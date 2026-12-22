# Custom Creative Look: SD-card import and independent adjustments

[Modification locations and implementation](IMPLEMENTATION.md) · [JSON format](FORMAT.md) · [Combining with other methods](INTEGRATION.md) · [Training results](../../docs/custom-lut-training/README.md) · [Agent training method](../../docs/custom-lut-training/AGENT_TRAINING.md) · [English interface resources](UI-LANGUAGES.md) · [Joystick and dial input](INPUT.md) · [34-language rename and Fn menu](FN-MENU.md)

See the [cleanup method](RUNTIME-CLEANUP.md) for runtime code cleanup and the current component identities. The maintainer tested the cleaned integrated firmware and reported normal operation with no observed problems.

Adds **Custom Creative Look** under **Exposure/Color → Color/Tone** on the Sony A7 IV (ILCE-7M4). Each look stores its own parameters and can be previewed, adjusted, replaced and deleted directly on the camera.

- **Import converted JSON-format Custom Creative Look files individually from an SD card**, one file per look.
- **Each look has eight built-in adjustments and one strength control**. The preview page shows the eight adjustments; the detailed adjustment page shows all nine.
- **The first use after each power-on takes about 1 second to load**. The actual time varies with the file, card and camera state.
- **There are 16 custom slots in total, replaceable at any time**. Imported looks and each slot's parameters are stored in the camera; later use does not depend on the original SD-card files.

## Usage

On combined firmware that supports this feature, open **Custom Key/Dial Set.** for stills or movies and assign **Custom Creative Look** under **Color/Tone** to a camera button. If the [34-language rename and Fn-menu method](FN-MENU.md) is also integrated, you can add it under **Fn Menu Settings → Exposure/Color → Color/Tone** to the 12-tile Fn quick menu (the menu name is unified as "Custom Creative Look / 自定义创意外观" across all 34 languages). Back on the shooting screen, press the custom button or select it from the Fn menu to open the slot selection page. The camera-button entry has been confirmed on ILCE-7M4 hardware; the Fn menu and 34-language rename have completed dual-ASLR offline verification and await on-camera acceptance. [Shortcut modification locations and method](IMPLEMENTATION.md#lut-shortcut)

1. Place the converted `.json` files in the SD card's `PRIVATE/M4ROOT/GENERAL/LUT/` directory.
2. Open **Custom Creative Look**, press Left to enter import, choose the memory card and look file, and follow the on-screen prompts to import or replace a slot.
3. Use the direction keys, joystick, dial or the left number column on the touch screen to select a look for preview, then press Right to enter detailed adjustment. Select an item with Left/Right, and change the value with Up/Down, the dial or the on-screen adjustment controls. On the list page, turning the dial right moves down and left moves up; on the fine-adjustment page, turning right increases and turning left decreases.
4. Confirm to save; Cancel returns to the previous selection and parameters. **Reset** restores that look's default parameters and 100% strength. The delete page can delete the current look or clear all looks.

Ordinary `.cube`, DCP and similar files must first be converted to this project's native parameter JSON; renaming the extension does not convert them. JSON format and color-match quality are two separate things; see [format and conversion boundaries](FORMAT.md).

The base compilation result is stored in the camera and can be reused directly after power-on; the eight adjustments and strength can still be adjusted and saved independently as usual.

## File size and count requirements

| Item | Current requirement |
| --- | --- |
| Individual look file | Valid, nonempty UTF-8 native JSON, **at most 128 KiB (131,072 bytes, inclusive)**; measured by the actual size of each extracted file |
| SD-card import directory | **At most 256 directory entries** in `PRIVATE/M4ROOT/GENERAL/LUT/`; non-JSON files and subfolders also count, and subfolders are not scanned recursively |
| Stored in camera | **16 custom look slots**, replaceable or deletable; Off does not occupy a look slot |
| Filename | At most **63 UTF-8 bytes** including the `.json` extension; multibyte characters such as Chinese cannot be counted by character count; extension matching is case-insensitive |

Extract the look package first and put the required JSON files directly in the directory above. When the file count exceeds the limit, the scan fails — **it does not just show the first 256 entries**. Add files in batches and move archives, documentation and unnecessary subfolders out of that directory; the camera still stores at most 16 looks at once, while the memory card can hold more candidates.

Oversized or invalid JSON may cause scanning or import to fail. Firmware with [SD import list fast scan](../../native/lut-sd-read/README.md) enabled lists candidates by filename and reports an error only when such a file is selected and import is confirmed. If a file does not appear, first check the filename, format and target directory. The limits above apply to individual files, the designated import directory and on-camera slots; they are not a limit on the total file count of the whole SD card.

## Nine adjustments

| Item | Range |
| --- | --- |
| Contrast, highlights, shadows, saturation | −9 to +9 |
| Fade, sharpness, clarity | 0 to 9 |
| Sharpness range | 1 to 5 |
| Strength | 10% to 100%, in 10% steps |

Lowering strength gradually approaches the **fixed stock ST default look**, independent of the current ST adjustment values. Each slot stores its eight adjustments and strength independently.

## Camera interface

The photographs were supplied by the maintainer. The look names in the photographs are for demonstration only and do not mean this repository distributes that look data or promises equivalence to any commercial preset.

| Menu entry | Preview and eight adjustments |
| --- | --- |
| ![Custom Creative Look menu entry](images/menu-location.png) | ![Look preview](images/preview.png) |
| Nine-item detailed adjustment | Strength adjustment |
| ![Detailed adjustment](images/adjustments.png) | ![Strength](images/strength.png) |
| Select memory card | Select JSON file |
| ![Memory card](images/card-selection.png) | ![Look file](images/file-selection.png) |

## Implementation resources

This method provides implementation notes, specific modification locations, component identities and scope manifests, an independently buildable [CP cache core](../../native/custom-lut/README.md), an [AP compiled-result cache](../../native/persistent-cache/README.md), and camera interface photographs. Complete AP/CP, manufacturer color data and firmware installation packages are not distributed in this method; no one-command full firmware builder is added here.

When other features are involved, read the [integration notes](INTEGRATION.md) first. Do not overwrite files that already contain new features with an older complete AP/CP.

## Touch number column

The left number column can be touched to select Off or 01–16, and the look name and preview update with the selection. After touch selection, press OK to save; MENU cancels and returns to the previous selection; unimported slots can still be selected for import. The maintainer confirmed on hardware that the number-column touch issue is fixed.

For implementation and exact component builds, see [menu UI components](../../native/menu-ui-fixes/README.md); for the combination order, see the [integration notes](INTEGRATION.md).

## 4K 60P lower-half horizontal white line fix (CP 3D-Grid SRAM upload dedup)

When using a 3D-grid Custom Creative Look in 4K 60P video, the earlier CP engine `grid_bind.c` unconditionally set `param[0x24] = 1` on every frame, causing `0x3D20EC → 0x6DB6EA` to assert `[mmio+0xAD40] = 1` at 60 Hz during active scanout (the CPU exclusively locks the 405-point 3D-Grid SRAM), producing a 2–3 px horizontal bright line in the lower half of the frame (`y ≈ 1745..1800`).

- **Fix implementation**: In [`native/open-gate/og_cp_branch.c`](../../native/open-gate/og_cp_branch.c), [`og_cp_gates.S`](../../native/open-gate/og_cp_gates.S) and [`build_og_cp_avcam.py`](../../native/open-gate/build_og_cp_avcam.py), hook `0x3D20B0` (`0x6DB656`) and `0x3D20EC` (`0x6DB6EA`) through permanent RX gates (`0x00BA33E0..0x00BA35F0`, avoiding `0x0011C000..0x0011E000`, which boot remaps to `RW, XN=1` on hardware), and use the 2-slot per-MMIO-channel 64-bit hash cache at `0x00117120` to deduplicate the 405-word 3D grid: when hardware is already enabled and the grid content is unchanged, the SRAM lockout write is skipped; switching looks, changing strength, toggling the look or an ISP reset immediately triggers the stock upload.

## Picture Profile / Log Shooting exclusion, inhibit-reason prompt and `MR → PP` oversaturation fix

On earlier firmware, selecting a look in **Custom Creative Look** after enabling **Picture Profile** caused the control domain to return an inactive state, leaving the page stuck on "Processing..." with no way back; switching from `MR1` (Custom Creative Look on, Picture Profile off) to `M` (Picture Profile on) could occasionally leave the Custom Creative Look color domain behind and cause oversaturated video.

- **Fixes and enhancements (`6.19 ~ 6.10`)**:
  - **Menu placement and automatic gray-out (`6.04 / 6.07`)**: Place **Custom Creative Look (`MID 1589 / 0x635`)** immediately after the stock **Creative Look (`0x1F2`)** under **Exposure/Color → Color/Tone**; when **Picture Profile** or [Native Log Shooting (Method 16)](../16-native-3d-lut/README.md) is on, automatically gray it out, disable it and actively clear the `n6` domain (`ap_lut_sync_custcl_domain` / `port_lut_n6_effective_pp`), completely eliminating `MR1 → M (PP ON)` oversaturation;
  - **Stock inhibit-reason popup (`6.08 / 6.09`)**: Set the `MID 1589` leaf `+0x68` to `0x3E89` and hook `0x01C0EC78` (`port_custcl_disabled_caution`); when the grayed-out **Custom Creative Look** is clicked in the main menu or Fn menu, reuse the stock Creative Look `vt[0](0x0690)` to show the exact stock message 「该操作或设定无法如下进行。/ 图片配置文件 开」 ("This operation or setting cannot be performed as follows. / Picture Profile On") or the Log Shooting prompt (verified on camera on `6.09`);
  - **Compatibility fallback hang protection retained (`6.19 / 6.20`)**: Retain the `0x09006460` / `0x0903E118` / `0x0904ED00` fallback hooks and the localized notice `0x0204E89A` (「已开启图片配置文件，自定义创意外观不会生效」 — "Picture Profile is on; Custom Creative Look will not take effect"), and fully preserve all original Creative Look operation prompts when Picture Profile is off.

## Variable Gamma endpoints support (AP + CP remove the fixed-endpoint restriction together)

Earlier firmware fixed the end points of the photo and live-view Gamma curves to stock constants (live view `122844`, photos `130944` / `130945`), causing some migrated native parameter JSON files (for example `live.gamma` ending at `130944`, or R5 photo ending at `131071`) to trigger AP `p4_json_compile` returning `-11 (P4J_NATIVE)` on import (manifesting as abnormal behavior in fast-scan mode).

- **Fix implementation**: See the [variable Gamma endpoints notes and standalone source](../../native/custom-lut/gamma-endpoints/README.md) ([layout manifest](../../native/custom-lut/gamma-endpoints/reference-layout.json)). On both AP (`lut_gamma_endpoints.c`, jump-replacing `0x0903bab8` `live_valid` and `0x0903d158` `gamma_valid`) and CP (`cp_gamma_endpoints.c` + `cp_gamma.ld`, in-place replacing `0x00126070` / `0x001262a8` / `0x00126710` and recalculating CRC `0x00ba5a14`), remove the fixed-endpoint check and allow any nonzero 18-bit endpoint (`1..262143`), while still strictly validating a start point of `0`, monotonic non-decreasing values, 128-sample segments, the `0x220` control word equaling `Y[128]`, non-endpoint control template bytes, and the reachable range of CP 10%–100% strength blending. This change has completed offline emulation verification on AP dual-ASLR and full CP paths.

## Auto Review Custom Creative Look fallback-to-ST color fix

When **Custom Creative Look** is on and **Auto Review** is enabled for shooting, earlier versions (`≤ 6.38`) saved photos with correct color, but the Auto Review preview that appeared immediately after the shot fell back to the stock **ST (Standard)** color.

- **Root cause (`cpapp-b.bin`)**: Auto Review after mechanical-shutter shooting goes through the PreReview pipeline (`0x0041fe30..0x00420238`), which missed two Custom Creative Look connections:
  1. The PreReview Tone/Gamma build entry `0x0079d918` did not call `p3_photo_tone_defaults` (`0x00119805`);
  2. The 3D-LUT grid bind entry `0x0022325c` called `p3_grid_bind_frame` (`0x0011c4cd`) while admitting only the main photo frame (`q[12]==6, meta[11]==3`), whereas PreReview frames carry `q[12]==0x0b, meta[11]==1`, so they were rejected outright and fell back to default ST.
- **Fix implementation**: [`native/open-gate/autoreview_cl.c`](../../native/open-gate/autoreview_cl.c) and [`autoreview_cl_hooks.S`](../../native/open-gate/autoreview_cl_hooks.S) (compiled into the CP Extension by [`build_og_cp_avcam.py`](../../native/open-gate/build_og_cp_avcam.py)):
  - Inject a PreReview Tone/Gamma hook at `0x0079d918`;
  - At `0x0022325c`, for PreReview frames, construct a copy on the stack (`q_copy[12]=6, meta_copy[11]=3`) and pass it to `0x0011c4cd`, write `ready[1] = enable`, and return strictly according to the stock register contract to `0x002233a9` (non-PreReview frames keep the original chain back to `0x00ba55c1`);
  - Leave zero bytes modified in the existing Custom Look region `0x00118000..0x0011e000`, so the existing CRC is unaffected. Passed CP Unicorn offline emulation and on-camera acceptance on ILCE-7M4 `6.39`.
