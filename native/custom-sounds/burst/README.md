# Electronic shutter burst playback

> **Current on-camera-verified implementation**: prefer the [hardware-safe asynchronous in-lease DMA retrigger scheme (`async/`)](async/README.md) (it fixes the older synchronous `dma_stop + dma_start` returning `0x1003` in the busy state at `0xf48a1c34`/`0xf48a1c1c` on hardware, which caused every second burst sound to be dropped, and extends the AP silent tail to 450.79 ms to cover 3–10 fps bursts and longer shutter WAVs). The historical synchronous recipe in this directory is retained only to reproduce the 2026-11-21 standalone input pair.
>
> **Current on-camera-verified implementation**: see [`async/README.md`](async/README.md) for the hardware-safe two-phase async in-lease DMA retrigger (`0xa55a48 -> audio_poll_gate -> sound_audio_poll_hook`) and 450.79 ms AP silent-tail padding. The files in this directory remain pinned to the earlier 2026-11-21 synchronous recipe.

Applies to the following components that already integrate custom sounds on the ILCE-7M4. Run commands from the repository root. First check the SHA-256 of the two local inputs, and prepare ARM GNU GCC 16.1.0 and Zig 0.14.1. The build command rebuilds the two modules from C and assembly and checks the address, length and content digest of each allocated section. The next two commands then each verify the complete component, apply the changes and verify the complete output. Use both outputs together for the same firmware. To roll back, use the original pair of saved input components.

From the repository root, use ARM GNU GCC 16.1.0 and Zig 0.14.1 to rebuild and verify the native modules. Apply the recipe to both integrated components identified below. Integrate the resulting AP and CP together. To roll back, use the saved input pair.

| Component | Input SHA-256 | Output SHA-256 |
|---|---|---|
| AP · `appFw.so` | `5fce9c73b9dff3f42f8ade3effc848ddbf1c24f39f8cea036e5c29700759a8fa` | `01a89f1cba17c995cf6525b83c68c9f081c01e57247135b53b022ed89ffe1941` |
| CP · `cpapp-b.bin` | `cebf825e159fbf6974dbbf95a5e987d18b7db8526a98a96130257a2b808ae5da` | `13f744e25ebb46d2a5f82e6fc5fbd33e9b2989ed89c74e940d25b2a8be9c7b51` |

```powershell
python tools/build_sound_lifecycle.py --burst --arm-gcc C:/tools/arm/bin/arm-none-eabi-gcc.exe --zig C:/tools/zig/zig.exe --output output/burst-native
python -m a7m4.custom_sound_lifecycle --burst --component ap --input local/integrated/appFw.so --output output/appFw.burst.so
python -m a7m4.custom_sound_lifecycle --burst --component cp --input local/integrated/cpapp-b.bin --output output/cpapp-b.burst.bin
```

## Playback

AP calls the conversion wrapper (`0x9048E00`) at `0x8FB31F4`. After the original converter finishes, short sounds of at most 78 encoded blocks in the shutter slot reuse the zeroed tail of the buffer, extending the effective length to 155 blocks. Each block is 32 bytes and holds 31 samples at 24 kHz. The padded resource lasts 200.21 ms in total, keeping the original audio samples and volume. The capacity check reserves 64 bytes at the end. [AP source](pad.c)

When a similar custom shutter sound in CP is already playing, it moves the playback position back to the start through the native DMA stop and start calls, keeping the current volume, buffer and completion callback. If the shooting interval is shorter than the resource length, every shot can reuse this player. After the last replay, the player finishes the tail naturally and releases. If a later trigger arrives before the audible part of the previous sound has ended, it still cuts off the previous sound. During the first sound's wait for property initialization, repeated triggers may coalesce. [CP source](handoff.c) · [Component recipe](../../../a7m4/profiles/custom-sound-burst.json)

The AP extends the encoded length of shutter-slot clips of up to 78 blocks into the zeroed tail of the conversion buffer. The resulting 155 blocks last 200.21 ms. The CP rewinds an active custom shutter clip through the native DMA calls, retaining its gain, buffer and completion callback. The final clip plays through the tail and releases the player. An exposure that arrives while audible samples are still playing can interrupt them. Requests arriving during initial setup can still coalesce.

## Validation

Native code replay used a 69.75 ms shutter-sound resource triggered every 100 ms. Initial property-callback delays were modeled at 10, 20 and 30 ms; all three runs produced 20 starts for 20 triggers. After the first shot, every start occurred in the same simulation step as its trigger. With intervals varying from 100–130 ms, 10 triggers also corresponded one-to-one with starts. These times come from the scheduling model; physical exposure-to-speaker latency remains unmeasured.

Native replay used a 69.75 ms clip and a 100 ms trigger interval. With modeled initial delays of 10, 20 and 30 ms, each run produced 20 starts for 20 triggers. After the first shot, every start occurred in the same simulation step as its trigger. A ten-shot run with varying 100–130 ms intervals also produced one start per trigger. Camera exposure-to-speaker latency remains unmeasured.
