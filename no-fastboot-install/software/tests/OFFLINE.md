# USB offline regression runner

Run from `no-fastboot-install/agent/source/` with Python 3.12+. No test framework installation is needed for source checks. The runner never downloads dependencies, prepares drivers or sends camera commands.

## Source scope

```powershell
py -3 -I -B tests\run_offline.py --source-only --report build\source.json --junit build\source.xml
```

The source suites exercise the actual checkout modules:

| Suite | Boundary covered |
|---|---|
| build-assets | Directory/ZIP copying, locked scope, copy-time changes and IO failures using inert text |
| release-build | Shared version mismatch, failed-build cleanup, preserved installations and Windows long paths |
| asset-export | Exact export, failed-export retry, HTTPS cache/digest/range/retry handling with inert bytes |
| camera-storage | Read-only storage ancestry with mocked Windows cmdlets: unlabelled cards, foreign PMHOME, unreadable roots and ambiguous/cyclic devices |
| normal-identity | Fake devices, advertised language selection, bounded retries, body mismatch and handle disposal |
| connection-stop | Pre-read stop classification, StageBind restart gating, library mismatch diagnostics and rejection of claimed/read/write-started recovery |
| reader-cleanup | Actual reader protocol with inert frames: failed-worker cleanup, bounded missing-cleanup wait, identity mismatches, saved proof and pre-write recovery |
| operation-session | Session records, preserved history, invalid identifiers and actual child-process inheritance |
| state-io | UTF-8/BOM, atomic publication, sharing-error retry deadlines, failed-write preservation and real Windows sharing |
| runner | Failed/missing worker records, timeouts, report semantics, real preflight/copy on inert current-layout fixtures, and mocked package dispatch |

Each suite runs in its own isolated Python process. Source tests use temporary paths and synthetic data; they do not load a USB library, import the camera workflow or build camera workers. Preflight regressions write a clearly inert `release.json` fixture with the current manifest schema, dependency-metadata version and three root documents. Small text files stand in for app/runtime content under fixture-only locks; no fixture executable is run and production dependency locks are unchanged. These tests call the actual preflight and copy/re-preflight functions, including tamper, missing-file, scope and content-validation failures. They do not validate a complete release. The fake descriptor tests check retry policy rather than PyUSB's real descriptor decoders; the latter remain covered by the package-level USB identity test.

Windows sharing tests are skipped explicitly on other operating systems. JSON and JUnit retain these skips; a source PASS does not imply those platform checks ran elsewhere. Only Windows execution has been exercised for this contribution.

## Package scope

```powershell
py -3 -I -B tests\run_offline.py --package D:\M4-build --report build\package.json --junit build\package.xml
```

Use only a trusted, locally built Windows package. The preflight uses code from this checkout to hash release files, require the supported manifest schema and the version in `dependencies.json`, verify the original nine dependency groups and compare packaged app content with this checkout. It does not import package code. These consistency checks are not publisher-signature authentication for the supplied EXE.

For each check, the runner copies only app/runtime/vendor/tools/licenses, the EXE, and the explicitly manifested root `README.md`, `THIRD_PARTY.md` and `使用说明.md` into a fresh temporary directory, checks the copy again, and executes the check there. Other root files are excluded. Original state, logs and backups are never copied into the test run or modified. Reports cannot be written inside the supplied package, app or tests directories.

The package catalogue includes native `--verify`, production C audit/IO fault injection with inert syscalls, USB recovery, pre-read connection recovery, clean driver setup, local failure, state IO, startup session, USB identity, both stock/user menu sealing, and Issue #9 boundary regressions. Connection recovery runs real journals, the workflow and UI routing with replaced device/driver boundaries: StageBind restart, descriptor failure, incompatible library and legacy bind refusal use driver-only recovery; reader/write-started states retain the existing evidence path. Clean setup runs the real installer/enrollment code with mocked Windows ACL, scheduler, native compiler and device boundaries in a temporary fixture; it also verifies the storage helper is bundled and pinned. Issue #9 exercises read-lease restrictions, the native trust root with explicitly inert temporary inputs, cross-process recovery exclusion and current-session UI state; it never executes an inert runtime or requests elevation. There is one shared specification rather than a hard-coded test count. Incomplete packages cannot be marked successful.

The independent Agent `1.00` ZIP and historical desktop `1.00` ZIP are different builds. Use only a source-aligned Agent package for package tests; an older desktop package may supply matching runtime assets but not its app. Mismatch diagnostics retain actual versions and hashes. Rebuild this checkout as described in [RELEASING.md](../RELEASING.md); do not normalize versions or change hashes to bypass preflight.

Tests are deliberately sequential. Each package check receives isolated `ProgramData`, and child processes cannot inherit `M4_TOOL_DATA_ROOT` or a camera session. `--timeout SECONDS` bounds each suite/check (default 900, maximum 3600); timeout cleanup targets only the owned test process tree. Output capture retains at most the final 64 KiB in the report. A failure in one check does not suppress the remaining checks.

Package-copy cleanup uses Windows extended paths without requiring a global long-path setting. A cleanup error marks that check as failed, preserves its child-process result, and allows the remaining checks and final JSON/JUnit reports to complete.

## Results

| Result | Exit | Meaning |
|---|---:|---|
| PASS | 0 | All requested checks passed; inspect scope and platform skips |
| FAIL | 1 | A requested check or consistency check failed |
| PARTIAL | 2 | No check failed, but required package checks are blocked |

With no scope option, source tests run and all configured package checks are explicitly blocked until `--package` is supplied. With `--source-only`, those checks are outside the requested scope. Neither mode establishes physical-camera safety or successful firmware installation; every report records `camera_validated=false`.

JSON reports use `m4-usb-offline-tests/1`, containing per-suite exit codes, timing, timeout flags, unit outcomes and blocked reasons. JUnit represents blocked package cases as skipped with a `BLOCKED` message and preserves worker failures even if some unit rows passed. Report/test artifacts belong in ignored `build/` or another local output directory, not Git.

The runner's package dispatch tests use mocks only to check orchestration. Their success is not evidence that a full package integration check ran. A genuine full locked package is still required to validate that path end to end.

## Summary

- `--source-only`: runs source regressions without a full runtime package, using standard-library unittest, temporary text / fake devices, and explicitly labelled inert manifest fixtures to verify preflight and copying; it does not execute fixture EXEs and does not mean a complete release package passed.
- Default run: source checks execute normally; complete-package checks each show BLOCKED and the overall result is PARTIAL, so a missing runtime is not misreported as a full pass.
- `--package`: only for a trusted locally built package; after the original dependency locks, release files and app source consistency preflight pass, each check uses an independent temporary copy and does not pollute the original directory or camera state.
- Reports support JSON and JUnit and retain failures, timeouts, platform skips and blocked reasons. Only Windows execution has been verified for this implementation; source tests passing does not mean the full EXE, real elevated deployment, or on-camera installation passed.
