# Custom aspect ratios: modification locations and implementation method

For the current six-ratio and normal automatic-review implementation, see [New ratios and automatic-review fix](../../native/aspect-autoreview/README.md). The text below keeps the original four ratios and the addresses/identities of each historical component; new combinations use their own independent `layout.json`.

[Features and camera photos](README.md) · [Reference files and entry list](reference-layout.json) · [Methods directory](../../README.md)

This document gives the exact modified objects, addresses, fields and processing order for **17:6, 65:24, 5:4 and 7:6** in the accepted combined implementation. JPEG/HEIF use real cropping; RAW keeps the original frame; Live View shows the composition area with a mask.

The function names below are names used for analysis and custom code, not Sony's published source symbols. Addresses belong to this reference layout: AP addresses are ELF VAs and CP addresses are runtime addresses; neither can be used directly as an update-package offset. This layout is integrated on top of an already merged feature baseline derived from official 6.02; **the same displayed version does not mean the same file layout**.

This page is a location and porting guide. [reference-layout.json](reference-layout.json) records final file identities and preview entries checked against actual instructions, for reading and inspection; it is not a recipe for automatically applying patches. The complete aspect-ratio feature still needs to be integrated part by part; the album-zoom component additionally provides native source and exact component build commands, see Section 8. Each combined recipe still requires its corresponding existing AP/CP inputs.

## 1. First determine which files to modify

| Object | Partition / path | Modification scope of this feature |
| --- | --- | --- |
| AP | `nflasha15:/lib/appFw.so` | Eight menu entries, private state, message sending, Fn icon mapping, capture-page/Fn/selector-page masks, and playback native size recognition |
| libmpr | `nflasha15:/lib/libmpr.so` | JPEG read ratio classification compatibility, preserving real width/height, RAW types and the existing EXIF write fix |
| CP | `nflasha8:/cpapp-b.bin` | Receiving custom ratios, freezing selection per capture task, cropping JPEG and HEIF input |
| AVCAM | `nflasha3:/av-cam.bin` | Per-format JPEG dimension structure adaptation and HEIF SCN/THM geometry adaptation |
| Strings | `nflasha15:/share/app/string_*_horizontal.uxc`, `*_vertical.uxc` | 34 language banks in two orientations, 68 containers total; four ratio labels |
| Images | `nflasha15:/share/app/image_00_23_IPSX.uxc`, `image_00_32_IPSX.uxc` | Normal/selected icons for the four ratios, eight image IDs total, updated together in both resource containers |

The main file SHA-256 values of the capture/menu reference layout are below; the album-zoom component uses a separate exact input/output chain (see Section 8), and the new hooks must not be applied directly to the old AP here:

```text
appFw.so
80a0d71c8f46a4ad05dc2fcab9650465845c96b5700ac6dc90fea1fe28da8d3e
cpapp-b.bin
193b0df451a5eadf265aee0fc1ba8cbd66fb28992e8faa6418d67d5a71e8eb7b
av-cam.bin
3e881a3d9db8644c63a6d9fb9723d04c024d8e17b670c0d1635cd020459dd49f
image_00_23_IPSX.uxc
9a4bc7c4127701c6e5c2d0eed73a459fe938b32fbf91fbe32740f3a597052144
image_00_32_IPSX.uxc
adc5659b6f5d47b0db643e1c37bec84742722785bd4e79c62f93691b62b9036c
```

These are **modified reference files**, not an allowlist of unmodified inputs. The complete 76-item identity list also includes `libmpr.so`, `libObj.so` and `ldec.ko` used for this full-package check, marked `retained_dependency` in JSON; they are not the three objects this method adds modifications to. The final `libmpr.so` keeps SHA-256 `1a7a8007828810f948eb4fb95b9a269176355553a69977f6d8f2ae59516f5532`.

When integration of this feature started, the merged-mainline AP input SHA-256 was `72b2c8fd6e81a5c06d2c5747acaa1fb62d96ccd8e555f8fc5c245ae9046749fa` and the CP input was `80144264b0ed0e900e152bbe0085b7b721b029e4e446be040c1dee7117e77184`; they are not unmodified official files. The AVCAM input was `d70ea2d700bc5fb7aa1bcfdb46eb5adb45e7d8ed703f2167fb7526f89d177d3f`. When implementing on other combinations, reallocate module space and verify existing entries, and preserve registration and loading contracts of earlier features.

Address conversion rules:

```text
AP: in the PT_LOAD containing VA, file_offset = p_offset + VA - p_vaddr
CP: file_offset = VA - 0x108000
AVCAM: choose the corresponding mapping from the LIRO segment table; do not use one uniform delta for the whole file
```

The AP feature's new RX segment is at `0x9010000`, file offset `98959360`, final file/memory length `0x831C`, permissions `R-X`. The RW segment is at `0x9020000`, file offset `99024896`, file length `0x800`, memory length `0x1130`, permissions `RW-`; the portion beyond file length is zeroed by the loader. When extending segments, maintain the ELF program headers, relocations and adjacent segment boundaries together.

## 2. Ratio numbering and menu integration

The native aspect-ratio leaf is decimal `33`, and native parameters remain `0..3`. New ratios use private IDs, separate from menu aliases, resource IDs and wire values:

| Ratio | Selection ID | alias / option | Runtime text ID | Normal / selected image ID | Private wire |
| --- | --- | --- | --- | --- | --- |
| 3:2 | Native 0 | 126 | `0x0200A094` | Original resource | Native conversion |
| 4:3 | Native 1 | 127 | `0x0200A114` | Original resource | Native conversion |
| 16:9 | Native 2 | 128 | `0x0200A095` | Original resource | Native conversion |
| 1:1 | Native 3 | 129 | `0x0200A113` | Original resource | Native conversion |
| 17:6 | 4 | 5632 | `0x0200AB60` | `0x02001E90 / 0x02001E94` | 5 |
| 65:24 | 5 | 5633 | `0x0200AB61` | `0x02001E91 / 0x02001E95` | 6 |
| 5:4 | 6 | 5634 | `0x0200AB62` | `0x02001E92 / 0x02001E96` | 7 |
| 7:6 | 7 | 5635 | `0x0200AB63` | `0x02001E93 / 0x02001E97` | 8 |

### 2.1 Option table, registry and list model

The original four-row option table is at `0x3FDA5F0`, each row `0x80` bytes. Keep the four rows, append four new rows modeled on the 3:2 row, and place the eight-row table at `0x9020000`. New rows must fill:

```text
+0x00 / +0x04  alias / identity
+0x08          text ID
+0x20 / +0x24  normal / selected image ID
+0x28 / +0x2C  0xFFFFFFFF
+0x34          private selection ID 4..7
```

Modify leaf descriptor `0x5936990`: set `+0x54` count to 8; point the `R_AARCH64_RELATIVE` addend at `+0x58` to the new table; bind the three relative relocations at `+0x78/+0x80/+0x88` to the custom getter, setter and commit. The corresponding addends in this file are at `0xED9EE8/0xED9F18/0xED9F30/0xED9F48`; these four locations are **file offsets**.

Also add option registration records at `0x9020400` (four `<IIQ>` entries; pointer fields get appended relative relocations), alias table `0x9020440`, and parent-leaf map `0x9020468`. The alias table first keeps the range separator `(5631,5592)`, then places four `(5632+i,5632+i)`; the parent-leaf map is `(5632+i,33)`. Update `.rela.dyn` and `DT_RELASZ` together, and chain-call the already integrated registrars.

| AP modification point | Final jump target | Purpose |
| --- | --- | --- |
| `0x1732000` | BL `0x90108B8` | Option registration; original register function `0x1CD0FE4` |
| `0x173210C` | BL `0x90108E0` | Parent-leaf registration; original function `0x1CD1934` |
| `0x1737974` | BL `0x9010908` | Alias registration; original function `0x1CD2BEC` |
| `0x1C14BCC` | B `0x9010930` | Availability of new aliases; the rest is left to the original check |
| `0x1C0280C` | B `0x9010400` | Fill the eight-row text model after the original list generation |
| `0x1C0EE48` | B `0x90107B4` | Project the private alias to 126 before the size-display lookup |
| `0x1C06834` | B `0x90107D0` | Private-alias handling in the generic apply |
| `0x28F3EC8` | B `0x9010800` | Normalize private 4..7 to native 0 when the original parameter accessor returns |

The list adapter runs the original generator first and only handles models with leaf 33, valid row indices, view row kind 28, and `model+0xD30==8`. Set the eight image IDs at `model+0x30` and `+0x430` to `0xFFFFFFFF`, and fill `+0x830` with the eight text IDs. The selection list thus uses text uniformly, while Fn/status continue to read the normal/selected image fields from the option table.

### 2.2 String and icon resources

The four runtime text IDs `0x0200AB60..63` are stored in string containers as `0x1E00AB60..63`, with contents `17:6`, `65:24`, `5:4`, `7:6` in order. Add the same records to all 68 matching banks:

```text
magic       = "uxc\x07"
count       = u32(+12) / 0x1001, verify no remainder
id_base     = 0x1E000000 + (u16(+10) << 13)
index_table = +16, each entry u16; 0xFFFF means empty slot
data_base   = align4(16 + 2*count)
record      = data_base + 4*index_word
record body = u32 stored_id + UTF-8 string + NUL, 4-byte aligned
```

First verify that the target ID belongs to the bank and its index is empty, then append the record and update the index, keeping existing records. Only the four labels needed by this feature are listed here; final file identities are governed by the manifest.

Add eight icons to each of the two image containers, with indices `0x1E90..0x1E97` and stored key `0x1A000000+index`. The image container magic is `uxd\x07`; `count=u32(+12)&0x1FFF`, high record count `(count+1)//2`; index and `data_base` addressing work as above.

New icons use a 20 B descriptor `<IIHHII>`: key, flags `0xC0000000`, width 70, height 60, compressed stream length, payload offset relative to `descriptor+4`. When moving the payload area, maintain the relative offsets in the normal descriptor `+16` and the nine-slice descriptor `+36`, and preserve other image data.

The bitmap is little-endian RGBA4444: `(R4<<12)|(G4<<8)|(B4<<4)|A4`, visible width 70, row stride 80, 60 rows, total `80*60*2=9600 B`. Generate normal and selected images for each of the four ratios; the AP option `+0x20/+0x24` fields point to the corresponding IDs.

Compressed streams use the original resource decoder's **4 KiB output blocks**: split 9600 B into **4096, 4096, 1408** across three blocks, each with an independent dictionary, starting with `F0` and ending with a `00 00` back-reference; references must not cross blocks. Each eight tokens use one low-bit-first flag byte; literal is 0, two-byte reference is 1; reference distance is 12 bits, length codes 0..13 map to 3..16, and 14/15 map to 32/64. This reference bank also requires each block's compressed input to be at most 4096 B. Write the actual compressed length in the descriptor, and decode all three blocks to verify the total of 9600 B.

## 3. Saving the selection and passing it to the capture task

Stock parameters, size tables and default storage continue to see only native `0..3`; when a custom ratio is selected, they see `0` / alias `126` corresponding to 3:2. The custom selection is stored in independent state; do not write 4..7 directly into every stock enum consumer.

| Purpose | descriptor / existing call site | Final effective entry |
| --- | --- | --- |
| effective | `0x90104B8` | `0x9012178` |
| getter | `0x90105B4` | `0x90121B4` |
| setter | `0x90105E4` | `0x90121F4` |
| before apply | `0x9010618` | `0x901227C` |
| commit | `0x9010674` | `0x9012368` |

The left-column entries jump to the right column in the final file through B instructions. The native get/set/commit are `0x1C83A2C`, `0x1CA0E64`, `0x1CD2ED8` respectively.

The unified state starts at `0x9021000` with four u32 values: `restore_claim, selection, persist_status, reserved`. Bit 3 of `selection` indicates complete publication; the low three bits store the private ID, non-custom values are zeroed, and the high 28 bits are an incrementing epoch; read and write with release/acquire semantics. An explicit selection takes precedence over a later disk restore, and canceling back to the same ratio also updates the epoch to invalidate old preview results.

The getter returns 4..7 only when the native value is 0 and the private token is valid; the setter accepts 0..7, publishes the state first, then writes 0 or the original value to the native setter. The generic apply converts the custom alias to 126 for the original broker. Commit performs the native commit and saves the private record; browsing selection and final saving are not the same action, and cancel continues to use the original menu restore flow.

The settings record is at `/setting/custom_aspect_v2.dat` with 16 B little-endian content:

```text
u32 magic  = 0x32505243
u32 schema = 2
u32 id     = 4..7; 0 means cancel custom selection
u32 check  = ~id
```

Restore accepts only a successfully closed record of exactly 16 B with no trailing data and correct magic/schema/complement, with id 4..7; id 0 clears the selection and does not enable a private ratio on restore. First write `.tmp`, check the complete write, fsync/close, then rename to the final file, and finally sync `/setting`. The draw callback only reads the completion token; restore occurs at the menu/serialization entry or a valid capture-view creation boundary.

AP→CP serialization preserves consistency within one call:

1. At instruction point `0x35F9764`, jump to `0x9010820`, preserving the original `LDR W1,[X19,#8]` read contract; the native value completes the original conversion/check, and the effective private ID is frozen at `X29+0x60` in this stack frame.
2. At the send call site `0x35FA210`, jump to `0x901088C`; only for a frozen ID 4..7, change the single byte at `X1+8` in this packet to wire 5..8.
3. The adapter tail-calls the original send function `0x35ED6E0` at `0x90108B4`. The final send does not re-read the global selection; other live registers, NZCV, LR and message fields keep the original contract.

## 4. Handling boundaries for JPEG, HEIF and RAW

### 4.1 CP reception and per-photo latching

After receiving wire 5..8, CP saves `wire-1` as the private ID and normalizes the native processing value to **2, i.e. the CP-side native 3:2**. The AP-side 3:2 value is 0; they are not the same enum. Other wire values continue through the original conversion and clear the current private selection.

The final 12 CP call sites first enter a resident dispatcher: code address `0xBA5E38`, Thumb pointer `0xBA5E39`. It dispatches by the original LR and saves live registers/APSR, calling the extension module only when the module CRC and executable mapping are verified and `ready 0x1565EF0==1`; otherwise it replays the corresponding original instruction or callee. The module RX is `0x118000..0x11C000`.

| CP call site VA | New handler Thumb pointer | Purpose |
| --- | --- | --- |
| `0x3061CA` | `0x11B3E1` | Receive private wire, normalize, write back to GFW `R5+0xA8` |
| `0xA049B0` | `0x11B4BD` | Freeze request ID and ratio on GFW snapshot |
| `0xA03142` | `0x11B529` | Bind photo task after original capture copy |
| `0x40511A`, `0x404632` | `0x11B7D1` | Geometry of JPEG main-image and SCN request copies |
| `0x400E26` | `0x11B7D7` | Input ROI and target fit for JPEG THM |
| `0xA0D012`, `0xA0D05C` | `0x11B805`, `0x11B831` | Output width/height for main and sub file formats |
| `0xA0D0E8` | `0x11B7FD` | Three YC geometries of HEIF packet copy |
| `0xA0D25A` | `0x11B85D` | Clear task ratio after Notify completes |
| `0xA06184` | `0x11B4A1` | Clear ratio after original pool release succeeds |
| `0x3F4A48` | `0x11B7DD` | Clear sidecar at pool initialization |

`aspect_selected_custom` is at `0x11EC38`, and the frozen request and ID are at `0x11EC3C/0x11EC40`. GFW copy latches only when source=`0x10FE5D0`, destination=`0x11C1F90`, length `0xD14`, and source aspect is 2; the original memcpy `0x585FB8` runs as usual, and the ID comes from manager `0x11C1F68`.

Capture copy first calls the original `0x3ED2B9`, then checks `task=destination-0x20`, source=`0x11C1F90`, `task+0x24==2`, and `task+0x5550` equals the frozen request ID before setting the task's private ratio.

Task ratios are stored in external `task_ids=0x11EC44`, up to 490 bytes. Find the index from the original pool `0xFC1720` using base field `+0x10`, count field `+4` and object stride `0x60A8`; accept only an object start pointer. Encoding reads the ratio from that photo's sidecar, does not re-read the menu value, and does not insert fields into the original task structure.

### 4.2 Centered ROI and encoding alignment

The geometry structure is 12 B, six little-endian u16 values:

```text
canvas_w +0x0, canvas_h +0x2
width    +0x4, height   +0x6
x        +0x8, y        +0xA
```

The core `aspect_crop_geometry` Thumb pointer is `0x11B231`. Keep canvas, physical reference and pixel ownership; only compute the valid ROI. The main image accepts exact 3:2; auxiliary images use the private AUX flag `0x100`, allowing native approximate sizes with `abs(2*width-3*height)<=16`.

Given input valid size `sw,sh` and target `p:q`, the final algorithm is:

```text
if sw*q >= sh*p:
    h = align_down(sh, 8)
    w = ((h*p + q*8) // (q*16)) * 16
    if w > sw: w = align_down(sw,16)
else:
    w = align_down(sw,16)
    h = ((w*q + p*4) // (p*8)) * 8
    if h > sh: h = align_down(sh,8)
```

Center x is aligned down to 8 pixels, then clamped so neither the original valid ROI nor the encoder read range exceeds the canvas; y is constrained similarly by the read height. Canvas width must be a multiple of 128, and the read range uses `align_up(w,128)` and `align_up(h,8)`. The target minimum is 16×8; failure leaves the output unchanged. Ratio labels are nominal ratios; actual pixels have the integer rounding above.

For example, with a valid input of 7008×4672:

| Ratio | JPEG valid output size |
| --- | --- |
| 17:6 | 7008×2472 |
| 65:24 | 7008×2584 |
| 5:4 | 5840×4672 |
| 7:6 | 5456×4672 |

These four sizes have JPEG SOF and decode checks; the four values are not hard-coded for every size setting.

### 4.3 At which layer JPEG and HEIF are cropped respectively

Main and sub format fields are at `task+0x53E8/+0x53F0`, with values **1=JPEG, 2=RAW, 4=HEIF**.

JPEG is processed only when format 1 is present and the task has latched a custom ratio. Main-image source geometry is `task+0x5988`, SCN is `task+0x59EC`; after the original 12 B memcpy, modify the **target encoding request copy**, not the original task geometry. THM attaches at the original scaling stage; after cropping the input, it fits proportionally to a 160×120 target canvas, with fit width aligned down to 4 and height aligned down to 2, and centered padding.

Notify's main and sub format fields are packet `+0x1B0/+0x1BC`, with corresponding WH at `+0x1B6/+0x1C2`. The wrapper first calls the original `GetImageSize` (Thumb pointer `0x41D62D`); it writes cropped WH only for formats 1/4 and keeps the original value for format 2.

HEIF at `0xA0D0E8` calls the original `0x5861F8`, copying `0x25C` bytes from `task+0x55A4`. Only when parameters, format 4 and task ID all match, modify the main-image, SCN and THM geometry at `+0xCC/+0xEC/+0x10C` in the target copy. That copy is at Notify packet `+0x1E8`, so the three packet positions are `+0x2B4/+0x2D4/+0x2F4`.

The native AVCAM receiver wires this to CamMP context `+0x3BC/+0x3C8/+0x3D4`, and after DMM import it enters main and auxiliary image input. The original `0x1FEA58` generates each slot geometry, and `0x1FEE00` expands each PIN into ten-halfword SDF parameters: canvas WH, source xy, valid WH, embedded xy/WH. These two addresses are the AVCAM image offsets agreed in the next section. Processing then continues through the native DMM/SDF/MC/HEIF encoding chain.

### 4.4 Five modification windows in AVCAM

AVCAM uses **AArch64**. The `0x1Exxxx/0x1Fxxxx` addresses in the table and this section are **image/file offsets** of the specified `av-cam.bin`; the link base of this code mapping is `0xFFFFFFC001000000`; other segments need the LIRO mapping. Keep the image length and LIRO header as they are.

| File offset | Bytes | Modification |
| --- | --- | --- |
| `0x1EC728` | 4 | Main JPEG format constructor BL points to `0x1ED418` wrapper |
| `0x1EC74C` | 4 | Sub JPEG format constructor uses the same wrapper |
| `0x1ED3F8` | 296 | Equivalent reordering of the original size setter, preserving single-slot entry `0x1ED438` and adding the wrapper |
| `0x1FED94` | 12 | HEIF SCN target WH uses real source valid WH |
| `0x1FEF2C` | 104 | HEIF THM mode 2 fits 160×120 by real ROI |

The JPEG wrapper first calls the original format constructor `0x1EC79C`, and updates the corresponding size only when native aspect is 2, the target slot format is JPEG, and the packet WH differs from the template. Main/sub slots are at object `+0xA4/+0x224` and use their respective packet WH; RAW slots and buffer references are preserved.

HEIF SCN directly targets the actual input valid WH; THM keeps the 160×120 canvas, original fill `0x08000000` and flags `0x0800`, and fits centered according to input ratio. This modifies the encoding input and format size structures; it does not additionally modify the general EXIF/MakerNote path of `libmpr.so`.

### 4.5 RAW and validation scope

The custom selection provides 3:2 to the native RAW path; JPEG modifies the encoding request copy; Notify's RAW WH and the AVCAM RAW slot keep original values. Thus this preserves **the RAW main image's original frame**, not a promise that every byte of the ARW and the embedded preview are completely unchanged. The stored Bayer data of the four existing samples is 7040×4688, with default valid area 7008×4672 in all cases.

JPEG size verification should read the SOF and actual decode result, not rely only on EXIF or the in-camera gallery size fields; this implementation does not list full synchronization of those metadata as completed scope. The three HEIF ROIs and the native geometry path have offline replay; the complete HEIF encoding combination, the RAW+HEIF auxiliary-image lifecycle and all output scenarios still need separate testing.

## 5. Capture-page mask: integrating into the native guide lifecycle

The capture page uses two presenters with 585 and 442 control descriptors respectively. Reuse the guide row of type `0x3D` in each: row 4 in the first set, row 3 in the second. On creation, check the original allocation table and the whole fixed arena capacity, make that row create a real control, then register its parameter; other native rows, layers and activation policies remain effective.

All addresses are AP VAs; the following entries and jumps were checked instruction-by-instruction in the final `appFw.so`:

| Purpose | Original entry / call site | Final custom target |
| --- | --- | --- |
| Register after first page creation | `0x1DDAB68` | `0x9012BD8` |
| Register after second page creation | `0x1E56B2C` | `0x9012CE4` |
| Rebuild first page on orientation change | `0x1D54898` | `0x90131D4` |
| Rebuild second page on orientation change | `0x1D547B0` | `0x90132E0` |
| Parameter production calls for both sets | `0x1DDACC4`, `0x1E56C68` | `0x9012A98` |
| Device capability checks for both sets | `0x21853A0`, `0x2195FF0` | `0x9012F60`, `0x901301C` |
| Guide display check for this custom still photo | `0x244D2E0` | `0x9012BA0` |
| Guide update entry | `0x186D238` | `0x9012E68` |
| Guide destructor entry | `0x186D2AC` | `0x9012DF0` |

The native producer entry is `0x244CF94`, and the full body/prologue is at `0x244D1B4`. The wrapper runs the full body only for a registered guide, still-photo mode, and a published custom ratio; other paths call the original entry. The display check at `0x244D2E0` also recognizes only this wrapper's return address and cookie; it cannot enable all guides globally.

Registration state starts at `0x9021010` and contains 12 slots, i.e. six layers for each of the two page sets. Each slot records the parameter, generation, and the token for completed production. Production start clears the old result; completion checks the generation and current selection; drawing confirms again that the control still belongs to the slot. Destruction first unregisters; after rotation, re-register with the new control. The first set's rotation uses presenter layer `+0x278`, the second uses `+0x1E8`.

Drawing reads the completed parameter in the current control and uses a private rectangle copy to call the native orientation handler `0x186CA74` and ratio fit `0x186CFE8`. The ratio table is at `0x9012F40`, ordered 17/6, 65/24, 5/4, 7/6. Portrait fitting uses the corresponding reciprocals; do not rewrite the original viewfinder rectangle. The render read side only reads scalar state; it does not open the settings file, wait for restore, or re-acquire the native model lock from that callback.

## 6. Fn and aspect-ratio selector pages: separate creation, rotation and refresh integration

These three pages each have an independent control tree. The capture-page guide modification cannot replace their drawing integration.

| Page | Control count / blank image row | Initial creation call site | Orientation rebuild call site | Call site after native view update | Final geometry entry |
| --- | --- | --- | --- | --- | --- |
| `scr7036_0009` Aspect Ratio Selector | 98 / row 4 | `0x1DF5198` | `0x1D49FB0` | `0x1DF55F8` | `0x9018000` |
| `scr0135_0001` Fn | 38 / row 6 | `0x1DE4E70` | `0x1D4ADB0` | `0x1DE5344` | `0x9017000` |
| `scr0135_0002` Fn | 76 / row 6 | `0x1E33F84` | `0x1D4ACD0` | `0x1E34734` | `0x9017490` |

The old geometry entries for the three pages are at `0x9013490`, `0x90150BC`, `0x90140B0`; the final file keeps jumps to the table targets at these locations. When porting, follow actual branches to confirm the effective function; do not infer from retained symbol tables or arbitrary old functions in the segment.

The creation wrapper first verifies the current page's type tag, control count and allocation capacity, then enables only the real image control for the specified row; after executing the original `BLR X8`, it restores the input flags. Allocation is accumulated in 128 B units from the native type table, strictly keeping the total below arena capacity. The existence of a parameter object does not mean the image control has been created.

The drawing wrapper completes the original `BLR X2` update first, then draws two opaque black rectangles. That blank image already has nine Sprite rectangle slots; use only the first two and zero the sizes of the other seven. Preserve the native next-refresh behavior that hides/clears the mask, so the mask does not remain on cancel, stock ratios or other pages.

### 6.1 Verifying the real control and snapshot

| Field | Selector page | Fn 38-control | Fn 76-control |
| --- | --- | --- | --- |
| presenter view pointer | `+0x80` | `+0x40` | `+0x68` |
| presenter parameter table pointer | `+0x88` | `+0x48` | `+0x70` |
| Current orientation | `+0x8` | `+0x8` | `+0x8` |
| Snapshot orientation | `+0x72C0` | `+0x1388` | `+0x13C0` |
| Snapshot output route | `+0x1130` | `+0x3258` | `+0x5380` |

The view's `+0x3E90` is the control count, `+0x3EC8 + row*8` points to that row's widget, and `+0x3EA0` is arena capacity. The parameter pointer should equal `widget+0x1D8`, and Sprite is `widget+0x248`. Confirm that Sprite records `+0xD0` is non-null, count `+0xD8 == 0x00090009`, and there is no loaded resource or pending image. A native `active=1` with image ID `0xFFFFFFFF` can still be a blank image; idle detection must combine these fields.

The selector page handles only leaf `presenter+0x5878 == 33`. The ratio comes from the alias `5632..5635` of the current highlight `presenter+0x71C8`, directly matching the four new ratios, **without requiring it to equal the confirmed ratio**. Its completed model snapshot base is `presenter+0xF48`:

```text
x/y/w/h  : snapshot + 0x128 / 0x148 / 0x168 / 0x188
route    : snapshot + 0x1E8
format   : snapshot + 0x208
mapping  : snapshot + 0x5A60
direction: snapshot + 0x6378
```

Fn uses the currently published ratio token. Within the original model lock `0x2EE71E8` / unlock `0x2EE6EC4`, copy the following scalars and compute and draw **after unlocking**:

| Native getter | VA |
| --- | --- |
| YUV x, y, w, h | `0x290E1B0`, `0x290E1D8`, `0x290E200`, `0x290E228` |
| Output route / panel aspect | `0x290F850` / `0x291D34C` |
| Capture mode / native still aspect | `0x28ECDF8` / `0x28F3EB8` |
| direction / display mapping | `0x292DB14` / `0x28EFAF4` |

The token before and after reading must be identical, and check still mode `2`, native aspect `0`, and that the current page's orientation and route match the snapshot. Drawing holds no model lock and does not save the model pointer to the next frame.

### 6.2 Compute the mask first on the physical plane, then transform the full rectangle

The original YUV viewfinder area always lies on the **640×480 physical plane**. The 480×640 portrait UI is the control layout and must not constrain the original YUV width and height. First verify `x>=0,y>=0,w>0,h>0,x+w<=640,y+h<=480`.

Display pixels are not square on every route. Use the following pixel aspect ratios according to native layout:

| route / format | Pixel aspect ratio `sn:sd` |
| --- | --- |
| route 0 | 1:1 |
| route 1, format 1 | 1:1 |
| route 1, format 2 | 4:3 |
| route 1, format 3 | 9:8 |

For target ratio `N:D`, let `n=N*sd`, `d=D*sn`. The following integer formulas match the final geometry code and compute the single-side mask thickness as the nearest integer for positive values:

```text
a = w*d; b = h*n
if a > b:
    t = (a-b+d) // (2*d)
    bars = [(x,y,t,h), (x+w-t,y,t,h)]
else:
    t = (b-a+n) // (2*n)
    bars = [(x,y,w,t), (x,y+h-t,w,t)]
```

If the thickness is zero or the two sides cover the whole viewfinder area, keep the native display. Then transform each `(x,y,w,h)` using `direction` and `mapping` from the **same snapshot**:

```text
direction == 0: keep unchanged
(direction == 1) XOR (mapping == 4): (480-y-h, x, h, w)
other valid portrait orientations:  (y, 640-x-w, h, w)
```

This matches the original guide's complete rectangle transformation at `0x186CB28`, including origin, far edges, width and height. Orientation 1↔2 may update only the direction value without rebuilding the control, so every full refresh must still recompute. A zero local Sprite rotation angle does not mean the page was not globally rotated.

Drawing uses native widget position `0x1717260`, rect position `0x1716380`, rect size `0x17176D0`, rect color `0x1715A70`, and widget mode `0x1716630`. The extra callback preserves integer registers, SIMD, NZCV, FPCR/FPSR and stack alignment after the replaced call.

**Live View of a custom aspect ratio indicates the crop area with a mask. When entering some parameter settings pages, the preview may temporarily revert to the original 3:2 frame; after returning to the capture screen, the mask for the selected ratio is restored. This only affects preview display on settings pages: JPEG/HEIF stills are still cropped to the selected ratio, and RAW keeps its original frame.**

## 7. Integration and validation order

1. Extract the target AP, CP, AVCAM and UI resources; record complete SHA-256 values, ELF/LIRO mappings and every original instruction. Addresses occupied by other merged features must be included in the layout; do not choose patches by displayed version alone.
2. Complete the menu table, ID mapping, private state and AP→CP message contract first, then add per-task cropping. Preserve the four stock ratios, confirmation/cancel and the RAW path.
3. Implement encoder alignment and buffer range checks for each of the four ratios; apply the corresponding geometry on the JPEG main image, auxiliary image and each HEIF YC path.
4. Update all 68 string banks, both image containers and the AP icon fields together. Decode each actual compressed block separately and check output byte count and image content.
5. Integrate creation, refresh, rotation and destruction for the capture page, both Fn pages and the aspect-ratio selector page separately. Verify orientation 0/1/2, display mapping, stock-ratio clearing, and the difference between current highlight and confirmed ratio.
6. When building the AP AArch64 freestanding module, explicitly fix VAs, stack alignment, relocations and calling conventions; use `-mgeneral-regs-only -mno-outline-atomics` for the pure-integer/atomic read side. CP uses ARM/Thumb call-state trampolines, and AVCAM links and patches as AArch64. Check undefined symbols, automatic thunks, segment overlap, BSS zeroing and memory boundaries.
7. After packaging, re-extract the final files and compare against expected output identities; check partition CRC, data blocks and signatures. Correct candidate files in the build directory are not enough; verify the members inside the actually signed package.
8. Verify on a physical camera: browse/cancel/confirm/restart, the four ratios, continuous portrait/landscape switching, Fn and selector pages, stills and RAW; record software replay and physical results separately.

This selector page has 336 native create/rotate/clear replays, 3,475 draw checks and 3,968 calling-convention checks. The final package completed signature, 739,727 data-block, partition CRC and 76 target-file checks; the maintainer subsequently confirmed normal portrait/landscape operation. That confirmation comes from a single A7M4 and is not extended to an exhaustive conclusion for all output devices and all parameter pages. JPEG/RAW have sample geometry checks. Size measurements and album playback of four 17:6 HEIF originals are in [Section 8.4](#heif-album).

The 23 AP preview jumps in the accompanying document manifest were re-read from the final file and verified, listing VA, file offset, instruction bytes and target. The rest of the description comes from the final retained implementation and frozen validation evidence. This publication only adds method documents and reference metadata; it does not change accepted firmware.

Related implementations: [LUT / aspect-ratio / sound component merge](../../native/feature-integration/README.md), [JPEG EXIF dimensions sync](../../native/jpeg-exif-dimensions/README.md). Each is limited to its own applicable input hash.

## Combination with SD JSON / multi-slot LUT

The current LUT wraps the capture-copy entry points `0xA049B0` and `0xA03142`, preserving the original ratio freeze/copy semantics while binding colour parameters and references. The AP ratio segment and CP actual-ratio code remain; shared BOOT, READY and space budgets must be checked against the new combined layout. [Current layout and impact check](../08-custom-lut/INTEGRATION.md).

## 8. In-camera album zoom compatibility

JPEG / RAW+JPEG playback requires handling both native size recognition and read ratio classification; extending only one size table is not enough. Component source, linker script, 12-item size table and builder are in [aspect-playback](../../native/aspect-playback/README.md); full identities are in [layout.json](../../native/aspect-playback/layout.json).

### 8.1 Native size recognition

The AP shared entry `0x2E2922C` is called by `0x26FB5F0`, `0x3160BD8`, `0x34DF5E4` and `0x3565060`, and includes upstream `playback_content_rec_type` publication. The native rule disables the zoom entry for "non-native photo + RAW", so the extension must run before attribute publication.

At the shared entry, jump to `0x904C000` and return a match only for STILL and exact project crop sizes; other paths replay the original first `stp` and return to `0x2E29230`. Preserve `x0..x7` and nine stack arguments, 17 arguments in total, and do not modify the current capture menu or photo. Code/table is 160 bytes with 272 bytes of RX space reserved; native `0x3160BDC` remains `mov sp,x29`.

### 8.2 JPEG read ratio

`libmpr`'s `app1_exif::_get_caminfo` (`0x279F90`) computes the ratio type from Exif A002/A003 width/height ratios. 5:4 already has a native range, while ratios such as 65:24 clear the `CamMetaInfo[0xC]` valid bit at `0x27A4FC`. AP conversion produces unknown 7/8, and `0x315EF18` selects the placeholder-image route.

At the JPEG-specific getter exit `0x272130`, jump to `0x470400`: keep the original ratio if valid; if the original ratio is invalid, dimensions are valid and they exactly match a project size, set the valid bit and native base layout hint 0, then execute the original `mov w0,#2` and return to `0x272134`. The 184-byte code/table extends the existing RX to `0x4B8`, preserving the live program header `0x370000`, sound and the JPEG EXIF write fix.

This enum is only a layout-compatibility hint; actual width and height are preserved independently. For a 7008×2584 photo, the native JPEG canvas may be padded to 7008×2592 as requested, but the valid area remains 7008×2584. The original image, Exif file, RAW geometry, CP cropping and HEIF writes are not modified. Natively recognized 5:4 and unknown non-project sizes keep their original handling.

### 8.3 Component order and validation scope

This component's AP input is the existing sound-lifecycle/LUT combination output, and its MPR input is the JPEG EXIF dimensions sync output; output identities join with the [current combination manifest](../08-custom-lut/reference-layout.json). Do not modify the hash restrictions of old standalone recipes; when porting, reallocate space, match real inputs, and verify entries and calling conventions.

The maintainer confirmed the fix for the in-camera zoom issue with custom-ratio RAW+JPEG. Public source rebuilds are byte-identical to the AP/MPR components of this implementation; native read/dispatch/geometry and dual-load-base checks retain independent boundaries. This JPEG read revision does not constitute physical acceptance of HEIF zoom.

<a id="heif-album"></a>

### 8.4 Custom-cropped HEIF cannot be opened in the in-camera album

All four camera-shot 17:6 HIF files decode on a PC, but the old in-camera reader cannot recognize the `ispe` size 1616×568 as a screen preview while traversing the main image's `thmb` references, and parsing returns −1. The main-image information has not been read at this point. The fix is in the `/lib/libmpr.so` read path; already captured files can be used directly for verification.

| Execution order in the reader | Modification location (ELF VA) and method |
|---|---|
| 1. Distinguish screen preview from thumbnail | Replace `cmp w0,#1080` at `0x2683A4` with a `B` to `0x470600`. Here w1 is width and w0 is height. Keep the original screen check for height 1080 or width 1920, and the upstream thumbnail check for either side equal to 320. Send the six screen-preview sizes 1616×568, 1616×600, 1344×1080, 1264×1080, 1616×696, 1616×688 back to the original screen branch `0x2683BC`. 256×208 and 240×208 go to the original thumbnail branch `0x268380`; the rest still go to the original unknown-size branch `0x2683D0`. |
| 2. Return main-image information | Replace `ldp x19,x20,[sp,#0x10]` at the HEIF getter tail `0x270284` with a `B` to `0x4704E8`. Read the main-image width/height from `x19+0x3B4` and compare item by item with the 18 existing crop sizes at `0x470458`. Handle only valid metadata: keep when width/height already match; if they are still the uncropped size for that setting, update them to the main-image width/height. Set the base layout when the layout marker is missing. Execute the replaced register-restore instruction and return to `0x270288`. |

**Reproduction.** Use an input library containing the six-ratio size table, SHA-256 `8ed18ace6f925e611e140171a8fc81e622da0e5795da907d191e867546f60923`. Build on a copy according to the table below. Compile the two source files separately with `zig cc -target aarch64-freestanding-none -c` and take each `.text`. All offsets in the table are relative to the start of the ELF file; bytes are listed in file order. [Main-image metadata source](../../native/aspect-playback/heif_primary.S) · [Auxiliary-image classification source](../../native/aspect-playback/heif_auxiliary.S)

| Build step | Code written and entry | RX program header |
|---|---|---|
| First attach main-image getter | Write `0xA0` bytes of main-image code to `0x3704E8`. Change `F3 53 41 A9` at file offset `0x270284` to `99 00 08 14`. | Segment at VA `0x470000`, both `p_filesz` and `p_memsz` change from `0x4E8` to `0x588`. |
| Then attach auxiliary-image classification | Write the `0x84` bytes of classification code and size table to `0x370600`. Change `1F E0 10 71` at file offset `0x2683A4` to `97 20 08 14`. | Both fields of the same segment grow from `0x588` to `0x684`. The two 64-bit little-endian fields are at `0x480270` and `0x480278`. |

The intermediate library with the main-image revision has SHA-256 `eca418b35c8b91e41b737dc59750ec7e19bfd658ed091a54ac8c63c09c481efc`; continue from step 2. The complete output should be `971f576f350360a147b0252a7278a55373fdcffc893e3e4e629865d2bf0a7b0d`. When reverting the reader, restore the backup of the corresponding input library.

**Verification.** All four 17:6 originals have a 7008×2472 main image (four 10-bit HEVC tiles), a 1616×568 screen preview and a 320×112 thumbnail. The intermediate library with only the main-image revision returns −1 for all four; the complete output returns 0 for all four with the correct main-image width and height. An independent decoder successfully decodes the main image, preview and thumbnail. Changing the screen preview in memory to the unknown 1616×567 is still rejected by the reader. Physical camera testing confirmed that custom-cropped HEIF files can be opened in the album; 17:6 is the tested ratio supported by original-file dimensions.

## 9. Capture-task copy and face/eye-priority AF

The initial Capture parameter conversion goes through A03142, but the native copy constructor A03612 directly copies existing photo parameters and bypasses that entry. Native task fields are copied, but the external `task_ids` are not inherited, so the copy may encode using native 3:2 or a stale ratio left in the target slot. Live View reads AP's confirmed selection, so a correct mask at that moment does not prove the capture task still carries the crop state.

The [task-copy component](../../native/aspect-capture-clone/README.md), after the original A03650 1E8-byte memcpy, queries the frozen ID from the source task and writes it to the target task's existing sidecar. ID 0 is passed the same way to clear old values; non-2 native ratios keep normal handling. Encoding does not read the current menu, and later selection changes do not overwrite already captured photos. Source and target native task bytes are exactly the same as the native copy result.

The helper is at `11B700` in the current combined CP, 84 bytes, with no new BSS or heap; task_index/ID entries are `11B1F9/11B261`, and the sidecar is `11D00C`. A03650 calls the existing `BA54B0` gate, reusing the old freeze dispatch row `BA5508`, with LR changed to A03655; when not ready it still calls the original ARM memcpy `585FB8`. The original freeze call A049B0 is already taken over by LUT's `BA5F30` wrapper and calls the ratio-freeze function directly, without going through this old dispatch row. Prefix CRC is updated at current `BA5A10`; these addresses belong to the current combined input and cannot reuse addresses such as `11EC44` from an old standalone CP.

The order is sound-lifecycle CP → `a7m4.aspect_capture_clone` → optional AWB priority. The recipe also lists the exact input for running AWB first; both orders rebuild to the same result. AP, `libmpr`, AVCAM and resources are unchanged, and the already integrated album-zoom handling is preserved. [Exact input/output and source identity](../../native/aspect-capture-clone/layout.json) is independent of the old basic combination recipe; the old recipe's input restrictions are unchanged.

The maintainer confirmed the cropped-photo issue fix under "Face/Eye Priority AF". Offline replay runs the actual copy function, encoding requests and main/sub format Notify, distinguishing JPEG cropping from the full RAW frame; physical AF detection and task scheduling are not simulated offline, so this confirmation is not extended to all capture modes or physical HEIF acceptance.

## 10. Small ratio icons in the regular menu

The four new rows in option table 9020000 previously kept the template 3:2 small icon 02000A69 at +0C; Fn images use +20/+24, and fixing Fn does not replace regular-menu icons. Now change 902020C, 902028C, 902030C, 902038C to 02001E98–02001E9B respectively; the four fields total 16 bytes, and the remaining AP instructions and option attributes are unchanged.

Both `image_00_23_IPSX.uxc` and `image_00_32_IPSX.uxc` add 76×40, stride 80, RGBA4444 images. Reuse the middle 40 rows of the existing four Fn numeric images and center horizontally; the 6400 B of pixels are encoded as two independent F0 blocks of 4096/2304. The UXD directory's 16-bit word offsets add 80 B at the end of the original descriptor; old payloads shift and adjust rel; the new compressed stream goes into the verified all-zero reserved tail area, preserving file length, filesystem allocation and all original/Fn image compressed bytes.

[Native source, image builder and exact component identities](../../native/menu-ui-fixes/README.md) are ordered album-zoom AP → LUT touch → menu-icon AP; update both corresponding image banks together. They do not change still-image ratios, CP, MPR or the preview mask. The maintainer confirmed this fix on a physical camera; native query and resource-parsing replay do not equal GPU/hardware decode execution.
