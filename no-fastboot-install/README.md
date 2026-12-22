# Install firmware without Fastboot

[Modification mechanism and locations](IMPLEMENTATION.md) · [M4 Camera Tool guide](TOOL-1.0.0.md) · [Software source and build](software/README.md)

> [!IMPORTANT]
> **Before installation, confirm the camera model is Sony ILCE-7M4 (A7 IV / A7M4) and the firmware version is official Sony V6.02.**
>
> **Successful flashing has been reported on mainland China, Hong Kong, Japan and Canada-market A7M4 bodies. Compatibility is not guaranteed for regional versions other than mainland China.**

Use an ordinary USB data cable to prepare the update environment on the Sony ILCE-7M4, then let the camera install `BODYDATA.DAT` from the SD card. This flow needs no Multi-interface flashing cable, boot bridge or Fastboot entry. The camera must boot normally and enter USB mass-storage mode; this is not a replacement for recovery tools when the camera cannot boot.

Download the firmware installation package for this camera and the **M4 Camera Tool** from the project [Releases](https://github.com/Erlla/sony-a7m4-custom-firmware/releases).

The software actually modifies the updater environment partition p1. Before operating, keep a backup of this camera, use an original Sony battery, meet the updater's charge requirement and maintain stable power. The automatic p1 backup made by the tool is not a complete eMMC, calibration or separate CP NOR backup.

## 1. Android phone (Recommended · No PC / No drivers)

Use the **[A7IV USB Toolbox (`v0.1-release`)](https://github.com/xcsilent/a7iv-video-extensions/releases/tag/v0.1-release)** developed by [@xcsilent](https://github.com/xcsilent) (source: [`tools/a7iv_android_tool`](https://github.com/xcsilent/a7iv-video-extensions/tree/main/tools/a7iv_android_tool)), connecting the Android phone and camera directly through a USB-C OTG cable with no PC, no phone root and no Windows USB driver hassle:

1. Place the applicable `BODYDATA.DAT` in the **root of the card in slot 1**.
2. Install `A7IV-USB-Tool-v0.1-release.apk` on the phone, set the camera to USB Mass Storage mode (MSC), and connect it through a USB-C OTG cable.
3. In the tool, first back up `cnflasha1` and `nflasha2` to `A7IV_BACKUP/` on the camera's secondary card (with an automatically generated `.sha256`) or to the phone, then apply the updater verifier patch (and adjust the reported version number as needed).
4. Disconnect USB as prompted by the tool and complete the installation in the camera's **Version / Software Update**.

## 2. Windows desktop (M4 Camera Tool 1.03)

### 1. Put the firmware on the memory card

Download `BODYDATA.DAT` from the Release and put it directly in the **root of the card in slot 1**; no extraction is needed, and do not put it in a subfolder. Download and extract the camera tool separately; the tool does not read, validate or copy the installation package on the card.

### 2. Open the software and write the patch

Extract the M4 Camera Tool completely to a short directory, such as `D:\M4`. Turn the camera on, connect it to the computer in **USB Mass Storage mode**, and open `M4相机工具.exe`.

**The software needs administrator privileges; confirm the Windows administrator authorization. The first use needs to install related drivers and may take a long time; please wait patiently.**

Figure 1 shows the screen just after the software opens. After confirming the camera and connection are ready, tick **"相机已开机，USB 已连接，电量充足"** ("Camera is on, USB is connected, battery is sufficient") and click **"写入补丁"** ("Write patch"), then wait for the program to run.

![Figure 1: Initial software screen; tick the readiness option and click Write patch](images/tool-start.png)

The program completes backup, checks, on-demand writing and independent full readback. If prompted mid-way to reconnect USB, keep the camera on, unplug and replug as prompted and continue; do not update on the camera yet.

If p1 has completed but the menu connection fails, 1.03 offers "检查连接并继续菜单" ("Check connection and continue menu") and does not require rerunning the patch. Keep power and the connection stable and continue; the "恢复普通 USB" ("Restore normal USB") function can still be used independently when you need to restore the computer connection.

### 3. Unplug as prompted and update on the camera

Wait until **"可以拔下 USB 开始更新"** ("You can unplug USB and start the update") appears as in Figure 2, then keep the camera on and unplug USB, return to the shooting screen first, and then open the camera's **Version / Software Update**.

![Figure 2: Update environment ready; unplug USB as prompted and start the camera update](images/ready-to-update.png)

Check the target version on the camera update screen in Figure 3, select **"执行"** ("Execute"), and wait for the update to finish and the camera to restart automatically. The figure uses **6.02 → custom 6.01** as an example; 6.01 is this project's custom firmware label.

![Figure 3: Camera-side update confirmation screen, example 6.02 to custom 6.01](images/camera-update.png)

The menu window lasts about **10 minutes**; start the update within the remaining time shown by the software. **After the update starts, do not turn off the power or remove the memory card, and do not cut power because the computer-side countdown ends.**

### 4. Reconnect USB after the update ends

After the update completes and the camera boots normally, check the version, shooting, saving and playback, then reconnect USB to the computer, click **"更新已结束"** ("Update ended") shown in Figure 2, and in the dialog confirm that the camera has ended the update and entered the shooting screen.

The software displays **"本轮操作已结束"** ("This round of operation has ended") as in Figure 4. If you need to restore the camera storage connection on the computer, click **"恢复普通 USB"** ("Restore normal USB") and follow the software prompts.

![Figure 4: Operation ended; restore normal USB connection if needed](images/update-ended.png)

If the **"恢复任务仍在处理"** ("Recovery task is still processing") prompt appears as in Figure 5, keep the camera on, replug USB as prompted, click **"恢复普通 USB"** again, and wait for the software to confirm recovery.

![Figure 5: USB recovery still processing; replug USB as prompted and click Restore normal USB again](images/usb-reconnect.png)

"Update ended" only records your confirmation; it requires no USB connection and does not automatically verify the firmware installation result. Reconnecting USB is for the subsequent restoration of the computer storage connection; whether to restore is based on the software's later prompts. "Restore normal USB" does not restore official firmware.

## 3. macOS (Apple Silicon native port)

Use the **[Sumu559/sony-a7m4-tool-mac](https://github.com/Sumu559/sony-a7m4-tool-mac)** ported by [@Sumu559](https://github.com/Sumu559) and verified through the complete flow on A7M4 hardware (supports only Apple Silicon M1/M2/M3 and other arm64 Macs; Intel Macs are not supported):

1. Put the applicable `BODYDATA.DAT` in the **root of the card in slot 1**; go to [Releases](https://github.com/Sumu559/sony-a7m4-tool-mac/releases/latest), download the archive and extract it.
2. Double-click **`install.command`** for the first time to install dependencies and verify integrity automatically (internet required, about 1–3 minutes; if blocked by the system, right-click to open or run `xattr -cr <extracted directory>`).
3. Connect the camera to the Mac in USB Mass Storage mode (MSC). It is recommended to first double-click **`诊断连接.command`** ("Diagnose connection") for read-only verification, then double-click **`启动.command`** ("Start") (enter the login password in Terminal so `sudo` takes over the camera USB interface claimed by the system kernel), and follow the on-screen prompts to complete backup, patch writing and camera-side update.

## 4. AI Agent mode (Windows automated assistance · 1.03)

**Model recommendation: use [DeepSeek V4.1 Flash](https://api-docs.deepseek.com/news/news261017/), or a large model whose reasoning, coding and tool-calling ability is not lower than that level; the Agent must also have internet access, local file access and command execution ability.**

With a local AI Agent that can access the internet, access local files and run commands, copy the [user prompt](agent/USER_PROMPT.zh-CN.md) to start. Following the [full operating instructions](agent/PROMPT.zh-CN.md), the Agent downloads the tool, checks the environment, asks whether to download the latest applicable firmware package, provides the online self-download addresses for LUT and audio assets, and guides the user step by step; it waits for explicit consent before actually writing.

When you only need to restore the computer's normal USB connection, just say "仅恢复普通 USB" ("restore normal USB only"); it does not enter the firmware installation flow. See **[Agent entry](agent/README.md)** · [Standalone recovery](agent/USB_RECOVERY.zh-CN.md) · [Official runtime package](https://github.com/Erlla/sony-a7m4-custom-firmware/releases/tag/A7M4-Agent-ToolKit-V1.03) · [Agent source](software/README.md).

## Restore official firmware

To restore official firmware, the updater in the custom target package must retain correct re-update logic. With that condition satisfied, obtain an applicable official original package with an increased version yourself and install it through Sony's official update flow; there is no need to run the patch tool again. Acceptance of returning this camera to official 6.02 has been completed; see [validation notes](VALIDATION.md) for the specific conditions.

## Mechanism

Normal USB service entry runs a restricted native worker → fully reads and patches the current p1 update environment → temporarily releases two RAM menu version checks → the user executes the SD-card update on the camera.

The current receiver's signature status returns success **0**, the version Boolean check returns true **1**, and two other local version rejection results are changed to success. The two menu checks in the shooting system use temporary RAM modifications and do not permanently change the version page. For complete locations and bytes, see [IMPLEMENTATION.md](IMPLEMENTATION.md) and [patches.json](patches.json).

Retaining the original official signature bytes in the DAT does not mean the modified content still passes official RSA signature verification. Installing the modified package relies on the current receiver patch; it does not involve Sony's private key and does not generate a new valid official signature.

## Compatibility and software status

The tool judges compatibility by the actual updater, instructions and layout, not by a whitelist of version numbers displayed by the camera. Changing the version label usually does not require replacing the software; different critical code still stops the operation. It has not been verified that any version, any camera model or any DAT can be installed.

The tool has "写入补丁" ("Write patch") and "恢复普通 USB" ("Restore normal USB") entries; users place the package manually, and restoring official firmware is only documented. Each round keeps integrity checks, a complete p1 backup and an independent full readback after writing, and does not run full ARM64 emulation or fault simulation. Every reopen creates a new session and shows the initial screen; the previous state does not lock the new session; backups and logs are retained.

Download the complete portable package from [Releases](https://github.com/Erlla/sony-a7m4-custom-firmware/releases). This directory also provides the method, recipes, software notes and [software source and build entry](software/README.md) for developers to review or build themselves.

## Acknowledgements

- The no-Fastboot installation approach references the research and implementation ideas of the [YuuLuo/a7c2-camera-tools](https://github.com/YuuLuo/a7c2-camera-tools) project; thanks for making the related work public.
- Thanks to [@xcsilent](https://github.com/xcsilent) for providing the open-source Android USB-C OTG toolbox [A7IV USB Toolbox](https://github.com/xcsilent/a7iv-video-extensions/releases/tag/v0.1-release).
- Thanks to [@Sumu559](https://github.com/Sumu559) for providing the Apple Silicon macOS native port [sony-a7m4-tool-mac](https://github.com/Sumu559/sony-a7m4-tool-mac).
