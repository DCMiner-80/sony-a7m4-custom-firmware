# Method 11: OpenGate (3:2 full-sensor video: 4K / 5.7K / 3.5K 60P, NTSC & PAL)

[Detailed modification locations and four-core architecture](IMPLEMENTATION.md) · [Native source](../../native/open-gate/README.md) · [Back to modification methods](../../README.md#2-modification-methods)

Adds **4 native 3:2 full-sensor OpenGate** recording formats directly to the stock movie "File Format" menu (`MID 34`) of the Sony ILCE-7M4 (A7 IV), making full use of the sensor's 3:2 vertical height. It needs no external runtime memory-injection script, supports independent saving and one-step direct recall in the movie-dial custom slots `MR1 / MR2 / MR3`, and coexists with bidirectional direct switching alongside stock 16:9 formats, [Uncropped Full-Frame 4K 60P/50P](../12-uncropped-4k60-ff/README.md) and [3.5K Oversampled Full-Frame 1080P](../15-oversampled-35k-1080p/README.md):

| Menu entry | Output resolution (3:2) | Sensor readout mode | TV system and frame rate | Codec and bit depth (per in-camera recording settings) | In-camera album playback |
|---|---|---|---|---|---|
| `XAVC S 4K 3:2 24/25P` | `3840 × 2560` | Full-frame `0x08C0` / `0x0880` | NTSC `24p` / PAL `25p` (locked in menu) | XAVC S (H.264, e.g. 100M/140M 4:2:2 10-bit) | Normal in-camera playback supported |
| `XAVC S 5.7K 3:2 24/25P` | `5760 × 3840` | Full-frame `0x08C0` / `0x0880` | NTSC `24p` / PAL `25p` (locked in menu) | XAVC S (H.264 / HEVC-compatible pipeline, M=1 `elst=0`) | Actively blocked in camera to prevent hangs; play and edit on a PC |
| `XAVC HS 3.5K OG` | `3456 × 2304` | Full-frame 2×2 Binning `0x5002` (`3504×2336`) | NTSC `60/30/24p` & PAL `50/25p` | XAVC HS (H.265 10-bit, 4:2:0 / 4:2:2) | **Normal in-camera playback supported** |
| `XAVC S 3.5K OG` | `3456 × 2304` | Full-frame 2×2 Binning `0x5002` (`3504×2336`) | NTSC `60/30/24p` & PAL `50/25p` | XAVC S (H.264 8-bit 4:2:0 / 10-bit 4:2:2) | **Normal in-camera playback supported** |

> `3.5K OG` uses `3456 × 2304` (strictly 3:2 with both width and height 128-px aligned, satisfying BIONZ XR `tcalc_isp` `yccomp=2` `unit=32` and 2-Stripe TDL/STP hardware checks; a clean 1.014× downscale from the sensor's `3504×2336`, with zero cropping, zero black borders and zero stretching).

---

## Video stream and cross-core control-flow diagram

OpenGate uses an **AP / MPR / CP / AVCAM four-core pure firmware-branch architecture** (zero `/dev/mem` or runtime memory patches, zero changes to stock ROM/RAM tables and CP `.data`). The control plane is atomically synchronized from AP to MPR and CP through native channels; AVCAM stays 100% stateless and dispatches automatically by frame size. The data plane flows through the sensor, CP ISP, DMM, AVCAM hardware encoder, MPR muxing and VDF preview chain:

```mermaid
flowchart TD
    subgraph CTRL["Control plane: four-core pure firmware-branch synchronization"]
        U["User selects MID 34 menu item (21 rows)
4K OG (5641) / 5.7K OG (5642)
3.5K HS OG (5643) / 3.5K S OG (5644)"] --> AP_MENU["AP appFw.so (6.20 slim runtime)
Independent MR1/2/3 slot persistence /setting/og_mr_slots.dat + photo-mode video format pre-selection
Proxy exclusion (PRM 0x5A7 + dedicated prompt 0x0204E89B) + real S&Q/Timelapse disable
50 Hz minimal tick_runtime.c + lineage_recycle.c slot reclamation
Legacy OG exit VDF SET_YUV_MUTE (0x014d) anti-yellow-flash mask"]
        AP_MENU -->|"In-process call 0x4F01/0x4F02 (~20 ns)"| MPR_CTRL["libmpr.so
og_mpr_state (0x650200)
mode = 0..6 (including 3.5K OG/HD)"]
        AP_MENU -->|"Pre-sync before first frame & CMD 0x4000 'OGCP' (<1 ms)
Atomic MPR rollback when CP fails"| CP_CTRL["CPAPP-B.BIN
og_cp_state (0x00117100)
STR wake auto-resync via GET_STATE"]
    end

    subgraph DATA["Data plane: complete OpenGate 3:2 video-stream processing path"]
        SEN["1. CMOS sensor full-frame 3:2 readout
4K/5.7K OG: PAL 0x0880 / NTSC 0x08C0 (S0..S10 shadow table)
3.5K OG: full-frame 0x5002 (3504x2336) + 24p dedicated H=375/V=4004
IRQ-save spinlock 3-slot one-time drec cache (0x117180)"]
        --> CP_SGC["2. CP / ISP geometry, clock and bad-pixel correction (DDX)
4K/5.7K: ROM delta materialized SGC (0x1141C0/0x114FC0) + 0x8000 BASE DDX
3.5K OG: Movie 0x5002 SGC (0x1113B4) + 2x2 Bayer phase-preserving DDX (og_cp_ddx.c)
0x449274 + 0x44E392 dual-point high-frequency protection against early downclocking"]
        CP_SGC --> CP_OUT["3. CP size-class 3 output, stripes and STP slot[15] registration
4K OG: 3840x2560 (2-stripe STP)
5.7K OG: split=3 + DmmCfg (0x43F/0x5F2) -> 5760x3840 (4-stripe STP)
3.5K OG: 3456x2304 (2-stripe TZ Calc + STP)"]

        CP_OUT -->|"Live-view branch"| DISP_AF["4a. Preview geometry and AF tracking-box correction
0x1E4B78 + 0x1E4DA0 unify LCD/EVF/HDMI to 3:2
0x5B08B2 shrinks tracking-box height exactly to 27/32 centered
Dynamically materialized og_lcdfill (0x117480) + red box PRM[0x643]=0"]
        DISP_AF --> LCD["LCD / EVF / HDMI 3:2 live preview"]

        CP_OUT -->|"Encoding main path"| AV_DISP["4b. AVCAM (av-cam.bin) stateless (W, H) dispatch
A3-clip & A0-unit (w23!=0 safe)
103 synthetic descriptors + 46 HEVC / 57 AVC profiles
DFS 4K encoder clock threshold lowered to 3456 (0xD80)"]
        AV_DISP --> IMOLA["5. Imola hardware video encoder
Real-time compression 3840x2560 / 5760x3840 / 3456x2304"]
        IMOLA --> MPR_MUX["6. libmpr.so pure-branch muxing (22 hooks H0..H21)
SetEncOpenParam / ClipInfo / MP4 stsd accept 3456 & 5760
5.7K forces elst=0 (M=1) and 1:1 PAR
H12 album-playback whitelist + H21 MR entries[16] FIFO reclamation"]
        MPR_MUX --> SD["7. Write standard 3:2 MP4 file to SD card"]
    end

    subgraph PB["Playback safety protection"]
        SD -->|"In-camera playback reads tkhd"| PB_GUARD["mpr::PbStart width/height gate
3.5K OG & 4K OG play directly and smoothly in camera
width > 4096 (5.7K) safely blocked to prevent deadlock"]
    end

    CP_CTRL -.->|"Gate switch (Movie only and not FF)"| CP_SGC
    MPR_CTRL -.->|"Gate switch"| MPR_MUX
```

---

## Key capabilities and critical fixes (aligned with the mainline `6.21` slim no-SSH layout)

1. **Four-core pure firmware branches, unified hardware bad-pixel correction (DDX) and cold-boot safety boundary**:
   - All `CPAPP-B.BIN` cold-boot gates reside in permanent `.rodata` cavities: Bank-1 (`0x00BA33E0..0x00BA35F0`), Bank-2 (`0x00BA6594..0x00BA66E8`) and Bank-3 (`0x00F31E40..0x00F32000`); hot code resides in the CRC-checked RX region (`0x0010A000..0x0010D000`); the RW shadow pool is relocated as a whole to `0x00117100..0x001178BC` (completely avoiding the R356 N1WO slot area). This strictly guarantees **0 bytes modified** in the ARM cold-reset stack (`0x00108000..0x0010A000`), CP `.data` (`0x00F32000..0x01046000`) and LUT runtime `XN=1` pages (`0x0011C000..0x0011E000`).
   - **Unified hardware bad-pixel correction (DDX, `og_cp_ddx.c`)**: Hooks `0x7D9EA6` / `0x7DDA94` / `0x7DA8B2`, establishes an `0x8000` BASE redirect for Legacy OG (`4K/5.7K 3:2`), and for `0x5002` video modes (`3.5K OG` / `4K FF` / `3.5K HD`) performs real-time 2×2 Bayer phase-preserving coordinate projection from the camera's own factory + user pixel-map bad-pixel table (`idx0`) (static photo `0x5002` is 100% isolated).
   - Strict mode isolation: when photo, S&Q, Timelapse or uncropped 4K 60P/50P FF is active, CP and MPR automatically fall back to the corresponding path.
2. **`3.5K OG` (`3456×2304` 24/25/30/50/60p H.264/H.265) hardware closed loop and complete bitrate coverage**:
   - **Eliminates the `-0.85 EV` dark band in the lower half of the frame at `24P` shutter ≥ `1/100 s` (`7.15`)**: Includes a dedicated 24-byte `og_5002_24p_b0_time` (**`H=375, V=4004 < 4096, dither=0`**, exact `47.952048 Hz / 2 = 23.976024 fps`) and a 52-byte `CP_DRIVE_RECORD` delta table, so the 12-bit `SHR` counter of IMX710 2×2 Binning never wraps across the full shutter range `1/24..1/8000 s`.
   - **Completes 3.5K OG 60p/50p bitrate profiles and cross-cadence stability**: AVCAM expands to **103 synthetic descriptors** (**46 HEVC / 57 AVC**), adding AVC 50M and HEVC 140M/50M profiles for 3.5K OG 60p/50p; an IRQ-save spinlock 3-slot one-time `drec` shadow cache (`0x00117180..0x00117190`) + `0xA1E49A`/`0xA1E51E`/`0x9FFCDE` eliminates cross-cadence tearing; the DFS 4K encoder clock threshold is lowered to `3456` (`0xD80`) to ensure full-frequency 60P encoding.
   - **2-Stripe / 4-Stripe STP dynamic registration (`7.13 / 7.21 / 7.27`)**: `og_cp_ensure_stp_slot15()` dynamically registers `3456×2304` (2-stripe), `3840×2560` (2-stripe) and `5760×3840` (4-stripe) into the free slot `[15]` of all 7 STP subtables in RAM, eliminating CP `STP_ERROR (-14)` / `HW_BUSY` / `BUFFER FULL` (CP `.data` remains unchanged at 0 bytes).
3. **EVF / HDMI 3:2 preview geometry and touch AF tracking-box fix (`7.16`)**:
   - `0x1E4B78` + `0x1E4DA0` uniformly map LCD, EVF and HDMI in all 3:2 OG modes to `picture = 1 (3:2)`, completely eliminating the EVF being squashed to 16:9;
   - `0x5B08B2` precisely shrinks the touch/subject tracking-box height under 3:2 OG to `27/32` and keeps it vertically centered, so all three outputs show a 1:1 square tracking box.
4. **Independent `MR1 / MR2 / MR3` slot storage, photo-mode pre-selection, Fn/C1-C2 shortcuts, dedicated proxy prompt and anti-yellow-flash (`7.18 ~ 6.19`)**:
   - Adds a 28-byte `'OMR1'` validated persistent file `/setting/og_mr_slots.dat`, independently recording the custom formats of the four slots: normal movie `M` and movie dial `MR1 / MR2 / MR3`. It strictly follows stock MR temporary-modification semantics (does not overwrite unsaved slots) and fully preserves the Legacy OG 24p/25p bitrate selection when switching across modes;
   - **Photo mode supports pre-selecting all 8 custom video file formats (same as stock)**: In photo mode, the `MID 34` menu can directly select any custom video format, and switching back to movie mode jumps directly to the selected format in one step; it also fixes Fn / C1-C2 custom shortcut (`scr7036_0009`) and My Menu (`MID 34`) switching paths;
   - **Dedicated proxy-recording prompt (`0x0204E89B`)**: After proxy recording is enabled, the 4 OpenGate formats are automatically grayed out; clicking them pops up the dedicated prompt 「代理录制开启后无法使用片门全开功能」 ("OpenGate functions cannot be used while proxy recording is enabled") through the stock `InhibitCautionMgr` hooks (`0x1922420` / `0x1C14F50`), and fixes odd-entry `h3` header encoding in `build_og_uxc.py` (`(((n + 1) // 2) << 13) | n`);
   - `port_cp_movie_format` (zero stack offset, compatible with the R310 164B extension) pre-syncs before the first frame; `lineage_recycle.c` + MPR `H21` automatically reclaim retired slots (eliminating degradation after 16 consecutive switches); 5 upper-layer record-start gates + `VDF SET_YUV_MUTE (0x014d)` hardware blackout mask + CP dual-point ClockControl protection completely eliminate stream-switch hangs and yellow-green screen flashes.
5. **Bidirectional exclusion, authoritative S&Q protection, APS-C/S35 disable and `6.20` slim runtime**:
   - **All 8 new custom video formats uniformly disable APS-C / Super 35mm shooting (`PRM 0x5aa`)**: Interception covers the main menu / My Menu / Fn, the 3 sub-options (On/Auto/Off), custom-key switching (`0x02598514`) and command settings (`0x025CA0C0`) across all paths, and when APS-C=On is manually enabled, all 8 custom formats are reversely grayed out; all stock video formats, still photos and S&Q/Timelapse are 100% unrestricted;
   - Identifies real S&Q and Timelapse from the authoritative lock-free parameter `exposure_mode (0x02909CC8)`, graying out and blocking submission of all custom formats across all paths; it also fixes gray-out after USB unplug / direct playback-to-menu entry (`system_mode == 4`) and deferred submission `AD_DEFERRED_COMPLETE` in non-live-view states;
   - **`6.20` extreme runtime slimming**: Removes the 16 KB ring event log and the `/tmp_wbshd` disk-write thread, replacing them with a 41-line diskless 50 Hz `tick_runtime.c` (depends only on `pthread_create` + `nanosleep`), removes 7 hot-path trace-only/spin hooks and enables `--gc-sections`, shrinking the AP custom section `RX` by `14.4%` (`51,796 → 44,344 B`) and custom `.bss` by `80.7%` (`20,768 → 4,016 B`).
6. **Deep fixes for critical `6.05 ~ 6.10` defects**:
   - **Root-cause fix for 5.7K OpenGate + S-Log3 / 3D-LUT stutter (`6.08` on-camera acceptance)**: Stock `DmmCfg.bin` `Pool 0x49` (only 6 buffers) triggers DMM `0xFFFF8026` exhaustion and dropped frames when 5.7K OG enables S-Log3 (`InputHdrMode=0x302` needs 7 concurrent frames); this adds an independent **`Pool 0xaa` (`parent=0x712`, `8 × 28.875 MB = 231 MB`)** and remaps `0x43F` to `0x8FF` (trimming 17 dead cell rows to keep exactly 42,976 B), fully restoring smooth live view and recording;
   - **Fixes for 4K / 5.7K OG switching to photo: top band, false-color flash and sleep-wake deadlock (`6.05 / 6.06` on-camera acceptance)**: Enables the `0x00D3458C` bits[10:8] `0x700` live-mode gate, guards the `0x449274` sleep branch and aligns STR wake-up, and delays photo-mode OGCP exit to `before_cp_format` after `0x1031`, completely eliminating the top 20% brightness band, mid-stream false-color flash and sleep-wake hang when switching from 4K/5.7K OG to photo;
   - **CP/AP robustness hardening (`6.10 / 6.12` offline emulation + on-camera verification)**: `og_cp.elf` is compiled uniformly with soft float (`-mcpu=cortex_a9-neon-vfp3 -mfloat-abi=soft`, zero VFP/NEON instructions) and 8-byte stack alignment is fixed for 12 `og_cp_gates.S` stubs; the deferred-exit flag is preserved during double `SET_MODE(0)`; `OG_SHADOW_5002_24P` always syncs the stock table; fixes `commit_deferred` phase reset, photo-state `OG_SWITCH_FAULT` automatic recovery, the `maybe_trigger_lcd_refresh` read barrier and the `og_record_save` file-write spinlock; **`6.12` adds `ap_infra_exec_wait (0x035ED6E0)` synchronous-call serialization hooks (`0x035ED798` / `0x035ED8E4` + `og_infra_sync_mtx`)**, fully eliminating the red-black-tree AB-BA preemption deadlock triggered by concurrent high-frequency dial switching and background `CMD 0x4000` while keeping the R310 `0x093091F8` stack-frame check unchanged.
7. **Deep defect fixes for `6.13 ~ 6.19` (on-camera verified)**:
   - **PAL `MR3 (4K OG 25p) <-> AUTO (Stock 4K 25p)` yellow-blue color-cast root fix (`6.18`)**: Hardware diagnosis showed that when the custom dial directly switches between same-size 4K 25p formats, CP takes the `30 ms` same-format fast path without rebuilding the sensor pipeline (while menu switching naturally passes through an HD park); this adds `og_fw_cp_hd_park(int ntsc)` (`CMD 0x4000 size=5`) and `ad_last_cp_size` tracking, and in `port_og_mr_cp_pre` / `port_og_mr_batch_pre`, before crossing the Legacy OG boundary to a non-HD format, actively executes one CP HD park; together with the bidirectional `VDF SET_YUV_MUTE` mask, the color cast is completely eliminated without polluting the CP VD ISR hot path;
   - **Photo direct-rec 4K/5.7K OG stop-record color cast and 4K FF hang fix (`6.05 / 6.09 / 6.10`)**: Adds `ad_mpr_entered` (cleared only at `on_exit_rec 0x1031`) to strictly delay CP exit after photo direct-rec stop until `before_cp_format`, and updates `av_identity_r344_slowshutter.c` to reclaim stale non-private slots/maps so a stop EOS does not trigger permanent `state.exhausted=1`;
   - **4K OG cold-boot occasional vertical stretch and independent XAVC S 4K frame-rate memory (`6.09`)**: After cold start / sleep pre-applies 3:2 OG, attaches a two-stage zero-flicker `VDF 0x014b` refresh (`+150 ms` / `+600 ms`) to ensure the LCD is strictly 3:2; adds `ad_s4k_fps_slots[3]` to isolate stock XAVC S 4K and `3.5K OG` frame rates, preventing 24/25p lock leakage;
   - **Cold-boot / sleep-wake zero-idle-IPC hardening (`6.19`)**: Removes the blind 0.5 s timed `CMD 0x4000` polling of the AP color-calibration bridge, replaces it with event-driven `ap_dcal_on_power_on` + `ap_dcal_on_cp_ready` placed behind the `ad_mr_loading` guard, completely eliminating occasional cold-boot live-view hangs, and cleans up early experimental redundant CP hooks.
8. **`6.20 ~ 6.21` bitrate isolation, exit preview, card `M1–M4` slots and burst/Auto Review fixes**:
   - **Independent carrier bitrate slots (`6.20`)**: Adds `ad_s4k_qual_slots` / `ad_shd_qual_slots` to independently remember the bitrate of each OpenGate and stock format, eliminating the problem that changing the bitrate of any one OG mode affects other OG modes;
   - **Fix for residual 3:2 live-view after `4K OG / 5.7K OG` switches back to non-OG (`6.20`)**: When the menu switches from 4K/5.7K OG back to a stock 16:9 format, actively refreshes the VDF layout, restoring 16:9 live view immediately without entering and exiting the album;
   - **Card `M1–M4` custom-slot save and recall support (`6.20`)**: Hooks `0x26ae568` (`port_og_save_expand_mr`) and extends `/setting/og_mr_slots.dat` to cover card slots `M1–M4`; the new 3.5K/4K/5.7K OG and 5.8K formats can all be saved and recalled independently and no longer fall back to XAVC S 4K;
   - **`3.5K OG (S/HS)` and `3.5K HS HD 4:2:2` photo-mode / cross-format in-camera playback fix (`6.26 / 6.01`)**: The original `libmpr.so` hooks `H8/H9/H10` (`0x225728` / `0x225b64` / `0x225ba8`, located in `fn 0x2256fc`) mapped width/height only when `og_mpr_state.mode ∈ {3, 4}` (and `H9` `mode == 6`), causing playback parsing (`IntegPlayGetRecordInfoFromMp4 0x228d4c` / `GetRecordInfoFromMp4 0x228fa8` → `0x2256fc`) to fail in photo mode (`mode == 0`) or non-3.5K video modes; now `3456` / `3504` (and `1920` in `H9`) are mapped to `3840` unconditionally (`5760` remains gated by `mode == 2`), so playback is smooth in photo mode and in any video mode;
   - **Custom sound STR reclamation / cold-boot acceleration and Auto Review burst hang fix (`6.20 / 6.21`)**: See [Method 06: Custom shutter and focus sounds](../06-custom-sounds/README.md#shutter-sound-during-high-speed-bursts).

---

## On-camera frame rate and zero-frame-drop test results (2026-12-09)

On ILCE-7M4 hardware, using a `1/500 s` shutter to film a **180 Hz monitor four-track UFO motion test** (180 Hz / 90 Hz / 45 Hz / 22.5 Hz), the 4 OpenGate formats were checked for container PTS/Duration audit, per-frame sub-pixel horizontal displacement tracking, inter-frame pixel difference detection and cumulative time residual analysis:

| Test format | Resolution / codec | Nominal frame rate / total frames | 180 Hz strip advance per frame (screen refresh steps) | Independent measured frame rate (180 Hz clock) | Cumulative time residual range (RMS) | Duplicate / dropped frames | Conclusion |
|---|---|---|---|---|---|---|---|
| **`XAVC S 4K 3:2 24/25P`** | `3840×2560` / H.264 10-bit 4:2:2 | `23.976p` / `156` frames | Strict alternation of **7 steps (77 times) / 8 steps (78 times)** | **`23.99 fps`** (`23.990`) | `-4.20 ~ +5.07 ms` (`2.70 ms`) | **0 / 0** | True `23.976p`, no dropped frames |
| **`XAVC S 5.7K 3:2 24/25P`** | `5760×3840` / H.264 10-bit 4:2:2 | `23.976p` / `180` frames | Strict alternation of **7 steps (87 times) / 8 steps (92 times)** | **`23.96 fps`** (`23.955`) | `-6.30 ~ +5.72 ms` (`2.68 ms`) | **0 / 0** | True `23.976p`, no dropped frames |
| **`XAVC S 3.5K OG`** | `3456×2304` / H.264 10-bit 4:2:2 | `59.94p` / `420` frames | **All 419/419 times exactly 3 steps** (`37.95 ± 0.09 px`) | **`59.95 fps`** (90 Hz track `59.952`) | `-0.74 ~ +0.56 ms` (`0.27 ms`) | **0 / 0** | True `59.94p`, no dropped frames |
| **`XAVC HS 3.5K OG`** | `3456×2304` / HEVC 10-bit 4:2:2 | `59.94p` / `420` frames | **All 419/419 times exactly 3 steps** (`37.95 ± 0.06 px`) | **`60.05 fps`** (22.5 Hz track `60.048`) | `-0.75 ~ +0.72 ms` (`0.35 ms`) | **0 / 0** | True `59.94p`, no dropped frames |

- **Beat-frequency cross-check**:
  - For `23.976p`, the theoretical advance per frame is `180 / 23.9760 = 7.5075` steps, with a half-step phase flip every `66.6` frames; both `4K OG` and `5.7K OG` measured phase-flip intervals of **`66–67` frames**, and the residual RMS `2.68–2.70 ms` matches the theoretical jitter of 180 Hz discrete-screen `7.5`-step quantization (`±2.78 ms`).
  - For `3.5K OG` 60P (H.264 & H.265), all `838` frame transitions were exactly `3` steps (no `0`-step duplicate frames, no `6`-step skipped frames), and the screen refresh line drifted smoothly at the exact `59.94 fps` beat frequency, with an audio/video duration difference of `0.000000 s`.

---

## Usage

1. Enter Movie mode and confirm that **Proxy Recording** is **Off**.
2. Open `MENU → Shooting → Image Quality → File Format` and select at the bottom of the list:
   - **`XAVC S 4K 3:2 24/25P`** (`3840×2560`)
   - **`XAVC S 5.7K 3:2 24/25P`** (`5760×3840`)
   - **`XAVC HS 3.5K OG`** (`3456×2304`, H.265 10-bit, 24/25/30/50/60p selectable)
   - **`XAVC S 3.5K OG`** (`3456×2304`, H.264, 24/25/30/50/60p selectable)
3. To store an OpenGate format in movie-dial custom slot `1 / 2 / 3`, simply use the stock "Shooting Set Memory" function to save and switch it independently.
4. After recording, `3.5K OG` and `4K OG` can be played back directly in the in-camera album; for `5.7K OG`, remove the memory card and play it on a PC or import it into editing software.

---

## Validation scope and known limitations

- **On-camera verification record**:
  - `7.13 / 7.15 / 7.17`: `3.5K OG` (H.264 & H.265, `3456×2304` 24/30/60p) has been verified on hardware with zero stream errors and no dark band at `1/125 s` shutter, and passed 22/22 cross-format stream switches + 53 consecutive rapid record/stop cycles with zero `STP_ERROR` / zero `FACE TIMEOUT` stress tests.
  - `7.26 / 7.27 / 7.28`: Verified on hardware: `5.7K OG` 25 s 600 frames with zero `STP_ERROR`, `MR1/2/3` independent storage and one-step direct recall without yellow flash, S&Q disabling all custom formats, and the above 4 OpenGate formats' 180 Hz UFO shoot with zero dropped / zero duplicate frames.
  - `6.03–6.09`: Verified on hardware: unified hardware bad-pixel correction (DDX), 3.5K OG 60/50p extended bitrates, photo-mode video format pre-selection, Fn/C1-C2 shortcuts and My Menu switching, dedicated proxy-on prompt popup (`0x0204E89B`), APS-C/S35 bidirectional exclusion, retired-slot automatic reclamation, `6.05/6.06` switching to photo with no band and no false-color flash plus sleep-wake recovery, `6.08` 5.7K OG + S-Log3 / 3D-LUT `Pool 0xaa` 8-buffer smooth recording, and overall stability of the `6.09` slim release package.
  - `6.10–6.12` (on-camera high-stress acceptance): Soft-float compilation + 8-byte stack alignment, `OG_SWITCH_FAULT` photo recovery, `og_record_save` spinlock, `/log/lut` migration and the `6.12` `ap_infra_exec_wait (0x035ED6E0)` synchronous IPC serialization and CP `loc_mtx` / `PP=OFF` MLUT gating all passed offline dual-ASLR emulation and on-camera high-frequency rapid slot switching acceptance (17 slot switches in 4 seconds + 4 OpenGate stream switches + 13 recordings, 161/161 `cp_format` pairs, zero `ULOGIO` errors, all UIPC queues `A=0`).
  - `6.13–6.19` (on-camera acceptance): Verified on hardware: PAL `MR3 (4K OG 25p) <-> AUTO (Stock 4K 25p)` zero-color-cast switching via CP HD park, photo-mode direct recording of 4K/5.7K OG with normal stop recording, cold-boot 4K OG with zero vertical stretch, independent XAVC S 4K frame-rate memory, and `6.19` battery-pull cold boot / sleep wake with no hang.
- **Limitations**:
  - `5.7K 3:2` does not currently support in-camera album playback (safely blocked in camera);
  - None of the 4 OpenGate 3:2 modes supports enabling proxy recording at the same time (bidirectional exclusion with `PRM 0x5A7`);
  - Only targets the reviewed ILCE-7M4 `6.02` derived mainline layout and cannot be applied directly to unknown firmware versions.
