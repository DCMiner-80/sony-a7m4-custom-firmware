# LUT, aspect-ratio and sound component integration

This directory provides CP adaptation source, the exact address layout and offline component-integration tools for integrating a standalone aspect-ratio implementation into an existing LUT and sound framework. Public content is organized by function; test firmware versions, packages, per-round acceptance and research progress are maintained in the research repository.

You must hold the AP, CP and resource files listed in [layout.json](layout.json) yourself. Inputs and the compiler are checked against full SHA-256 values; these constraints define the applicable scope, and fixed addresses must not be treated as common across firmware versions.

## Integration method

| Object | Problem to solve | Implementation |
| --- | --- | --- |
| CP | Standalone aspect-ratio code occupies LUT data and resident adaptation space | Move aspect-ratio RX to `0x11B000..0x11D000` and BSS to `0x11D000..0x11D400`, use an independent READY word `0x1565F0C`, and coordinate BOOT, CRC and MMU mappings |
| ARM/Thumb | Absolute symbols lose the Thumb type | Preserve the type with `.type` and `.thumb_set`, and generate BLX |
| AP | Program headers, relocation tails and constructor entries are shared | Keep the main LOAD and append the aspect-ratio LOAD; 13 PHDRs and 4 new relocation entries follow the main 106 records, and chain the two constructor entries |
| Text | Aspect-ratio IDs `0x0200AB60..AB63` conflict with sound dialogs | Change only the 8 references in the aspect-ratio section to `0x0200AB4C..AB4F` |
| String container | Appended records may overflow u16 word offsets | Reorder live records, put the longest item last, and preserve the logical records of the 68 language-orientation banks |

AP aspect-ratio RX `0x09010000..0x0901831C` and LUT RX `0x09000000..0x0900C232` do not overlap; what must be coordinated is the old shared section, program headers, relocations and constructor entries. Do not overwrite the whole existing main line. For AVCAM/icon inputs see the [aspect-ratio reference layout](../../methods/07-custom-aspect-ratios/reference-layout.json).

## Tools

The [integration tool](../../a7m4/feature_integration.py) and [its tests](../../tests/test_feature_integration.py). CP source is in `cp/`; AP uses a three-way byte comparison against the common baseline and handles conflicts explicitly, while resources are merged by string records.

```powershell
python -m pip install -e ".[firmware,test]"
python -m a7m4.feature_integration cp --main local/main-cp.bin --gcc path/to/arm-none-eabi-gcc.exe --output local/combined-cp.bin
python -m a7m4.feature_integration ap --base local/base.so --main local/main.so --aspect local/aspect.so --output local/combined-appFw.so
python -m a7m4.feature_integration string --name string_english_horizontal.uxc --base local/base.uxc --main local/main.uxc --aspect local/aspect.uxc --output local/combined.uxc
python -m pytest -q tests/test_feature_integration.py
```

Run from a source checkout with the adjacent `native/`; a wheel-only standalone installation is not supported. Outputs must be new files; the tool refuses overwrites and Python `-O`, and it neither signs nor operates a device. `frozen_research_source_id` is a diagnostic identity for the exact input and must not be treated as a live hash of any later source.

## Scope and verification

[Component check summary](validation.json) and [layout and concurrency review method](REVIEW.md). CP, AP and 68 banks have been rebuilt and compared with the listed inputs, and the source and output identities stay fixed. The OS services used by native replay are modeled; offline checks cannot replace in-camera pixels, actual scheduling or performance tests.

The frozen basic integration recipe in this directory retains the early standalone reference-slot interface. The current complete LUT method supports SD JSON import, 16 slots, eight fine adjustments, strength and cache reuse; see [Custom LUT](../../methods/08-custom-lut/README.md). Do not treat this directory's old recipe output as the current complete LUT implementation, and do not replay old addresses on new combined files. JPEG cropping also requires independent synchronized metadata; see [JPEG EXIF dimension fix](../jpeg-exif-dimensions/README.md).

The output components are not sufficient to flash by themselves; full integration still needs sound libraries, AVCAM, icons, language resources, filesystem and partition verification. Vendor programs, color templates, DAT, build by-products and specific test-version records are not distributed in this directory.
