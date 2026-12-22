# LUT touch selection and aspect-menu icons

[Custom LUT](../../methods/08-custom-lut/README.md) · [Custom aspect ratios](../../methods/07-custom-aspect-ratios/README.md) · [Exact component recipe](layout.json)

For later AP title glyph changes, see [Picture Profile and LUT icons](TITLE-ICONS.md). [Runtime cleanup](../../methods/08-custom-lut/RUNTIME-CLEANUP.md) folds this page's touch logic into GUI dispatch; the original standalone component is still used to rebuild the prerequisite stage.

## Changes and composition

This component completes two UI behaviors: the numbered column on the left of Custom LUT supports touch selection and preview; the aspect-ratio menu shows a corresponding small icon for 17:6, 65:24, 5:4 and 7:6. The maintainer confirmed on camera that both reported issues are fixed.

The AP order is: existing sound lifecycle → playback-magnification compatibility AP → `lut-touch` → `aspect-ap`. Aspect-ratio icons also need both resource components `image-23` and `image-32`, which act on `/share/app/image_00_23_IPSX.uxc` and `/share/app/image_00_32_IPSX.uxc`. Each step accepts only the complete input hashes listed in the [recipe](layout.json); these are components for already-integrated features, not direct patches to official firmware.

The LUT selection notification is native `020F0001`, type 4; message `+10/+14/+18` are widget 9, scene D9 and the absolute row number. 0 is "Off", and 1–16 map to internal slots 0–15. `03010000` is only touch-begin and carries no row number. The new entry is at `904D000`, called from fixed dispatch table `903104C`; continue using the original preview queue and OK/MENU save/cancel without committing on touch. The original size recognition at `904C000`, original transaction functions and object ownership remain. `abi.h` describes only accessed fields, not a complete GUI object that can be separately allocated.

Aspect-menu small icons are in option table `9020000+(4+i)*80h+0Ch`, separate from Fn's `+20/+24`. The four new entries originally copied the 3:2 small-icon field; they now map to `02001E98..02001E9B`. The new resources keep the stock menu 76×40 canvas, 80-pixel aligned row stride and RGBA4444 format, reuse the numeric artwork of existing Fn resources, and encode into 4096/2304 two F0 blocks. All original and Fn compressed image bytes are preserved, using the all-zero tail reserved space so file length and filesystem allocation stay unchanged.

## Offline build

Run from the repository root with Python 3.11+ and project dependencies; native entries use the Zig compiler specified by the recipe. Input files are extracted by the user from matching components, and output paths must not already exist.

```powershell
python -m a7m4.menu_ui_fixes --component lut-touch --input appFw.playback.so --zig C:/tools/zig/zig.exe --output output/appFw.touch.so
python -m a7m4.menu_ui_fixes --component aspect-ap --input appFw.touch.so --output output/appFw.menu.so
python -m a7m4.menu_ui_fixes --component image-23 --input image_00_23_IPSX.uxc --output image_00_23_IPSX.menu.uxc
python -m a7m4.menu_ui_fixes --component image-32 --input image_00_32_IPSX.uxc --output image_00_32_IPSX.menu.uxc
```

Integrate the icon AP fields together with both resource banks, then update partition checksums, package and sign per the original flow. Component tools process only local files and do not write to the camera. Complete AP, resource banks and firmware are not published in this directory.

## Scope and implementation

The LUT number column now accepts touch selection through the native row-selection notification. Row zero means Off; rows 1–16 map to slots 0–15. The original preview queue, confirmation and cancellation retain transaction ownership. Touch-begin is a separate event without a selected-row payload.

The aspect popup uses a separate compact icon field from the Fn images. Each added ratio now has its own 76×40 menu image. The resource builder reuses the accepted numeric artwork, preserves all original/Fn compressed payloads, and retains both bank lengths. Its two independent compressed blocks match the existing 4KiB block profile.

Apply the AP components after sound lifecycle and the aspect-playback AP layer, in the order shown above, and apply both image-bank components for the aspect popup. The exact inputs and outputs are pinned in `layout.json`; earlier standalone recipes retain their own limits. CP, MPR, capture geometry and the existing playback helpers are unchanged by these UI layers.

The public source rebuilds the accepted AP stages and both image banks exactly. Native instruction replays cover row handling, menu queries and resource parsing; OS/model/render services and hardware decoding have separate boundaries. The maintainer confirmed the two reported UI issues on camera; this is not acceptance of every mode, output or body.
