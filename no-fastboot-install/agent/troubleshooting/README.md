# M4 USB patch: historical issues and troubleshooting index

Updated: 2026-11-11. Covers 28 categories of issues actually encountered, for the Agent to consult as needed. This page publishes current conclusions, diagnostic bases and handling limits without uploading raw logs, p1 dumps, camera identifiers, private paths or full research histories.

## How the Agent uses this index

1. First query the original `job` in its original directory to get the build identity, failure stage, diagnostic code, write/cleanup state and current pending items.
2. Read [index.json](index.json) and find candidates by exact error, diagnostic code and stage; read only the matching category documents. There is no need to download all historical material every time.
3. Check the entry's "Check this round". A keyword match is only a clue; for example, `StageBind` may be a certificate, missing file or pending reboot and does not directly establish the cause. When several entries match, narrow the range with current evidence.
4. Once the cause is confirmed, handle it and recheck; with insufficient evidence, keep collecting the specific missing items. For entry defects or stale state, follow the [autonomous troubleshooting rules](../PROMPT.zh-CN.md#8-autonomous-diagnosis-repair-and-recovery) to inspect the corresponding source and repair the host-side issue.
5. Prompt separately for system authorization, Windows restart, camera restart and USB replug, and wait for a real reply. After handling, check the same task; do not write again just because the error is the same.
6. If the index is inaccessible, continue by querying the existing task and the current official recovery pending items; state that historical records could not be checked and do not invent old cases. Keep unmatched faults as new issues instead of forcing the most recent entry onto them.

`cause_status` describes the scope of historical evidence; `match_is_diagnosis=false` explicitly forbids treating search results as a confirmed diagnosis. After documentation updates, the actual current task result still governs.

## Do not confuse versions

| Series | Description |
|---|---|
| Historical desktop 1.00/1.0.1/1.02 | Historical versions mentioned in entries; not standalone Agent versions |
| Old experimental Agent `1.02-agent-20261110-r1`–`r6` | Development builds using desktop numbering; r5 completed on-machine hardware drills, r6 was offline speedup verification |
| Desktop / Agent **1.03** | Shared source; current Agent build `1.03-agent-20261111-r1` fixes original-task menu continuation after a stopped connection. This build has not yet had new clean-Windows/camera acceptance |
| | |

1.03 is provided as a [GitHub release asset](https://github.com/Erlla/sony-a7m4-custom-firmware/releases/tag/A7M4-Agent-ToolKit-V1.03); the [resource manifest](../resources.json) pins the current build's download URL, size and SHA-256, and the public ZIP check matches local delivery. This build still needs new clean-Windows/camera acceptance. The old experimental `1.02-agent-20261110-r1` has the known issues USB-022–024 on this page and is not for new write tasks; for existing tasks, first query in the original directory and recover according to currently allowed pending items; do not copy them to a new build to continue. When replacing the asset later, synchronize the resource manifest and acceptance scope.

## Look up by issue

| ID | Issue | Stage |
|---|---|---|
| [USB-001](setup.md#usb-001) | StageBind: certificate not trusted | Driver staging |
| [USB-002](setup.md#usb-002) | StageBind/Restore: Windows restart required | Driver binding or restore |
| [USB-003](setup.md#usb-003) | StageBind: driver file missing | Driver staging |
| [USB-004](setup.md#usb-004) | First-run setup: directory or task already exists | First-run setup |
| [USB-005](setup.md#usb-005) | Task definition misjudgment: account name and SID | First-run setup |
| [USB-006](setup.md#usb-006) | UAC cancelled or authorization window not yet confirmed | Background authorization |
| [USB-007](connection.md#usb-007) | USB string descriptor: no langid | Normal identity read |
| [USB-008](connection.md#usb-008) | Service mode 0336 cannot be uniquely enumerated | Service identity switch |
| [USB-009](connection.md#usb-009) | USBSTOR restored, but PMHOME/drive letter does not appear | Normal USB restore |
| [USB-010](connection.md#usb-010) | Can neither write nor restore | Abnormal recovery routing |
| [USB-011](connection.md#usb-011) | Another directory or desktop task has not finished | Task coordination |
| [USB-012](workflow.md#usb-012) | status.json missing or stuck on old failure page after startup | Local state loading |
| [USB-013](workflow.md#usb-013) | Failed to save snapshot or control record | Local files and state saving |
| [USB-014](workflow.md#usb-014) | Menu preparation cannot find old release manifest | Local menu packaging |
| [USB-015](workflow.md#usb-015) | No change for a long time after 705/766 or 766/766 | Local preparation after backup |
| [USB-016](workflow.md#usb-016) | libJiritsu differs from offline binding | Service library compatibility check |
| [USB-017](workflow.md#usb-017) | Unknown updater library | p1 content analysis |
| [USB-018](workflow.md#usb-018) | Native preread rejected phase 90 / error -2 | Read-only backup or menu preread |
| [USB-019](workflow.md#usb-019) | p1 complete, but menu not ready | Menu handoff |
| [USB-020](workflow.md#usb-020) | Software update menu grayed out | Camera menu observation |
| [USB-021](workflow.md#usb-021) | Update failed: 6 fast blinks, 8 slow blinks | User camera installation |
| [USB-022](agent.md#usb-022) | Agent doctor cannot detect an actually connected camera | Agent read-only enumeration |
| [USB-023](agent.md#usb-023) | Elevated background is still constrained by a Windows Job | Agent background launch |
| [USB-024](agent.md#usb-024) | Agent interpreter and Provider digests differ | Startup/Provider verification |
| [USB-025](agent.md#usb-025) | Slow progress query, authorization popup again on confirmation menu, contradictory prompts | Agent monitoring and guidance |
| [USB-026](security.md#usb-026) | Defender reports Bearfoos | System protection blocking |

## Maintenance rules

- Each entry keeps matching clues, historical cause, this-round checks, handling method and verification scope; unknown root causes are not written as fixed.
- When new evidence overturns an old recommendation, update the corresponding entry. The earlier practice of deleting ProgramData/state and retrying has been replaced by record-preserving initialization and recovery flows and is no longer recommended.
- Describe actual cases, simulation tests, clean-computer acceptance and physical camera writes separately. New-computer verification must not borrow leftover drivers, certificates, tasks or state from the development machine.
- The Agent may perform host-side repairs, targeted verification and archiving of stopped tasks based on the corresponding source and on-site evidence. Continue to use the project's patch and verification chain, and record local repair builds and migration bases.
- Keep source reports and summaries locally for traceability; public content keeps only sanitized conclusions. Before future problem contributions, first remove private logs, device identifiers and backups.

[Return to Agent prompt](../PROMPT.zh-CN.md)


- [USB-027: p1 complete, but menu cannot continue after restoring USB](agent.md#usb-027)

Affected standalone 1.00/1.01 r1 tasks for USB-027 can follow the [original-task continuation guide](../PROMPT.zh-CN.md#how-to-continue-when-p1-is-complete-and-the-menu-connection-stopped-103) to upgrade the original directory and generate fresh confirmation; this limited migration does not apply to old experimental or desktop tasks.


- [USB-028: Connection wait time and descriptor cause unclear](agent.md#usb-028)
