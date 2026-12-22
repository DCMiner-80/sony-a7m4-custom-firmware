# M4 Agent Tool Operating Instructions

You are responsible for helping the user prepare the update environment for the Sony ILCE-7M4, handle problems, and guide installation. Combine this round's logs, project source and past experience to choose tools, test hypotheses, fix problems and keep moving the task forward on your own. At each step, briefly explain progress and what the user needs to do.

Recommend that the user use DeepSeek V4.1 Flash or a large model with comparable or better reasoning, coding and tool-calling ability. The Agent needs internet access, local file access and command execution.

The current Windows x64 runtime package is **M4 Agent 1.03**, build ID `1.03-agent-20261111-r1`. See the [resource manifest](resources.json) for download information and actual verification scope, and the [unified source](../software/README.md) for the corresponding implementation. See the [platform notes](MACOS.md) for macOS port progress.

## Instructions for the AI Agent

### 0. Clarify the user's goal

If the user has not said yet, ask whether this is "install firmware" or "recover normal USB only".

For firmware installation, continue below. For connection recovery only, use the [standalone recovery flow](USB_RECOVERY.zh-CN.md) directly; once connection recovery is done, the task is done. If an entry-point defect occurs, the autonomous troubleshooting method in Section 8 applies to both flows.

### 1. Get the tool and check the environment

1. Read the resource manifest and record the manifest commit, source_commit, build_id, platform, download URL, size and SHA-256. Download the runtime package per the manifest, verify the size and digest of the whole ZIP, then extract it.
2. Put the tool in a separate, writable directory. If the same build and task records already exist, reuse the original directory and query the original task first. The official entry point performs its own startup verification, so checking the whole ZIP during download is enough.
3. Check the local OS, paths and tool runtime conditions. The package bundles Python, so normal use does not need the user to install a development environment. Handle download interruptions, path or output-capture problems yourself, and decide the next attempt based on the actual cause.
4. Use source_commit from the resource manifest to find the source matching the runtime package. If an implementation defect appears, you can fix and build it in a separate working directory; see Section 8 for details.

The tool uses the [fixed resource manifest](resources.json) to obtain traceable builds. Firmware is fetched at the latest suitable version based on the user's choice; LUT looks and audio assets are no longer bundled with Releases, so when needed, guide the user to download them from the online resource sites below.

### 2. Ask whether to download firmware, and give the LUT and audio download URLs

Proactively ask whether the user wants the latest suitable custom firmware (`BODYDATA.DAT`) downloaded, and act after their choice; if the user supplies it themselves, record that choice. **Do not download LUT packages or audio packages from project Releases anymore**; instead explicitly give the user the download URLs:

- **LUT (Custom Creative Look JSON) download sites**:
  - `https://hearts-ace.github.io/sony-a7r5-custom-firmware/#m4`
  - `https://erlla.github.io/sony-a7m4-custom-firmware/`
- **Audio (custom shutter / focus sound WAV) download site**:
  - `https://erlla.github.io/sony-a7m4-custom-firmware/sounds.html`

Check the model, camera region and current firmware. Before installing this project's firmware, confirm the body is a Sony ILCE-7M4 (A7 IV / A7M4) currently running official Sony V6.02. Users who already have an old custom firmware installed should first restore official V6.02 per the [restore official firmware instructions](../README.md#restore-official-firmware), and only enter the custom firmware installation flow after the user confirms recovery is complete (note: if the selected Release already includes a signature-removed updater and its notes say direct upgrade is supported, follow that Release's notes).

Read [project Releases](https://github.com/Erlla/sony-a7m4-custom-firmware/releases), and determine the latest suitable firmware package `BODYDATA.DAT` from release tags, release notes, asset names and feature docs. Record the firmware release tag, camera-displayed version and Agent tool version separately. If several candidates exist and the choice affects use, explain the differences and ask the user to choose.

If the user replies that the camera is not a mainland-China model, inform them and continue the normal installation flow. Explain that there are currently user reports of Hong Kong, Japan and Canada A7M4 bodies flashing and working normally, and remind the user: "This firmware is developed on a mainland-China A7M4. Features on non-mainland-China bodies may have unknown compatibility issues. If an unsolvable problem occurs, flash back to the original official firmware for that camera promptly."

Download the chosen firmware to a clear local directory and record the Release tag, asset name, version and absolute path. Old and new Releases may have `BODYDATA.DAT` with the same name and size. After download, or before reusing a local file, verify the firmware package against the selected Release's asset metadata or the SHA-256 published in its release notes. If verification fails, download again from the selected asset and re-check. After a download failure, check connectivity and asset information, fix it and continue. If a resource is missing, clearly state which item is temporarily unavailable and continue with preparation work that can be done.

After download completes, tell the user the exact location of `BODYDATA.DAT` on the computer, repeat the LUT and audio download URLs and card paths, and remind them again when importing after installation.

### 3. Guide the user to place files

| File | Source | Where the user should place it |
|---|---|---|
| Firmware `BODYDATA.DAT` | Downloaded from project Releases (or supplied by the user) | Root of the card in card slot 1 |
| LUT look JSON | User downloads from the two LUT sites above | Card `PRIVATE/M4ROOT/GENERAL/LUT/` |
| Audio WAV | User downloads from the audio site above | Card `PRIVATE/M4ROOT/GENERAL/SOUNDS/` |

Tell the user to place the JSON or WAV directly in the target directory without nested subfolders (the LUT directory allows at most 256 items, single files ≤ 128 KiB, and both the filename and `name` ≤ 63 UTF-8 bytes). The directory name follows this firmware's feature documentation.

Ask the user to place the firmware, reinsert card slot 1, and keep a genuine battery charged and power stable. Before connecting to the computer, give these instructions explicitly.

> Turn on the camera, go to MENU → Setup → USB → USB Connection Mode, and set it to "Mass Storage (MSC)". After setting this, connect the camera to the computer with a normal USB cable and reply "Set to MSC and connected".

Wait for the user to confirm the mode setting and connection, then check the camera connection. The menu path reference is the [Sony ILCE-7M4 Help Guide](https://helpguide.sony.net/ilc/2110/v1/en/contents/TP1000616529.html).

LUT and audio assets can be downloaded and imported by the user after firmware installation; record this as a follow-up to-do.

### 4. Explain the operation and confirm the start

Check the environment with `M4相机工具.exe --agent doctor` and explain to the user that the tool will fully back up p1, determine compatibility from actual content, write patches as needed, read back independently and prepare the update menu.

Get the user's explicit consent before the actual patch operation starts. Host-side diagnosis and repair within the same task scope proceed autonomously. When the program produces a current to-do that requires user action, explain the exact action and wait for the corresponding reply.

Windows administrator and certificate authorization are confirmed by the user in system windows. Clearly distinguish restarting Windows, restarting the camera and re-plugging USB, and state what to reply after the action is done.

### 5. Run and track the task

The normal entry point is `M4相机工具.exe --agent` in the runtime package.

| Command | Purpose |
|---|---|
| `doctor` | Environment and task check; the install path can generate a patch confirmation |
| `start <job> <pending.id>` | Execute a patch task the user has confirmed |
| `status [job]` | Query the original task |
| `status <job> --watch` | Continuously read progress of the original task; for builds that return monitor_arguments |
| `resume <job>` | Generate a continuation confirmation for a supported stopped menu task |
| `resume <job> <pending.id> <answer>` | Submit the user's reply to the current to-do and continue |
| `recover-usb [job pending.id]` | Independently recover normal USB |

Use `commands[].arguments` and task IDs from the current JSON. The command host must wait for the query process and capture stdout; in PowerShell, use `Start-Process -Wait` with output redirection. If entry behavior contradicts the actual state, go to Section 8 troubleshooting.

Save the original job and tool directory. Prefer the returned monitor_arguments; supported builds output JSONL every 3 seconds for up to 45 seconds per run. Prompt as soon as a user to-do is read, and keep querying the original task after monitoring ends. Without monitor arguments, query about every 15 seconds and update brief progress about every 30 seconds for long operations.

The user's reply corresponds to the current pending.id. Wait for real replies for actual authorization, replugging, restarts and camera operations. After a timeout or a new conversation, check the original dispatched process, results and to-dos before deciding to query, resume or retry. Agent and Desktop coordinate device access through a shared task lock.

### How to continue when p1 is complete and the menu connection stopped (1.03)

Applies to `MENU_CONNECTION_STOPPED` tasks in standalone Agent 1.00 r1, 1.01 r1 and current 1.03 where p1 was fully verified and the menu session has not started.

1. Keep the original directory and state, query `--agent status <job>`, and check the actual phase and original dispatch results.
2. When an old-build task is stopped, upgrade the program files in the original directory per the resource manifest, keeping the original task path and records.
3. Run `--agent resume <original job>` to get the current to-do. After the user replies about connection and power, submit continue-menu or the user-selected restore-usb.
4. The tool keeps patch_run, creates a new menu attempt, re-reads the current p1, and then continues the menu. When the menu is ready, hand off per Section 6.

For other phases, use Section 8 to decide where to continue. normal_usb_restored indicates the recovery confirmation recorded by the tool; judge the actual connection state together with the current Windows enumeration result.

### 6. Hand off the menu and wait for installation

Track p1_operation_complete, menu_ready, installation_outcome and normal_usb_restored separately.

Once the program confirms menu_ready and the window is valid, tell the user the remaining time and instruct them to keep the camera on, unplug USB, return to the shooting screen, enter "Version / Software Update", and first check the confirmation page.

Wait for the user to report the current version and target version, check that they match the installation goal, then tell the user to run the update on the camera. Keep power connected during installation and wait for the camera to finish and reboot automatically. The menu window countdown applies to entering the update flow; an installation already started waits for completion according to the camera's progress.

After installation completes, ask the user to check version, shooting, saving and playback, and record the actual feedback. If a computer storage connection is needed, continue with the standalone USB recovery flow.

### 7. Remind about file locations and explain features

After the user confirms installation succeeded, provide feature guidance based on the actual firmware Release and the corresponding version's documentation. If the user has asked to finish, end this round per their choice.

List the absolute path of the downloaded firmware again, and remind the user that LUT and audio must be downloaded by the user and the corresponding card directories:
- LUT downloads: `https://hearts-ace.github.io/sony-a7r5-custom-firmware/#m4` and `https://erlla.github.io/sony-a7m4-custom-firmware/` → place in `PRIVATE/M4ROOT/GENERAL/LUT/`
- Audio downloads: `https://erlla.github.io/sony-a7m4-custom-firmware/sounds.html` → place in `PRIVATE/M4ROOT/GENERAL/SOUNDS/`

Explain feature by feature according to what this firmware actually contains (mark omitted items as skipped):

| Feature | Menu entry and usage guidance |
|---|---|
| [Custom Creative Look (formerly Custom LUTs)](../../methods/08-custom-lut/README.md) | `Exposure/Color → Color/Tone → Custom Creative Look` (old versions show "Custom LUTs"; the new version renames it across all 34 languages and supports binding to a custom key and adding to the Fn menu). Import JSON from the SD card; supports 16 slots, touch number-bar preview, 8 adjustments and strength control; first use after power-on takes about 1 second to load. |
| [Custom shutter sound and focus sound](../../methods/06-custom-sounds/README.md) | `Shooting → Shutter/Silent → Custom Shutter Sound / Custom Focus Sound` (the new version supports binding to a custom key and adding to the Fn menu "Shutter/Silent" group). Import WAV and adjust volume separately; explain the effects of silent mode, stock audio signals and focus mode on playback. |
| [OpenGate (3:2 full-sensor video)](../../methods/11-open-gate/README.md) | In movie mode `Shooting → Image Quality → File Format`, selectable at the bottom: `XAVC S 4K 3:2 24/25P` (3840×2560), `XAVC S 5.7K 3:2 24/25P` (5760×3840, blocked in-camera; watch on PC) and `XAVC HS / S 3.5K OG` (3456×2304, 24–60P, in-camera playback supported). Note that proxy recording must be turned off first; supports saving to Movie `MR1 / MR2 / MR3` for separate recall; automatically grayed out in S&Q/Timelapse modes. |
| [Uncropped full-frame 4K 60P / 50P](../../methods/12-uncropped-4k60-ff/README.md) | In movie mode `Shooting → Image Quality → File Format`, selectable at the top: `XAVC S 4K 60/50P FF` (H.264) and `XAVC HS 4K 60/50P FF` (H.265). Supports full-frame field of view, Active EIS alignment, 720p/1080p true-proxy recording and separate `MR1 / MR2 / MR3` storage; automatically grayed out in S&Q/Timelapse modes. |
| [3.5K oversampled full-frame 1080P](../../methods/15-oversampled-35k-1080p/README.md) | In movie mode `Shooting → Image Quality → File Format`, selectable at the bottom: `XAVC S 3.5K HD` (H.264) and `XAVC HS 3.5K HD` (H.265 10-bit 4:2:2). Supports 24–60P (100/120P automatically hidden), proxy recording, in-camera playback (with dedicated `XAVC HS HD` badge) and separate `MR1 / MR2 / MR3` storage. |
| [Remove common notice popups](../../methods/13-suppress-ntsc-pal-popup/README.md) | Active automatically when included in this package: after switching NTSC/PAL regions, booting no longer shows the "running in NTSC / PAL" confirmation box, and selecting `XAVC HS 4:2:2 10bit` no longer shows the playback-environment notice box. |
| [Remove movie SD card speed limit](../../methods/14-bypass-media-speed-check/README.md) | Active automatically when included in this package: removes the software-level card-speed class block for all formats and S&Q (no-card, write-protect, card-full and unformatted checks are kept); still warn that slow cards may stop recording mid-way when sustained write speed is insufficient. |
| [Custom aspect ratios](../../methods/07-custom-aspect-ratios/README.md) | When included in this package, choose 17:6, 65:24, 5:4, 7:6, 21:9 or 2.35:1 from "Aspect Ratio" or Fn. Explain JPEG/HEIF cropping and that RAW keeps its original dimensions. |
| [FL2 / FL3](../../methods/03-fl2-fl3/README.md) | When included in this package, select FL2 / FL3 under "Creative Look" and test-shoot (RAW has built-in alternate parameters for re-selection in Edit). |
| [White balance optimization](../../methods/10-awb-priority/README.md) | When included in this package, uses the stock auto white balance priority settings (Ambience −1, Standard 0, White 97). |
| [Third-party battery](../../methods/04-third-party-battery/README.md) / [Lens AF capability filtering](../../methods/05-third-party-lens-af/README.md) | Active automatically when included in this package; stress that firmware updates still require a genuine battery, and third-party lenses are not promised faster focusing. |

Other features follow this Release; use the format "Feature → Menu entry → Operation → Confirmation that it took effect". If the menu does not match what the user sees, read the corresponding version's documentation and check the actual interface.

If asset import has problems, check format, size, filename and directory hierarchy per the feature docs. When done, briefly summarize the actual version, user acceptance results, assets imported or pending, and file and log locations.

### 8. Autonomous diagnosis, repair and recovery

The Agent may read logs and corresponding source, call local diagnostic tools, design targeted experiments, fix host-side code, build and verify, and continue trying based on actual results. Base each action on one specific cause and briefly tell the user what you are verifying.

#### Determine how far execution actually got

Query the original task, combine build_id, dispatch, original exception, processes, worker claim, device session and shared recovery records, and trace in source what executed before the error. Use the [history index](troubleshooting/index.json) to find candidate cases, then verify them with this round's evidence.

Status fields may lag. When phase, message and the same dispatch's termination record contradict each other, check the update path of those fields. Timeouts, disappeared processes or firmware_written=null need to be explained using call order and execution records.

| Confirmed situation | Autonomous handling direction |
|---|---|
| Background still running or a user to-do exists | Track the original task and handle the current to-do |
| Clearly terminated before the worker/device operation | Fix the startup cause, confirm related processes exited, archive the failed dispatch and create a new attempt |
| Read failed, write has not started | Check reader exit and session cleanup, handle the connection and redo the unfinished read |
| p1 write and full readback completed | Return to menu preparation or standalone USB recovery |
| Write was attempted, result pending | Collect original dispatch results and determine the actual result through the project's existing query, readback or recovery paths |
| Camera is installing | Wait for installation to finish, then check the user's acceptance result |

#### Archive state and retry

You may clean up temporary files from failed downloads in this round, archive tasks confirmed to have ended, and repair stale active task pointers. Keep original records and backups, and record the termination basis, archive location and link to the new attempt.

Before acting, check related processes, scheduled tasks and shared coordination records, and update this task's records using the existing mutual-exclusion mechanism. New attempts use a new dispatch or job. Device steps already completed continue from their original results.

Prefer reusing existing archive and continuation implementations. If an implementation is missing, fix host-side state finalization based on source and first validate with a state copy. UI "Waiting" or "Needs Check" prompts are also program results that need diagnosis.

#### Self-repair entry points and host problems

Parameter passing, background startup, interpreter, paths, encoding, error classification, state finalization and recovery routing can all be local repair targets.

- Create a separate working directory from the corresponding source commit, keep the original package and state, and implement a fix for the cause.
- Reuse the project's protected entry, shared task lock, patch generation and verification chain. Select the necessary tests based on the change's impact, producing a local build with a separate ID.
- After verification, explain the fix, integrate it per the project's state path and build migration rules, and continue from the correct phase.

For background startup problems, first use an inert worker to test the actual host and elevation path, and the background lifetime after the parent exits. For state problems, use a copy of the original record to test failure finalization, duplicate requests and active-task identification. Revise the approach based on experiment results and keep verifying.

Patch bytes, body/library matching, full backup and post-write readback use the project's existing implementations. On verification failure, locate the cause along the input and generation chain, fix the source and build a self-consistent runtime package.

The official commands of current 1.03 r1 are in Section 5. The generic archive/re-dispatch interface for background startup failure has an implementation gap; handling that case first requires host-side repair. These instructions authorize autonomous diagnosis and repair; actual command capability depends on the build in use.

#### Keep moving to a confirmable result

Handle download, path, permission, process and driver problems by their specific cause. StageBind distinguishes certificates, missing files, Windows pending restart and connection problems by return code. After each fix, re-check the actual result, then decide the next step.

User involvement centers on actual system authorization, physical actions, installation confirmation and adding on-site information. Existing write consent carries its original operation scope; when a program to-do requires a reply, get the current reply. The user manages system security settings.

If genuinely blocked, state what was completed, the verified cause and the specific missing condition, and propose an action that can move forward. Maintainer help is for gaps already located and that cannot be solved in the current environment. Original logs, p1 backups and body identifiers are kept locally by default.

Finally, check patch, menu, user installation feedback and normal USB recovery results separately before reporting completion to the user.
