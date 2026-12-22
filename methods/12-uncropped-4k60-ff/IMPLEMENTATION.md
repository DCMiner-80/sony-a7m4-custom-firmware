# Full-Chain Modification Locations and Implementation for Uncropped Full-Frame 4K 60P / 50P

[Feature overview and video pipeline flowchart](README.md) · [English](README.en.md) · [Native source](../../native/uncropped-4k60-ff/README.md)

This page records the exact modification locations and key engineering problem closures for ILCE-7M4 (A7 IV, based on the official 6.02-derived mainline merged layout, aligned with the `6.20` trimmed / `6.01` release layout) **uncropped full-frame 4K 60P / 50P** (R333–R359 + 7.00–6.20 extended bitrates, native CP `SRC2` proxy, unified `0x5002` proportional preview, slow-shutter fix, DDX bad-pixel correction and slot reclamation) across 5 binary members and 34 language banks.

---

## 1. Cross-Core Members and Division of Changes

| Member | Partition and path | Key changes | Public core source and tools |
|---|---|---|---|
| `appFw.so` | `nflasha15:/lib/appFw.so` | MID 34 menu extension (`0x1606` S-FF, `0x1607` HS-FF, fixing the `5638` `XAVC S 4K` icon), dual-codec PRM routing and cross-mode bitrate memory (`r359_target_rec60`), H.264 `140M/50M` extension and HDMI/Seq/inhibit fixes, still-mode preselect and Fn/C1-C2 switching, `lineage_recycle.c` retired-slot reclamation, native proxy connect/disconnect hooks, red-frame prompt and `6.20` trimmed runtime | [`src/ap/ack.h`](../../native/uncropped-4k60-ff/src/ap/ack.h) / [`src/ap/r359_ap_ack.c`](../../native/uncropped-4k60-ff/src/ap/r359_ap_ack.c) / [`src/ap/ap_ack.S`](../../native/uncropped-4k60-ff/src/ap/ap_ack.S) + [`lineage_recycle.c`](../../native/open-gate/src/ap/lineage_recycle.c) + [`reference-layout.json`](../../native/uncropped-4k60-ff/reference-layout.json) |
| `libmpr.so` | `nflasha15:/lib/libmpr.so` | 4 codec parameter check points (`H17..H20`) allow all **10 groups** of AVC/HEVC 60P/50P modes (including AVC `140M/50M`), `H21` MR `entries[16]` FIFO slot reclamation, keeping R353 `-95` non-interrupting NOP | [`src/mpr/mpr_r357.S`](../../native/uncropped-4k60-ff/src/mpr/mpr_r357.S) / [`og_mpr_branch.S`](../../native/open-gate/og_mpr_branch.S) + [`build_ff_mpr.py`](../../native/uncropped-4k60-ff/build_ff_mpr.py) |
| `libInfraAvbbc.so` | `nflasha15:/lib/libInfraAvbbc.so` | R333 private ACK dispatcher, binding `codex_mpr_3504_record_v1_1416` via lazy `dlsym` to pass full-frame 60P/50P identity | [`src/infra/ack.h`](../../native/uncropped-4k60-ff/src/infra/ack.h) / [`src/infra/infra_ack.c`](../../native/uncropped-4k60-ff/src/infra/infra_ack.c) / [`src/infra/infra_ack.S`](../../native/uncropped-4k60-ff/src/infra/infra_ack.S) |
| `cpapp-b.bin` | `nflasha8:/cpapp-b.bin` | Unified `0x5002` (`3504×2336`) full-frame SGC lock for standby/recording, proportional `3824×2152` `IMYCO1` preview (removing stretch/shift when starting recording), native CP `SRC2` 1080p/720p proxy (moving the RW pool away from N1WO to remove HEVC proxy deadlock), `og_cp_ddx.c` `0x5002` bad-pixel correction, 3520/3504 STP tables, dual-core `SRC1` + `0xA329EE` DMM lock holding, Active EIS `UPM` alignment | [`src/cp/r356_cp_delivery.c`](../../native/uncropped-4k60-ff/src/cp/r356_cp_delivery.c) / [`src/cp/r353_cp_delivery.S`](../../native/uncropped-4k60-ff/src/cp/r353_cp_delivery.S) / [`og_cp_branch.c`](../../native/open-gate/og_cp_branch.c) / [`og_cp_ddx.c`](../../native/open-gate/og_cp_ddx.c) and others |
| `av-cam.bin` | `nflasha3:/av-cam.bin` | R344 LIRO RTOS CPU lock + **`av_identity_r344_slowshutter.c` slow-shutter (`1/30 s`) slot-stealing and DMM `0x2d9` leak fix** + 4 pure-branch `FF Proxy SRC0` hooks | [`src/av/av_identity.c`](../../native/uncropped-4k60-ff/src/av/av_identity.c) / [`src/av/av_identity_r344_slowshutter.c`](../../native/uncropped-4k60-ff/src/av/av_identity_r344_slowshutter.c) / [`src/av/av_identity.S`](../../native/uncropped-4k60-ff/src/av/av_identity.S) + [`og_av_branch.S`](../../native/open-gate/og_av_branch.S) |
| 34 `_f` language banks | `nflasha15:/share/app/string_*_f.uxc` | Add `0x021C6E00` (`XAVC S 4K 60/50P FF`) and `0x021C6E01` (`XAVC HS 4K 60/50P FF`) | [`build_ff_menu_uxc.py`](../../native/uncropped-4k60-ff/build_ff_menu_uxc.py) |

---

## 2. Core CP (`cpapp-b.bin`) Video Pipeline Changes

1. **Eliminate occasional 2:1 LCD horizontal stretch (R349 / R356)**:
   - The stock static `0x5002` SGC table (`0x00C01A48`) is half-width `1754×2336` (2:1 pixel ratio), while the video full-frame `0x5002` SGC table (`0x001113B4`) is full-width `3504×2336` (1:1 square pixels).
   - Add `is_ff_movie_cp(active)` in `r349_sgc_5002` (`0x255A74`) and `is_5002_movie_context` (`0xA3052E/42/66`) (test: `*(u32*)0x00116AE0 != 0 && (is_movie_bank(active) || *(u32*)(0x011CF8B8 + 0x11A4) == 3)`), placed after the static `0x5002` isolation check, so that entering FF `0x5002` from any mode locks `0x001113B4` (`3504×2336`), with static photo `0x5002` 100% isolated.
2. **Dual-core `SRC1` scaling and DMM delayed-release lock (R339–R348)**:
   - Full-frame `3504×1971` is scaled in real time by dual-core `SRC1` to `3840×2160` (10-bit 4:2:2). Hook `0xA329EE` to hold the input+output DMM buffers, and fix `r320_pump` exhausting 12 slots when the downstream Imola does not return buffers (`ID_HELD`); add matching `3520/3504` STP tables and Active EIS `UPM` parameters (`0xA24E68` / `0x457C9C`, field of view aligned to `5946×3344`).
3. **Eliminate the bright line at the LCD right edge during recording and horizontal stretch/shift when recording starts (R350 + `6.10` proportional `3824×2152` preview)**:
   - In `r323_prepare_open_gate` (`0xA20582`) and `og_hot_r350_imyco1_tail` (`0x10E87C`), for `channel == 1` (`IMYCO1`) keep the `aligned_w × h = 3840×2160` step unchanged and adjust the display crop window from `3824×2160` to a strict 16:9 proportional **`3824×2152`** (matching the unified `0x5002` runtime for standby and recording, and fixing `4K FF` LV `LR` `0x004302A3`), keeping the 16 px right border to prevent the VFY bright line while completely removing the slight horizontal stretch and view shift at the moment the record button is pressed; the main encoding channel `IMYCO0` keeps the full `3840×2160` with zero change.
4. **Native CP `SRC2` real proxy, RW pool away from N1WO, `0x5002` DDX bad-pixel correction and retired-slot anti-degradation (`6.05–6.19`)**:
   - Enable native `SRC2` 1080p/720p proxy hardware scaling on the CP side through `0x110B8C` / `0x113AEE` / `0x44B7C0`, and move the whole OpenGate/CP RW shadow pool to `0x00117100..0x001178BC` (completely away from the R356 N1WO slot area) to remove the HEVC proxy-on deadlock;
   - Add [`og_cp_ddx.c`](../../native/open-gate/og_cp_ddx.c) (Bank-3-gated `0x7D9EA6`/`0x7DDA94`/`0x7DA8B2`) to phase-preservingly map the local `idx0` bad-pixel table into the `0x5002` video stream using 2×2 Bayer;
   - Complete the non-CMD4000 / repeated-submission keepalive hooks (`0x11231C..0x11A78C`) and R356 HEAD CRC (`0x110018`), working with AP [`lineage_recycle.c`](../../native/open-gate/src/ap/lineage_recycle.c) and MPR `H21` automatic retired-slot reclamation to eliminate `0x5002` degrading back to `0x0B20` after 16 consecutive mode/record-start-stop cycles.

---

## 3. AVCAM (`av-cam.bin`) Encoding and Real Proxy Changes

1. **R344 native LIRO RTOS CPU lock and slow-shutter leak fix ([`av_identity_r344_slowshutter.c`](../../native/uncropped-4k60-ff/src/av/av_identity_r344_slowshutter.c))**:
   - Through `*(0xFFFFFFC001000020)`, call the Sony LIRO kernel primitives `sns_ctx (+0x2D8)`, `sns_loc (+0x2E0)`, `loc_cpu (+0x2B8)`, `unl_cpu (+0x2C0)` to wrap the frame mapping lock, eliminating deadlock when low-priority `TSKVIDENC` holds the lock while high-priority `IMLENCSTAT`/`VDT` preempts on the same core;
   - Add `av_identity_r344_slowshutter.c` to precisely fix identity-table slot stealing and DMM `0x2d9` buffer leaks in slow-shutter 60P repeated-frame cases such as `SS = 1/30 s`.
2. **7.00 real proxy recording `FF Proxy SRC0` (4 pure-branch hooks at [`og_av_branch.S`](../../native/open-gate/og_av_branch.S) Hooks 6–9)**:
   - Stock rejects mounting the `SRC0` scaler on `IMYCO1 = 3824×2160` (because `3824 % 32 != 0` and the 720p width `1274` computed from `3824` fails `SRC0 % 4 == 0`), and the output defaults to reusing `0x488` (13.27 MB), which causes pool contention deadlock with `RDIMG`.
   - 4 precise stateless hooks close the loop:
     - **`0x1DE350` (`og_av_ff_proxy_can_resize`)**: returns allowed only when the input is `3824×2160`, the output is `1280×720` or `1920×1080`, and `fps <= 60`;
     - **`0x1C66A0` (`og_av_ff_proxy_rc_size`)**: treats the input width as `3840` for aspect-ratio calculation, producing exact 4-pixel-aligned `1280×720` / `1920×1080`;
     - **`0x1C69CC` (`og_av_ff_proxy_rc_alloc`) and `0x1C75FC` (`og_av_ff_proxy_rc_comp`)**: when the `0x488` input is scaled to `<= 1920×1080`, reallocate the output buffer pool to the separate stock-unused `0x487` (3.31 MB × 8 buffer pool), with zero `DmmCfg.bin` change and zero contention with the main stream `0x488`.

---

## 4. MPR (`libmpr.so`) and AP (`appFw.so`) Modification Locations

### 1. `libmpr.so` ([`src/mpr/mpr_r357.S`](../../native/uncropped-4k60-ff/src/mpr/mpr_r357.S) / [`og_mpr_branch.S`](../../native/open-gate/og_mpr_branch.S))
Extend 4 check points: `mg_apply (0x514730)`, `r310_mg_observe (0x56984C)`, `info_4912 (0x4912A0)`, `info_6011 (0x601150)`, allowing all **10 groups** of AVC (`VideoParamComb 0/2`, including the new `140M 4:2:2 10bit`, `50M 4:2:2 10bit`, `50M 4:2:0 8bit`) and HEVC (`VideoParamComb 5/7`) modes at NTSC `fps=(7,5)` and PAL `fps=(5,4)`, and overlay `H21` (`0x5110D8`) on the unified mainline to implement MR `entries[16]` FIFO retired-slot reclamation.

### 2. `appFw.so` ([`src/ap/r359_ap_ack.c`](../../native/uncropped-4k60-ff/src/ap/r359_ap_ack.c) + [`src/ap/ap_ack.S`](../../native/uncropped-4k60-ff/src/ap/ap_ack.S))
- **Dual-codec menu and PRM separation**: `0x1606` (`XAVC S 4K 60/50P FF`, `file=7`, frame rate `0x530`, bitrate `0x53A`) and `0x1607` (`XAVC HS 4K 60/50P FF`, `file=6`, frame rate `0x52F`, bitrate `0x537`) are registered at the top of `MID 34` and written into 4 menu trees.
- **Zero-crop flicker (R354 / R356)**: hook `0x35EE7C8` (batch-sync forced encoding `apsc = 0/FF`) and `0x35A19F4` (`set_setting_load` override for album exit `mode1=0x00` and MR dial switch `mode1=0x04`, sending a pre/post paired `CMD 0x40A2/0x40A3 (FF)` 47 ms before `IMYCO0-BBYCI0` takes effect).
- **Direct switching and lock-free race protection (R358 / R359 / 7.00 / 7.02)**:
  - `0x930A5B4` → `r358_movie_submit_private()`: when switching directly between `S-FF ↔ HS-FF`, synchronously call `native_movie_revoke()` to clear `rec_dirty / op.param_dirty`, then immediately submit the target codec;
  - `r359_switch_guard_active()`: 100% lock-free (strictly do not call reentrant lock-taking `native_prop_pending`), preventing an old frame rate from triggering `r326_flush` mistaken withdrawal during a codec switch;
  - `now()` is called through `bl dlsym@plt (0x17166A0)`, eliminating the `RTLD_LAZY` SIGSEGV from dereferencing `.plt[0]` on cold start when `appFw.so` has no `DT_BIND_NOW`;
  - `r357_snapshot_frame_get()` / `r357_snapshot_rec60_get()` read stock `0x530/0x53A` fixed when `op->param_dirty == 0` (`nu->before` stage), fixing the problem where `HS-FF → S-FF` after using OpenGate triggers `NR_BEFORE_MISMATCH (2)` and falls back to normal cropped 4K;
  - `r359_prepare_og_exit()` + `0x930A604` set to `NOP` (`1F2003D5`), supporting FF entered from the tick thread to atomically return to OpenGate or any stock mode through the UI thread and clear the persisted `intent`.
- **Extended bitrates, Fn/C1-C2 shortcuts, still-mode preselect and icon fix (`6.03–6.20`)**: when integrated with the unified mainline ([`native/open-gate/src/ap/`](../../native/open-gate/README.md)):
  - Add `r359_target_rec60` cross-mode bitrate memory, 4K FF H.264 `140M/50M` recording-setting mapping, HDMI/Seq assertion fixes (`0x3183068`/`0x3183384`/`0x3489F28`/`0x348A4E4`) and inhibit solver INT_MIN crash fix (`0x24D1688`/`0x24D1D38`/`0x24D1E48`);
  - Fix Fn / C1-C2 custom shortcuts (`0x1BA5B94` / `0x1F064BC`) and My Menu switching, and the `5638` list icon `0x0200142A → 0x02002A74` (shows the correct `XAVC S 4K`), and open preselect of all 8 custom video formats in still mode;
  - Lock 60p/50p through `.rela.dyn` hooks for `0x52F` (`0x5973F28`) and `0x530` (`0x596FEB8`); `MR1 / MR2 / MR3` independently record `FF S4K / FF HS4K` slots; `0x35D9220`/`0x364B1B4`/`0x364B298` synchronize the native CP `SRC2` proxy lifecycle and work with `lineage_recycle.c` to reclaim retired slots.
- **Real proxy pass-through and red frame**: 7.00 removes all 34 proxy-blocking hooks from early R355/R356, letting FF pass the real `PRM 0x5A7` to deliver dual-stream `ENC_PROXY`; hook LCD/EVF `update_rec_frame` to temporarily set `PRM[0x643] = 0` while FF is active to show the stock red recording frame.

---

## 5. AI-Assisted Reproduction Steps and Baseline Boundaries

This repository publishes the top-level core source for all 5 binary members, the language banks, the standalone `libmpr.so` build script and [`reference-layout.json`](../../native/uncropped-4k60-ff/reference-layout.json), with no Sony original binaries:

1. **Zero-dependency build directly against official `6.02`**:
   - **34 `_f` language banks**: use [`build_ff_menu_uxc.py`](../../native/uncropped-4k60-ff/build_ff_menu_uxc.py) to write `0x021C6E00` (`XAVC S 4K 60/50P FF`) and `0x021C6E01` (`XAVC HS 4K 60/50P FF`) directly into official `6.02` `share/app/string_*_f.uxc`; natively compatible with `flags=8` and `flags=15`.
   - **7.00 real proxy `FF Proxy SRC0` hooks**: use [`../open-gate/build_og_cp_avcam.py`](../../native/open-gate/build_og_cp_avcam.py) to write Hooks 6–9 from [`og_av_branch.S`](../../native/open-gate/og_av_branch.S) into the pure zero-hole `0xCE8000..0xCF4000` of `av-cam.bin`.
2. **Incremental modules layered on the `0x5002` full-frame baseline layout** (verify baseline prerequisites before AI-assisted porting):
   - **`libmpr.so` ([`build_ff_mpr.py`](../../native/uncropped-4k60-ff/build_ff_mpr.py))**: requires the input `libmpr.so` to already have the `PHDR[15]/[16]` extension segments and `codex_mpr_3504_record_v1_1416` entry (`R326` baseline layout); on that basis it automatically compiles and injects the 4 dual-codec checks from `mpr_r357.S` and 2 `-95` NOPs.
   - **`libInfraAvbbc.so` (`src/infra/`)**: hook `0x1B1784` (stock continuation point `0x201788`) and communicate with MPR via `GLOB_DAT` lazy-loaded `dlsym("codex_mpr_3504_record_v1_1416")`.
   - **`cpapp-b.bin` (`src/cp/`)**: `r356_cp_delivery.c`, `r353_irq.c`, `r353_owner.c`, `r353_identity.c` and `r355_upm_patch.S` depend on the underlying `0x5002` full-frame SGC table (`0x001113B4`), `3520/3504` STP tables and dual-core `SRC1` routing layout; after compiling and linking, update the 3 CP CRC32 values (`0xBA5A14` / `0x11AFDC` / `0xBA5A10`) per `reference-layout.json`.
   - **`av-cam.bin` (`src/av/`)**: first extract the 3 segments of stock function instructions listed in `reference-layout.json` from the local official `av-cam.bin` to generate `free23_native.S` (`0x2713CC..0x2714D8`, `0x2710EC..0x2711B4`, `0x90E38..0x910BC`), then compile `av_identity.c` / `av_identity.S` / `av_identity_base.S` and inject into the `0xCD8000..0xCE8000` RX hole and `0xD00000..0xD20000` BSS.
   - **`appFw.so` (`src/ap/`)**: connect `r359_ap_ack.c` and `ap_ack.S` to an `appFw.so` that already has the `MID 34` 4-menu-tree registration (`0x1606` / `0x1607`) and the `R350–R357` AP extension segment, and verify `0x930A604` is `NOP` (`1F2003D5`) and `now()` goes through `dlsym@plt (0x17166A0)`.
3. **Validation and packaging**: after each change, combine offline instruction-level emulation (covering `dlsym@plt` cold start, S-FF↔HS-FF switching, OG↔FF switching, the R344 preemption lock and the 7.00 `0x487` proxy pool), then package through [custom update signing](../01-custom-signing/README.md) and run full-frame verification.
