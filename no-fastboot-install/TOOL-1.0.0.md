# M4 Camera Tool

The software is for users who prepare the installation package manually: put the package on slot 1 → connect to the computer over USB → **Write Patch** → unplug when prompted → run the update on the camera. For steps, see [README](README.md).

## Current Features

| Entry | Purpose |
|---|---|
| Write Patch | Fully back up the current p1, check the actual content, patch as needed and perform an independent full read, then prepare the time-limited update menu |
| Restore Normal USB | After startup, directly check and restore the normal Windows connection; existing pending tasks are checked along the original evidence flow without rewriting the patch or starting the menu |
| View Log / Open Run Records | View backups and records created on this computer |

The software has no "Camera" or "Firmware File" sidebar and no button to restore official firmware. It does not read, find, hash-check or copy SD-card installation packages, and it does not ask you to change software when you change the target package.

The version shown by the camera is not an allowlist; it stops when actual key code or layout is incompatible. A correct patch does not need to be written again, but it still needs a readback check. Normal operation keeps integrity checks, full backup and independent full readback after writing; it does not run full ARM64 emulation or simulated disconnect, short-write or rollback-failure tests.

## First-Time Setup and Connection Recovery

First launch requires the normal Windows administrator UAC prompt for local driver helper setup. The software does not confirm UAC automatically. Each run directory is bound to a local user and camera; a new user must start from a clean distribution package and cannot use someone else's binding, partition backup or historical tasks.

When prompted to reconnect USB, keep the camera on and replug the cable; the software then confirms the connection. Restoring normal USB handles only communication and driver state; it does not restore official firmware.

If creating the initial record on the computer fails, the software first checks whether device steps have not started, then closes the local failure and allows standalone connection recovery, without requiring write material that was never generated. A brief state-file lock only retries local JSON publication; device operations are not submitted twice.

When the write result is unknown, first check the native result and the backup, and if needed perform an independent full p1 readback; restore the driver only after confirming. A readback mismatch or an unknown driver-task result still stops the flow; do not delete state files to force another write.

## Opening the Software Again

Each launch creates a new session and shows the initial "Write Patch" screen; backups and logs are kept. A new patch operation re-reads the camera and does not reuse previous write material. If a cross-session USB recovery is still running or its result is unconfirmed, only the original task is checked and it is not scheduled again. If the camera is updating, wait for the update to finish first.

## Restoring Official 6.02

The updater inside the custom target package must have correct re-update logic and follow the official upgrade version order; this tool has installed official 6.02 from such custom firmware through the normal menu without running the patch tool again. Check the version, shooting, saving and playback on the camera; the tool itself does not decide whether the final DAT was installed successfully.

## Distribution Status

The current [Release](https://github.com/Erlla/sony-a7m4-custom-firmware/releases) portable package shows **1.00** in its interface; the repository source uses the **1.0.1** version identifier. For direct use, download the Release portable package; [software source and build guide](software/README.md) is for review or self-building, with third-party runtime components obtained separately.

When purely local menu preparation fails, the complete patch and readback evidence are still kept and the interface offers "Continue Preparing Update Menu"; when a menu plan already exists or execution has started it is not resent automatically. Starting the patch again and continuing the menu are different operations.
