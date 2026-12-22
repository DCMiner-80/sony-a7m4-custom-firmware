# Validation Results and Scope

The per-item results in the table below come from actual operation on one M4, saved full-read results and user functional confirmation. They do not mean that every camera, Windows environment or firmware layout has been validated. This directory keeps only results and identifiable samples, without camera logs or a research timeline.

**Installation feedback updated on 2026-11-11. Successful flashing has been reported on mainland China, Hong Kong, Japan and Canada-market A7M4 cameras. Compatibility is not guaranteed for regional variants other than mainland China. Official Sony V6.02 is required before installation.** These regional installation reports were collected by the maintainer. Each component result below applies to its recorded camera and samples.

| Validation item | Current result | Scope |
|---|---|---|
| Normal USB native execution | Verified | Runs in the service process with EUID 0 |
| p1 patch write | Verified | Single commit; independent full readback of 766 blocks matches the target SHA-256 |
| Dual-location RAM menu window | Verified | Instruction readback, 600-second window and recovery path; the confirmation page can show a lower target version |
| Official 6.02 → verified custom firmware | Completed | User confirmed the target version and that shooting and saving work |
| Verified custom firmware → official 6.02 | Completed | Normal menu installation; user confirmed 6.02 and that shooting, saving and playback work |
| M4 Camera Tool 1.0.0 | User-verified working | Saved logs confirm the patch, independent full read and dual RAM preparation; the tool does not itself verify the final installation package |
| Arbitrary firmware / arbitrary-version downgrade | Not verified | Unrestricted display version does not mean arbitrary code layout or target packages are compatible |

## Baseline and Re-update Conditions

| Sample | SHA-256 |
|---|---|
| Official 6.02 original package `M4-Ver.6.02.DAT` | `ad6df47a0a93a46336b9920a0d8891d0c766f8c96fa68ebda8685f6c21621188` |

The baseline hash documents where the recipe came from; it is not a card-file allowlist for the tool. The tool does not inspect the DAT the user puts on the card. The same version label does not prove identical content, nor that the updater can install official firmware again. The custom target updater must satisfy the signature state, version booleans and local version-gate semantics described in [IMPLEMENTATION.md](IMPLEMENTATION.md), and the official target version must follow the normal upgrade order. Experimental package version labels and per-round test records are not public feature versions.

A complete patch readback, successful menu preparation and successful final installation are three different results. Field flash-light counts alone cannot uniquely diagnose a cause; stop repeated updates and keep the logs. Do not group every "6 fast, 8 slow" pattern under one fault.

The current public candidate passed documentation-link checks, patch byte/source consistency and release-difference checks; this round of cleanup did not operate a camera. For the release status of the complete 1.0.0 distribution, see [Software Guide](TOOL-1.0.0.md).
