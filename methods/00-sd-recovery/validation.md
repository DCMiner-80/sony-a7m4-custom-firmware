# Public SD-update recovery adaptation validation

Date: 2026-10-21. Scope: source adaptation, documentation, resource registration and offline validation for Method 0 in this repository; this round does not connect to a camera or write to a device. The public version reuses existing host modules, and recovery writes remain limited to this round's `nflasha2` candidates. Patches, configurations and shared FAT/fastboot modules for the other five methods were not modified.

## Results

- **167 repository-wide tests passed, 0 failed, 0 skipped**. Of these, 33 cover recovery/connection regressions and 8 cover public integration, for 41 new recovery-related tests; the remaining 126 are existing feature regressions.
- The real BAT ran on Windows with the backend replaced by an isolated fake Python module; confirmed Chinese and space/`&` paths, read-only arguments and exit-code propagation. No real fastboot program was executed.
- Synthetic FAT images verified the exact initrd SHA-256 and MD5 gates; unknown profiles and corrupt checks were rejected. Missing/modified external resources stop before acquiring the device lock.
- Confirmed AST equivalence of 13 key functions/methods between the public adaptation and the original recovery core, including `make_trigger`, `inspect_sd_environment`, `recover`, the command allowlist and one-write authorization. Adaptation differences are in-package imports, reuse of the local resource manifest, portable startup and the default local log path.
- In the first full test run, one existing lens CLI test failed decoding because the Windows child-process output used the system encoding; a complete rerun after setting `PYTHONUTF8=1` passed without changing the lens test or recipe.

Reproduce (run from the repository root; no camera access):

```powershell
$env:PYTHONUTF8 = '1'
.\.venv\Scripts\python.exe -m pip install -e ".[test,firmware]"
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe tools/check_public_tree.py
```

## Evidence → Finding → Path

| Evidence | Verifiable content | Conclusion and limits |
|---|---|---|
| E-001: [core](../../a7m4/sd_recovery.py) `make_trigger` / `recover` / `RecoveryTransport` | Only two DAT4 bytes and at most two 32 B directory entries can change; fresh six-partition backup, pre-write content recheck, single write, full readback | F-001: an offline-validated bounded recovery trigger, not a whole-device restore tool |
| E-002: [recovery tests](../../tests/test_sd_recovery.py), [connection tests](../../tests/test_sd_recovery_connection.py) | Simulated backup/device changes, command FAILED, USB 121, write failure, readback failure and restart timeout | F-002: rejection paths do not report false installation success and do not automatically retry potentially partial writes |
| E-003: [public integration tests](../../tests/test_sd_recovery_public.py) | Synthetic updater, resource registration, real BAT and default local session directory | F-003: the public adaptation works when the user provides external resources; it does not depend on the maintainer's computer paths |
| E-004: previous maintainer on-camera records from the same machine (original backups and logs stay local) | Observed `NOR_FLASH END`, `WRITE NOR_IMG END`, `User Update OK`, matching NOR readback and normal viewfinder operation | Supports the historical feasibility of the existing MODE5 route; original camera evidence is not public, and this round did not re-verify a physical installation of the public version |

P-001 (callflow): existing fastboot → camera and resource checks (E-001/E-003, F-003) → six-partition backup and updater match → generate/recheck settings candidates (E-001, F-001) → at most one settings write and full readback (E-001/E-002, F-001/F-002) → normal reboot → in-camera SD updater independently verifies and installs → separately confirm the result from in-camera state/logs/readback.

Remaining limits: the current profile contains four exactly verified updater environments (the updater shared by official 3.02 / 6.02 and three verified custom updaters); it cannot be extrapolated to all unreviewed official or third-party firmware. A corrupted in-camera updater, an unreadable card, a package not accepted by the existing keys or other hardware faults may prevent recovery. The host cannot read the DAT on the card and cannot confirm in-camera installation completion. See the [Chinese method](README.md) / [English](README.en.md) for usage and error handling.

## 2026-11-30 allowlist incremental verification

On top of the original `bd81714e…`, three verified ILCE-7M4 initrd SHA-256 values were added:

- `2aea454ee676c2019ea44026cb15421756ef0631ef45ce5311d168c0f8b318e5`: updater environment shared by official 3.02 and 6.02 (same-camera 3.02 fault recovery to 6.02 verified).
- `d385a2ba5cdf51a6cf80f2de6ec259aa9198c702b144ae70488579b84e6afec2`: verified custom signature-check-removed updater (`verifyKey=0`, version check `1`).
- `6e506948cdc86752c6f8702366802db6d62a612922e304013c345fff4f9473f5`: custom signature-check-removed updater whose files and metadata match `d385a2ba…` item by item, passed offline recheck and triggered the same-camera recovery flow.

## SHA-256 of key files in the first public adaptation (historical record, 2026-10-21)

The hashes below are computed from the repository's LF text bytes; Git text normalization of BAT files and Windows working-tree CRLF are not mixed into the same byte sequence.

| File | SHA-256 |
|---|---|
| `a7m4/sd_recovery.py` | `79a9597a783e466e6a3b66cbbf5760c18502ec1695f659b55c2162444afed7a1` |
| `a7m4/recover_sd.py` | `d4bedb4da6f5300698c1caf727e5304fabaf3e75791242be03dd22365dc52193` |
| `a7m4/profiles/sd-recovery.json` | `c4123a98d0718f1ed8a8feb124f31a9c473c3e457b2ae4b3957c9ae735a74dec` |
| `tests/test_sd_recovery.py` | `f53c0b58f2d246466fec5399cb1bea594e0d44e53c4f6412e0f6666c34298c36` |
| `tests/test_sd_recovery_connection.py` | `5a50349d15d479567c06a6dc6ba47ccb355d23c1291149709441f6d6188ae16a` |
| `tests/test_sd_recovery_public.py` | `a8c66c7fcc33dfc046c6c902dcbbaf2e7f828b3f33213336d775eda1ecbe35ff` |
