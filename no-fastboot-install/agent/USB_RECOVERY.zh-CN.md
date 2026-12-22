# Restore normal USB connection only

Applies to M4 Agent tool 1.03. This mode only handles Windows normal USB driver and connection recovery. It does not back up or write p1, prepare the update menu, or install firmware, and it does not need BODYDATA.DAT, LUT or sound files.

## Copy to the Agent

> Follow this project's official Agent workflow to restore only the camera's normal USB connection. After obtaining and verifying the tool package specified by the resource manifest, query existing jobs first, then use the `--agent recover-usb` entry. Do not run patching, menu preparation or firmware installation; no firmware or media downloads are needed. For system authorization, USB replugging, Windows restart or camera actions, clearly prompt me and wait for my reply. After recovery, query the original job and confirm the normal connection; on errors, consult the historical issue library and keep existing records.

Give this text together with the [main prompt link](PROMPT.zh-CN.md) to an Agent that can operate the local terminal.

## Agent execution order

1. Obtain the Windows x64 tool package according to the [resource manifest](resources.json), verify the whole ZIP's size and SHA-256, then extract it. Prefer reusing an existing original job directory; do not overwrite state, and do not hash the extracted contents file by file again.
2. Query existing jobs with the official entry `M4相机工具.exe --agent status`. **This mode does not start with doctor**: in the current version, doctor creates a patch-confirmation pending item when idle and a camera is detected. Restoring USB only does not need that item.
3. Call `M4相机工具.exe --agent recover-usb`. Without a job ID, the command only shows existing unfinished jobs, or creates a recovery confirmation when idle; this step does not switch the driver immediately.
4. If the current pending item is recovery, confirm with the user that the camera is connected and no firmware installation or other camera task is running. Wait for a real reply, then use the returned `commands[].arguments` to execute the recovery command with the current `job` and `pending.id`. The first run may need Windows administrator authorization; explain the purpose and wait for the user to confirm in the system window.
5. Query the same job while the background work runs; use `monitor_arguments` when present. Only prompt for replug, Windows restart or camera restart when the current pending item requires it, and continue after the reply. If the driver is restored but the drive letter has not appeared, do not re-dispatch recovery, and do not rewrite p1.
6. Report success only after the query result explicitly shows `normal_usb_restored=true`. Exit code 0, `query_ok=true`, or USBSTOR alone cannot replace this result. Stop when recovery ends; do not automatically start patching or installation.

## When an existing job exists

- If a job in another directory or on the desktop side is unfinished: query the job in the returned original directory; do not start a new recovery in a new directory.
- If the original job currently allows recovery: use the corresponding pending item; do not create another writer job.
- The 1.03 `MENU_CONNECTION_STOPPED` pending item offers both `continue-menu` and `restore-usb`. For USB-only recovery, choose only `restore-usb` and submit with the returned resume parameters; do not treat `continue-menu` as a recovery operation.
- If the reply is a write confirmation, a continue menu without a recovery option, or an outcome to be reviewed: **do not submit these operations for USB recovery**. The current version does not force an arbitrary unfinished job into standalone recovery; first check the state and reason. If the recovery entry is blocked by a state misclassification or launch defect, follow the [autonomous troubleshooting rules](PROMPT.zh-CN.md#8-autonomous-diagnosis-repair-and-recovery) to check the source and current-run evidence, fix host-side cleanup, and then continue standalone recovery.
- If the camera is still installing: wait for installation to finish and for user feedback; do not interrupt installation to restore the PC drive letter.

## Where to look on errors

Search the [historical issue index](troubleshooting/index.json) first, then check the current evidence:

- [USBSTOR is back but PMHOME / drive letter has not appeared](troubleshooting/connection.md#usb-009).
- [Recovery is blocked by write state](troubleshooting/connection.md#usb-010).
- [Another directory still has an unfinished job](troubleshooting/connection.md#usb-011).
- [Windows restart is explicitly requested](troubleshooting/setup.md#usb-002).

USB-only recovery does not automatically solve every hardware connection problem. Explain step by step when user action is needed, and keep unknown causes marked as unknown.
