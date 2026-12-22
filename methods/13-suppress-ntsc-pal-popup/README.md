# Method 13: Remove Common Caution Popups (Boot NTSC/PAL and H.265 10bit)

[Standalone patch tool](../../native/suppress-ntsc-pal-popup/README.md) · [Layout and address manifest](../../native/suppress-ntsc-pal-popup/reference-layout.json) · [Back to modification methods](../../README.md#2-modification-methods)

This method uses in-place instruction patches in `appFw.so` (no new ELF segments, no `.rela.dyn` changes) to remove two confirmation popups that frequently interrupt operation in daily shooting, and supports enabling either group independently as needed:

1. **"Running on NTSC / Running on PAL" boot popup** (2 sites, 8 bytes total): after switching region NTSC ↔ PAL, boot goes directly to the viewfinder instead of blocking for key confirmation.
2. **Playback environment popup when selecting H.265 (`XAVC HS 4:2:2 10bit`)** (**31 sites, 124 bytes total**): completely suppresses the popup "Playback of movies recorded in XAVC HS 4:2:2 10bit requires an appropriate environment." (`caution_id = 0x45c`, UXC `0x0200A480`) in the main menu, Recording Settings (including all option rows such as 200M/100M), Fn, S&Q and Timelapse shooting.

---

## 1. Boot NTSC/PAL popup (2 sites, `--mode ntsc-pal`)

Locate `0x0200A1B7` (`Running on NTSC.`, caution `0x379`) and `0x0200A1B6` (`Running on PAL.`, caution `0x381`) in the language bank `string_*_horizontal.uxc`, and trace them to both popup entry points in `rep_boot_controller::init` (`cons/rep_boot_controller.cpp`):

| Location | `appFw.so` runtime VA | Stock instruction (AArch64 little-endian) | Patched instruction (AArch64 little-endian) | Description |
|---|---|---|---|---|
| Popup entry 1 | `0x02108AD0` | `15 02 00 34` (`cbz w21, #0x2108b10`) | `10 00 00 14` (`b #0x2108b10`) | Unconditionally skips the first NTSC/PAL caution block, preserving lock release and subsequent initialization |
| Popup entry 2 | `0x02108FDC` | `f5 01 00 34` (`cbz w21, #0x2109018`) | `0f 00 00 14` (`b #0x2109018`) | Unconditionally skips the second NTSC/PAL caution block, preserving lock release and subsequent initialization |

---

## 2. H.265 (`XAVC HS 4:2:2 10bit`) popup (31 sites, `--mode hs10bit`)

Locate the `screen_caution_data_tbl` entry (VA `0x59B71C8`, `caution_id = 0x45c`) and patch all **31** UI trigger points precisely (2 direct branches + 11 getters + 18 Recording Settings `.rodata` option-row fields):

### 1. 2 direct popup branches
| `appFw.so` VA | Stock instruction | Patched instruction | Description |
|---|---|---|---|
| `0x01B491D4` | `e1 02 00 37` (`tbnz w1, #0, #0x1b49230`) | `17 00 00 14` (`b #0x1b49230`) | Skip enqueueing the `0x45c` popup when Recording Settings selects the option |
| `0x01B4C160` | `41 04 00 54` (`b.ne #0x1b4c1e8`) | `22 00 00 14` (`b #0x1b4c1e8`) | Skip enqueueing the `0x45c` popup when File Format `0xe8` is selected |

### 2. 11 menu / Fn / S&Q / Timelapse caution getters (`#0x45c → #0x4cf` `CAUTION_ID_NO_CAUTION_DISPLAY`)
| `appFw.so` VA | Stock instruction | Patched instruction | Register |
|---|---|---|---|
| `0x01CDD8D0` | `81 8b 80 52` | `e1 99 80 52` | `mov w1, #0x4cf` |
| `0x01CDDA5C` | `94 8b 80 52` | `f4 99 80 52` | `mov w20, #0x4cf` |
| `0x01CDDB08` | `94 8b 80 52` | `f4 99 80 52` | `mov w20, #0x4cf` |
| `0x01CDDB44` | `80 8b 80 52` | `e0 99 80 52` | `mov w0, #0x4cf` |
| `0x01CDDB90` | `80 8b 80 52` | `e0 99 80 52` | `mov w0, #0x4cf` |
| `0x01CDDBF0` | `80 8b 80 52` | `e0 99 80 52` | `mov w0, #0x4cf` |
| `0x01CDDC40` | `80 8b 80 52` | `e0 99 80 52` | `mov w0, #0x4cf` |
| `0x01CDDC7C` | `81 8b 80 52` | `e1 99 80 52` | `mov w1, #0x4cf` |
| `0x01CDDCEC` | `80 8b 80 52` | `e0 99 80 52` | `mov w0, #0x4cf` |
| `0x01CDDD3C` | `80 8b 80 52` | `e0 99 80 52` | `mov w0, #0x4cf` |
| `0x01CDDD78` | `81 8b 80 52` | `e1 99 80 52` | `mov w1, #0x4cf` |

### 3. 18 Recording Settings `.rodata` option-row static `caution_id` fields (`5c 04 00 00 → cf 04 00 00`)
Covers `0x04066588`, `0x04066688`, `0x04066888`, `0x04066988`, `0x0406AD08`, `0x0406AE08`, `0x0406E788`, `0x0406E888`, `0x0406EA88`, `0x0406EB88`, `0x04071788`, `0x04071A08`, `0x04071B08`, `0x04074E88`, `0x04077488`, `0x04077588`, `0x04079E08`, `0x04079F08`, completely removing the static `0x45c` popup triggered when clicking options such as `200M/100M 4:2:2 10bit` in the Recording Settings menu (see [reference-layout.json](../../native/suppress-ntsc-pal-popup/reference-layout.json) for the complete address list).

- **Non-invasive and compatible**: Only the instructions and `.rodata` entries above are modified in place; other caution popups are unchanged. It is 100% orthogonally compatible with all other methods, including custom LUTs, custom sounds, aspect ratios, OpenGate, uncropped 4K 60P/50P and 3.5K oversampled 1080P.

---

## One-click patch application (zero external dependencies)

The tool automatically converts VAs to file offsets by parsing the `PT_LOAD` segment table of `appFw.so`'s ELF and strictly verifies the stock bytes:

```powershell
# Apply both popup removals together (default --mode all)
python native/suppress-ntsc-pal-popup/patch_ntsc_pal_popup.py `
  --input  local/base/appFw.so `
  --output output/appFw.no-popups.so

# To apply only one group, specify --mode ntsc-pal or --mode hs10bit
python native/suppress-ntsc-pal-popup/patch_ntsc_pal_popup.py `
  --mode   hs10bit `
  --input  local/base/appFw.so `
  --output output/appFw.no-hs10bit-popup.so

# Verify whether the patch has been applied
python native/suppress-ntsc-pal-popup/patch_ntsc_pal_popup.py `
  --input output/appFw.no-popups.so `
  --verify-only
```

After generating the new `appFw.so`, put it back at `nflasha15:/lib/appFw.so`, then follow [custom update signing](../01-custom-signing/README.md) to complete packaging and full verification.

---

## Validation scope and known boundaries

- `appFw.so` static byte verification and dual-ASLR offline regression are complete, and the method has passed on-camera verification on ILCE-7M4 combined firmware:
  - `7.05` and later versions confirmed on camera that the "Running on NTSC / Running on PAL" popup no longer appears at boot;
  - `7.22 / 6.19+` confirmed on camera that selecting `XAVC HS 4:2:2 10bit` (including File Format and all Recording Settings option rows such as 200M/100M) no longer shows the environment popup, and other cautions and recording functions are unaffected.
- The fixed VAs apply only to the verified ILCE-7M4 `6.02` derived layout; when the original bytes do not match, the script automatically reports an error and refuses to modify.
