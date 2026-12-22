# Native custom-sound source

The six modules contain 65 fixed-link inputs in total (C, headers, assembly and linker scripts). They are adaptation code written for this project, not original Sony source. Camera firmware version numbers do not participate in the build; fixed VAs, protocol constants, menu IDs and schemas are ABI data of the reference layout.

| Module | Function |
|---|---|
| `runtime/` | RIFF/PCM validation, two-slot state, name and waveform persistence, SD listing and stock controller adaptation |
| `worker/` | Bounded event queue, deduplication, Q24/F0 conversion, native leases, AP/CP transactions, restart recovery |
| `volume/` | 10%–100% menu, 50% baseline, persistent sidecar and queued commit |
| `ui/` | Refresh three profiles and the parent page in the original GUI cycle after asynchronous commit completes |
| `owner/` | CP private BIND/PREPARE/COPY/COMMIT/POLICY and native short-sound lifecycle |
| `cp-gain/` | CP scalar correction for private sounds only, descriptor/cookie validation and state ranges |

The combined layout also includes a separately linked [handoff module](handoff/README.md), which handles mutual focus/shutter preemption, latest-trigger priority and a natural burst tail. It uses its own exact CP recipe and build command and does not change the fixed ABI of these six base modules.

The current composition applies the [sound lifecycle module](lifecycle/README.md) after the base handoff layer, connecting AP preparation with CP playback, reservation and gain rules. Sound resources are prepared by converting saved WAV files; daily playback uses in-memory data. The [LUT compilation cache](../persistent-cache/README.md) remains enabled. Right after power-on, custom sounds may take a few seconds to become active.

## Reproducing the build

The verified tools are the external Zig 0.15.2 AArch64 freestanding compiler and ARM GNU GCC 16.1.0 / Binutils. The tools are not packaged with the source; different compiler versions may change code layout, and the scripts reject digest mismatches—do not ignore errors and install anyway.

```powershell
python -m pip install -e ".[test]"
python tools/build_custom_sound_native.py --zig C:/tools/zig/zig.exe --arm-gcc C:/tools/arm/bin/arm-none-eabi-gcc.exe --output output/sound-native
```

`source-manifest.json` checks every fixed-layout input; `build-plan.json` records complete parameters, link bindings, section addresses/sizes, compiled-section digests and explicit post-link revisions. All modules have no unresolved symbols; AArch64 keeps the `-mgeneral-regs-only` contract, with no floating point/SIMD and no runtime library. Debug flags are preserved to reproduce the original compiled-section instruction layout; local debug ELFs or machine paths are not distributed.

On Windows, build arguments use paths relative to the module working directory, to avoid some GCC linkers misinterpreting non-ASCII absolute paths. We recommend placing the project and `output/` on the same drive and running the commands on this page from the repository root. The two callback modules are not standalone executables; a linker warning about missing `_start` does not mean there is an unresolved called symbol.

Each module keeps its original compiled ELF and also generates `installed.elf`, which applies the post-link revisions listed in the plan within same-length allocated sections and strictly verifies the final installed section digests. The runtime post-link revisions include mechanical/electronic front-curtain shutter support, preserving the switch on mode change, and the `PRIVATE/M4ROOT/GENERAL/SOUNDS/` scan/read path; actual installation uses the sections of `installed.elf`. None of these are directly flashable partitions or complete firmware; see [Method 6](../../methods/06-custom-sounds/README.md) for the complete file recipe.

## C core regression

```powershell
python tools/prepare_current_sound_sources.py --output output/sound-policy-source
C:/tools/zig/zig.exe cc -O2 -std=c11 -Inative/custom-sounds/runtime/include tests/native/custom_sound_core.c output/sound-policy-source/sound_core.c -o output/sound-core-test.exe
output/sound-core-test.exe
```

The generator derives the current policy source from the fixed input without overwriting the original input. The checks cover PCM decoding, AF-S/AF-A/AF-C/MF routing, default fallback, mute, mechanical/front-curtain playback, switch preservation on mode change, failed commits not changing state, complete snapshot restoration and tamper rejection. These are host logic checks, not in-camera audio or power-loss experiments.

## English

The six modules contain the project's own adaptation code, not original Sony source. Their fixed addresses and protocol/schema IDs describe the exact reference ABI, never a firmware display release. Use external Zig 0.15.2 and ARM GCC 16.1.0, run the build command above from the repository root, and select a fresh output directory. The builder validates the source inventory, complete compile/link arguments, section address/size/hash, unresolved symbols and explicit post-link corrections. `installed.elf` reproduces the final installed sections; it is not an installable firmware or partition image. The installed runtime includes mechanical/front-curtain support and the `PRIVATE/M4ROOT/GENERAL/SOUNDS/` directory through explicit post-link edits. Generate current-policy C with `tools/prepare_current_sound_sources.py` for the host harness; the fixed-layout compiler inputs remain intact. The C harness checks policy/persistence with synthetic PCM and no camera I/O.

The integrated layout adds a separately linked [handoff module](handoff/README.md) for mutual focus/shutter preemption, latest-trigger priority and a natural final tail. Its own exact CP recipe and build command preserve the six base modules' fixed ABI.

The current [sound lifecycle layer](lifecycle/README.md) composes AP resource preparation with CP reservation cancellation, shared gain reads and repeated focus playback. It restores conversion from the saved WAV when resources are prepared; the persistent audio-result wrapper is not active. [Base LUT compilation caching](../persistent-cache/README.md) remains enabled. Custom sounds may take a few seconds to become active after power-on.
