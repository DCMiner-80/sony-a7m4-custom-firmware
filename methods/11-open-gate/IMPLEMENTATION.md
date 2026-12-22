# OpenGate and 3.5K Oversampling Four-Core Pure Firmware-Branch Modification Points and Implementation

[OpenGate feature overview and flowcharts](README.md) · [English](README.en.md) · [3.5K Oversampled 1080P](../15-oversampled-35k-1080p/README.md) · [Native source](../../native/open-gate/README.md)

This page records the specific modification points for the ILCE-7M4 (A7 IV, based on the official 6.02 derived mainline fusion layout, aligned with the `6.20` slim / `6.01` release layout) **OpenGate (4K / 5.7K / 3.5K OG) and 3.5K Oversampled 1080P (3.5K S/HS HD) pure firmware branches** across AP, MPR, CP, DmmCfg, AVCAM, the 34 common language banks and 2 image icon banks. All addresses are runtime VAs of the corresponding ELF/flat image (AP converts to file offset via `PT_LOAD`, CP uses `VA - 0x108000`).

---

## 1. Four-core members and responsibilities

| Member | Partition and path | Modifications | Public core source and tools |
|---|---|---|---|
| `appFw.so` | `nflasha15:/lib/appFw.so` | `MID 34` menu extension (21 rows, adds `5641..5646`), independent `MR1/2/3` persistence, photo-mode video format preselection, Fn/C1-C2 shortcuts and My Menu switch fixes, 4K FF H.264 `140M/50M` extension, proxy mutual exclusion + dedicated popup (`0x0204E89B`), Picture Profile + Custom Creative Look deadlock prevention (`0x0204E89A`), APS-C/S35 disabled for all 8 custom formats (`PRM 0x5aa`), `lineage_recycle.c` slot recycling, `tick_runtime.c` 50 Hz slim runtime (removes 7 trace/idle hooks, enables `--gc-sections`), true `VDF SET_YUV_MUTE` yellow-flash prevention and `XAVC HS HD` badge | All standalone sources in [`src/ap/`](../../native/open-gate/README.md) + [`reference-layout.json`](../../native/open-gate/reference-layout.json) |
| `libmpr.so` | `nflasha15:/lib/libmpr.so` | `PHDR[15]` (`0x642000`) **22** PC-relative pure branch hooks (`H0..H21`: including `H17..H20` 4K FF AVC `140M/50M` pass-through and `H21` MR `entries[16]` FIFO recycling) + `0x650200` state word, `M1..M8` `comb=8` bit masks, default built-in `M9` card-speed limit removal (can be disabled), zero changes to stock `.rodata g_videoParamComb` | [`og_mpr_branch.S`](../../native/open-gate/og_mpr_branch.S) + [`build_og_mpr.py`](../../native/open-gate/build_og_mpr.py) |
| `cpapp-b.bin` | `nflasha8:/cpapp-b.bin` | Bank-1 (`0x00BA33E0..0x00BA35F0`), Bank-2 (`0x00BA6594..0x00BA66E8`) and **Bank-3 (`0x00F31E40..0x00F32000`)** permanent `.rodata` cold-start gates (**50** hooks total) + CRC-checked RX hot code (`0x0010A000..0x0010D000`) + relocated RW shadow pool (`0x001141C0`/`0x00114FC0` + `0x00117100..0x001178BC`); covers unified DDX bad-pixel correction (`og_cp_ddx.c`), native CP `SRC2` 4K FF proxy, proportional `3824×2152` `IMYCO1` preview, `3.5K OG`, `H=375/V=4004` 24p, `27/32` AF box, STP `slot[15]`, dual-point ClockControl protection and 3D-Grid deduplication; zero `.data`/reset-stack/`XN=1` page changes | [`og_cp_gates.S`](../../native/open-gate/og_cp_gates.S) / [`og_cp_branch.c`](../../native/open-gate/og_cp_branch.c) / [`og_cp_ddx.c`](../../native/open-gate/og_cp_ddx.c) + [`designs/`](../../native/open-gate/README.md) + [`build_og_cp_avcam.py`](../../native/open-gate/build_og_cp_avcam.py) |
| `DmmCfg.bin` | `nflasha8:/DmmCfg.bin` | Syncs row 241's 5.7K output memory-pool fields (`0x43F / 0x5F2`) and `dmmwb4688_v1` | [`dmmwb4688_v1.json`](../../native/open-gate/designs/dmmwb4688_v1.json) + [`build_og_cp_avcam.py`](../../native/open-gate/build_og_cp_avcam.py) |
| `av-cam.bin` | `nflasha3:/av-cam.bin` | Deploys a 100% stateless dispatcher in the all-zero RX hole `0xFFFFFFC001CE8000..0xFFFFFFC001CF4000` (**103** synthetic descriptors, **46 HEVC / 57 AVC** profiles, 4 FF true-proxy hooks) + 2 DFS 4K encoder clock thresholds (`0x1633C8`/`0x171EF4`: `0xF00 → 0xD80`) | [`og_av_branch.S`](../../native/open-gate/og_av_branch.S) + [`build_og_cp_avcam.py`](../../native/open-gate/build_og_cp_avcam.py) |
| 34 common language banks + 2 icon banks | `nflasha15:/share/app/string_*.uxc` & `image_01_{23,32}_IPSX.uxc` | Appends all **12** menu and message strings `0x0204E890..0x0204E89B` (including odd-entry `h3` header encoding fix); in-place RGBA4444 compositing of `0x020024DC` via `/dev/ldec` into the `XAVC HS HD` dedicated playback icon | [`build_og_uxc.py`](../../native/open-gate/build_og_uxc.py) + [`build_hs_hd_icon_uxc.py`](../../native/open-gate/build_hs_hd_icon_uxc.py) |

---

## 2. AP (`appFw.so`) modification points

- **Segment layout**: Deploys RX (`0x093A0000`) and RW (`0x093D0000`) in `PT_LOAD[26..27]`, with zero relocations and a static ASLR zero-pointer table.
- **21-row `MID 34` menu extension**: `[0x1606 S-FF, 0x1607 HS-FF, 13 stock items, 5641 4K OG, 5642 5.7K OG, 5643 3.5K HS OG, 5644 3.5K S OG, 5645 3.5K S HD, 5646 3.5K HS HD]`; unified option cache covers `0..5646`.
- **Independent `MR1 / MR2 / MR3` persistence and one-step recall (`7.18 ~ 7.20`)**:
  - `og_fw_sync.c` adds a 28-byte `'OMR1'` verified table `/setting/og_mr_slots.dat` (`.tmp → fsync → rename → directory fsync`), independently recording `slot[0..3]` (`M` and `MR1/2/3`), and on first upgrade automatically migrates `slot[0]` from the old `/setting/open_gate.dat`;
  - Hooks `0x35A19B4 → port_og_set_setting_save` (`CMD 0x4058`), `0x35A19F4 → port_35k_set_setting_load` (`CMD 0x4057`), `0x35A1A74 → port_og_mr_batch_pre` (withdraw before SD-card MR batch) and `0x34818D4 → port_og_mr_cp_pre` (pre-sync before in-camera MR1/2/3 sends `CP_FMT_SEND`);
  - `cp_format_trace.c` calls `og_movie_adapter_before_cp_format()` before the first packet `CP_FMT_SEND`, giving one-step zero-jump cold boot / STR wake / switch back to movie; `maybe_auto_reconcile_idle()` sets 500 ms carrier-mismatch debounce and supports active pull-up of FF-slot standby;
  - `3.5K HD` manual switching docks on full-frame `ALIAS_XAVC_S_I_HD (140)` and aligns `PRM 0x533` (`0x28F3FF8`/`0x1CCB4AC`), removing boot/switch scaling and 30p flicker.
- **True hardware black-screen mask to prevent yellow flash (`7.26`)**:
  - Hooks the stock sole `SET_YUV_MUTE` call site `0x035990C4 → port_vdf_set_yuv_mute` (chained to `0x035BFBA8`, `VDF cmd 0x014d`): when leaving Legacy OG (`4K/5.7K OG`), sends a pure-black mute lock-free in `og_fw_apply` and before `CMD 0x4000`, intercepts the stock early `mute=0` during transition, and restores live view after `MR_LOAD` + `MPR 0x1030` stabilizes for `24` frames (stock/FF `30` frames, hard timeout `110` frames to prevent permanent black);
- **Lock-free recording-start gating, proxy mutual exclusion, fixed frame-rate lock and red frame**:
  - Hooks 5 upper-level recording-start entries (`0x271A6A8`/`0x271A734`/`0x271A81C`/`0x271A914 → port_rec_start_entry`, `0x272EB4C → port_rec_start_entry_alt`) and 3 lower-level entries (`cmd 0x43/44/45`), strictly prohibiting calls to `native_prop_pending (0x24E394C)`; `event_bridge.c` sets `writer_busy=1` only when `MPR_CB 0x1007 payload[2]==0`, and error reports clear it immediately;
  - Proxy mutual exclusion hooks the real `PRM 0x5A7` (`0x59788D8` / `0x510E588`); OG modes (`1..4`) and proxy are strictly mutually exclusive in both directions, while `3.5K HD` (`5..6`) allows proxy recording (`port_mpr_set_movie_param_1/2` only rewrite the main stream `+0x178/+0x17c`, keeping proxy streams `+0x1a6/+0x1a8/+0x1ac` untouched);
  - Fixed frame-rate lock hooks `.rela.dyn` `0x5973F28` (`0x52F`) and `0x596FEB8` (`0x530`) plus 4 `0x1C9F0C4` visibility predicates (forced `adrp+add`), locking 4K/5.7K OG (24/25p) and S/HS 4K FF (60/50p), and hiding/disabling 100/120p under `3.5K HD`;
  - All 6 custom modes (`1..6`) enable the stock red recording frame via `0x218E5D8`/`0x219A1A8`.
- **Authoritative S&Q protection and `7.29` USB unplug/playback-to-menu fix (`7.27 ~ 7.29`)**:
  - Binds the authoritative lock-free parameter `native_exposure_mode (0x02909CC8)`: `og_sq_mode_active()` only classifies S&Q (`10..14, 16`) and Timelapse (`24..29`), graying out on all paths and blocking all 8 custom formats (`5638, 5639, 5641..5646`);
  - `og_movie_dial_active()` (`!og_sq_mode_active() && system_mode != 1 && exposure_mode ∈ {5..9, 15}`) fixes the false graying when `system_mode == 4` (USB mass-storage unplug / playback straight into menu), and completes deferred commit `AD_DEFERRED_COMPLETE` in non-Live-View states;
  - `port_set_media_transfer_rate (0x026F992C)` and `port_eval_movie_media_rate (0x0264CB54)` provide defense in depth for card-speed removal.
- **Disable APS-C / Super 35mm capture for all 8 new custom video formats (`PRM 0x5aa`)**:
  - `movie_adapter.c` adds `og_apsc_forbidden()`, returning `1` only in normal movie mode when any custom format (`5638/5639` FF or `5641..5646` OG/3.5K) is active or switching (stock video formats, still photos and S&Q/Timelapse all return `0` and are unrestricted);
  - Redirects `.rela.dyn` `0x05916030` (original `0x01C7B214`) → `port_apsc_leaf_disabled` (disables main menu / My Menu / Fn menu leaf nodes) and `0x0510E5E0 / 0x0510E5E8 / 0x0510E5F0` (original `0x01C7B2BC / 0x01C7B284 / 0x01C7B24C`) + `og_native_option_predicate` indices `0x23b..0x23d` → `port_apsc_opt_{on,auto,off}_disabled`;
  - Hooks `0x02598514 → port_toggle_super_35mm` (original `0x02598470`, intercepts both custom-key toggles) and `0x025CA0C0 → port_set_super_35mm` (original `0x025C9F90`, intercepts command setting);
  - Reverse mutual exclusion: `og_manual_apsc_crop_active()` feeds `5638/5639` (`og_native_menu_disabled_ff_{s4k,hs4k}` and `port_{,cached_}option_disabled`); when APS-C=On is set manually, all 8 custom formats gray out together, while stock 4K 60/50p forced-crop direct entry and `FF ↔ FF` switching are preserved.
- **`6.03–6.20` key AP enhancements and runtime slimming**:
  - **Automatic retired-slot recycling ([`lineage_recycle.c`](../../native/open-gate/src/ap/lineage_recycle.c))**: hooks `0x09303F68` (`port_fj_note_set_alloc`), `0x09302D00` (`port_fd_registered_reclaim`) and `0x093015C8` (`port_po_factory_reclaim`), working with MPR `H21` to prevent FJ/MR/FD/PO 16-slot exhaustion from triggering `0x5002 → 0x0b20` degradation;
  - **Native CP `SRC2` proxy control plane and 500 ms timeout**: adds `0x35D9220`/`0x364B1B4`/`0x364B298` proxy connect/disconnect lifecycle hooks, and raises the LUT (`0x0900558C`) and aspect-ratio (`0x09061D80`) control-channel receive timeout from `50 ms` to `500 ms`; `port_cp_movie_format` switches to zero stack offset + tail hook `0x35F8E44`, fully compatible with the R310 164B `CMD 0x4000` extension;
  - **Photo-mode preselection, Fn/C1-C2 shortcuts, 4K FF extended bitrates and icon fix**: enables selecting all 8 custom video formats in photo mode; adds `0x1BA5B94` (`port_fn_dial_commit_mid34`) and `0x1F064BC` (`port_ui_post_transition_dispatch`) to fix Fn/C1-C2/My Menu/playback delayed switching; completes 4K FF H.264 `140M/50M` recording setting mappings, HDMI/Seq assertion fixes (`0x3183068`/`0x3183384`/`0x3489F28`/`0x348A4E4`) and inhibit-solver INT_MIN crash fix (`0x24D1688`/`0x24D1D38`/`0x24D1E48`); fixes the `5638` (`XAVC S 4K 60/50P FF`) list icon `0x0200142A → 0x02002A74` (`0x906208C`/`0x9382DEC`);
  - **Dedicated popups and deadlock prevention**: with proxy on, clicking an OpenGate format shows `0x0204E89B` via `0x1C14F50`/`0x1922420` + `.rela.dyn` (`0x5886690`/`0x5886668`/`0x58F7CD0`/`0x58F8880`); operating Custom Creative Look with Picture Profile on shows `0x0204E89A` via `0x09006460`/`0x0903E118`/`0x0904ED00`, eliminating the permanent "Processing" deadlock;
  - **`6.20` slim runtime ([`tick_runtime.c`](../../native/open-gate/src/ap/tick_runtime.c))**: removes the 16 KB event ring buffer and `/tmp_wbshd` disk-write logic, keeping only a 41-line 50 Hz minimal worker thread (only `dlsym` `pthread_create` + `nanosleep`), removing 7 hot-path trace/idle hooks and enabling `--gc-sections` (`RX -14.4%`, custom `.bss -80.7%`).
- **`XAVC HS 3.5K HD` gallery playback and dedicated badge (`7.07 ~ 7.10`)**:
  - `0x34BFBA8 → port_convert_codec_type_str` maps 4 `HEVC_1920_1080_*` strings; `0x360556C`/`0x3605618`/`0x360CC88` return `5` for 1080p HEVC to ensure smooth playback; 3 UI view call sites (`0x3612B34`/`0x3613D74`/`0x3614FB4 → og_hevc_hd_ui_fmt_54dc`) return `6` to hit the custom `XAVC HS HD` icon (`0x020024DC`).

---

## 3. MPR (`libmpr.so`) modification points

All code sits in the tail of `PHDR[15]` at `0x642000` (zero relocations), and the state word `og_mpr_state` (64 B) sits at the end of `PHDR[16]` `.bss` at `0x650200`:

- **22 single-instruction `B` hooks (`H0..H21`)**:
  - `H0` (`0x512CD0`): takes over `0x4F01/0x4F02` (supports `mode 0..6`);
  - `H1..H6` (`0x0D2B74`/`0x0D2E54`/`0x0D6874`/`0x11F4E0`/`0x222B90`/`0x222BDC`): write 4K/5.7K/`3456×2304` width and height and 5.7K `elst=0`;
  - `H7..H11` (`0x224158`/`0x225728`/`0x225B64`/`0x225BA8`/`0x225D6C`): allow `3456` and `5760` widths, HEVC 4:2:2 (including `1920` and `3456`) and 1:1 PAR;
  - `H12` (`0x10CD68`): gallery playback allowlist, unconditionally mapping `3456` and `3504` to the 4K frame-rate table `0x10CE5C`;
  - `H13` (`0x0D22B4`): `GetVideoResolution` returns `2 (FHD)` for `comb == 8`;
  - `H14..H16` (`0x11985C`/`0x250544`/`0x2466E8`): `comb == 8` MPF PQL mapping (`0x2C`/`0x2E`) and `HEVC_1920_1080_*` synthetic enum/NRT XML strings;
  - `H17..H20` (`0x514730`/`0x56984C`/`0x4912A0`/`0x601150`): allow the new 4K FF H.264 `140M 4:2:2 10bit`, `50M 4:2:2 10bit` and `50M 4:2:0 8bit` check profiles;
  - `H21` (`0x5110D8`): automatic recycling of retired MR `entries[16]` FIFO slots.
- **9 in-place instruction patches (`M1..M9`)**:
  - `M1..M8` (`0x0D213C` and 7 other sites): complete the `VideoParamComb == 8` (bit 8 = `0x0100`) bit mask and NRT HEVC High Tier, completely eliminating `XAVC HS 3.5K HD` 4:2:2 10-bit recording watchdog reboots;
  - `M9` (`0x105B5C`): single instruction in `RateCheck::GetMediaTransferRateInh` to remove the card-speed limit (see [Method 14](../14-bypass-media-speed-check/README.md); can be disabled with `--no-bypass-media-speed-check`).

---

## 4. CP (`cpapp-b.bin`) and `DmmCfg.bin` modification points

- **Strict zero-modification red lines**: ARM cold reset stack (`0x00108000..0x0010A000`), CP `.data` (`0x00F32000..0x01046000`) and LUT `XN=1` page (`0x0011C000..0x0011E000`) all have **0 bytes changed**; `og_s4` (`0x001171A0`) and the 3 `og_lcdfill` groups (`0x00117480`) are dynamically materialized into the cold-start zeroed RW pool, and the whole RW pool avoids the R356 N1WO slot area.
- **Relocated RW shadow pool layout (`0x001141C0`/`0x00114FC0` + `0x00117100..0x001178BC`)**:
  - `0x001141C0` / `0x00114FC0`: 2×3000 B L/R SGC shadow buffers;
  - `0x00117100` / `0x00117120` / `0x00117140`: `og_cp_state`, 2-slot 3D-Grid dedup cache, DDX runtime control block;
  - `0x00117180` / `0x0011718C` / `0x00117190`: 3-slot one-time `drec` cache + IRQ-save spinlock (`mrs cpsr + cpsid i + ldrex/strex + dmb ish`) + `pending_24p`;
  - `0x00117194` / `0x00117198` / `0x0011719C`: native CP `SRC2` proxy state (`proxy_mode` / `proxy_dirty` / `proxy_frame`);
  - `0x001171A0` / `0x00117320` / `0x00117480` / `0x00117600` / `0x00117760`: `og_s4`, `0x5002 24P` 348 B `CP_DRIVE_RECORD` shadow area, 3×120 B `og_lcdfill` and Legacy NTSC/PAL shadow areas.
- **Permanent `.rodata` cold-start gates Bank-1 (`0x00BA33E0..0x00BA35F0`) + Bank-2 (`0x00BA6594..0x00BA66E8`) + Bank-3 (`0x00F31E40..0x00F32000`), 50 hooks total**:
  - Bank-1 (22 hooks): `CMD 0x4000` main/pre entries, 4 SGC, S0/S4, 3 `drec`, `0x1E4B78` VDF fit entry, 3 AF/LCD rectangle tables, `split`/`memid`/`outwh`, and `0x3D20B0`/`0x3D20EC` 3D-Grid deduplication;
  - Bank-2 (15 hooks): `0x43029C`/`0x430A30`/`0x430B64`/`0xA1C7D0` (`0x5002` mode selection, including `og_hot_rec60_mode` restoring R356 `0x4303BE` `r6`), `0x89B03A` (`og_5002_24p_b0_time` `H=375, V=4004`), `0x4458F2`/`0x445DE6`/`0x445E72` (3.5K OG three-point non-invasive 3:2 override), `0xA1E49A`/`0xA1E51E`/`0x9FFCDE` (24p cross-tick stop/start and atomic commit), `0x1E4DA0` (EVF/HDMI 3:2), `0x5B08B2` (AF box `27/32`), `0x449274` + `0x44E392` (dual-point ClockControl high-frequency protection);
  - Bank-3 & R356 coordinated hooks (13 hooks): unified DDX bad-pixel correction (`0x7D9EA6`/`0x7DDA94`/`0x7DA8B2`, [`og_cp_ddx.c`](../../native/open-gate/og_cp_ddx.c)), native CP `SRC2` proxy (`0x110B8C`/`0x113AEE`/`0x44B7C0`), proportional `3824×2152` `IMYCO1` preview (`0x10E85C`/`0x10E87C`), non-CMD4000 / repeated-submission keepalive hooks (`0x11231C..0x11A78C`), `3.5K HD` `size_class=5` fix (`0x011D0A5C`) and R356 HEAD CRC recompute (`0x110018`);
  - `og_cp_ensure_stp_slot15()`: dynamically registers `3456×2304` (2-stripe), `3840×2560` (2-stripe) and `5760×3840` (4-stripe) into the free slot `[15]` of all 7 STP subtables at `0x0100C454`.

---

## 5. AVCAM (`av-cam.bin`) modification points

Deploys a 100% stateless dispatcher in the all-zero RX hole `0xFFFFFFC001CE8000..0xFFFFFFC001CF4000` ([`og_av_branch.S`](../../native/open-gate/og_av_branch.S)):

| Location | `av-cam.bin` offset | Purpose |
|---|---|---|
| `A3-clip` | `0x190190` | Allows `3840×2560`, `5760×3840` and `3456×2304` (returns 4K-class `16`) |
| `A0-unit` | `0x2137AC` / `0x213800` | Independently matches `4K OG`, `5.7K OG` and `3.5K OG` (compatible with the single-stream `w23 != 0` path) |
| `A1-desc` / `A2-profile` | `0x21B9CC` / `0xCD5CC4` / `0x21BB64` | Scans **103 synthetic descriptors** (58 Legacy OG + 45 `3456×2304` all-frame-rate AVC/HEVC groups, including 60p/50p 140M/50M) and **46 HEVC / 57 AVC** profiles |
| `FF Proxy SRC0` | `0x1DE350` / `0x1C66A0` / `0x1C69CC` / `0x1C75FC` | 4K 60P/50P FF 720p/1080p true-proxy scaling and independent `0x487` buffer pool |
| DFS 4K clock threshold | `0x1633C8` / `0x171EF4` | `cmp w9, #0xF00 (3840)` → `#0xD80 (3456)`, ensuring `3456×2304@60p/50p` uses the 4K hardware encoder frequency |

---

## 6. AI-assisted reproduction steps

Use locally and legally unpacked ILCE-7M4 official `6.02` derived baseline files together with `Python 3.11+`, `pyelftools` and `Zig 0.14+`, and build in this order:

1. **Build `DmmCfg.bin`, `av-cam.bin`, `cpapp-b.bin`** (automatically compiles and links `og_cp_gates.S` + `og_cp_branch.c` + `og_cp_ddx.c` and recomputes all 4 CP CRCs):
   ```powershell
   python native/open-gate/build_og_cp_avcam.py `
     --input-dmm local/base/DmmCfg.bin `
     --input-av  local/base/av-cam.bin `
     --input-cp  local/base/cpapp-b.bin `
     --out-dir   output/open-gate `
     --zig       zig
   ```
2. **Build `libmpr.so`** (22 hooks `H0..H21` + `M1..M8` `comb=8` + default `M9` card-speed removal):
   ```powershell
   python native/open-gate/build_og_mpr.py `
     --input-mpr  local/base/libmpr.so `
     --output-mpr output/open-gate/libmpr.so `
     --zig        zig
   ```
3. **Extend the 34 common language banks `string_*.uxc` (`0x0204E890..0x0204E89B`) and composite the `XAVC HS HD` icon**:
   ```powershell
   python native/open-gate/build_og_uxc.py `
     --input-dir  local/base/uxc-common `
     --output-dir output/open-gate/uxc-common

   python native/open-gate/build_hs_hd_icon_uxc.py `
     --input-dir  local/base/uxc-images `
     --output-dir output/open-gate/uxc-images
   ```
4. **Compile and link AP-side `appFw.so`**: use all standalone slim source files in [`native/open-gate/src/ap/`](../../native/open-gate/README.md) (enable `-ffunction-sections -fdata-sections -Wl,--gc-sections`, using `tick_runtime.c` by default), and integrate into the local `appFw.so` according to `rx_segment` / `rw_segment`, all hooks, `.rela.dyn` hooks and the 21-row `MID 34` menu table listed in [`reference-layout.json`](../../native/open-gate/reference-layout.json); optionally add [Method 13 popup removal](../13-suppress-ntsc-pal-popup/README.md).
5. **Package and verify**: after putting the above outputs back into the corresponding partitions, complete packaging and the 12 deep checks per [custom update signing](../01-custom-signing/README.md) before on-camera testing.
