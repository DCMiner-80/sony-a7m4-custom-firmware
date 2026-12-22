# M4 Agent tool 1.03

**Model recommendation: use [DeepSeek V4.1 Flash](https://api-docs.deepseek.com/news/news260910/), or a large model whose reasoning, coding and tool-calling ability is at least at that level; the Agent must also have internet access, local file access and command execution.**

Let a local AI Agent download the tool, check the connection, prepare the camera update environment and guide you step by step. It can also restore only the Windows normal USB driver. Supports Windows x64; the PC does not need Python, Git or a compiler installed. Cloud chats cannot directly operate local USB.

[Official runtime package](https://github.com/Erlla/sony-a7m4-custom-firmware/releases/tag/A7M4-Agent-ToolKit-V1.03) · [Full operating prompt](PROMPT.zh-CN.md) · [Resource manifest](resources.json) · [Source and build](../software/README.md)

## Copy for the Agent

```text
First remind me: I recommend DeepSeek V4.1 Flash or a large model of at least comparable ability, and the Agent must support internet access, local file access and command execution.

Please read and follow the project's latest Agent operating instructions in full:
https://github.com/Erlla/sony-a7m4-custom-firmware/blob/main/no-fastboot-install/agent/PROMPT.zh-CN.md

Please help me operate my Sony A7M4. If I have not stated the purpose, first ask whether this time is "install firmware" or "restore normal USB only", then run the corresponding flow.

When installing firmware, first ask whether I need to download the latest applicable modified firmware (BODYDATA.DAT), and wait for my choice before downloading. After downloading, tell me the file location and how to place it on the memory card; LUT and audio files are no longer bundled in the Release, so tell me the download URLs to get them myself (LUT: https://hearts-ace.github.io/sony-a7r5-custom-firmware/#m4 and https://erlla.github.io/sony-a7m4-custom-firmware/ ; audio: https://erlla.github.io/sony-a7m4-custom-firmware/sounds.html ) and the memory card placement directories; after installation, introduce feature usage according to the actual firmware version.

When preparing the installation, prompt me to go to the camera's MENU → Setup → USB → USB Connection Mode and set it to "Mass Storage (MSC)", then connect to the PC, and wait for me to confirm the setting and connection are complete.

Explain current progress and what I need to do in short English throughout. Wait for my explicit consent before actually writing patches; when system authorization, USB plugging/unplugging or a restart is needed, clearly state the exact action and wait for my reply.

When a problem occurs, proactively investigate using this round's logs, the corresponding build source and the historical issue database, fix verifiable host-side problems and recheck. After confirming the old task has ended and no device operation has started, you may keep the original records, archive invalid states and create a new attempt; if the patch has already completed, continue the following steps. Record the basis and result of each attempt, and keep progressing to completion or a clear specific blocker. When restoring USB only, use the standalone recovery flow.
```

You can also share [this user prompt](USER_PROMPT.zh-CN.md). The full operating instructions still use the original link, so no new entry point is needed later.

## What you need to do

1. When installing firmware, tell the Agent the camera version and body region, and choose whether to download the latest applicable firmware `BODYDATA.DAT`; LUT and audio assets are downloaded by the user from the online filter library and audio library; for usage scope see the [installation guide](../README.md).
2. As prompted, put the applicable `BODYDATA.DAT` into the root of slot 1 and use an original battery with sufficient charge. Go to the camera's MENU → Setup → USB → USB Connection Mode, set it to "Mass Storage (MSC)", then connect to the PC and tell the Agent you are done.
3. The Agent first explains backup, on-demand patching and readback, then waits for your explicit consent. System authorization, plugging/unplugging and similar actions are also confirmed by you.
4. Only when the tool clearly confirms the menu is ready, unplug as prompted, check the target version, and run the installation on the camera. After completion, check version, shooting, saving and playback.

Downloading the tool only checks the size and SHA-256 of the whole ZIP; do not additionally verify file by file. The program's own startup integrity check still runs. Firmware and asset downloads are handled separately from your choice and do not automatically write to the SD card.

**Restore USB only:** tell the Agent directly "restore normal USB only, do not install firmware", and follow the [standalone recovery flow](USB_RECOVERY.zh-CN.md). This path first queries `status`, then enters `recover-usb`; do not first call `doctor`, which creates a patch pending item. If there is an unfinished task, check the original task first; do not delete records to force an unlock.

## p1 completed but stuck at menu preparation

Follow the [original-task continuation guide](PROMPT.zh-CN.md#how-to-continue-when-p1-is-complete-and-the-menu-connection-stopped-103) to upgrade the original directory and run `--agent resume <original job>`, create the current confirmation, and choose to check the connection and continue the menu or restore USB per the pending item; this flow does not re-dispatch the p1 writer. Only supported tasks proven not to have started a menu session are accepted.

## Commands and resources

The official entry is `M4相机工具.exe --agent` in the runtime package, with the core executed by the bundled Python. The native launcher provides integrity checks, a protected runtime directory and Windows authorization. Normal installation uses the prebuilt runtime package; for entry-point failures, trace the source and make targeted repairs per the [autonomous troubleshooting rules](PROMPT.zh-CN.md#8-autonomous-diagnosis-repair-and-recovery).

| Command | Purpose |
|---|---|
| `doctor` | Read-only environment check and enumeration; the install path can create a write-confirmation pending item |
| `status [job]` | Query the job and allowed actions; `status <job> --watch` reports progress continuously |
| `start <job> <pending.id>` | Start the patch flow after the user explicitly agrees to the current pending item |
| `resume <job>` | Regenerate user confirmation for a stopped menu task without operating the device |
| `resume <job> <pending.id> <answer>` | Continue according to this pending item and the user's reply |
| `recover-usb [job] [pending.id]` | Standalone driver recovery; without arguments, first creates or shows a confirmation |

Specific arguments follow the tool JSON `commands`; do not copy IDs from other tasks. Patch completion, menu ready, user-reported installation completion and normal USB restoration are recorded separately. A successful query and exit code 0 do not mean the camera installation succeeded. After a command wait times out, query the original dispatch, check termination evidence, then archive or continue per the autonomous troubleshooting rules. The background launch-failure archive interface of 1.03 r1 still has an implementation gap; the host-side state cleanup must be fixed before that path can be restored.

Maintainers can use [Get-M4Agent.ps1](Get-M4Agent.ps1) to download the pinned ZIP from the [resource manifest](resources.json). The script only downloads and extracts and does not start device operations; download failure retries at most three times, a digest mismatch stops, and an existing same-build directory keeps its records. Ordinary users just give the prompt above to the Agent.

## Validation scope and issue handling

The current fixed package is `1.03-agent-20261111-r1`. The resource manifest records offline checks, download verification, clean Windows and camera acceptance separately; "official release" does not mean the latter two have been newly measured. The specific command chain has installation feedback built by the earlier development machine, but this cannot claim that all Agent hosts or new PCs pass.

The [historical issue database](troubleshooting/README.md) is searchable by stage and diagnostic code and requires checking this round's evidence. By default only the diagnostic summary is shared; backups, body identifiers and private logs stay local. Windows restart, camera restart and USB plugging/unplugging are prompted separately; the Agent does not disable security software or confirm UAC for the user.

macOS has not completed on-device adaptation and does not allow writes; see the [adaptation notes](MACOS.md). This round both desktop and Agent are 1.03 and are built from the [shared source](../software/README.md); older records are still distinguished by their specific build_id.
