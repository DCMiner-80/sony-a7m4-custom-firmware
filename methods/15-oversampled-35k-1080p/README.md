# Method 15: 3.5K Oversampled Full-Frame 1080P Video (`XAVC S 3.5K HD` & `XAVC HS 3.5K HD`, 24–60P)

[Unified four-core implementation details](../11-open-gate/IMPLEMENTATION.md#6-ai-assisted-reproduction-steps) · [Native source](../../native/open-gate/README.md) · [Back to modification methods](../../README.md#2-modification-methods)

Stock Sony ILCE-7M4 (A7 IV) `XAVC S HD` (1080P) uses only a lower-resolution readout in full-frame mode and offers only H.264; it does not provide `XAVC HS HD` (H.265 10-bit 1080P). This method reuses the four-core pure firmware-branch pipeline shared with [OpenGate 3:2](../11-open-gate/README.md) / [Uncropped 4K 60P/50P](../12-uncropped-4k60-ff/README.md), oversamples the full-frame high-speed sensor readout mode **`0x5002` (`3504 × 2336` full-frame readout → `3504 × 1972` 16:9 active area)** to standard **`1920 × 1080` (16:9)**, and adds two full-frame oversampled 1080P formats to the stock File Format menu (`MID 34`):

| Menu entry | Output resolution (16:9) | Sensor readout and oversampling | TV system and frame rate | Codec and bit depth | Proxy recording & album playback |
|---|---|---|---|---|---|
| `XAVC S 3.5K HD` (alias `5645`) | `1920 × 1080` | `0x5002` full-frame `3504×1972 → 1920×1080` oversampling | NTSC `60/30/24p` & PAL `50/25p` (100/120p hidden/clamped) | H.264 (8-bit 4:2:0 / 10-bit 4:2:2) | **Proxy recording supported**; native in-camera playback |
| `XAVC HS 3.5K HD` (alias `5646`) | `1920 × 1080` | `0x5002` full-frame `3504×1972 → 1920×1080` oversampling | NTSC `60/30/24p` & PAL `50/25p` (100/120p hidden/clamped) | **H.265 10-bit** (4:2:0 `comb=6` / **4:2:2 `comb=8`**) | **Proxy recording supported**; in-camera playback supported plus dedicated **`XAVC HS HD`** badge |

---

## Complete video stream processing flow

```mermaid
flowchart TD
    subgraph CTRL["Control plane: menu, real-time H.265 rewrite and independent MR slots"]
        U["User selects MID 34 menu item\n5645: XAVC S 3.5K HD (H.264)\n5646: XAVC HS 3.5K HD (H.265 10-bit)"] --> AP["AP appFw.so\n100/120p menu hidden and auto-clamped to 50/60p (PRM 0x531)\nFull-frame parking on XAVC S-I HD (140) + PRM 0x533 frame-rate alignment\nmode 6 SetMovieParam main-stream rewrite comb 1->6 / 3->8 (proxy stream protected unchanged)\nIndependent MR1/2/3 persistence + true S&Q/Timelapse disabling + red-frame caution"]
        AP -->|"0x4F01/0x4F02"| MPR_CTRL["libmpr.so (mode = 5 / 6)"]
        AP -->|"CMD 0x4000 'OGCP'"| CP_CTRL["CPAPP-B.BIN (mode = 5 / 6)"]
    end

    subgraph DATA["Data plane: full-frame 3.5K oversampled 1080P pipeline"]
        SEN["1. Full-frame sensor 0x5002 readout (3504x2336)\nNTSC 24p uses dedicated H=375, V=4004 (<4096 to prevent shutter dark band)\nIRQ-save spinlock drec shadow cache"] --> CP_ISP["2. CP 1-Stripe ISP oversampling pipeline\nLock full-frame movie SGC (0x001113B4) + retain 16:9 crop (3504x1972)\nBypass R356 4K rewrite -> 1-Stripe hardware oversampling output 1920x1080"]
        CP_ISP --> ENC["3. Imola hardware encoder\nEncode H.264 or H.265 10-bit 1080P (+ optional proxy stream)"]
        ENC --> MPR["4. libmpr.so (M1..M8 + H13..H16)\nComplete the 8 masks and resolution for comb=8 (HEVC FHD 4:2:2 10-bit)\nWrite MPF PQL 0x2C/0x2E and standard HEVC_1920_1080_* NRT XML"]
        MPR --> SD["5. Write standard 1080P MP4 + XML to SD card"]
    end

    subgraph PB["In-camera album playback and dedicated badge"]
        SD --> AP_PB["appFw.so + image_01_{23,32}_IPSX.uxc\nport_convert_codec_type_str recognizes the 4 HEVC_1920_1080_* entries\nsidb playback permission returns 5 (smooth playback)\nUI badge returns 6 -> in-place composite LDEC 'XAVC HS HD' icon (0x020024DC)"]
    end

    CP_CTRL -.-> CP_ISP
    MPR_CTRL -.-> MPR
```

---

## Key technical points

1. **Unlock the complete native `XAVC HS HD` (H.265 10-bit 4:2:2 `comb=8`) chain**:
   - Although stock `libmpr.so` defines FHD HEVC 4:2:2 10-bit in `g_videoParamComb[8]`, 8 bitmask getters in `0xD20D4..0xD291C` omit bit 8 (`0x0100`), so direct recording triggers a `chromaFormat=0xFE` watchdog reboot;
   - `build_og_mpr.py` fully enables H.265 1080P 4:2:0 and 4:2:2 10-bit recording and NRT XML output through 8 mask patches in `M1..M8` plus `H13..H16` (resolution, MPF PQL `0x2C/0x2E` and `HEVC_1920_1080_M10P/M42210P@L4/L41` enum/string mapping);
   - `appFw.so`'s `port_mpr_set_movie_param_1/2` rewrites the main stream to `comb 6/8` only in a stack copy and strictly protects the proxy stream parameters at `+0x1A6/+0x1A8/+0x1AC`, so **both `3.5K S HD` and `3.5K HS HD` can enable proxy recording normally**.
2. **Native-style `XAVC HS HD` album playback badge (zero-growth in-place LDEC composition)**:
   - By fully reverse-engineering Sony's `/dev/ldec` 4096-byte block LZ77 RGBA4444 format, [`build_hs_hd_icon_uxc.py`](../../native/open-gate/build_hs_hd_icon_uxc.py) automatically composes a **`XAVC HS HD`** 96×32 icon with the stock font and shadow at pixel level from stock `0x020024DB` (`XAVC HS 4K`) and `0x020024C4` (`XAVC S HD`), and writes it in place into A7M4's unused `0x020024DC` slot (zero file growth).
   - `appFw.so` distinguishes the playback check (returns `5` to allow smooth playback) from the UI badge view (`0x3612B34`/`0x3613D74`/`0x3614FB4` return `6` to show the `XAVC HS HD` icon).
3. **Uncropped boot/slot-switch experience and 100/120p protection**:
   - When switching into `3.5K HD`, `100p` (PAL) and `120p` (NTSC) in `0x531` are automatically hidden and disabled, and existing `100/120p` settings are automatically clamped to `50/60p` (stock `XAVC S HD` keeps `100/120p` intact);
   - Both boot-time restore and manual switching park on full-frame `XAVC S-I HD (140)` and synchronously align the `PRM 0x533` frame rate, eliminating the APS-C secondary scaling and the 30p flash;
   - Adds the `size_class=5` (`0x011D0A5C`) routing fix for `3.5K HD`, ensuring the full chain runs stably on true `0x5002` 3.5K oversampling and natively benefits from the unified `0x5002` DDX bad-pixel correction (`og_cp_ddx.c`);
   - Shares with OpenGate independent `MR1 / MR2 / MR3` slot persistence, Photo-mode video-format pre-selection, Fn/C1-C2 shortcut switching, pre-first-frame pre-sync one-step recall, authoritative `exposure_mode` S&Q/Timelapse disabling, full-path bidirectional exclusion with APS-C / Super 35mm (`PRM 0x5aa`), and the `6.20` slim runtime.

---

## On-camera frame-rate and zero-drop test results (2026-12-09)

On an ILCE-7M4 with a `1/500 s` shutter, **180 Hz monitor four-track UFO motion tests** (180 Hz / 90 Hz / 45 Hz / 22.5 Hz) were recorded for both 3.5K oversampled 1080P 60P formats, followed by container PTS audit, per-frame sub-pixel horizontal displacement tracking and cumulative timing residual analysis:

| Test format | Resolution / codec | Nominal frame rate / total frames | 180 Hz strip advance per frame (screen refresh cells) | Independent measured frame rate (180 Hz clock) | Cumulative timing residual range (RMS) | Duplicate / dropped frames | Verdict |
|---|---|---|---|---|---|---|---|
| **`XAVC S 3.5K HD`** | `1920×1080` / H.264 10-bit 4:2:2 | `59.94p` / `360` frames | **All 359/359 are 3 cells** (`21.06 ± 0.13 px`) | **`59.94 fps`** (90 Hz track `59.944`) | `-0.30 ~ +0.68 ms` (`0.17 ms`) | **0 / 0** | Real `59.94p`, no dropped frames |
| **`XAVC HS 3.5K HD`** | `1920×1080` / HEVC 10-bit 4:2:2 | `59.94p` / `360` frames | **All 359/359 are 3 cells** (`21.06 ± 0.08 px`) | **`59.94 fps`** (90 Hz track `59.944`) | `-0.75 ~ +0.48 ms` (`0.19 ms`) | **0 / 0** | Real `59.94p`, no dropped frames |

- **Beat-frequency cross-check**: `180.00 Hz` and `59.9401 fps` have a theoretical beat of one screen refresh cycle every `333` frames; in the `XAVC HS 3.5K HD` 90 Hz track, two phase slips were measured at frames **9** and **344** (interval **335 frames**), and the audio/video duration difference was `0.000000 s`, confirming 100% true `59.94p` independent sensor exposure with zero dropped frames and zero duplicate frames.

---

## Build, usage and validation scope

- **Build method**: This method uses the same four-core pure firmware-branch source and CLI builders as OpenGate; see [unified four-core implementation details](../11-open-gate/IMPLEMENTATION.md#6-ai-assisted-reproduction-steps) and [`native/open-gate/README.md`](../../native/open-gate/README.md) for the complete steps.
- **Usage**: In Movie mode, open `MENU → Shooting → Image Quality → File Format` and select **`XAVC S 3.5K HD`** or **`XAVC HS 3.5K HD`** at the bottom of the list. In Recording Settings you can freely select 24/25/30/50/60p and bitrate, and enable proxy recording or store to `MR1/2/3` as needed.
- **Validation scope**:
  - Verified on camera (`7.10–6.09` slim mainline): true `0x5002` recording for `XAVC S / HS 3.5K HD` (RTMD `11.551 ms`, sharpness `+12.8%` over stock HD), unified `0x5002` DDX bad-pixel correction, smooth in-camera playback with the dedicated `XAVC HS HD` badge, zero-scaling full-frame boot, Photo-mode pre-selection, independent `MR1/2/3` storage/recall, APS-C/S35 exclusion, S&Q disable protection, and the 180 Hz UFO on-camera zero-drop test above;
  - `6.10` (offline verification): strictly bound the `*vq` rewrite in `rewrite_hevc_slot` to the corresponding `*comb`, and fixed the UXC count mask parsing (`h3 & 0x1FFF`) in `build_hs_hd_icon_uxc.py`.
