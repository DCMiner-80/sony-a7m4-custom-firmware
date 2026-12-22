# Hardware-Safe Async Burst Shutter Sound Retrigger

## Root Cause

The old synchronous burst patch ([parent directory R2 scheme](../README.md)) calls native `dma_stop(0)` (`0xa56c57`) first during a burst, then calls `dma_start(0)` (`0xa55d73 -> 0xa56bb2`) microseconds later.

On real ILCE-7M4 hardware, `0xa56c57` writes stop command `0xbf` to `0xf48a1c30` and returns immediately, while the audio DMA hardware is still command-busy (`0xf48a1c34 & 7 != 0`) and the running flag (`0xf48a1c1c & 3`) has not dropped. The immediately following `0xa56bb2` sees `0xf48a1c34 != 0` and returns error `2` directly (`0xa55d73` returns `0x1003`). As a result, every burst trigger first cuts off the previous sound and then falls back to slow native Stop + Sysnd property teardown/setup (~110–150 ms silence), producing a steady 2:1 dropped-sound pattern at 10 fps electronic shutter and mechanical bursts.

On ILCE-7M4 silicon, `dma_stop(0)` (`0xa56c57`) writes stop command `0xbf` to `0xf48a1c30` and returns immediately while hardware keeps `0xf48a1c34` (command busy) and `0xf48a1c1c` (running) asserted until stop settles. Calling `dma_start(0)` (`0xa55d73 -> 0xa56bb2`) microseconds later fails with `0x1003`, chopping the active sound and falling back to slow native Stop + Sysnd property teardown/setup (~110–150 ms silence, producing ~2:1 dropped shots in Hi+ electronic and mechanical bursts).

## Design

1. **Two-phase in-lease async retrigger on CP** ([cp_shutter_burst_handoff.c](cp_shutter_burst_handoff.c) · [cp_shutter_burst_handoff.S](cp_shutter_burst_handoff.S) · [cp_shutter_burst_handoff.ld](cp_shutter_burst_handoff.ld) · [cp_shutter_burst_reservation.c](cp_shutter_burst_reservation.c)):
   - Hooks the native audio driver poll entry `0xa55a48` with a 24-byte resident gate `audio_poll_gate` (`0xba52e8..0xba5300`, checks `0x1565f08 == 1`, and falls back directly to stock `0xa55a4c` on `bad_sound`), jumping to `sound_audio_poll_hook` (`0x01045b00..0x01046000`, reusing the tail of the executable page already mapped by CP extended startup, strictly non-overlapping with `cp_ext .text 0x010457a0..0x01045b00`).
   - When the same custom sound is triggered in a burst, issues only `0xbf` without releasing the Sysnd resource lease; masks native completion polling during `RW_STOPPING`, waits for hardware `0xf48a1c34 == 0 && 0xf48a1c1c == 0`, then clears `0x145b070..7c` inside the original lease and calls `0xa55d73(0xfc6ad8, 0xfc6af4, 0)` to replay from sample 0; during `RW_POST_START`, waits for `0xf48a1c1c != 0` before handing back to native completion polling.
   - For the second shutter arriving while the first cold-start shot is still initializing properties (`B(0xf57bac) == 1`), adds `RW_DEFERRED` delayed retrigger: after the first sound plays, it automatically triggers the second shot within the lease, avoiding the first round dropping the second sound.
   - Explicit Stop, `preparing()`, mute/off, cross-class preemption (focus↔shutter) and the hardware timeout watchdog (>40 ticks) all immediately clear the async state and return control to the native flow; the sound page CRC is recomputed synchronously (`0xba51ec = ~crc32(0x11e000..0x120000)`).
   - **`6.17` long-recording permanent-silence fix**: corrects the `busy()` test to `p[0] > 1u` (preventing `PIN[0]==1` constant focus reservation from making the handoff layer misjudge a permanent busy state and mask all electronic-shutter and focus sounds), adds a 100-tick stuck-busy watchdog and upgrades `drain()` to a strong CAS.
   - **`6.21` burst cadence uniformity, power-on/wake latency and Auto Review burst deadlock fixes**:
     - **Cadence uniformity**: adds a Layer-1 bounded MMIO short spin in `begin_in_lease_rewind()` (`RW_IMMED_SPIN_MAX = 8192`), paired with Layer-2 5 ms `sound_handoff_tick()` stepping `step_in_lease_rewind_hw(..., 0)`, removing 20 ms audio-poll-grid quantization and sound-tail truncation jitter;
     - **Power-on/wake first-shot latency**: AP-side hooks `0x08fb0c00` (`port_csnd_reclaim_eligible`), `0x08fb0710` (`port_csnd_resource_tick`) and `0x08fb4e28` (`port_csnd_private_start`, tightening the `CP_QUERY` timeout limit to +75 ticks ≈ 155 ms), shortens the failure-reclaim wait at `0x08fb25ac` from 250 ticks to 25 ticks (~52 ms), and proactively triggers `csnd_event_startup` when the CP ready reply arrives at cold start;
     - **Auto Review + electronic shutter burst deadlock fix**: tightens the `.resgate` limit to `0x00ba58e4` (exactly 36 B), completely preserving the adjacent `0x00ba58e4..0x00ba5900` (28 B) `aspect_prereview_resident` resident trampoline, preventing Auto Review `0x1005`/`0x1012` from skipping the native YC PIN constructor (`0x00424018`) and sliding into the `0x00ba5900` CRC32 loop, which deadlocks the capture chain.
2. **AP 450.79 ms silence-tail extension** ([ap_shutter_pad_450ms.c](ap_shutter_pad_450ms.c) · [ap_shutter_pad_450ms.ld](ap_shutter_pad_450ms.ld)):
   - Extends the coverage of `pad_shutter` (`0x9048e00`, called from `0x8fb31f4`, ASLR-safe) from `<= 100 ms -> 200 ms` to `<= 400 ms -> 450.79 ms` (`349` blocks = `11168 B` = `10819` frames @ 24 kHz), covering low-speed (3 fps) through high-speed (10 fps) bursts and longer custom shutter WAVs (such as 255 ms). Slot 1 focus sound and audio over 400 ms pass through unchanged.
   - After flashing, re-import a custom shutter WAV once from the camera menu so the 450 ms silence tail takes effect.

## Build & Integration

The CP side is already integrated directly into [native/open-gate/build_og_cp_avcam.py](../../../open-gate/build_og_cp_avcam.py) (compiled and applied together with `--input-cp` by default; disable with `--no-shutter-burst`). Standalone compile verification command (requires Zig 0.14.1+):

```powershell
# CP module (Thumb-2 soft-float, same as build_og_cp_avcam.py)
zig cc -target thumb-freestanding-eabi -mcpu=cortex_a9-neon-vfp3 -mfloat-abi=soft -Oz -g `
  -ffreestanding -fno-builtin -fno-stack-protector -fno-unwind-tables -fno-asynchronous-unwind-tables `
  -fno-jump-tables -ffunction-sections -fdata-sections -Wall -Wextra -Werror -nostdlib `
  -Wl,--gc-sections -Wl,--build-id=none `
  -Wl,-u,admission_gate -Wl,-u,begin_gate -Wl,-u,app_admission_gate -Wl,-u,reserve_gate -Wl,-u,audio_poll_gate `
  -Wl,-T,native/custom-sounds/burst/async/cp_shutter_burst_handoff.ld `
  native/custom-sounds/burst/async/cp_shutter_burst_handoff.c `
  native/custom-sounds/burst/async/cp_shutter_burst_handoff.S `
  native/custom-sounds/burst/async/cp_shutter_burst_reservation.c `
  -o output/cp_shutter_burst.elf

# AP 450ms padding module (AArch64, written into 0x9048e00..0x9049000)
zig cc -target aarch64-freestanding-none -Oz -g -ffreestanding -fno-builtin -fno-stack-protector `
  -mno-outline-atomics -nostdlib -Wall -Wextra -Werror -Wl,--build-id=none,-e,pad_shutter `
  -Wl,-T,native/custom-sounds/burst/async/ap_shutter_pad_450ms.ld `
  native/custom-sounds/burst/async/ap_shutter_pad_450ms.c `
  -o output/ap_shutter_pad_450ms.elf
```

## Verification

- **Offline hardware-busy Unicorn emulation**: with simulated `0xf48a1c34`/`0xf48a1c1c` busy delay, the negative control (old R2) reproduces `10/20` for a 10 fps 20-shot burst (9 fallback Stops); the new design reaches `20/20` under all four `(stop_busy, start_busy)` parameter sets (1 native admission, 0 native Stops), `7/7` for 8.7 fps mechanical bursts, `8/8` for 3 fps slow bursts, `10/10` for cold-start delayed retrigger, and passes all lifecycle/watchdog/`bad_sound` fallback and AP dual-ASLR tests.
- **On-camera verification**: confirmed on real ILCE-7M4 mainline `6.03`; every burst frame plays its sound normally with no dropped sounds. See [reference-layout.json](reference-layout.json) for the complete addresses and contract.
