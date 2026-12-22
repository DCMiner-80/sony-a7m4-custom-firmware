# M4 Desktop and Agent 1.03

- The desktop app and Agent build from the same source, so fixes for the two entry points are not out of sync.
- Normal USB waiting now polls inside one background process and produces a single snapshot at the end; the drive letter no longer has to return before continuing the menu.
- When p1 is complete but the menu session has not started, you can check the connection and continue only the menu, or independently recover USB; p1 writing is not dispatched again.
- Error summaries preserve the real stage, device/LANGID/identity string differences, errno and libusb error codes; transfer errors are not directly inferred to mean firmware corruption.
- Qualified stopped standalone Agent 1.00/1.01 tasks can be upgraded in their original directory with state preserved and a new confirmation generated; active tasks or tasks with unknown results are not re-dispatched.
- The download helper keeps a UTF-8 BOM for Chinese parsing compatibility with Windows PowerShell 5.1.

Validation: 211 source test cases, 16 package-level checks, 8 inert download checks passed, and 21 PowerShell files parsed under 5.1. Package-level checks include the native launch chain, first-use setup substitute, driver reuse/recovery, stock/user menu paths and actual desktop control routing. Development regressions use substitutes and do not appear in the user's normal patch operation.

No new clean-Windows or physical-camera installation acceptance was done in this round; the full backup and independent readback remain, and this does not guarantee that all USB hardware problems are solved. See [VALIDATION-1.03.json](VALIDATION-1.03.json) for the detailed scope.

Source is now maintained in one place under no-fastboot-install/software/; the old agent/source/ keeps only a migration entry. The original prompt link is unchanged. The A7C2 reference project's current commit matches the earlier research; this round completes host polling, continuation and diagnostics without copying model-specific protocols.
