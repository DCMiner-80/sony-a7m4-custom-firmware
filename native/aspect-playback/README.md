# In-camera playback zoom for custom-aspect photos

This component completes native size recognition and JPEG read layout for custom-cropped photos, so JPEG / RAW+JPEG images can be zoomed in the in-camera album. The photo's actual crop width and height are preserved, and the RAW original frame and gallery are unchanged. The maintainer confirmed the fix on a physical camera.

[Method and address notes](../../methods/07-custom-aspect-ratios/IMPLEMENTATION.md) · [Exact input/output and source identity](layout.json) · [Component tool](../../a7m4/aspect_playback.py)

## Two processing layers

| Layer | Processing |
| --- | --- |
| AP native size recognition | Hooks `0x904C000` at `0x2E2922C`. STILL types accept the 12 distinct output sizes formed by four ratios, full-frame/APS-C, and L/M/S. Other inputs continue to the original function; `x0..x7` and the nine stack arguments are preserved. All four existing call sites share this result. |
| JPEG read layout | Native Exif reading recognizes only a limited set of aspect ratios; sizes such as 65:24 leave the ratio-valid bit in `CamMetaInfo[0xC]` at 0. Hooks `0x470400` at the JPEG-specific getter exit `0x272130`, adding only the base layout hint 0 and valid bit 1 for photos whose metadata dimensions are valid, whose ratio is invalid, and that exactly match a project size. |

The base layout hint is native enum-compatibility information; the independent pixel width and height still govern decoding and scaling, so a 65:24 photo does not become 3:2. Ratios natively recognized such as 5:4 keep their original classification, and unknown sizes keep their original handling. RAW types and JPEG/HEIF capture writes are not modified.

AP code/table is 160 bytes with a 272-byte reservation; `libmpr` code/table is 184 bytes. Both extend their existing RX program-header range, keep file lengths unchanged, and add no BSS, heap or persistent state. AP preserves the LUT and sound segments; `libmpr` preserves sound CommonStop and the JPEG EXIF write fix. Do not overwrite the current component with an old standalone full library.

## Building components from exact inputs

Run from the source checkout and keep the adjacent `native/` directory. Use Zig 0.14.1 Windows x86_64; full compiler SHA values are in `layout.json`. Inputs are the AP after existing feature composition and the `libmpr` with sound / JPEG EXIF fixes, not unmodified stock files. The tool checks full input, source, compiler and output SHA values and refuses to overwrite existing files.

    python -m pip install -e ".[firmware,test]"
    python -m a7m4.aspect_playback --component ap --input local/appFw.input.so --zig path/to/zig.exe --output local/appFw.playback.so
    python -m a7m4.aspect_playback --component mpr --input local/libmpr.input.so --zig path/to/zig.exe --output local/libmpr.playback.so
    python -m pytest -q tests/test_aspect_playback.py

The output parent directory must already exist; the tool only generates the two components and does not package, sign or access the device. The integration order is existing sound/LUT AP → this component AP; JPEG EXIF-dimension sync `libmpr` output → this component MPR. Full installation still requires the filesystem, partition and update-package build workflow.

## Validation limits

Public source rebuilds from the exact inputs and is byte-identical to the accepted AP/MPR components. In native read comparisons, custom JPEG changes only the runtime ratio-valid bit while preserving pixel width and height; ordinary 3:2 and RAW metadata are unchanged. For AP native geometry, a 7008×2584 image produces a 7008×2592 aligned canvas while the valid area stays 7008×2584. The actual hooks preserve calling conventions at both load bases.

Read replay uses explicit libc / allocation / lock / message-service models; the optional XMP-overwrite allocation-failure branch is covered. Offline replay does not run hardware entropy decoding, SD IO or display interaction; the physical zoom conclusion comes from the maintainer's single A7M4. HEIF playback zoom is outside the acceptance scope of this JPEG read component.
