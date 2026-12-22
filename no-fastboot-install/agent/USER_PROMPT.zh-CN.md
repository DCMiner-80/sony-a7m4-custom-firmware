# User Prompt for the AI Agent

**Model recommendation: use [DeepSeek V4.1 Flash](https://api-docs.deepseek.com/news/news260910/), or a large model whose reasoning, coding and tool-calling ability is at least at that level; the Agent must also be able to access the network, read and write local files, and run commands.**

Copy the whole block below to a local AI Agent that can access the network, read and write local files and run commands. The latest operating instructions behind the link are the authoritative detailed rules.

```text
First remind me: use DeepSeek V4.1 Flash or a capability-equivalent or stronger large model, and the Agent must support network access, local file access and command execution.

Read and follow the project's latest Agent operating instructions in full:
https://github.com/Erlla/sony-a7m4-custom-firmware/blob/main/no-fastboot-install/agent/PROMPT.zh-CN.md

Help me operate my Sony A7M4. If I have not stated my goal, first ask whether this session is to "install firmware" or "restore normal USB only", then run the matching flow.

When installing firmware, first ask whether I need to download the latest applicable modified firmware (BODYDATA.DAT) and wait for my choice before downloading. After download, tell me the file location and how to put it on the memory card. LUT and audio files are no longer bundled in the Release, so tell me the download pages (LUT: https://hearts-ace.github.io/sony-a7r5-custom-firmware/#m4 and https://erlla.github.io/sony-a7m4-custom-firmware/ ; audio: https://erlla.github.io/sony-a7m4-custom-firmware/sounds.html ) and the memory-card directories. After installation, introduce feature usage according to the actual firmware version.

During installation preparation, tell me to go to the camera MENU → Setup → USB → USB Connection Mode and set Mass Storage (MSC), then connect the computer, and wait for me to confirm setup and connection are complete.

Explain current progress and what I need to do in brief English throughout. Wait for my explicit consent before any actual patch write. When system authorization, USB replug or a reboot is needed, state the exact action and wait for my reply.

When a problem occurs, proactively check this round's logs, the matching build source and historical issues, fix verifiable host-side problems and recheck. After confirming an old task has ended and no device operation has started, you may keep the original records, archive invalid state and create a new attempt; if the patch is already complete, continue with later steps. Record the basis and result of each attempt, and keep going until completion or a clear, specific blocker. Use the standalone recovery flow for USB-only recovery.
```
