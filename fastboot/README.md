# Fastboot maintenance scripts and boot files

**Flashing can damage the camera or lose data. Only for the Sony ILCE-7M4 (A7 IV / A7M4), with official V6.02 as the modification baseline. Back up your camera first, use a genuine Sony battery, and keep power connected while writing.**

The portable version supports Windows 10/11 x64 and bundles Python and its dependencies. You still need the Multi interface flashing cable and an RP2040-Zero. See [wiring instructions](../docs/wiring.md). Running from source requires Python 3.11+.

## Files and operations

| File or entry point | Purpose |
|---|---|
| [fastboot.bin](assets/fastboot.bin) | Fastboot service program loaded into camera RAM |
| [uart_boot.ino.uf2](assets/uart_boot.ino.uf2) | RP2040-Zero serial boot bridge; flash it once after holding BOOTSEL while plugging in |
| [Enter fastboot.bat](../advanced/进入fastboot.bat) | Starts the camera Fastboot service; does not read or flash partitions |
| [Exit fastboot and boot.bat](../advanced/退出fastboot开机.bat) | Sends reboot so the camera exits Fastboot |
| [Back up all data.bat](../advanced/备份全部数据.bat) | Saves all eMMC partitions exposed by the payload, including boot0/boot1, partition tables and checksums |
| [View or set firmware version.bat](../advanced/查看或设置固件版本.bat) | Shows the version, or changes the version number the camera reports |
| [Flash signature-bypass updater.bat](../advanced/刷入验签跳过版更新器.bat) | Generates a custom public key and verifyKey patch from the local backup, then flashes and reads back after confirmation |
| [Restore official signature public key.bat](../advanced/恢复官方验签公钥.bat) | Restores the updater public key and signature-verification code from an original official backup of the same camera |
| [One-click recovery from SD card.bat](../advanced/一键救砖_从SD卡恢复.bat) | When the camera is already in Fastboot, prepares the recovery flag and reboots so the in-camera updater reads BODYDATA.DAT from card slot 1 |
| [Check Fastboot connection only.bat](../advanced/只检查fastboot连接.bat) | Only enumerates the device and queries the model; does not read/write partitions or reboot |
| [Install Fastboot driver.bat](../advanced/安装Fastboot驱动.bat) | Opens the bundled WinUSB installer; the first install on a new PC needs administrator confirmation |

"All data" means the eMMC partitions this payload can read. The independent CP NOR, other MCUs and all hardware state are outside that backup. Version modification only changes the reported version and does not install other firmware features. The custom public key is used for RSA signature verification of update packages; the verifyKey patch does not remove that RSA verification.

## Environment setup

### Portable version

Extract the portable ZIP completely and double-click the matching BAT file. No system Python install, library downloads or PATH setup is needed. The package already contains the PC-side Fastboot tools, matching DLLs, SquashFS tools, Python and dependency libraries, with a registered resource manifest. `setup.bat` only checks resources in the portable package.

If the correct driver is already installed, you can run directly. On a new PC, after the camera enters Fastboot, run "Install Fastboot driver"; in Zadig choose **Device → Load Preset Device**, load the bundled `vendor/local/driver/A7M4-Fastboot.cfg`, confirm **VID 18D1 / PID 4EE0** and **WinUSB**, then install. Installation needs administrator approval; after it completes, run the read-only connection check. The preset includes the device interface GUID required by Fastboot, so driver signature enforcement does not need to be disabled.

The portable package carries component licenses and corresponding source for GPL/LGPL tools. The source package still needs resources prepared manually as described below.

### Source package

1. Extract the Release archive completely and double-click `setup.bat` in the root to install Python dependencies.
2. Prepare the Windows tools and license files for [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools), [Google USB Driver](https://developer.android.com/studio/run/win-usb) and [squashfs-tools-ng 1.3.2](https://github.com/AgentD/squashfs-tools-ng/tree/v1.3.2) yourself. These external distributions are not repackaged.
3. Register the resources (replace paths with actual local directories):

```powershell
.\.venv\Scripts\python.exe tools/prepare_fastboot_resources.py --platform-tools C:/tools/platform-tools --usb-driver C:/tools/usb_driver --squashfs C:/tools/squashfs-tools-ng
.\.venv\Scripts\python.exe -m a7m4 doctor
```

The SquashFS directory can contain the EXE/DLL files directly, or use the `bin/` layout of its original distribution. See [environment setup](../docs/setup.md) for full resource requirements. UART_TX in the UF2 is a historical build option; these maintenance entry points only use boot-bridge commands 1–5 and do not provide interactive UART transmission.

## Order of use

Enter Fastboot → Back up all data → View/set version or modify the updater as needed → Exit Fastboot.

Entry points that modify the camera first complete a backup of all eMMC partitions during the current connection, then show the pending writes and require you to type a confirmation string. No prebuilt camera partition images are distributed with the package. To restore official signature verification, choose a complete backup of the same camera made before modification that has the official public key and original verification code; a modified backup cannot serve as the official original.

Source code is in [a7m4](../a7m4/) and [source](source/). See [SOURCES.md](SOURCES.md) for the origin, build materials and license scope of the boot files, and [assets/manifest.json](assets/manifest.json) for file identities.

## Recovery from SD card

First confirm the camera is in Fastboot and put a suitable `BODYDATA.DAT` in the root of card slot 1. Run "Check Fastboot connection only" to confirm the connection, then run "One-click recovery from SD card". The script backs up the six partitions needed for recovery, verifies the update environment, prepares and writes the recovery flag, reads everything back, and then reboots. This recovery backup is not a full eMMC backup.

This entry point has no second interactive confirmation. It only accepts the exact update environment listed in the built-in configuration and cannot cover every cause of bricking; the package does not include a firmware DAT. See the [one-click recovery guide](../methods/00-sd-recovery/README.md) for conditions and state descriptions.

## Command line

```powershell
python -m a7m4 install-driver
python -m a7m4 enter
python -m a7m4 maintain --action backup --already-fastboot
python -m a7m4 maintain --action set_version --already-fastboot
python -m a7m4 maintain --action unlock --already-fastboot
python -m a7m4 maintain --action restore_official --already-fastboot
python -m a7m4 exit
```

The portable package uses `runtime/python/python.exe` in place of `python` above.
