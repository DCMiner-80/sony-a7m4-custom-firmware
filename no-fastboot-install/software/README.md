# M4 desktop and AI Agent 1.03 source

The desktop application and AI Agent use the same patch, connection and recovery logic in this directory. Normal users download the finished package and do not need Python, Git or a compiler.

- [Desktop download](https://github.com/Erlla/sony-a7m4-custom-firmware/releases/tag/A7M4-ToolKit-v0.1.2)
- [AI Agent entry](../agent/README.md) · [Operating prompt](../agent/PROMPT.zh-CN.md) · [Resource manifest](../agent/resources.json)
- [Build and release](RELEASING.md) · [Source provenance](SOURCE.json)

## 1.03 improvements

1. Normal USB communication waiting polls in one PowerShell process, enumerates PnP once per round and saves one snapshot at the end. The verified driver continues to be reused between patching and the menu, without waiting for a drive letter.
2. When p1 is complete and the menu session has not started, the desktop application offers "Check connection and continue menu"; the Agent returns the current pending action. First verify the original evidence and the same camera body; if the connection is usable, only create a new menu attempt and do not dispatch a p1 writer again. When the connection is still abnormal, keep standalone USB recovery.
3. Descriptor errors distinguish device not enumerated, missing LANGID, missing identity string and underlying transport failure; they preserve the actual stage, errno, libusb error code and wait count, and do not describe every error as a menu failure.
4. Stopped menu jobs from standalone Agent 1.00/1.01 can be upgraded in their original path while keeping state, and the original job can then be queried; old running jobs, unknown write results and unknown builds are still not dispatched again.

Firmware compatibility is determined from actual library content; the displayed version number has no allowlist. Full backup, a single on-demand write, independent full readback and the menu-readiness check are retained. A7C2 authentication retries, service protocols and read/write patch bytes were not ported.

## Scope of use

The desktop starts `M4相机工具.exe` by default; the Agent calls `--agent doctor/status/start/resume/recover-usb` on the same native entry point. The software does not read, check, copy or install DAT; the card update is performed by the user on the camera. Each operation only performs an integrity check and does not run development fault tests.

Normal connection recovery, p1 completion, menu readiness and the user's report that installation finished are recorded separately. When a driver task requires a Windows restart, the computer must actually restart. A failed read-only check must have cleanup evidence, and an unknown write result cannot be cleared by deleting state.

First initialization reuses matching configurations and fills in missing tasks; both the normal and service identities prepare drivers. Certificates and UAC on a new computer must be confirmed by the user. The native entry point keeps integrity checks, a protected runtime directory and a read-handle cache; Authenticode signing is not provided, and integrity checks do not mean antivirus software will not raise a false positive.

## Build

The development computer needs Windows x64, Python 3.12+ and the system C# compiler; the user package includes its own dependencies.

```powershell
py -3 -I -B prepare_assets.py --download --cache D:\M4-cache --output D:\M4-assets
# Or use --from-package D:\可信便携包.zip to extract pinned assets offline.
py -3 -I -B build.py --assets D:\M4-assets --output D:\M4-build
D:\M4-build\M4相机工具.exe --verify
py -3 -I -B tests\run_offline.py --package D:\M4-build --report D:\M4-tests.json
```

`assets-files.json` pins 3257 files in 9 groups. The input package only provides matching assets; `app` comes from the current source and does not copy old state or firmware. Building is allowed only into a new output directory. The version is uniformly **1.03**, and the Agent `build_id` is **1.03-agent-20261111-r1**. Historical desktop 1.02 and standalone Agent 1.00/1.01 are different builds; jobs must not be mixed just by number.

Package-level tests use one-time temporary copies and stubs and must not be run against a user installation directory. See [offline checks](tests/OFFLINE.md) and the [fault matrix](tests/FAULT_MATRIX.md). Clean Windows, real UAC/driver and camera installation still require separate acceptance; offline PASS is not the same as passing on hardware.

## References and license

The no-Fastboot approach refers to [YuuLuo/a7c2-camera-tools](https://github.com/YuuLuo/a7c2-camera-tools). Connection state, driver reuse and recovery separation refer to [QAQLeonard/a7c2-tools](https://github.com/QAQLeonard/a7c2-tools/tree/ef7db116e13e37be91e9af20360dc9bba8d64a9b). This round independently implements M4 host-side improvements and does not copy their source under different licenses.

Third-party runtime components retain their respective licenses, see [THIRD_PARTY.md](THIRD_PARTY.md). The published source and runtime packages contain no complete firmware, camera firmware libraries, body bindings, p1 backups or private logs.
