# Agent launch and progress

[Back to index](README.md) · [Machine-readable search index](index.json)

First check the current task and build, then validate historical clues with this round's evidence. If the entry point itself is defective, trace the source, fix the host-side logic and verify per the [autonomous troubleshooting rules](../PROMPT.zh-CN.md#8-autonomous-diagnosis-repair-and-recovery).

<a id="usb-022"></a>
## USB-022 · Agent doctor cannot detect a camera that is actually connected

**Matching clues:** `CONNECTION_REQUIRED`, `normal_count`, `PnP`, `正则`, `UTF-8`.

**Stage:** Agent read-only enumeration. **Cause status:** Multiple possible causes for the same symptom.

**Historical cause:** An ordinary Python string in the old experimental Agent affected PowerShell USB regex escaping/diagnostic encoding, which previously caused detection or output anomalies; future "not connected" and multiple-device cases also correctly return a connection requirement.

**What to check this round:** Check build_id, normal/service enumeration counts and the raw read-only enumeration error; whether a device task was entered is determined by the current state.

**Handling:** Use a build containing the fix via the resource manifest; for a real connection problem, set normal mass storage per the user's pending item and recheck. Only with no active task, use the new build in a new directory.

**Do not do this:** Do not run unknown USB scripts, modify the regex inside the on-site package to bypass startup checks, or clear old state.

**Evidence and validation scope:** Drilling localization on 2026-11-10; the fix is included in experimental r5/r6 and the standalone Agent 1.00 local build; do not infer from a same-named Release tag that old attachments were updated.

<a id="usb-023"></a>
## USB-023 · Elevated background is still constrained by a Windows Job

Matching clues include `LAUNCH_FAILED`, `launch-error.json`, `IsProcessInJob`, `BREAKAWAY` and the literal message `Windows 独立后台仍受进程作业约束，未开始相机操作。` ("The independent Windows background process is still constrained by a process job; camera operation has not started.").

### Confirmed execution location

In `1.03-agent-20261111-r1`, `Launcher.cs` first verifies administrator identity, then checks the Job. If the first check finds an owning Job, it starts an independent process via WMI; if the independent process still returns attached, it throws the error above. This error occurs before starting the Python worker and has not yet entered that dispatch's driver and p1 operations. When matching, check the original build_id, dispatch and complete error text.

That build's `status_result` overrides status, message and diagnostic only when returning JSON. The persistent record may still be `DISPATCHING/AWAITING_SYSTEM_AUTHORIZATION`, next_step still requests a query, and doctor returns the old state again. When this source path matches, the administrator check has already passed; next, handle background launch and state cleanup.

`IsProcessInJob` with a null JobHandle checks whether the process belongs to any Job. Also check the actual restrictions and process lifetime to determine whether host shutdown terminates the background process. [Microsoft API documentation](https://learn.microsoft.com/en-us/windows/win32/api/jobapi/nf-jobapi-isprocessinjob), [Job lifetime documentation](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects)

### How the Agent should continue

1. Check the same dispatch's launch-error, worker claim, session records, related processes and shared task records. Confirm from the source what actually executed before the error.
2. Read the current host, parent process chain, Job restrictions and WMI return result, and form concrete hypotheses for the background launch. First use an inert worker to verify the launch path including the actual elevation flow and survival after the parent process exits.
3. Per Section 8 of the main prompt, fix launch and termination state cleanup in a source copy, reuse the protected entry point, and give a local build identifier and targeted test results.
4. When, after confirming no device operation started and the related processes have all ended, keep the original dispatch evidence, archive the invalid active state, and create a new attempt. 1.03 r1 currently lacks a generic failure-archive interface; implement the corresponding fix first.

Existing logs record only the error text and dispatch; host name, parent chain, Job restrictions and WMI process information need to be captured on the affected PC. The earlier r5 local installation success and subsequent inert tests cover their own actual execution environments. This entry records the localized 1.03 fault and troubleshooting path; program fixes and field-validation progress must be recorded separately.

<a id="usb-024"></a>
## USB-024 · Agent interpreter and Provider summary mismatch

**Matching clues:** `pythonw.exe`, `python.exe`, `解释器`, `runtime`, `digest`, `摘要`.

**Stage:** Launch/Provider verification. **Cause status:** Historical case confirmed.

**Historical cause:** The old experimental Agent background used pythonw.exe, but the Provider bound python.exe; this is not a permission problem that can be solved by changing the expected digest.

**What to check this round:** Compare the explicit verification error, the selected interpreter and this build identifier; a generic "integrity failure" alone cannot identify this item.

**Handling:** Use an official build that correctly distinguishes Agent python.exe from GUI pythonw.exe. End the original task according to the query/recovery result first; do not mix in new package state.

**Do not do this:** Do not manually replace the interpreter, modify the Provider/release hash, or skip verification.

**Evidence and validation scope:** Experimental r5 fixed this and completed the local camera flow; standalone Agent 1.00 uses the same fixed entry point.

<a id="usb-025"></a>
## USB-025 · Slow progress queries, authorization prompt again during menu confirmation, contradictory prompts

**Matching clues:** `monitor_arguments`, `--watch`, `无需操作`, `管理员授权`, `766/766`.

**Stage:** Agent monitoring and guidance. **Cause status:** Historical case confirmed.

**Historical cause:** The old prompt restarted the full entry every 3–5 seconds; menu observation also dispatched an administrator background process; the old Reporter could retain the previous stage's progress or append "no action needed" to an authorization message.

**What to check this round:** Check whether the current build returns monitor_arguments, real pending and progress. Download ZIP verification and the program's internal startup check are two different levels.

**Handling:** When monitor_arguments is present, use it directly; after JSONL monitoring ends (at most 45 seconds), query the original task. When an old build lacks this field, use the original status and do not guess new arguments. Menu feedback submits only the current resume; user actions still wait for a real reply.

**Do not do this:** Do not concurrently dispatch multiple monitoring/write jobs, do not hash each file additionally or repeat --verify, and do not interpret exit code 0 as successful camera installation.

**Evidence and validation scope:** Added in experimental r6 and passed source, official entry and two menu package-level checks; offline preparation time dropped by about 46%, which is not whole-camera installation time.

<a id="usb-027"></a>
## USB-027 · p1 completed, but no menu continuation entry after normal USB restoration

**Matching clues:** `MENU_CONNECTION_STOPPED`, `P1_COMPLETE`, `normal_usb_restored=false`, Issue #24/#25.

**Stage and cause:** Menu pre-check after p1 verification. Standalone r1 routes this state to USB recovery and ends the recovery task after recovery succeeds; there is no path back to menu preparation. A readable PC card cannot automatically update the program's verification fields. The original USB identity failure cause still needs on-site evidence and cannot be inferred from this entry's keywords.

**What to check this round:** Original job, build_id, complete p1 result, menu stopped_before_session/safe_to_restore, window_started/preread_started/installation_may_be_running, and whether either menu job already has a claim. A camera that has already installed the target DAT, a started window, or an unknown write result is outside this continuation scope.

**Handling:** Per the 1.03 original-task continuation guide in the official prompt, keep the original directory and state, upgrade, then run `--agent status <original job>` and `--agent resume <original job>` to obtain current user confirmation; 1.03 can first check the connection and continue the menu, or choose standalone USB recovery. The tool keeps patch_run, creates a new menu attempt, fully pre-reads the current p1 again, and does not re-dispatch the p1 writer.

**Boundaries:** Do not delete the old plan, claim or state, do not change phase, and do not treat USB_RESTORE_COMPLETE as successful installation. Old desktop tasks are not Agent jobs and cannot directly use this command. The fix passed source and in-package substitute-boundary regression; it did not replace real camera and clean-Windows acceptance.


<a id="usb-028"></a>
## USB-028 · Slow connection wait or descriptor errors cannot locate the stage

**Matching clues:** USB_IDENTITY_UNAVAILABLE, MENU_COMMUNICATION_PENDING, WINDOWS_SNAPSHOT_TIMEOUT, LIBUSB_ERROR_ACCESS/BUSY/TIMEOUT/PIPE/NO_DEVICE.

**Cause and scope:** The old wait loop repeatedly started PowerShell, captured and verified a full snapshot, and one snapshot enumerated normal and service identities separately; this increased host overhead, and the two counts could come from different instants. Old descriptor errors always said "menu not prepared", even if they occurred before the backup.

**1.03 handling:** Poll PnP within one PowerShell process, enumerate once per round, and save only one snapshot at the end; do not scan storage drive letters. Descriptor diagnostics provide the actual stage, failure_kind, errno, backend_error_code, attempts and elapsed_seconds. When a menu connection stops, redo only the menu steps that have not started.

**Checks this round:** code and stage, same-machine identity, normal/service enumeration, whether p1 completed, whether the window and write started, and the current pending item. Codes such as ACCESS alone cannot prove that Defender, a cable or a particular driver caused the issue. First check the connection/recovery per the program; do not automatically re-authenticate or resend upload, START or COMMIT.

**Validation boundaries:** Inert PnP fixtures cover service → briefly disappears → normal, multiple devices, timeout and disabled storage scan; source and package regression verify routing and old tasks. There is no new clean Windows or camera measurement, and no whole-camera flashing speedup percentage conclusion.
