# Method 12: Uncropped Full-Frame 4K 60P / 50P (XAVC S & XAVC HS, with Real Proxy Recording)

[Detailed modification locations and full-chain implementation](IMPLEMENTATION.md) · [Native source](../../native/uncropped-4k60-ff/README.md) · [Back to modification methods](../../README.md#2-modification-methods)

Stock Sony ILCE-7M4 (A7 IV) firmware forces a **Super 35 / APS-C crop (about 1.5× field-of-view crop)** in 4K 60P / 50P mode. This method enables the sensor's full-frame high-speed readout mode **`0x5002` (`3504 × 2336` full-frame 1:1 square-pixel readout)**, scales it in real time through CP dual-core `SRC1` to standard `3840 × 2160` 4K resolution, and adds two independent full-frame 60P / 50P options at the top of the stock Movie File Format menu (`MID 34`), covering **NTSC 60P / PAL 50P**, **both H.264 and H.265 codecs**, **Active EIS enhanced-stabilization full-frame FOV alignment**, and **real dual-stream 720p / 1080p proxy recording**.

---

## Complete video stream processing flow (main stream + real proxy + live view)

This method connects five cooperating layers: **Sensor (`0x5002`) → CP (`CPAPP-B.BIN`) → AVCAM (`av-cam.bin`) → MPR (`libmpr.so` / `libInfraAvbbc.so`) → AP (`appFw.so`)**. After CP dual-core `SRC1`, the data stream splits into the **main encoded stream (`IMYCO0`)** and the **preview / real proxy stream (`IMYCO1`)**:

```mermaid
flowchart TD
    subgraph CTRL["Control plane: menu selection, zero-crop flash and transition protection"]
        MENU["User selects MID 34 menu item (including Photo-mode pre-selection and Fn/C1-C2)\n0x1606: XAVC S 4K 60/50P FF (H.264, XAVC S 4K icon)\n0x1607: XAVC HS 4K 60/50P FF (H.265)"] --> AP["AP appFw.so (R358 / R359 + 6.20 slim mainline)\nDirect S-FF <-> HS-FF switching & cross-mode bitrate memory\nlineage_recycle.c + MPR H21 slot auto-reclaim prevents degradation after 16 switches\nPass through real proxy lifecycle (0x35D9220 / 0x364B1B4 / 0x364B298)"]
    end

    subgraph CP_PIPE["CP / ISP pipeline (CPAPP-B.BIN, unified 0x5002)"]
        SEN["1. CMOS sensor full-frame 60/50fps readout\nStandby and recording both use 0x5002 (3504 x 2336, zero REC-start framing jump)\nog_cp_ddx.c 2x2 Bayer phase-preserving real-time bad-pixel correction"]
        --> SGC["2. SGC / STP / Active EIS geometry processing\nLock full-width movie SGC table 0x001113B4 (3504x2336)\nEliminate stock 0x00C01A48 2:1 LCD horizontal stretch\n3520/3504 STP table + Active EIS UPM (5946x3344) FOV alignment"]
        SGC --> L2["3. L2 image processing (TDL / DST / VFX)\nR347 bypasses false DCE detection in pure direct-link recording\nNative CP SRC2 1080p/720p proxy hardware scaling (0x110B8C/0x113AEE)"]
        L2 --> SRC1["4. Dual-core SRC1 real-time scaling (3504x1971 -> 3840x2160)\n0xA329EE DMM delayed-release lock protects input/output buffers\nSplit two hardware DMA outputs: IMYCO0 & IMYCO1"]
    end

    subgraph AV_PIPE["AVCAM encoding and proxy pipeline (av-cam.bin, LIRO RTOS)"]
        SRC1 -->|"Channel 0: IMYCO0 (full 3840x2160 10-bit 4:2:2)\nDMM pool 0x488"| LIRO["5a. R344 LIRO RTOS frame identity table + slow-shutter fix\nav_identity_r344_slowshutter.c eliminates 1/30s slot theft and DMM 0x2d9 leak"]
        LIRO --> ENC0["6a. Imola hardware encoder ch=0 (main stream)\nEncode XAVC S (H.264) or XAVC HS (H.265)\n4K 60P / 50P (10 bitrate/bit-depth profiles total)"]

        SRC1 -->|"Channel 1: IMYCO1 (proportional 3824x2152 / pitch 3840x2160)\n0x10E87C keeps strict 16:9 aspect, zero REC-start stretch offset"| VFY["5b. Live-view display (VFY 4x scaling)\nAP temporarily sets PRM[0x643]=0 to show the stock red recording frame"]
        VFY --> LCD["LCD / EVF 16:9 uncropped real-time preview"]

        SRC1 -->|"When proxy is ON (native CP SRC2 / AVCAM SRC0)"| SRC0["5c. Native CP SRC2 + AVCAM FF Proxy coordination\n1080p / 720p real dual-stream proxy, CP RW pool avoids N1WO\nEliminate HEVC proxy freeze and buffer contention"]
        SRC0 --> ENC1["6b. Imola hardware encoder ch=1 (real proxy stream)\nSimultaneously encode 720p / 1080p Proxy stream\nZero buffer contention with main pool 0x488"]
    end

    subgraph MUX["Muxing and storage (libInfraAvbbc.so -> libmpr.so)"]
        ENC0 --> MPR["7. libmpr.so (H17..H21 validation pass and slot reclamation)\n4 validation points pass all 10 AVC/HEVC 60P/50P profiles\nDual-stream EncOpen2 muxes main video and proxy video separately"]
        ENC1 --> MPR
        MPR --> SD["8. Write to SD card: full-frame 4K 60/50P MP4 + optional Proxy MP4"]
    end

    AP -.->|"Video parameters and anti-crop sync"| SGC
    AP -.->|"Dual-codec / dual-TV-system PRM configuration"| MPR
```

---

## Supported codec and bitrate profiles (NTSC 60P & PAL 50P, 10 profiles total)

| Menu entry | Codec | Bitrate / chroma & bit depth | `VideoParamComb` | Frame rate / recording PRM |
|---|---|---|---|---|
| `XAVC S 4K 60/50P FF` (`0x1606`) | H.264 (AVC) | 200M 4:2:2 10bit | `2` | Frame rate `0x530` / bitrate `0x53A` |
| `XAVC S 4K 60/50P FF` (`0x1606`) | H.264 (AVC) | 150M 4:2:0 8bit | `0` | Frame rate `0x530` / bitrate `0x53A` |
| `XAVC S 4K 60/50P FF` (`0x1606`) | H.264 (AVC) | **140M 4:2:2 10bit** | `2` | Frame rate `0x530` / bitrate `0x53A` |
| `XAVC S 4K 60/50P FF` (`0x1606`) | H.264 (AVC) | **50M 4:2:2 10bit** | `2` | Frame rate `0x530` / bitrate `0x53A` |
| `XAVC S 4K 60/50P FF` (`0x1606`) | H.264 (AVC) | **50M 4:2:0 8bit** | `0` | Frame rate `0x530` / bitrate `0x53A` |
| `XAVC HS 4K 60/50P FF` (`0x1607`) | H.265 (HEVC) | 200M 4:2:2 10bit | `7` | Frame rate `0x52F` / bitrate `0x537` |
| `XAVC HS 4K 60/50P FF` (`0x1607`) | H.265 (HEVC) | 150M 4:2:0 10bit | `5` | Frame rate `0x52F` / bitrate `0x537` |
| `XAVC HS 4K 60/50P FF` (`0x1607`) | H.265 (HEVC) | 100M 4:2:2 10bit | `7` | Frame rate `0x52F` / bitrate `0x537` |
| `XAVC HS 4K 60/50P FF` (`0x1607`) | H.265 (HEVC) | 75M 4:2:0 10bit | `5` | Frame rate `0x52F` / bitrate `0x537` |
| `XAVC HS 4K 60/50P FF` (`0x1607`) | H.265 (HEVC) | 45M 4:2:0 10bit | `5` | Frame rate `0x52F` / bitrate `0x537` |

---

## Comparison with stock 4K 60P/50P and usage notes

| Comparison item | Stock 4K 60P / 50P | This method (full-frame 4K 60P / 50P FF) |
|---|---|---|
| Field of view / crop | Forced APS-C / Super 35 (about 1.5× crop) | **Uncropped full-frame** (same FOV as 4K 24P/30P, including Active EIS alignment) |
| Sensor readout | APS-C area 4.6K oversampling | Full-frame `3504 × 2336` high-speed readout, then scaled by CP dual-core `SRC1` to `3840 × 2160` |
| Proxy recording | Supported | **Native CP `SRC2` + AVCAM 720p / 1080p real dual-stream proxy supported** (zero freeze for both H.264 and H.265) |
| Stock modes retained | — | All stock APS-C 4K 60P/50P, 4K 24P/30P, photo and S&Q remain available without interference |

### Usage
1. Enter Movie mode and open `MENU → Shooting → Image Quality → File Format`.
2. Select **`XAVC S 4K 60/50P FF`** (H.264) or **`XAVC HS 4K 60/50P FF`** (H.265) at the top. In stock Recording Settings you can choose the corresponding 60p/50p bitrate and turn Proxy Recording on or off as needed.
3. Direct switching between S-FF and HS-FF is supported; you can store and one-step recall them in Movie-mode custom dial slots `MR1 / MR2 / MR3`, and switch in both directions with [OpenGate 3:2](../11-open-gate/README.md) and [3.5K Oversampled 1080P](../15-oversampled-35k-1080p/README.md) (note: turn off proxy recording before switching from FF to OpenGate 3:2; S&Q, Timelapse and manually enabled APS-C S35 modes automatically grey out the option, and stock 4K 60/50p forced-crop can switch directly to FF; when FF is active, the APS-C/S35 menu and custom keys are disabled on all paths, while stock modes are unrestricted).

---

## On-camera zero-drop / zero-duplicate-frame test results (2026-12-07)

To confirm that the full-frame `0x5002` + dual-core `SRC1` real-time pipeline has no container frame drops or front-end duplicate frames (fake 60P), an ILCE-7M4 was used with a `1/500 s` shutter to film a **180 Hz monitor UFO motion test** (180 Hz / 90 Hz / 45 Hz three tracks + bottom status bar). Both H.264 and H.265 full-frame 4K 60P modes were recorded continuously for about 1 minute each (`3,630` frames / `60.5605 s`, `60000/1001`), followed by full-clip container PTS verification and per-frame phase-correlation displacement measurement:

| Metric | `XAVC S 4K 60P FF` (H.264 4:2:2 10-bit) | `XAVC HS 4K 60P FF` (H.265 4:2:2 10-bit) |
|---|---|---|
| Total frames / duration / bitrate | `3,630` frames / `60.5605 s` / ~221.7 Mbps | `3,630` frames / `60.5605 s` / ~221.7 Mbps |
| Container PTS / Duration anomalies | **0** (strict `1001/60000 s` step) | **0** (strict `1001/60000 s` step) |
| Duplicate frames (`dx ≈ 0`, fake 60P) | **0 frames** (minimum single-frame `MAD = 13.86`) | **0 frames** (minimum single-frame `MAD = 20.75`) |
| Full-frame drops (skipping 6 180 Hz steps) | **0 frames** | **0 frames** |
| 180 Hz track total advance / mean per frame | `10,887` steps ÷ `3,629` intervals = **`3.000000` steps/frame** | `10,887` steps ÷ `3,629` intervals = **`3.000000` steps/frame** |

- **Conclusion**: In both 1-minute recordings, total steps are conserved exactly across all `3,629` inter-frame intervals (`10,887 = 3,629 × 3`; the occasional `(2, 4)` / `(1, 5)` pairs were confirmed by multi-track frame inspection to be zero-sum micro-jitter of the 180 Hz display-side VSync), proving that H.264 and H.265 uncropped full-frame 4K 60P both deliver **100% true 59.94p full-frame independent exposure with 0 dropped frames and 0 duplicate frames**. (Note: this dedicated test covers the full-throughput NTSC 60P case; PAL 50P has lower throughput and has passed regular and real-proxy on-camera verification, but the same 180 Hz track step measurement has not been run separately.)

---

## On-camera sharpness and image-quality quantitative comparison (2026-12-19: 13-format resolution and sharpness quantitative shootout, Creative Look ST)

On ILCE-7M4 with the latest unified-mainline firmware, using an `FE 50mm F1.4 GM` on a fixed tripod with fully locked optical parameters (RTMD measured identical aperture `0x8000 = 49151` and focus distance `0x8001 = 53732` across all 13 clips, with stable sensor fields at first/middle/last frames), **10 custom modes + 3 stock modes** (13 formats total) were compared from the same position under **Creative Look ST (`CaptureGammaEquation=rec709` / `CaptureColorPrimaries=rec709`)**:

- **Physical field of view (FOV) and equal-physical-scale normalization**: Actual FOV was calibrated using the same EAN-13 barcode width fraction `bc_w_frac` (full-frame baseline median = `0.10847`; barcode height-to-width ratio `0.5347–0.5385` consistent across all clips):
  - The 10 full-frame clips have `bc_w_frac = 0.10840–0.10899` (`4KFF S/HS` is `0.10899`, about `+0.5%` versus the other full-frame clips; the other 8 full-frame clips are `0.10840–0.10851`, deviation `< 0.1%`);
  - `5.8K->4K HS` and `5.8K->HD` are `0.13184` (**`1.215×` crop FOV**, corresponding to RTMD `e405 = 5760×3240`);
  - `Stock 4K 50P crop` is `0.16264` (**`1.499×` crop FOV**, corresponding to RTMD `e405 = 4672×2628`);
  - In addition to native `LW/PW` (line widths per picture width), all horizontal rankings, spatial frequency axes, fine-text PSD bands and noise bandwidths are uniformly converted to the equal-physical-FOV metric **`LW/FFW` (line widths per equivalent full-frame width)**: `LW/FFW = LW/PW × (bc_w_frac / 0.10847)`.

### 1. Clip list, codec and RTMD sensor mode

| Format label | Output format | Frame rate | Codec / bit depth | Average bitrate | RTMD sensor `e405` | Readout `e40e` (µs) | `e425` | `e51b` active window | `bc_w_frac` | Equivalent crop |
| :--- | :--- | ---: | :--- | ---: | :--- | ---: | ---: | :--- | ---: | ---: |
| **4KFF S** | 3840×2160 | 59.94p | H.264 4:2:2 10b | 358.29 Mbps | `7008×4672` | 11551 | 3692 | `6807×3829` | 0.10899 | 1.005× |
| **4KFF HS** | 3840×2160 | 59.94p | HEVC 4:2:2 10b | 358.29 Mbps | `7008×4672` | 11551 | 3692 | `6807×3829` | 0.10898 | 1.005× |
| **4K OG** | 3840×2560 | 23.98p | H.264 4:2:0 8b | 179.51 Mbps | `7008×3942` | 31758 | 3692 | `6807×3829` | 0.10847 | 1.000× |
| **5.7K OG** | 5760×3840 | 23.98p | H.264 4:2:0 8b | 179.51 Mbps | `7008×3942` | 31758 | 3692 | `6807×3829` | 0.10851 | 1.000× |
| **3.5KOG S** | 3456×2304 | 59.94p | H.264 4:2:2 10b | 358.29 Mbps | `7008×4672` | 11551 | 4383 | `6807×4538` | 0.10846 | 1.000× |
| **3.5KOG HS** | 3456×2304 | 59.94p | HEVC 4:2:2 10b | 358.29 Mbps | `7008×4672` | 11551 | 4383 | `6807×4538` | 0.10845 | 1.000× |
| **3.5KOG HD S** | 1920×1080 | 59.94p | H.264 4:2:2 10b | 215.42 Mbps | `7008×4672` | 11551 | 3692 | `6807×3829` | 0.10845 | 1.000× |
| **3.5KOG HD HS** | 1920×1080 | 59.94p | HEVC 4:2:2 10b | 215.42 Mbps | `7008×4672` | 11551 | 3692 | `6807×3829` | 0.10844 | 1.000× |
| **5.8K->4K HS** | 3840×2160 | 50p | HEVC 4:2:2 10b | 224.62 Mbps | `5760×3240` | 18898 | 3031 | `5457×3069` | 0.13184 | 1.215× |
| **5.8K->HD** | 1920×1080 | 50p | H.264 4:2:2 Intra | 187.18 Mbps | `5760×3240` | 18898 | 3031 | `5457×3069` | 0.13183 | 1.215× |
| **Stock 4K 50P crop** | 3840×2160 | 50p | H.264 4:2:2 10b | 373.59 Mbps | `4672×2628` | 13012 | 2456 | `4397×2473` | 0.16264 | 1.499× |
| **Stock 4K 25P uncropped** | 3840×2160 | 25p | H.264 4:2:2 10b | 187.18 Mbps | `7008×3942` | 26727 | 3691 | `6804×3827` | 0.10840 | 0.999× |
| **Stock HD 50P** | 1920×1080 | 50p | H.264 4:2:2 10b | 187.18 Mbps | `7002×3942` | 8910 | 3689 | `6798×3824` | 0.10841 | 0.999× |

### 2. Equal-physical-FOV combined sharpness ranking (`LW/FFW`, H/V-MTF50 is the median of 5 time points)

| Rank | Format | Native H-MTF50 (LW/PW) | **H-MTF50 (LW/FFW)** | Native V-MTF50 (LW/PW) | **V-MTF50 (LW/FFW)\\*** | Relative to stock 4K 25P (H / V) | 1-mod CTF | Peak MTF H / V |
| ---: | :--- | ---: | ---: | ---: | ---: | :--- | ---: | :---: |
| 1 | **5.7K OG** | 2919 | **2920** | 2957 | **2959** | +34.9% / +50.9% | 0.964 | 1.00 / 1.00 |
| 2 | **4K OG** | 2499 | **2499** | 2372 | **2372** | +15.4% / +20.9% | 0.993 | 1.00 / 1.00 |
| 3 | **Stock 4K 50P crop** | 1606 | **2408** | 1575 | **2361** | +11.2% / +20.4% | 0.935 | 1.00 / 1.00 |
| 4 | **5.8K->4K HS** | 1828 | **2221** | 1677 | **2038** | +2.6% / +4.0% | 0.965 | 1.00 / 1.00 |
| 5 | **Stock 4K 25P uncropped** | 2166 | **2165** | 1962 | **1961** | +0.0% / +0.0% | 0.977 | 1.00 / 1.00 |
| 6 | **4KFF S** | 2052 | **2062** | 1861 | **1870** | -4.7% / -4.6% | 1.066 | 1.00 / 1.00 |
| 7 | **4KFF HS** | 2041 | **2051** | 2051 | **2061** | -5.3% / +5.1% | 1.054 | 1.00 / 1.00 |
| 8 | **3.5KOG HS** | 2026 | **2026** | 1893 | **1893** | -6.4% / -3.5% | 1.024 | 1.00 / 1.00 |
| 9 | **3.5KOG S** | 2018 | **2018** | 1488 | **1487** | -6.8% / -24.1% | 1.026 | 1.00 / 1.00 |
| 10 | **3.5KOG HD S** | 1680 | **1680** | 1265 | **1265** | -22.4% / -35.5% | 1.177 | 1.27 / 1.00 |
| 11 | **3.5KOG HD HS** | 1668 | **1668** | 1308 | **1307** | -23.0% / -33.3% | 1.178 | 1.27 / 1.00 |
| 12 | **5.8K->HD** | 1317 | **1600** | 1268 | **1541** | -26.1% / -21.4% | 1.106 | 1.02 / 1.00 |
| 13 | **Stock HD 50P** | 1374 | **1373** | 1287 | **1286** | -36.6% / -34.4% | 0.894 | 1.37 / 1.00 |

> \*Note: H/V-MTF50 is the median of single-frame ISO 12233 slanted-edge results at five clip-length time points `15% / 35% / 55% / 72% / 86%`. V-MTF50 uses the horizontal top edge of the barcode's wide black bars; because it is nearly parallel to the pixel grid and lacks phase diversity, sub-pixel phase can cause ±25% variation (for example, `3.5KOG S/HS` V-MTF50 1487 vs 1893, while the fine-text vertical PSD `-10.85 / -10.86 dB` is identical). Use the `Fine text V 1500–1900 dB` band below as the basis for vertical sharpness conclusions.

### 3. Fine-text high frequency, DataMatrix and noise bandwidth metrics

| Format | Fine text H 800–1500 (dB) | Fine text H 1500–1900 (dB) | Fine text H 2500–3400 (dB) | Fine text V 1500–1900 (dB) | DM physical gradient mean/P95 | Noise -6dB bandwidth H / V (LW/FFW) | Noise AC_H(1,2) | Temporal noise std |
| :--- | ---: | ---: | ---: | ---: | :--- | :--- | :--- | ---: |
| **4KFF S** | -2.19 | -5.82 | -19.90 | -11.00 | 52.9 / 305.3 | 2006 / 1715 | 0.566 / 0.207 | 0.00309 |
| **4KFF HS** | -2.16 | -5.77 | -19.88 | -10.94 | 52.6 / 305.8 | 2118 / 1579 | 0.575 / 0.165 | 0.00324 |
| **4K OG** | -1.42 | -3.63 | -15.13 | -6.92 | 58.6 / 377.4 | 2540 / 2526 | 0.404 / 0.110 | 0.00382 |
| **5.7K OG** | -1.74 | -4.05 | -13.19 | -7.48 | 58.9 / 440.2 | 2557 / 2887 | 0.490 / 0.202 | 0.00390 |
| **3.5KOG S** | -1.98 | -5.69 | -19.07 | -10.86 | 50.4 / 284.5 | 1940 / 1800 | 0.538 / 0.198 | 0.00313 |
| **3.5KOG HS** | -2.00 | -5.72 | -19.13 | -10.85 | 51.3 / 291.2 | 1808 / 1614 | 0.570 / 0.211 | 0.00303 |
| **3.5KOG HD S** | -1.65 | -9.03 | — | -14.09 | 44.2 / 197.9 | 1684 / 1379 | 0.346 / -0.002 | 0.00299 |
| **3.5KOG HD HS** | -1.63 | -9.02 | — | -13.82 | 44.0 / 197.2 | 1520 / 1465 | 0.389 / 0.030 | 0.00286 |
| **5.8K->4K HS** | -1.48 | -4.84 | -16.36 | -7.36 | 57.5 / 398.8 | 3092 / 2930 | 0.487 / 0.064 | 0.00602 |
| **5.8K->HD** | -1.28 | -7.11 | -18.05 | -8.11 | 49.2 / 243.0 | 2334 / 2334 | 0.180 / -0.058 | 0.00452 |
| **Stock 4K 50P crop** | -2.13 | -4.97 | -14.88 | -7.36 | 59.1 / 451.7 | 3898 / 3135 | 0.391 / 0.062 | 0.00490 |
| **Stock 4K 25P uncropped** | -1.68 | -4.52 | -17.80 | -7.97 | 56.7 / 365.2 | 2798 / 2715 | 0.350 / 0.015 | 0.00356 |
| **Stock HD 50P** | -5.74 | -19.05 | — | -17.04 | 40.3 / 180.1 | 1495 / 1372 | 0.364 / 0.059 | 0.00184 |

> Fine-text PSD uses physical `200–600 LW/FFW` as the `0 dB` reference; the 1080p output Nyquist limit is about `1920 LW/FFW`, so the `2500–3400` band is marked `—`.

### 4. Key conclusions

1. **First tier (`2165–2920 LW/FFW`)**: **`5.7K OG` (`2920`) > `4K OG` (`2499`) > `Stock 4K 50P crop` (`2408`, 1.50× crop) > `5.8K->4K HS` (`2221`, 1.22× crop) ≈ `Stock 4K 25P uncropped` (`2165`)**. `5.7K OG` ranks first in both horizontal and vertical with no overshoot (peak MTF `1.00 / 1.00`); `5.8K->4K HS` exceeds stock 4K 25P in physical equivalent sharpness at a 1.215× crop (`+2.6% / +4.0%`) while retaining 50p.
2. **`4KFF S / HS` returns to the lower edge of the first tier after the fix (`2062 / 2051 LW/FFW`, 95% of stock 4K 25P)**: After fixing the `6.38` CP `k60_full_format_copy_1` stack offset, `4KFF S/HS` locks onto the `0x5002` full-frame readout path (RTMD `e405=7008×4672`, readout `11551 µs`, `e425=3692`, `e55f=0`, field-for-field identical to `3.5KOG HD`, completely leaving the old `7002×3942 / 8910 µs / e55f=1` path). Horizontal MTF50 reaches **`2062 / 2051 LW/FFW`** (`+52%` over ~1350 before the regression), fine-text high frequency `-5.82 / -5.77 dB` approaches stock 4K 25P (`-4.52 dB`), peak MTF is `1.00 / 1.00` with zero overshoot, and temporal noise std (`0.00309 / 0.00324`) is significantly lower than cropped 4K 50P (`0.00490`) and `5.8K->4K HS` (`0.00602`).
3. **`3.5KOG S / HS` (59.94p) is basically on par with `4KFF S / HS`**: horizontal `2018 / 2026 LW/FFW` (93%–94% of stock 4K 25P), fine-text horizontal `-5.69 / -5.72 dB`, vertical `-10.86 / -10.85 dB`; it shares the `0x5002` 11.55 ms full-height readout with `4KFF` and retains the 3:2 vertical framing window (`e51b = 6807×4538`).
4. **1080p group: `3.5KOG HD S/HS` (`1680 / 1668`) > `5.8K->HD` (`1600`) >> `Stock HD 50P` (`1373`)**: `3.5KOG HD` fine-text horizontal high frequency (`-9.03 dB`) leads stock HD 50P (`-19.05 dB`) by **+10 dB**; `5.8K->HD` has the mildest overshoot (peak `1.02`) and the widest noise -6 dB bandwidth (`2334 LW/FFW`); `Stock HD 50P` still runs on `7002×3942 / 8910 µs / e55f=1`, showing the characteristics of "very strong edge overshoot (`1.37`) + strong noise reduction smoothing detail (DataMatrix gradient `40.3`, lowest in the field)".
5. **H.264 (`S`) and HEVC (`HS`) paired comparisons show almost no difference**: for `4KFF` (`2062 vs 2051`, `-0.5%`), `3.5KOG` (`2018 vs 2026`, `+0.4%`) and `3.5KOG HD` (`1680 vs 1668`, `-0.7%`), fine-text H/V PSD differences are all `≤ 0.05 dB`; at high bitrates (215–358 Mbps) 10-bit 4:2:2, codec format has no discernible effect on sharpness.

### 5. Quantitative curves and 1:1 local detail comparison images

All local comparison images use strictly the same physical-FOV area (positioned relative to the barcode frame) and are enlarged with Nearest-Neighbor to the same display size; 1080p clips show more visible pixel blocks after enlargement, which is a real output-grid difference.

![13-format quad chart: H/V MTF, fine-text horizontal PSD and temporal noise PSD](images/sharpness-mtf-psd.png)

![13-format physical equal-FOV sharpness and high-frequency metric ranking bar chart](images/sharpness-ranking.png)

![ROI 1 tiny ingredient text across 13 formats at equal physical magnification](images/sharpness-tiny-text.png)

![ROI 2 EAN-13 barcode black/white vertical bars across 13 formats](images/sharpness-barcode.png)

![ROI 3 DataMatrix 2D code and caption text across 13 formats](images/sharpness-datamatrix.png)

![ROI 4 red text and horizontal divider line across 13 formats](images/sharpness-red-text.png)

> **Methodology and boundaries**: Results are offline analysis of recorded MP4 clips (not the firmware internal register configuration itself); RTMD fields are observational evidence only. ST is a Rec.709 high-contrast Look; all 13 formats were measured under the same Look, same camera position, same aperture/focus, so they are strictly comparable within the group. For 1080p clips, 1 barcode module is only about `2.2–2.9 px`, near Nyquist, so its overshoot and CTF absolute values are not fully on the same basis as 4K clips; `LW/FFW` for cropped formats depends on barcode FOV calibration (error about `±0.2%`).

---

## Validation scope and known notes

- **On-camera verification record**:
  - `R358 (6.93)` passed on-camera verification on ILCE-7M4: `XAVC S 4K FF` / `XAVC HS 4K FF` recording in NTSC 60P & PAL 50P, direct mutual switching, Active EIS FOV alignment, zero crop-flash when exiting the album / MR switching dials, LCD with no bright line on the right edge and no horizontal stretch.
  - `7.00` confirmed on ILCE-7M4 that **PAL 50P and NTSC 60P full-frame 4K real proxy recording** work normally.
  - `7.18–7.28` (unified mainline): on-camera verified Movie-mode `MR1 / MR2 / MR3` independent storage and active recall, NTSC/PAL 60p/50p frame-rate menu locking, authoritative `exposure_mode` S&Q/Timelapse disable protection, and all-format recording together with [Method 14 removing the card-speed limit](../14-bypass-media-speed-check/README.md).
  - `6.03–6.09` (unified slim mainline): on-camera verified H.264 `140M / 50M` extended bitrates and cross-mode bitrate retention, **unified `0x5002` + `3824×2152` proportional preview in standby and recording with zero REC-start offset stretch**, native CP `SRC2` H.264/H.265 1080p/720p proxy recording with zero freeze, **`1/30 s` slow-shutter DMM leak fix + `< 1/25 s` (such as `1/20 s` and slower) CP `r320_failed → r324_completed_failure` guard fix (`0x10E66C → 0x10FF40`, `6.03`)**, slot reclamation with no `0x0b20` degradation after 16+ consecutive switches, `0x5002` DDX bad-pixel correction, Fn/C1-C2 and Photo-mode pre-selection, `5638` `XAVC S 4K` list icon fix, and overall stability of the slim runtime.
  - `6.10` (offline simulation verification, pending on-camera retest): fixed the issue where turning off proxy while not in live Movie view and then switching back to Movie triggered `rebuilding == 1` blocking `SET_PROXY(OFF)` (`proxy_routes_idle()`), and added the `R356_FF_FLAG_ADDR != 0` guard for `og_cp_select_sgc`.
  - `6.38` / `6.39` (**verified both on camera and offline**): fixed the regression after integrating 5.8K PAL 50P where `k60_full_format_copy_1` (`0x007d50fa → 0x00ba5bff → 0x00112e38`) pushed `-16 B` onto the stack, causing `0x00112e96` to misread the caller's `frame_id`, which triggered 4K FF N1WO binding failure and fallback to `0x0b20` + `GetInfo.cpp:1891`. Replaced it with a **zero-stack-offset call** using a save slot `0x015667E0` at the end of CP BSS protected by non-recursive mutex `0x1e` (compile-time guarded by `dcal_cp.c` `_Static_assert`). On-camera three-segment recording at the same position (`4K FF → 3.5K OG → 4K FF`) and memory `ulogio` verification passed (confirmed for both `6.38` and `6.39` with the integrated Auto Review fix and Method 20 waveform/level line): CP locks `0x5002` (`3504×2336`), STP input `3504×2304`, zero `0x5002 → 0x0b20` degradations, `GetInfo.cpp:1891` zeroed, horizontal FOV ratio `HFOV(4K FF / 3.5K OG) = 1.0000` (correlation `0.99027`).
- **Physical optical characteristics note**: Standby preview and recording now both run unified on `0x5002` full-frame readout and use a proportional `3824×2152` `IMYCO1` preview (completely eliminating the 2%–3% REC-start FOV jump and slight horizontal stretch of the early `0x0B20 → 0x5002`). Because the sensor uses `3504×2336` full-frame 2×2 Binning high-speed readout, resolving power is slightly lower than 7K oversampled 4K 24p/30p, but flat-area temporal noise is only half of stock cropped 4K 60P; this is the hardware readout trade-off for uncropped full-frame 60P/50P.
