# Setup, authorization and StageBind

[Back to index](README.md) · [Machine search index](index.json)

First check the current task and build. The following is summarized historical experience, not an automatic diagnosis of a new fault; handling always follows the pending items of the current official entry point.

<a id="usb-001"></a>
## USB-001 · StageBind: certificate not trusted

**Matching clues:** `StageBind`, `0x800B0109`, `-2146762487`, `CERT_E_UNTRUSTEDROOT`.

**Stage:** driver staging. **Cause status:** confirmed in historical cases.

**Historical cause:** a new-PC log proved that the driver signature chain was not trusted and the failure occurred in the staging stage; this is separate from Defender's Bearfoos alert.

**Check this round:** read the original StageBind task result and the raw values and stage in stage.log/stage_error.log; the presence of a StageBind title alone does not justify applying this conclusion.

**Handling:** explain the purpose of the libwdi public-key certificate through the current official setup pending item and wait for the user's explicit choice in the system authorization window; after cancellation, continue with the new pending item. Recovery uses only the original task entry points allowed by the program.

**Do not:** manually import unknown certificates, disable signature checks, or retry after deleting the task; a mutation flag being true does not mean binding or writing has succeeded.

**Evidence and validation scope:** an actual archive on 2026-10-31 confirmed the cause; certificate authorization and routing went through isolated tests. This cannot guarantee that all Windows policies accept this driver.

<a id="usb-002"></a>
## USB-002 · StageBind/Restore: Windows restart required

**Matching clues:** `reboot_required`, `3010`, `WINDOWS_RESTART_REQUIRED`, `USB_RESTORE_WINDOWS_RESTART`.

**Stage:** driver binding or restoration. **Cause status:** confirmed in historical cases.

**Historical cause:** a historical StageBind had already returned reboot_required=true while the old host kept reading descriptors; another recovery task returned 3010 and was misclassified as a failure.

**Check this round:** check the current original task's reboot_required, uninstall_exit_code, the program's restart pending item and post-restart confirmation; do not look only for the USBSTOR string.

**Handling:** clearly ask the user to save their computer work and choose "Restart" in Windows; wait for a real reply, then query the same task in the original directory and continue according to the pending item.

**Do not:** reopening the software, restarting the camera or re-plugging USB cannot replace a Windows restart; do not let the Agent restart the computer automatically or repeatedly dispatch driver tasks.

**Evidence and validation scope:** confirmed by actual records on 2026-10-28 and 11-06; later fixes distinguish restart, re-enumeration and unknown writes.

<a id="usb-003"></a>
## USB-003 · StageBind: driver file missing

**Matching clues:** `stage_svc.log`, `WdfCoInstaller01011.dll`, `WinUSBCoInstaller2.dll`, `The system cannot find the file specified`.

**Stage:** driver staging. **Cause status:** confirmed in historical cases.

**Historical cause:** an old service driver package included only INF/CAT and lacked the amd64 coinstaller that the INF depends on; it was later found that the deployer also did not create its parent directory. Return code 2 alone is not a unique diagnosis.

**Check this round:** check the staging object, missing file name and whether the process stopped during the deployment copy stage according to the error record; read the logs and do not require the Agent to recompute hashes of the entire extracted directory.

**Handling:** use the complete repair package pinned by the resource manifest; when no task is active, extract the same verified ZIP to a new short directory. For an existing task, check the original record first; formal setup handles remnants.

**Do not:** assemble DLLs from forums, modify INF/CAT, or treat directory existence as completed setup.

**Evidence and validation scope:** a controlled pnputil layout comparison on 2026-10-31 confirmed the missing file; later logs corrected the earlier misjudgment of "already installed successfully".

<a id="usb-004"></a>
## USB-004 · First setup: directory or task already exists

**Matching clues:** `A task folder already exists`, `An installation already exists`, `refusing replacement`.

**Stage:** first setup. **Cause status:** confirmed in historical cases.

**Historical cause:** old setup was not repeatable: an earlier interruption left a directory behind, or the task directory already existed but was not fully registered. Directory existence does not prove that a camera operation occurred.

**Check this round:** query setup receipts, device_started, whether the task is running and failed_fields; distinguish reusable matching configuration, empty/partial configuration and unknown active tasks.

**Handling:** current formal setup checks matching configuration and creates missing tasks; retry setup according to the pending item without restarting camera tasks that were already dispatched.

**Do not:** follow the earlier advice to "delete ProgramData, task directories, enrollment". It has been replaced by later setup fixes that preserve records.

**Evidence and validation scope:** V4/V5 screenshots and archives confirmed it; on 2026-11-01 a fully isolated setup covered interruption and existing tasks; simulation is not equivalent to a fresh real Windows machine.

<a id="usb-005"></a>
## USB-005 · Task definition misjudgment: account name and SID

**Matching clues:** `Unexpected task definition`, `task_checks`, `principal_resolved`, `failed_fields`.

**Stage:** first setup. **Cause status:** confirmed in historical cases.

**Historical cause:** V6 compared the account name returned by Windows directly as a string with the SID used at registration; the real task service reads the same user back as an account name. There may also be other real definition differences.

**Check this round:** look at failed_fields in task_checks and distinguish principal-only representation differences from mismatched actions, paths, users or triggers.

**Handling:** use a build that includes SID normalization and continue with formal setup; if fields still differ, keep the specific fields for maintainer review.

**Do not:** delete and recreate just because task names match, and do not relax checks on other users or unknown task actions.

**Evidence and validation scope:** on 2026-11-01 it was reproduced read-only and normalization was verified on the real Windows task service; the reference task was not changed.

<a id="usb-006"></a>
## USB-006 · UAC cancelled or authorization window not yet confirmed

**Matching clues:** `ADMIN_CANCELLED`, `1223`, `AWAITING_SYSTEM_AUTHORIZATION`, `first use`.

**Stage:** background authorization. **Cause status:** multiple possible causes for the same symptom.

**Historical cause:** cancellation, an unhandled system window and protected background launch failure must be distinguished. Waiting for authorization itself is not a write failure, and a command timeout does not prove the background has stopped.

**Check this round:** check the same job's pending, launch-error, dispatch and raw winerror. Continue with a new request ID only after an explicit ADMIN_CANCELLED.

**Handling:** tell the user which Windows window needs confirmation and why; wait for a real reply and continue with the program's current command. If still waiting, only query the original task.

**Do not:** click UAC on the user's behalf, automatically agree to certificates, repeatedly start, or map an earlier "agree" to a new pending.id.

**Evidence and validation scope:** the Agent state machine covers cancellation and an independent background; historical drills did re-request authorization.
