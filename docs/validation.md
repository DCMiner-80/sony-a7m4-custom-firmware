# Validation

Installation feedback was updated on 2026-11-11. Successful flashing has been reported on mainland China, Hong Kong, Japan and Canada-market A7M4 cameras. Compatibility is not guaranteed for regional variants other than mainland China. Official Sony V6.02 is required before installation. See [installation validation](../no-fastboot-install/VALIDATION.md). Each component result below applies to its recorded camera and samples.

Installation feedback updated on 2026-11-11. Successful flashing has been reported on mainland China, Hong Kong, Japan and Canada-market A7M4 cameras. Compatibility is not guaranteed for regional variants other than mainland China. Official Sony V6.02 is required before installation. See [installation validation](../no-fastboot-install/VALIDATION.md). Each component result below applies to its recorded camera and samples.

2026-10-21: Added the [SD recovery validation record](../methods/00-sd-recovery/validation.md). The public adaptation reuses the existing FAT/fastboot modules and checks the recovery workflow, connection errors, resource registration and BAT launch offline; no camera was operated and the five other patch recipes did not change. / Added public SD-recovery validation. The adaptation reuses existing FAT/fastboot modules, checks synthetic workflows/resources/launchers offline, and does not operate a camera or change the five patch recipes.

> Update: the dated checks below are historical. Current fixed-A1 evidence and remaining limits for FL2/FL3 are in the [latest validation](../methods/03-fl2-fl3/color-validation-20261017.md). The earlier color-difference notice does not cover that new evidence.

Date: 2026-10-15. Machine-readable results: [validation-results.json](validation-results.json).

This page retains the initial release's 81 tests and FL2/FL3 package validation. For the latest 100 tests for new Methods 4/5, partition/combined-package checks and untested status, see [new method validation](features-validation.md). The dynamic-matrix samples at that time differed from software re-selection; the lens focus-speed modification has not been tested on hardware. / This page retains the initial 81-test release evidence. See [feature validation](features-validation.md) for the latest 100-test extension, filesystem/package checks and untested status. The earlier dynamic-matrix samples differed from software re-selection; lens speed effects have not undergone physical testing.

2026-10-15: Added lens stock-flow research: [Method guide](../methods/05-third-party-lens-af/README.md) / [English](../methods/05-third-party-lens-af/README.en.md), the [replay script](../tools/replay_lens_af_flow.py) and [16 native replay results](../methods/05-third-party-lens-af/native-flow-results.json). These separately validate ID compatibility filtering, request/cache/speed selection and descriptor range fallback; range classes and protocol inputs are synthetic data, and setter argument passing is explicitly bridged. It does not change existing patch recipes, add range unlocking or validate physical speed. / Additional stock-flow research separates ID filtering from descriptor-based range fallback. The 16 original-instruction cases use synthetic inputs and an explicit setter-argument bridge. This does not change the patch recipe, unlock the range gate or validate physical performance.

## Initial source release validation

- Installed the core, test and optional firmware dependencies in a fresh Python 3.12 virtual environment; 81 automated tests passed. / Installed in a fresh Python 3.12 environment; 81 automated tests passed.
- Synthetic camera tests cover full backup gating, cancel/short-read/verification failures, session expiration, same-camera binding, source changes before writing, exact confirmation, full-partition hash after writing, restore restrictions, and Chinese/space paths in the real Windows BAT. The tests never touch a device. / Synthetic transport tests cover backup gates, failure/cancellation, session invalidation, content binding, stale sources, exact confirmation, full readback, restore restrictions and the actual Windows BAT with localized/spaced paths. No hardware is contacted.
- Explicit BCD vectors include 0.00, 6.09, 6.10, 6.15, 6.20 and 9.99; invalid legacy encodings are rejected. / Known BCD vectors and invalid existing encodings are checked.
- The mock bridge covers uart_boot 1/2 and rejection of unknown versions; assertions use only commands 1–5 and do not use interactive UART transmit command 6. / Mock bridge checks cover both supported handshakes, refusal of unknown versions and use of commands 1–5 only, without interactive UART transmit command 6.
- Independently constructed BK4/UFU fixtures validate indexing, long records, color-difference conversion, preservation of other segments, rejection of checksum errors, byte-identical re-encoding with no changes, full re-decoding after changes, and RSA signing ranges. / Independently constructed fixtures exercise BK4 indexing/long records, coefficient conversion, unrelated segments, invalid checksums, exact no-op re-encoding, modified roundtrip and signing ranges.
- Rebuilt with locally owned samples; the full SHA-256 of AP and CP match the verified targets `d17e61…bdd8ff` and `4551c7…3b3479`; the camera-settings edit result is byte-identical to the historical v6 verified artifact, and existing deployed nfa6 color data remains unchanged. Personal image and data hashes are not published. / Local owned inputs reproduce the exact reviewed AP/CP targets and historical v6 settings result. Already-deployed nfa6 color data remains identical. Personal images and their hashes are not published.
- Rebuilt a custom-signed SD acceptance package from official 6.02, modifying four image members and two manifests while preserving the other TAR members; the updater's four-function original allowlist, PEM fingerprint and SquashFS metadata roundtrip pass. / Rebuilt a custom-signed SD acceptance package from official 6.02; changed four images and two manifests, preserving other TAR members. Updater original-function allowlists, PEM identity and SquashFS metadata roundtrip passed.
- Additionally used the independent `struct` decoding path in [verify_sd_package.py](../tools/verify_sd_package.py), without importing the builder's NumPy codec: all 739,727 blocks were verified and byte-compared with the 754,521,088-byte plaintext; RSA, DEND, header CRC, all five part_image CRCs, the updater image CRC and the WBI3 flag were checked. / An independent struct-based decoder, not the builder codec, verified all blocks, byte-compared the full plaintext, checked RSA/DEND/header CRC, all five part-image CRCs, the updater image CRC and WBI3.

Repeat the independent audit on a local build:

```powershell
python tools/verify_sd_package.py output/fl23-sd/BODYDATA.DAT --plain output/fl23-sd/work/plain.bin --public-key keys/published/A7M4_updater_public.pem --report local/package-audit.json
```

When `decode` itself reports `rsa_verified=false`, that only means its role is decoding/block verification; signatures are verified separately by the signer and the independent audit above. Do not read one field in isolation as the complete package verification result. / The decoder's `rsa_verified=false` means that stage does not authenticate signatures; the signer and independent audit verify RSA separately. Read the complete verification results together.

## Historical hardware evidence and limits

The maintainer's historical camera has installed self-signed test packages. User feedback confirms the FL2/FL3 photo/movie names and color changes, and on 2026-10-11 explicitly confirmed that FL3 playback names are correct after the update. / Historical feedback confirms custom-signed test package installation, shooting/movie names and color changes, and correct FL3 playback after the 2026-10-11 update.

This new host tool and the newly rebuilt package **have not been connected to or flashed on a camera**. The following are not automatically recorded as passing: FL2 playback after the update, raw MakerNote values, physical NOR/eMMC CP hashes, all persistence and special modes, default slots after factory reset, physical FX2 pixel comparison, and hardware compatibility of the new upstream UF2/payload. / This extracted host and newly rebuilt package have not been flashed. Post-update FL2 playback, raw MakerNote fields, physical NOR/eMMC hashes, all persistence/special modes, factory-reset slot defaults, pixel comparison to FX2 and newly built upstream payload compatibility remain unresolved hardware checks.

Passing source checks and tests is not a guarantee of safe flashing and does not mean compatibility with arbitrary cameras/firmware. / Passing offline checks is neither a flashing safety guarantee nor compatibility with arbitrary cameras/firmware.

## Custom shutter and focus sounds

[Features and operation](../methods/06-custom-sounds/README.md), [modification method](../methods/06-custom-sounds/IMPLEMENTATION.md), [component verification record](custom-sounds-validation.json). The public file recipe reconstructs AP, CP, MPR and all 68 language resources; the native build verifies source compilation and post-link installed sections for the six modules. The current policy supports a shared sound for mechanical/electronic front-curtain/electronic shutter and imports from `PRIVATE/M4ROOT/GENERAL/SOUNDS`.

[Independent resource repair](../methods/06-custom-sounds/menu-resource-repair.md) and the complete recipe use consistent target banks; after integration, extract the directory from the final package and run `verify-resources`. Firmware display labels do not participate in compatibility checks; complete input digests, addresses and call contracts are prerequisites.

The [sound handoff source](../native/custom-sounds/handoff/README.md) and `python -m a7m4.custom_sound_handoff` correspond to bidirectional preemption in the combined CP. The builder verifies each compiled section's bytes, and the component tool verifies complete input/output and original byte ranges; the LUT CP component chain records the final identity as well. The base sound recipe keeps its original exact-input contract.

The reference recipe reconstructs AP, CP, MPR and all 68 language resources. The six native modules verify compiled and installed sections, including the current mechanical/electronic shutter policy and directory edits. Host/native checks do not replace physical audio, SD, scheduling or cross-layout integration checks.

## Custom aspect ratios

2026-10-22: [Method 7](../methods/07-custom-aspect-ratios/README.md) records the final behavior of 17:6, 65:24, 5:4 and 7:6, JPEG/HEIF cropping and raw RAW geometry, ratio text/Fn icons and preview masks. The maintainer confirmed that landscape and portrait previews work in the combined implementation and attached two 65:24 camera photos. Some parameter settings pages temporarily show 3:2 and restore the selected ratio mask when returning to the shooting page; this concerns preview only.

The maintainer accepted landscape and portrait previews on the accepted integrated camera build. [Method 7](../methods/07-custom-aspect-ratios/README.en.md) documents the final behavior and two 65:24 camera examples. 336 native lifecycle cases, 3,475 drawing checks, 3,968 ABI checks and final package verification passed. JPEG/RAW geometry has sample checks; a separate measured HEIF sample is not included. This publication adds documentation and photographs without changing firmware or host programs.

2026-10-23: Added [Method 7 implementation details and modification locations](../methods/07-custom-aspect-ratios/IMPLEMENTATION.md) and the [reference identity manifest](../methods/07-custom-aspect-ratios/reference-layout.json). The manifest contains the identities of the final 76 members; 23 AP preview B/BL entries were rechecked against the final file for instructions, targets and file offsets. The menu's 16 jumps, 8 option rows and 4 relative relocation addends, as well as the final CP/AVCAM member identities, were separately checked against the frozen implementation. This was documentation review and static identity checking; no new firmware build or camera test was added, and no complete automatic patch recipe for this feature was published.

## Custom LUTs

The maintainer reported normal on-camera operation of the cleaned combined firmware. The cleanup method lists native replay coverage, component identities and intermittent issues that still need long-term observation. [Runtime cleanup and validation scope](../methods/08-custom-lut/RUNTIME-CLEANUP.md)

The maintainer reported normal operation of the cleaned integrated firmware. Its method records replay coverage, component identities and the scope of the physical feedback. [Runtime cleanup verification](../methods/08-custom-lut/RUNTIME-CLEANUP.en.md)

[Method 8](../methods/08-custom-lut/README.md) records SD JSON import, 16 slots, eight adjustments, strength and automatic cache eviction. It includes six maintainer-authorized on-camera UI photos, modification locations and component identities, and records shared call/resource requirements with sound, aspect ratio and AF. Host thread checks of the cache core cannot replace real camera scheduling and long-term stress; UI acceptance cannot replace color-fitting measurements.


## Camera-written RAW FL2/FL3 alternatives

On 2026-11-11 the maintainer confirmed that Edit recognizes the camera-written FL2/FL3 alternatives. The [implementation and feedback scope](../methods/03-fl2-fl3/raw-alternative-looks-validation.md) separates directory recognition, native offline replay and later rendering validation.

On 2026-11-11 the maintainer confirmed that Edit recognizes the camera-written FL2/FL3 alternatives. The [implementation validation scope](../methods/03-fl2-fl3/raw-alternative-looks-validation.md) separates recognition, native offline replay and rendering evidence.

## Six ratios and automatic review

The maintainer confirmed that 21:9 and 2.35:1 work normally and reported on the final candidate that automatic-review stretching is fixed; the context is RAW+JPEG without a histogram. Public source reconstructs AP, CP, libmpr and 70 resources, matching the corresponding components in that firmware byte for byte. The [recipe](../native/aspect-autoreview/README.md), [measured scope](../native/aspect-autoreview/acceptance.json) and [offline boundaries](../native/aspect-autoreview/validation.json) are recorded separately. The histogram branch, zero-size sentinel layouts and other output/format/orientation combinations did not gain acceptance from this.

The maintainer confirmed both added ratios and the final automatic-review stretch fix in the reported RAW+JPEG/no-histogram context. Public source reconstructs all three components and 70 resource banks exactly. Histogram review, zero-size sentinel layouts and all other physical combinations are outside that acceptance.
