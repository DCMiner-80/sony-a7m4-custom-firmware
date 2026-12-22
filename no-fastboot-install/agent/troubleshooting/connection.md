# USB connection and recovery

[Back to index](README.md) · [Machine-readable issue index](index.json)

First verify the current job and build. The following are summarized historical lessons, not automatic diagnosis for new faults; handling always follows the current official entry's pending items.

<a id="usb-007"></a>
## USB-007 · USB string descriptor: no langid

**Match clues:** `The device has no langid`, `USB descriptor temporarily unreadable`, `Entity not found`, `backend -5`.

**Stage:** Normal identity read. **Cause status:** Multiple possible causes share the same symptom.

**Historical cause:** The old PyUSB path can swallow an underlying error and cache an empty LANGID; the same message may come from handle/enumeration, permissions, or a pending system restart, so insufficient administrator rights cannot be assumed directly.

**Check this round:** Read the `usb_identity` diagnostic, errno/backend_error, and the current StageBind `reboot_required`; confirm whether the failure occurred before the first backup or in the menu stage after p1 completed.

**Handling:** The current program only performs bounded descriptor re-enumeration; wait for its result. If a Windows restart is needed, follow USB-002; otherwise follow the current recovery pending item.

**Do not do this:** Do not hard-code 0x0409, use Windows text or old serial numbers to impersonate real identity, or repeatedly resend authentication or writes.

**Evidence and validation scope:** The 2026-10-28 GET_DESCRIPTOR failure has on-site evidence; another complete state on 11-06 also proves an unhandled restart requirement, and the two must not be merged into one root cause for every case.

<a id="usb-008"></a>
## USB-008 · Service mode 0336 cannot enumerate uniquely

**Match clues:** `Service 0336 did not enumerate uniquely`, `0336`, `service_count`.

**Stage:** Service identity switch. **Cause status:** Confirmed by historical cases.

**Historical cause:** In one new-PC case, the service device could not be enumerated after successful authentication: the old package covered only the normal PID, and the service PID had no driver. The old development PC relied on a driver left over from research, so the issue was not tested.

**Check this round:** Check whether normal identity authentication succeeded, the service enumeration count after switching, and the corresponding service-driver preparation result. Multiple devices and no devices at all are not the same problem.

**Handling:** Let the official tool prepare the complete normal/service driver group. If a session already exists, first finish or recover according to its result, then handle the permitted follow-up steps.

**Do not do this:** Do not repeatedly probe authentication, manually replace the driver with Zadig for an unknown driver, or treat success on the development PC as validation on a new PC.

**Evidence and validation scope:** The 2026-10-31 V2 old/new configuration comparison confirmed the cause; the dual-driver and missing coinstaller issues were then fixed separately.

<a id="usb-009"></a>
## USB-009 · USBSTOR restored, but PMHOME / drive letter did not appear

**Match clues:** `USBSTOR`, `PMHOME`, `WAITING_FOR_RESTART`, `USB_RESTORE_WAITING`, `Check the connected device`.

**Stage:** Normal USB recovery. **Cause status:** Multiple possible causes share the same symptom.

**Historical cause:** Switching the driver back, re-enumerating the device, and completing the camera firmware operation are different states. Historical cases repeatedly required a real replug before the normal connection could be confirmed.

**Check this round:** Look at `normal_usb_restored`, the original job's recovery state, whether the camera is still installing, and whether a Windows restart is explicitly required; a missing disk must not be used to infer that p1 writing failed.

**Handling:** Only when the current pending item allows it, clearly instruct the user to keep the camera on and replug USB, then wait for a reply; query the same recovery job afterward and do not re-dispatch. If a Windows restart is needed, use USB-002 instead.

**Do not do this:** Do not rewrite p1 just because there is no drive letter; do not misrecord the historical user's "replug" as proof of a camera restart.

**Evidence and validation scope:** Multiple rounds of user replugging and recovery receipts verified normal connection; specific future faults still depend on the current enumeration and pending items.

<a id="usb-010"></a>
## USB-010 · Neither writing nor recovery is possible

**Match clues:** `no writable material to check`, `write outcome not yet proven finished`, `cannot switch driver`, `DRIVER_BIND_OUTCOME_UNKNOWN`.

**Stage:** Exception recovery branching. **Cause status:** Multiple possible causes share the same symptom.

**Historical cause:** The old version treated pre-write failures such as initialization/descriptor errors as unknown writes, creating a loop because no writer material existed; a truly unknown write outcome also correctly triggers this limit.

**Check this round:** First check the failure stage, `device_started`, `firmware_write_attempted/written`, the start and final states of the reader/writer, and whether the menu started. A missing file or a single false field cannot replace complete proof.

**Handling:** Use the original job's official recovery branch. If a patch has a complete readback and the menu has not started, only continue the menu or recover the connection. If evidence is insufficient, collect the specific missing items and do not guess that it was a pre-write failure.

**Do not do this:** Do not delete state/claim/ProgramData, manually change passed/safe_to_restore, or rewrite in order to restore the connection.

**Evidence and validation scope:** The 2026-10-25 local JSON pre-write failure, the 10-28 descriptor and restart case, and the 11-06 initial bind error are different confirmed cases; they were fixed separately afterward.

<a id="usb-011"></a>
## USB-011 · Another directory or desktop task is unfinished

**Match clues:** `OTHER_INSTALLATION_PENDING`, `another tool directory still has an unfinished job`, `AI Agent job not finished`.

**Stage:** Job coordination. **Cause status:** Expected coordination protection.

**Historical cause:** Shared records prevent the Agent, desktop app or different extracted directories from operating on the same camera body at the same time; a new version directory cannot replace closing the original job.

**Check this round:** Check `original_tool_directory`, the original job, and whether there is a real completion/recovery result; do not guess the old job from the current new directory.

**Handling:** Return to the original directory and continue the original job with its official status/resume/recover-usb; if the original directory is missing, keep the shared record and document the missing items.

**Do not do this:** Do not automatically copy state to a new build, ignore old jobs just because the version changed to 1.00, or start two entries at once.

**Evidence and validation scope:** Shared jobs and independent build identity checks for the experimental Agent are covered; this is expected protection and must not be "fixed" to allow direct passage.
