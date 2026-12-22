# Custom LUT Gamma Variable Endpoints (AP + CP)

[Exact layout and address list](reference-layout.json) · [Validation record](validation.json) · [Source patch](source-changes.patch) · [Method 08 guide](../../../methods/08-custom-lut/README.md)

## Background and validation contract

Early custom LUT firmware hard-coded the Gamma curve endpoint as a fixed constant in both AP and CP (live view `122844`, photo `130944` / `130945`). When importing a native-parameter migration JSON (for example a look whose `live.gamma` endpoint is `130944` instead of `122844`, or an R5 photo endpoint of `131071`), AP `p4_json_compile` returns `-11 (P4J_NATIVE)`, which in fast-scan mode `p4_library_import` maps to `P4L_CHANGED` (the UI shows "card removed").

This change **removes the fixed-endpoint check in both AP and CP**, while keeping the existing safety and numeric contract:
- Both photo and live-view Gamma may specify any nonzero endpoint within the original 18-bit range (`1..262143`);
- The curve must still start at `0`, be monotonic nondecreasing, have 128 valid sampling intervals, and keep all 129 points at or below `262143`;
- The 32-bit little-endian control word at record offset `0x220` (bytes `544..547`) must equal `Y[128]`;
- All control-template bytes except `0x220..0x223` must still strictly match the stock/M4 template check;
- CP strength blending (10%–100%) still blends the actual Y values with the fixed ST curve; the derived check `p6n_validate_pair` validates the reachable range `[mixed(st, 1, s), mixed(st, 262143, s)]`; decoding and blending results for existing looks are completely unchanged.

> This change takes effect only when **deployed to both AP and CP together**.

## Option 1: Standalone binary patch source (recommended, aligned with mainline 6.01)

No private full LUT source tree is needed. Use the standalone relocation-free C source in this directory to patch an `appFw.so` and `cpapp-b.bin` that already contain the LUT framework:

### 1. AP `appFw.so` ([`lut_gamma_endpoints.c`](lut_gamma_endpoints.c))

- Pure standalone AArch64 C, with no writable globals and no dynamic relocations (ASLR-safe).
- Compile, then link into the combined AP RX segment, and replace the original fixed-check entry points with unconditional branches:
  - `0x0903bab8` (original `live_valid`, original bytes `c00900b4`) → `b lut_live_valid`
  - `0x0903d158` (original `gamma_valid`, original bytes `200100b4`) → `b lut_gamma_valid`

```powershell
zig cc -target aarch64-freestanding-none -O2 -fno-lto -mgeneral-regs-only `
  -ffreestanding -fno-builtin -fno-stack-protector `
  -fno-unwind-tables -fno-asynchronous-unwind-tables `
  -Wall -Wextra -Werror `
  -c native/custom-lut/gamma-endpoints/lut_gamma_endpoints.c `
  -o output/lut_gamma_endpoints.o
```

### 2. CP `cpapp-b.bin` ([`cp_gamma_endpoints.c`](cp_gamma_endpoints.c) + [`cp_gamma.ld`](cp_gamma.ld))

- Replaces 3 functions in place inside the original slots protected by the extended CRC (`0x00ba5a14`, covering `0x00120000..0x00128000`), using no extra RX hole space and padding spare bytes with Thumb NOP (`00bf`):
  - `.cp_gamma_live`: `0x00126070..0x0012610c` (156 B), entry `cp_live_valid_part0`, replaces `live_valid.part.0`
  - `.cp_gamma_p6`: `0x001262a8..0x001264ec` (580 B), entry `cp_p6n_validate_pair`, replaces `p6n_validate_pair`
  - `.cp_gamma_photo`: `0x00126710..0x00126818` (264 B), entry `cp_gamma_valid`, replaces `gamma_valid`
- After writing, recompute the extended CRC `0x00ba5a14` (`zlib.crc32(cp[0x120000:0x128000])`).

Standalone compile command:

```powershell
zig cc -target thumb-freestanding-eabihf -mcpu=cortex_a9 `
  -mthumb -mno-unaligned-access -Oz -g -std=c11 `
  -ffreestanding -fno-builtin -fno-stack-protector `
  -fno-unwind-tables -fno-asynchronous-unwind-tables `
  -nostdlib -Wall -Wextra -Werror `
  -Wl,--build-id=none,-e,cp_p6n_validate_pair `
  -Wl,-u,cp_live_valid_part0 -Wl,-u,cp_p6n_validate_pair -Wl,-u,cp_gamma_valid `
  -Wl,-T,native/custom-lut/gamma-endpoints/cp_gamma.ld `
  native/custom-lut/gamma-endpoints/cp_gamma_endpoints.c `
  -o output/cp_gamma_endpoints.elf
```

The unified CP build script [`native/open-gate/build_og_cp_avcam.py`](../../open-gate/build_og_cp_avcam.py) integrates this in-place CP replacement by default (disable it with `--no-gamma-endpoints`).

## Option 2: Apply patch from the LUT source tree ([`source-changes.patch`](source-changes.patch))

If you have a local LUT source working copy containing `20261021/task28_p1_runtime_codec`, `20261023_p3_native_engine` and `20261027_p6_reclaim`, you can also apply the source patch directly and rebuild AP and CP:

```powershell
git apply --check native/custom-lut/gamma-endpoints/source-changes.patch
git apply native/custom-lut/gamma-endpoints/source-changes.patch
```

When adapting an R5 preset, the photo part can keep `131071` and the first 128 Y values, and the live-view part can also keep any nonzero 18-bit endpoint (such as `130944`); each record must still use the corresponding M4 control template, update `0x220` in sync and recompute `payload_sha256`.

## English

Both AP and CP validators now accept record-defined nonzero 18-bit Gamma endpoints (`1..262143`) on photo and live branches instead of rejecting curves whose endpoint differs from fixed factory constants (`122844` / `130944` / `130945`). The curve must still start at `0`, be monotonic nondecreasing, sum to 128 sampling intervals, match the little-endian endpoint control word at offset `0x220`, and preserve all non-endpoint M4 control template bytes. Derived strength checks (`p6n_validate_pair`) validate the reachable blended range `[mixed(st, 1, s), mixed(st, 262143, s)]` for strengths `10%..100%`.

Two deployment paths are provided (both AP and CP must be updated together):
1. **Standalone binary patching (recommended)**: compile [`lut_gamma_endpoints.c`](lut_gamma_endpoints.c) for AArch64 (`appFw.so` hooks `0x0903bab8` and `0x0903d158`) and [`cp_gamma_endpoints.c`](cp_gamma_endpoints.c) with [`cp_gamma.ld`](cp_gamma.ld) for Thumb-2 in-place replacement of the three CP validators inside `0x00120000..0x00128000` (recomputing CRC `0x00ba5a14`; integrated by default in [`native/open-gate/build_og_cp_avcam.py`](../../open-gate/build_og_cp_avcam.py)). Exact addresses and original bytes are listed in [`reference-layout.json`](reference-layout.json).
2. **Source-tree patch**: apply [`source-changes.patch`](source-changes.patch) to a matching LUT source checkout and rebuild both processors.
