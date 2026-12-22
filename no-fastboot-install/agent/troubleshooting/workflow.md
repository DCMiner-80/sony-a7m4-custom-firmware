# Backup, patching, menu and installation

[Back to index](README.md) · [Machine search index](index.json)

First check the current task and build. The following is summarized historical experience, not an automatic diagnosis of a new fault; handling always follows the pending items of the current official entry point.

<a id="usb-012"></a>
## USB-012 · status.json missing or stuck on an old failure page after startup

**Matching clues:** `status.json`, `No such file or directory`, `recheck required`, `operation needs review`.

**Stage:** local state loading. **Cause status:** multiple possible causes for the same symptom.

**Historical cause:** in one case the old current index still pointed to a run that no longer existed; in others the UI merely inherited historical state. UI resets cannot eliminate an unresolved write.

**Check this round:** distinguish local state read failure from device failure and check the original task/independent control records and phase; first determine which records actually exist.

**Handling:** use the program's original task review entry. Advance only when the formal state machine proves it can close or start a new task; tell the user which evidence is missing.

**Do not:** fabricate status.json, delete current/claim, or treat a historical success as proof that the current new firmware is compatible.

**Evidence and validation scope:** a 2026-10-22 archive proved support for closing one specific old task; that one-time handling is not a general delete/rebuild recipe.

<a id="usb-013"></a>
## USB-013 · Failed to save snapshot or control record

**Matching clues:** `snapshot_ref.json`, `.tmp`, `WinError 5`, `WinError 32`, `WinError 33`.

**Stage:** local file and state saving. **Cause status:** multiple possible causes for the same symptom.

**Historical cause:** overlong temporary path creation failure was confirmed; another reproduction showed atomic replacement failing due to Windows file sharing. The specific occupying process was not proven in the original scene.

**Check this round:** read the exception path length, errno/winerror, free disk space and whether the failure occurred before or after writing. Do not treat every FileNotFoundError as a long path.

**Handling:** when no device task is running, optionally extract completely to a new short, writable directory; keep the active directory in place and check according to state. Use a build that already includes short temporary names, long-path I/O and shared-replacement fixes.

**Do not:** move the active directory, automatically close security or sync software, or claim that nothing was written when saving fails after a write.

**Evidence and validation scope:** long-path case on 2026-10-24; on 10-25 a real Windows file-sharing reproduction and limited retry preserving the old valid state passed.

<a id="usb-014"></a>
## USB-014 · Menu preparation cannot find the old release manifest

**Matching clues:** `app/provider/release.json`, `provider\release.json`, `MENU_PREPARATION_RETRY`.

**Stage:** local menu packaging. **Cause status:** confirmed in historical cases.

**Historical cause:** the slim package already used the central app/release.json, but two menu controllers still referenced the old provider manifest. Earlier material-generation tests did not cover seal/validate.

**Check this round:** confirm the p1 full readback result, the exact exception path, and whether a menu plan/start/execution already exists; do not jump to a new menu task based only on the error name.

**Handling:** use the program's "continue preparing menu" pending item and continue according to the saved proof; this historical fix does not require rewriting p1.

**Do not:** copy or forge release.json, edit hashes, or rerun an already-completed patch with start.

**Evidence and validation scope:** located from actual records on 2026-10-25; development tests for real material packaging, validation and the pre-write boundary of both menus passed.

<a id="usb-015"></a>
## USB-015 · No change for a long time after 705/766 or 766/766

**Matching clues:** `705`, `766`, `offline_replay`, `PATCH_PREPARING`, `receiver_replay_writer.py`.

**Stage:** local preparation after backup. **Cause status:** multiple possible causes for the same symptom.

**Historical cause:** old logs printed every 64 blocks, so 705 does not mean block 705 hung. Early daily workflows also ran a full simulation; later there were repeated image analysis and stale old progress.

**Check this round:** query the original task's current phase, heartbeat, progress and the end of the local log to determine whether it is still reading over USB, preparing locally or actually writing; do not judge only by the last block number.

**Handling:** new builds use continuous status feedback and tell the user the stage. Daily runs no longer execute simulation/fault injection; pure-computation hot spots have been optimized, but tasks must still not be re-dispatched while waiting.

**Do not:** unplug because there is no output, force-kill the background or repeatedly start; development benchmark speedups are not a promise for total camera installation time.

**Evidence and validation scope:** a 2026-10-24 log located the pre-write replay; experimental r6 offline generation/checking of identical input material was about 39.94→21.74 seconds, not a full-machine measurement.

<a id="usb-016"></a>
## USB-016 · libJiritsu differs from the offline binding

**Matching clues:** `Current library differs from offline binding`, `/usr/lib/libJiritsu.so`, `current camera firmware is not version 6.02`.

**Stage:** service library compatibility check. **Cause status:** confirmed in historical cases.

**Historical cause:** one real returned library length and ELF layout differed from the binding baseline; the USB frames and saved file matched, ruling out truncation in that transfer. The UI version label cannot prove library compatibility.

**Check this round:** read the complete raw exception, actual/expected library digests and lengths, and whether the task reached READ_STARTING. If the actual camera version is unknown, record it as unknown.

**Handling:** stop and restore the connection according to the formal workflow and keep the digests for maintainer adaptation; the user can check the supported firmware source through this package's documentation.

**Do not:** change the binding SHA to allow it through, bypass compatibility checks, or treat the "not 6.02" message as meaning the tool read out an actual version number.

**Evidence and validation scope:** complete transfer and ELF comparison on 2026-11-07 proved a different build; that unfamiliar library did not gain write compatibility acceptance from this.

<a id="usb-017"></a>
## USB-017 · Unknown updater library

**Matching clues:** `Unknown updater library`, `updater_lineage`, `content_stock`, `content_user`.

**Stage:** p1 content analysis. **Cause status:** multiple possible causes for the same symptom.

**Historical cause:** one historical case was an updater with its own public key wrongly sent through the official classifier; other unknown libraries may still be genuinely unsupported. Removing the version-page allowlist does not mean all binary layouts work.

**Check this round:** check the actual updater_lineage, library digests and this round's complete backup result, and verify whether the build contains the corresponding reviewed route.

**Handling:** let formal content classification decide the official or custom route; if it does not match, stop writing, recover according to the pending item and collect the actual digests.

**Do not:** force all unknown libraries to be treated as custom, or reuse another camera's p1 just because the version display is the same.

**Evidence and validation scope:** the custom-updater classification omission was located and fixed on 2026-10-24; unknown new builds still need independent analysis.

<a id="usb-018"></a>
## USB-018 · Native preread rejected: phase 90 / error -2

**Matching clues:** `Native p1 read rejected`, `phase 90`, `phase=90`, `error -2`, `flags=3`.

**Stage:** read-only backup or menu preread. **Cause status:** the single root cause in the original scene is unconfirmed.

**Historical cause:** old native frames grouped multiple failure objects under the same errno, so -2 cannot be used to infer that p1 does not exist. An fd close race is a candidate found in code, but the original scene lacks enough diagnostics, so the single root cause is unconfirmed.

**Check this round:** check the new diagnostics' step/errno, bytes read, reader result/cleaned match proof, whether this is a post-write readback, and window_started. If the old frame lacks the fields, state that the cause is unknown.

**Handling:** wait for the program's limited cleanup confirmation for the same task; use ordinary USB recovery only when it explicitly allows recovery. If cleanup proof is missing, handle according to the current pending item and the user's camera state, and do not fabricate completion.

**Do not:** resend START, write cleaned retroactively, or treat a post-write readback failure as a pre-write read-only failure; do not recommend directly flashing another image based on this.

**Evidence and validation scope:** a real-frame replay on 2026-11-08 preserved the original error, and cleanup/recovery classification was fixed; limited rechecks of later added diagnostics and read-only auditing passed native/host substitute tests.

<a id="usb-019"></a>
## USB-019 · p1 completed, but the menu is not ready

**Matching clues:** `HANDOFF_NOT_READY`, `final_unplug_ready`, `menu_ready=false`, `seconds_remaining`.

**Stage:** menu handoff. **Cause status:** multiple possible causes for the same symptom.

**Historical cause:** p1 completion, RAM window start, ordinary identity appearance and unplug-ready handoff are distinct facts; waiting for ordinary identity, insufficient window time or a handoff check exception can all make it not ready.

**Check this round:** read p1_operation_complete, menu_ready, window_started, the raw reason and remaining time. An old version's passed=true is not enough to prove installability.

**Handling:** act only according to the current pending item. When the camera needs a normal restart, first confirm that installation is not in progress and wait for the user's reply; only restore the old session, and do not rewrite p1 or automatically open a new window.

**Do not:** tell the user to start installation just because 561 seconds remain or p1 was fully read back. If installation has actually started, do not ask for power-off just because the window expired.

**Evidence and validation scope:** on 2026-11-08 specific handoff failure reasons and recovery routing were added; status checks use explicit menu_ready and the current window.

<a id="usb-020"></a>
## USB-020 · Software update menu is greyed out

**Matching clues:** `software update is greyed out`, `menu greyed out`, `cannot click`, `update button`.

**Stage:** camera menu observation. **Cause status:** multiple possible causes for the same symptom.

**Historical cause:** historical offline tracing found two different menu version conditions, and preparing only one was insufficient; connection state, package placement and camera conditions also affect the entry. Battery percentage itself is not root-cause evidence for this case.

**Check this round:** first check the program's menu_ready and window, then ask the user whether USB was disconnected as prompted, whether the slot-1 file was placed correctly and what the screen actually shows; do not mistake "greyed out" for a package verification rejection.

**Handling:** guide step by step according to the current official menu pending item; if not ready, first resolve this round's preparation and do not let the user try to execute. Continue installation only after the confirmation page accepts the target version.

**Do not:** change RAM addresses yourself, add a third guessed patch, or use an old window's success to prove this run is usable.

**Evidence and validation scope:** after preparing both locations on 2026-10-23 the user reached the confirmation page; later r5 confirmed 6.02→6.01 on the machine, with other conditions still checked each time.

<a id="usb-021"></a>
## USB-021 · Update failed: 6 fast flashes, 8 slow flashes

**Matching clues:** `6 fast flashes`, `8 slow flashes`, `6 fast 8 slow`, `0x86`.

**Stage:** user camera installation. **Cause status:** multiple possible causes for the same symptom.

**Historical cause:** an old 6.01 candidate returned false for the version boolean test; after in-camera readback confirmed it and it was fixed, the user eventually returned to official 6.02 successfully. But the same LED rhythm is not a unique mapping to this cause.

**Check this round:** ask about the actual screen/LED state and whether normal shooting works; check the source and available digest of the package used, and existing update/patch records. The version page's "6.01" cannot distinguish the old candidate from the fixed version.

**Handling:** record it as a user-reported installation failure and collect state according to the current failure pending item. Specific repair needs to target actual evidence and authorization; the ordinary Agent workflow does not switch to Fastboot by itself.

**Do not:** immediately assert a public-key error, re-sign the package or modify the patch, or apply another camera's backup; do not instruct immediate power-off based on this code.

**Evidence and validation scope:** the 2026-10-24 p1 readback on the specific camera, limited fix and user installation acceptance support this historical cause; the selection process for entering the old package in the camera still has evidence limits.
