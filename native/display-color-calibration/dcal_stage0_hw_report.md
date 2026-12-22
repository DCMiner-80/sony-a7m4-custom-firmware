# A7M4 Display Color Calibration — Stage 0 Hardware Verification Report (VPH P1 Hardware Verification Report)

- **Test firmware**: ILCE-7M4 `6.02`-derived mainline test build
- **Test channel**: AP `ap_dcal_bridge` → CP `CMD 0x4000 'DCAL'` (100% non-persistent RAM/MMIO probe, zero NV writes)

---

## 1. Hardware findings for the four unknowns

| Unknown | Hardware verification method | Hardware-verified result |
|---|---|---|
| **#1 Pipeline position (Pre vs Post-Blend)** | Lower `0xF42A7328[23:16]`, `MTX2 M00`, Gamma `0x7400/0x7480` and adjust `PANELWB` while observing the live view image and white OSD/menu text | **Confirmed Post-Blend (after blending)**: all 4 color modules sit after the OSD overlay, so white menu/parameter text and the live view image shift color together. This suits uniform calibration of the whole physical panel. |
| **#2 Channel order, polarity and activation** | Lower each channel independently to `0.25x` or inject a `+60` offset, then visually confirm the direction of color shift, without writing any extra latch bit | **All writes take effect immediately with no extra shadow latch**, and **different modules use different channel orders** (see Table 2):<br>• `0xF42A7328` RGB Gain = **BGR**<br>• `0xF42A7300..7310` MTX2 = **RGB**<br>• `0xF42A7400/7480/7C00` Gamma SRAM = **RGB**<br>• `0xF42A7318` PANELWB = **`[15:8]=Cb(+blue)` / `[7:0]=Cr(+red)`** |
| **#3 Factory NV calibration baseline on this unit** | Purely read-only capture of the CP working area and P1 MMIO for `L=0` (LCD) and `L=2` (EVF) | • `phys_map = [1, 3, 1, 3, 3]`: the LCD (`L=0`) and EVF (`L=2`) **share VPH P1 (`0xF42A7300`)**.<br>• Factory LCD `NV PANELWB=[0,0]`, `NV GAIN=[130, 125]` → `0xF42A7328 = 0x0082807D` (`B=130, G=128, R=125`); `MTX2` is enabled as the identity matrix `[512,0,0; 0,512,0; 0,0,512]`.<br>• Factory EVF `0xF42A7328 = 0x00808080` (`B=128, G=128, R=128`), `MTX2` is the identity matrix; `0xF42A7340..7358` switches to the BT.601 RGB→YCbCr matrix for the OLED driver.<br>• Active-display indicator: `0xF42A732C = 0x2D0 (720)` means LCD, `0x500 (1280)` means EVF; `L=0` runtime `+0x1C` (`word[7]`) is `1` when the LCD is active and `0` after switching to EVF. |
| **#4 Brightness-level mapping and Sony reload timing** | Embed visually invisible sentinels (`M00=511`, `Gain_R=124`), then step through LCD brightness `-2..+2/Sunny Weather`, switch to EVF, change EVF brightness, and switch to playback | • **LCD brightness index (even steps)**: `2, 4, 6, 8` (`-2..-1/0/+1`, Gamma[24]=`[504,500,508]`), `10` (`+2`, `[504,500,500]`), `14` (Sunny Weather, `[504,496,492]`).<br>• **EVF brightness index**: `2` (`[476,488,508]`), `6` (`[472,480,492]`), `8` / `10` (`[468,476,472]`).<br>• **Sony reload behavior**:<br>  - When only LCD brightness changes: Sony reloads **MTX2 + Gamma** and does **not reload** `0xF42A7328`.<br>  - When switching LCD ↔ EVF or during some menu/state changes: Sony reloads **MTX2 + Gamma + `0xF42A7328` RGB Gain** together.<br>  - `0x004BFE80(0)` (`REAPPLY_VPH`) reloads only MTX2/Gamma and does not overwrite `0xF42A7328`. |

---

## 2. Measured VPH P1 register truth table

| Register / SRAM | Format | Measured channel order / polarity | Unit value (`1.0x`) | Immediate effect |
|---|---|---|---|---|
| `0xF42A7328` RGB Gain | `u8[23:16]`, `u8[15:8]`, `u8[7:0]` | **`[23:16]=B`, `[15:8]=G`, `[7:0]=R` (BGR order)** | `128` (`0x80`) | Yes |
| `0xF42A7300..7310` MTX2 (`0x7314=1` enables) | 9× signed 11-bit Q9 | **`M00=R`, `M11=G`, `M22=B` (RGB order, packed column-major by hardware)** | `512` (`0x200`) | Yes |
| `0xF42A7400 / 0x7480 / 0x7C00` Gamma SRAM | 49× 11-bit (2 points packed per `u32`) | **`0x7400=R`, `0x7480=G`, `0x7C00=B` (RGB order)** | `1024` (max `1280`) | Yes |
| `0xF42A7318` PANELWB (`0x731C=1` enables) | `s8[15:8]`, `s8[7:0]` | **`[15:8]=+blue/-yellow (Cb)`, `[7:0]=+red/-cyan (Cr)`** | `0` | Yes |

---

## 3. Direct architectural guidance for the final implementation

1. **Zero-flicker, zero-NV-risk hook points**: because Sony reloads MTX2/Gamma when brightness changes and reloads MTX2/Gamma/`0xF42A7328` together when switching LCD↔EVF, the final implementation does not poll and overwrite in the background. Instead it intercepts and composes directly at the CP's 3 single-caller VPH dispatch paths (`0x00AC25E2` RGB Gain, `0x004C06EC` MTX2, `0x004C06FC` Gamma), ensuring zero flicker and complete isolation:
   - **Calibrate LCD only (`L=0`) and keep factory EVF (`L=2`) color**: `dcal_cp.c` strictly checks `r4 == 0` (LCD) at the hook entry so the EVF always keeps factory color parameters, while the LCD applies **RGB Gain (multiplied on top of the factory NV gain, written in BGR packing)**, **3×3 `MTX2` (column-major Q9 composition)** and **49×3 11-bit 1D Gamma**.
   - **Safe persistence path**: stored in `/setting/dcal.bin` (712 bytes, `'DCL2'` CRC32 check, atomic `rename` write to disk, supports SD-card `PRIVATE/DCAL/dcal.bin` import and one-step reset with `PRIVATE/DCAL/dcal_reset.txt`, and **never writes factory NV Backup 0x66/0x5F/0x60**).
