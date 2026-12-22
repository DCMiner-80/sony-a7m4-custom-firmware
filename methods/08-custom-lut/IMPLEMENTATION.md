# Custom LUT Modification Locations and Implementation

[Feature](README.md) · [Exact locations and hashes](reference-layout.json) · [Combination method](INTEGRATION.md)

The wiring and length descriptions below are the frozen baseline. For the current control-layer, backend and cache relink locations, trimmed scope and final AP/CP identities, see [runtime code cleanup](RUNTIME-CLEANUP.md).

This method adds a native menu, an independent parameter store and AP/CP color wiring. It is not renaming one filter in the stock menu, and it does not hand a generic RGB LUT to the ISP unchanged. The symbols below are custom source/analysis names; the addresses belong to the verified layout and are not public Sony source interfaces.

## Modified objects

| Object | Modification result |
| --- | --- |
| `nflasha15:/lib/appFw.so` | Menu, D9/DA native pages, JSON parsing, 16-slot transactional storage, eight fine-tune/strength items, AP worker thread and CP communication |
| `nflasha8:/cpapp-b.bin` | Photo/viewfinder color generation, native parameters and grids, parameter snapshots, Gamma/task reference handoff, cache-safe reuse |
| 68 horizontal/vertical language resources | LUT menu text, preserving sound and aspect-ratio resource records |
| Filesystem and image packaging | AP extension segment, file length and filesystem space it occupies; complete packages also recompute partition/container checks and signatures |

The `libmpr.so` sound and JPEG EXIF fixes and the `av-cam.bin` crop implementation are kept as existing dependencies. Complete component SHA-256 values, AP LOAD and CP ranges are listed in the JSON. The comparison input already has the LUT/sound/aspect-ratio framework; the delta table describes the exact locations that replace the existing LUT implementation, **not a one-click patch recipe starting from the official original file**.

AP addresses map to file offsets through their `PT_LOAD`: `offset = p_offset + VA - p_vaddr`. For CP, `offset = VA - 0x108000`. Do not write the two address sets directly into a DAT.

## AP menu and threads

| AP VA | Wiring |
| --- | --- |
| `0x221820C` | Native page event routing `lut_widget_route` |
| `0x23BA044` | Page manager initialization `lut_widget_manager_init` |
| `0x1840C60` | Application initialization suffix `n6_app_init_suffix` |
| `0x35E6244` / `0x35F5508` | Parameter and shooting path hooks |
| `0x351A774` / `0x351A738` | Native owner send and task execution |
| `0x1F0581C` | Global power-event recovery |
| `0x18412BC` | Controlled progress refresh at the end of the native GUI loop |
| `0x18C0424` | Import filename confirmation callback |
| `0x511D680/688`, `0x511D6E0/6E8` | Selection page/edit page presenter and controller factories |
| `0x50CD498`, `0x50CD1F8` | Native ruler and text factories |

Factory pointers and the matching `R_AARCH64_RELATIVE` addends must be updated together. Absolute runtime addresses need the ELF load bias added; standalone modules use PIC and a fixed export table, so do not treat the local emulation base as an in-camera address.

The LUT control RX is at `0x09000000` with length `0xEFF0` in this layout; control RW is at `0x08F73000`, length 53,128 bytes. Background RX is at `0x09030000`, length `0x18DDF` after adding the persistent cache described below, with the fixed ABI export table at `0x09031000`; RW is at `0x09050000`, 4 bytes in file and 160 bytes in memory. Keep aspect-ratio RX `0x09010000` and RW `0x09020000`. The actual program-header table file offset is `0x05E80000` with 15 entries; also maintain the ELF loader mapping for the whole object span.

The GUI only submits requests/display state; import and color transfer run in the corresponding worker threads. The short wait/refresh for initial load must stay at a verified native thread and GUI loop boundary; do not re-enter storage or color processing in an arbitrary event callback.

<a id="lut-shortcut"></a>

## Assigning Custom LUT to a Camera Button

This method applies to an ILCE-7M4 combined AP that already has the custom LUT selector. The input `/lib/appFw.so` has SHA-256 `6318ef530d7194ffd0f2a35243f4a497c154c3e8582aec981c772009c0f4e15c`. Integration has two steps: first make "Custom Key/Dial Set." list the LUT, then make the shooting-screen button run the normal menu selector initialization. Doing only the first step lets you bind the button, but pressing it will not open the right page.

| Registration location (AP ELF VA) | Write method |
|---|---|
| Color/Tone group `0x03F44A14` (group 21) | At `0x03F44A1C`, change the count from 6 to 7. The seventh row starts at `0x03F450C8` with row length `0x11C`. Write menu ID 1589 to the first little-endian u32; copy the remaining bytes from the first row of the same group (ID 497) to keep the still and movie physical-key applicability. |
| LUT descriptor `0x08F60000` | Change the press event at `+0x18` from `0x20000001` to `0x021600FD`; keep the no-action release value at `+0x1C`. Change the dedicated-page field at `+0x24` from `0x4CF` to `0x16D`. |
| Menu group table and event reverse-lookup table | Copy the `0x31A8` bytes starting at `0x03EBB658` to `0x08FBA800`, and append `(1589, 21)` at `0x08FBD9A8`. Copy the `0x12E0` bytes starting at `0x03EBE800` to `0x08FBE000`, and append `(0x021600FD, 1589)` at `0x08FBF2E0`. Each entry is two little-endian u32s. Update the table address and byte count in the two startup constructor code sites at `0x0173212C` and `0x01732170`. The tested combination also registers sound and aspect ratio, giving final table lengths of `0x31C0` and `0x1300`; compute these from the actual appended row count when porting. |

The button must go through the normal menu controller: request `0x2D6` from shooting page `0x351`, and once that controller is ready, call the normal confirmation function `0x02217FD4` with menu ID 1589. When the existing LUT route at `0x0221820C` receives the `0x16D` request issued by that menu, it initializes the selector and switches to `0xD9`. Requesting `0x16D` directly from the shooting page skips this step.

| Button path (AP ELF VA) | Modification in the tested combination |
|---|---|
| Native dispatch `0x01B68490`, event filter `0x01F066AC` | Hook `dispatch_index` and `filter_press` with `B` and `BL` respectively. LUT uses the dispatch index `0xB3` of the stock LUT selection; after the filter allows it through, restore the original press event, and when intercepted keep the original result. |
| Request entry `0x01BD439C`, enqueue `0x01D54E68`, `0x01D54F88` | Hook the entry with `B` into `key_request`, putting LUT tag 2 into `+0x12` of this queue record. Change the two enqueue write instructions from `strb w1,[x0,#17]` to `sturh w1,[x0,#17]` so normal requests clear the tag in a reused record. |
| Dequeue `0x01F05F20`, page ready `0x01F05F80` | Hook `dequeue` and `opened` with `B` respectively. The latter checks the target page, controller and its manager, then calls the normal menu confirmation. |
| Cursor read `0x02218010`, model update `0x0221604C` | Hook `selected_mid` and `model_mid` with `BL` respectively. Only inside this button-confirmation call both return the bound ID; normal menus keep the original cursor. |

The two AArch64 assembly files start at `0x08FBA000` and `0x08FBA100`. Compile them separately with `zig cc -target aarch64-freestanding-none -c`, write each object's `.text` to the matching VA, then wire the symbols by table. To roll back the whole group registration and routing, use the same AP saved before integration. The combined build (including other shortcut items) has AP SHA-256 `300a7fc678bcb1c427077281814711e6fb4ec49c365ce1f9b20fe12fdbe3c167`. [Event dispatch source](../../native/custom-lut/shortcuts/dispatch.S) · [Menu request and confirmation source](../../native/custom-lut/shortcuts/menu_request.S)

On-camera testing confirmed that after binding, the custom LUT opens from the shooting screen. Offline replay of the final code also covers photo and movie candidate lists, physical-key conversion and selector operation: from "Off" move down to select the first slot, then press left to enter the card-selection state.

## Button Behavior on the "Off" Page

On the "Off" page, pressing right does not enter the diagnostics or adjustment page; normal up/down switching, confirmation, close and back remain. The GUI source does not register a right-key entry for `perf_active = 1`; the [offline patch tool](../../tools/disable_lut_ram_diagnostics.py) for the exact old AP component changes `p4_gui_dispatch` at `VA 0x903EC48` from a conditional branch to a direct jump to normal key handling at `0x903EA08`. The file offset is `0x5E8EC48`, bytes `01eeff54 → 70ffff17`; the tool verifies the complete input SHA-256, ELF mapping and output SHA-256, and rejects unknown components.

```powershell
python tools/disable_lut_ram_diagnostics.py --input appFw.so --output appFw.no-diagnostics.so
```

This step outputs only the AP component. When assembling firmware you must still write it back to the filesystem, update the partition CRC and re-package the signature; the updater and CP need no change. For component identities see [reference-layout.json](reference-layout.json).

## Eight Preview Items, Nine Edit Items

The preview reuses the native eight-parameter display. The detail page keeps the eight sub-items of native type `0x5E`, with strength as a separate ninth item; do not change Sony's internal loop fixed at eight into nine. The ruler switches between signed, unsigned or sharpness range mode according to the current item.

The current orange highlight is still drawn by native type 11 No.23. Nine type 14 touch rectangles No.80–88 switch items, hiding only the current item's white outline/duplicate self hit-box while the other eight keep touch; do not hide the highlight, value or up/down arrows. Selection visibility is `p[0x2c] = (i - 80u) != cell`. The refresh timer anchor uses separate text No.40 and must not bind to the eight-item composite control No.33. The delete/clear button group is centered by screen width.

Each slot stores `delta[8]` and the strength level. The edit page shows the authored default plus fine-tuned effective value, clamped to the corresponding native range; confirm commits the selection and parameters, cancel restores the snapshot from before entering the page. Strength uses fixed ST default data as its endpoint, separate from current stock ST parameters; photo and viewfinder branches each handle coefficients, matrix and Gamma, and the added grid uses the zero grid as the reduced endpoint.

## Import and Persistence

The SD directory is `PRIVATE/M4ROOT/GENERAL/LUT/`, and the internal storage directory is `/setting/clut/looks`. Bind file identity between scan, selection and final read-in, and re-check the complete hash. Distinguish content by UUID, revision and runtime content hash; identity conflicts or a revision rollback cannot be treated as a normal replacement. The 16 user slots, internal transaction records and runtime cache are different concepts.

The internal index uses dual copies/generation recovery: write content, sync and verify first, then publish the index. Committed selection and preview each hold protection. Replacing content in active use must wait for a confirmed safe handoff point; a failed/cancelled import keeps the previous usable selection and must not just change the menu name to pretend success. On boot, restore from the in-camera committed state, then pass the full generation to CP; do not use the SD file as the sole data source at each boot.

## AP Base Compile Result Cache

The [persistent cache module](../../native/persistent-cache/README.md) saves pointer-free base compile results after the original JSON import write and readback succeed; they are reused on boot read, and created on first read of old content. Files are `/setting/clut/looks/C00.BIN`–`C63.BIN`, bound to the content-record identity, compile ABI and CRC. They correspond to internal record numbers, separate from the 16 user slots and CP resident banks.

Fine-tuning and strength continue to use value snapshots and do not change the base cache identity. Missing or invalid caches call the original JSON read and compile functions; original content and the dual-index transaction are unchanged. A cache hit skips base compilation, but first selection of another look still needs CP transfer, resource preparation and parameter application.

This AP module uses 3551 bytes of RX starting at `0x9048000`, with no new BSS. The fixed module keeps the sound wrapper export; the current combination uses the original WAV conversion entry through the sound lifecycle layer. Exact call sites and complete input/output identities are in the [component recipe](../../a7m4/profiles/persistent-cache.json). Follow the [AP modification chain](reference-layout.json) to finish the Off-page and sound-policy revisions first, then run:

```powershell
python -m a7m4.persistent_cache --input local/appFw.sound-policy.so --output output/appFw.cached.so
python -m a7m4.custom_sound_lifecycle --component ap --input output/appFw.cached.so --output output/appFw.sound-lifecycle.so
```

## CP Parameter Snapshot and Cache Reclamation

LUT content stays immutable; parameters use value snapshots, and each shooting task freezes its own eight values and strength identity. The 63 banks store simultaneously resident content and can be reused after the native user releases them.

The [cache core](../../native/custom-lut/cache_core.c) puts ready and the reference count in one atomic state word: the published state is `1 + 2 * refs`. A writer can take only a bank with no references; a reader first acquires a reference with CAS, then reads the 64-bit generation to avoid ARM32 tearing. A stale generation is refused. When all banks are occupied it returns BUSY and retries after a real reference is released; do not force-clear on timeout or menu Off.

| CP VA | Native lifecycle/color wiring |
| --- | --- |
| `0x30646A` | Handoff of references held by the global color object |
| `0x222D34` / `0x222FFE` | Main color processing entry/exit |
| `0x2E22C4` / `0x7A35D6` | tone and pending Gamma objects |
| `0xA06262` | Release the task's reference when the shooting task returns |
| `0x3F4A48` / `0x9CFAF8` | Reset and Gamma copy handoff |
| `0x69E772/69EA70/69F2FC/6A027A` | Grid copy handoff |
| `0x7D50FA` / `0xA21E3A` | Freeze parameter values inside native GFW copy boundaries |
| `0xA049B0` / `0xA03142` | After aspect-ratio freeze/task copy, bind LUT defaults and references |
| `0x22533A/225524`, `0x6A4F28/6A4C24` | Gamma, coefficient and matrix consumers |
| `0x22325C` / `0x3D2010` | Native grid upload and consumption boundaries |

CP LUT RX uses `0x118000..0x11B000`; grid/lifecycle code uses `0x11C000..0x11D000` and must not overwrite actual aspect-ratio code at `0x11B000..0x11B67C` or BSS at `0x11D000`. Reference data and codec are placed at `0x120000..0x126000` and `0x126000..0x128000` respectively. Resident partitions and all fine-grained edits are in the JSON; do not treat free space on a whole page as unowned area.

Native global color, viewfinder, tone, pending/converted Gamma, grid copies and photo tasks must all connect to the reference lifecycle. Deleting the cache only in the menu layer cannot guarantee safety for old data still referenced by asynchronous tasks.

## Porting and Verification Order

1. Identify the layout with complete component hashes, and confirm the space, hooks, registrars and text IDs occupied by existing methods.
2. Implement JSON validation and library transactions, then connect the AP owner thread, fixed ABI, CP generation and native reference handoff.
3. Keep the combined call chain and relink addresses; do not overwrite the new combination with a whole old AP/CP build.
4. Check ELF/PIC, Thumb types, LOAD/relocations, CP ranges, native fallback, fine-tune snapshot, old-frame retention, BUSY/reclamation and cancel/restart recovery.
5. Extract the complete package independently and check AP/CP, all resources and dependencies. Verify on camera the menu, import/replacement, nine-item adjustment, close recovery, shooting and saving, sound and cropping; do paired measurement separately for color conversion.

This page and the location list provide a reviewable method and results; a compilable cache core does not equal all sources and build dependencies of complete firmware.

## Native Touch Selection Notification for the Numbered List

The native selection notification for the numbered list is 020F0001, type 4; message +10 is widget 9, +14 is scene D9, +18 is the absolute row number. 0 means "Off"; 1–16 map to internal slots 0–15. The old handler converted only physical keys and detail-page touch, missing this notification; 03010000 is another touch-begin event without a row number.

The [menu UI component](../../native/menu-ui-fixes/README.md) adds 280 B of handling at 904D000, entered through the fixed entry at 903104C. It uses the original queue(A_PREVIEW) and keeps asynchronous generation, rapid-switch coalescing, OK confirmation and MENU cancel; touch itself does not commit settings. Shared GUI fields are accessed through an exact ABI view without allocating another object; no new BSS or heap. The album size recognition and original transaction functions at 904C000 are kept, and other scenes still enter the original dispatch.

Finish the album-magnification AP layer first, then apply lut-touch; you can then integrate the aspect-ratio menu icon layer. The exact-input limits of the old standalone recipes and the album layer do not change. The maintainer has confirmed this touch issue is fixed, and the public source can reproduce the corresponding AP component byte for byte.

## LUT Internal UI Languages

The [English and Simplified/Traditional Chinese resources](UI-LANGUAGES.md) complete card selection, file list, nine-item adjustment and status prompts. 50 new IDs go into the 34 shared horizontal/vertical banks; the display layer passes product labels to native resource lookup and keeps user names as dynamic text. For source, fixed ABI and exact component identities see [ui-languages](../../native/custom-lut/ui-languages/README.md). This display layer uses the trimmed layout and has been combined with shortcuts, the sound-menu registration fix and the HEIF playback fix; on-camera English display is still pending verification.

## Joystick and Dial Input

The [input adapter method](INPUT.md) appends 17 event mappings to the English-resources/shortcuts/HEIF combined AP. The LUT entry `0x903104C` continues through the `0x904FC00` adapter to `0x903E5E0`; borrowed messages are unchanged, and preview transactions and touch are still handled by the original GUI. For source, exact build and replay evidence see [input-adapter](../../native/custom-lut/input-adapter/README.md). The maintainer has confirmed Issue #52 is fixed.

## 34-Language Renaming and Fn Menu Integration

The [34-language renaming and Fn menu method](FN-MENU.md) ([source and scripts](../../native/custom-lut/fn-menu/README.md)) renames the 34 common language banks (`0x0204E85E`) and 68 horizontal/vertical language banks (`0x0200AB75`, keeping the `\ue662` icon prefix) to the stock Creative Look terminology in all 34 languages (for example "Custom Creative Look"). It also writes `MID 1589` into slot 6 of the `Fn Menu Settings` table `0x03EFB588`, page 1 group 21 (`0x03F03208`), binds the stock Creative Look static icon `0x02002290` to `0x08F60060`, and hooks `0x021AE62C` (`port_fn_grid_req`) to rewrite the Fn 12-grid `0x16D` request for `MID 1589` into `0x2D6 + tag 2`, reusing the existing shortcut launch chain. This change has passed round-trip checks on all 102 UXC banks and dual-ASLR offline instruction replay; on-camera verification is still pending.

## Gamma Variable Endpoint Check (AP + CP)

The [Gamma variable endpoint source and guide](../../native/custom-lut/gamma-endpoints/README.md) ([layout list](../../native/custom-lut/gamma-endpoints/reference-layout.json)) provides zero-relocation, ASLR-safe binary-level replacement that removes the AP and CP hard-coded checks on fixed Gamma curve endpoint values (`122844` / `130944` / `130945`):

- **AP `appFw.so`** ([`lut_gamma_endpoints.c`](../../native/custom-lut/gamma-endpoints/lut_gamma_endpoints.c)): linked into the combined AP RX hole, replacing `0x0903bab8` (`live_valid`, original bytes `c00900b4`) and `0x0903d158` (`gamma_valid`, original bytes `200100b4`) with unconditional branch `B`.
- **CP `cpapp-b.bin`** ([`cp_gamma_endpoints.c`](../../native/custom-lut/gamma-endpoints/cp_gamma_endpoints.c) + [`cp_gamma.ld`](../../native/custom-lut/gamma-endpoints/cp_gamma.ld)): in-place replacement inside the extended-CRC (`0x00ba5a14`, covering `0x00120000..0x00128000`) protected range for `live_valid.part.0` (`0x00126070..0x0012610c`), `p6n_validate_pair` (`0x001262a8..0x001264ec`) and `gamma_valid` (`0x00126710..0x00126818`), padding free space with Thumb NOP (`00bf`) and recomputing the `0x00ba5a14` CRC ([`native/open-gate/build_og_cp_avcam.py`](../../native/open-gate/build_og_cp_avcam.py) enables this by default).
- Both photo and viewfinder branches allow any non-zero endpoint in `1..262143` while still strictly checking start `0`, monotonic non-decreasing order, 128-sample segments, `0x220 == Y[128]`, non-endpoint control template bytes and the CP 10%–100% strength blend interval `[mixed(st, 1, s), mixed(st, 262143, s)]`.
