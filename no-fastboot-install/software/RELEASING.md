# Desktop and Agent 1.03 build and release check

Run on a Windows x64 development PC in the `no-fastboot-install/software/` directory, using Python 3.12+ and the system C# compiler. The steps below build a new directory and run offline checks; they do not request administrator authorization or access the camera.

```powershell
py -3 -I -B prepare_assets.py --download --cache D:\M4-cache --output D:\M4-assets
# If you already have a trusted ZIP, use --from-package D:\M4-portable.zip instead.
py -3 -I -B build.py --assets D:\M4-assets --output D:\M4-Agent-build
D:\M4-Agent-build\M4相机工具.exe --verify
py -3 -I -B tests\run_offline.py --package D:\M4-Agent-build --report D:\M4-checks.json --junit D:\M4-checks.xml
powershell -NoProfile -ExecutionPolicy Bypass -File tests\test_agent_download.ps1
```

The asset exporter keeps only the 3257 runtime components locked in `assets-files.json` and excludes the input package's app, state and firmware. The app is always built from the source in this directory. See `assets-sources.json` and [THIRD_PARTY.md](THIRD_PARTY.md) for download sources, digests and licenses. This development build chain requires full asset verification; ordinary Agent users only download the existing finished package and verify the whole ZIP, without repeating development checks.

The version comes from `app/product_version.py` and must match `dependencies.json`. Standalone Agent 1.00 and historical desktop 1.00 are different builds; do not edit manifests or digests to make an old app pass. Keep input and output directories separate; the build must not overwrite the user's install directory or records.

See the [offline test instructions](tests/OFFLINE.md) for check scope. Tests use temporary directories and substitutes; reports record missing scope and platform skips. An offline PASS does not mean acceptance on clean Windows, real UAC/drivers or camera installation. Downloader tests use inert ZIPs and do not go online or execute the EXE inside them.

At release time, save the source commit, build ID, ZIP byte size and SHA-256, and update the upper-level `resources.json`. The ZIP must contain only a clean finished package, without enrollment, backups, run records or personal configuration. Runtime source and third-party dependencies follow their respective licenses.

Existing official ZIPs do not change because of a source commit. When a replacement is needed, rebuild from the unified source, verify, publish a new build ID, and then update the resource manifest. Do not mistakenly record updated documentation as content that an old package already contains.

Desktop and Agent build from the same source, with distribution root directories `M4相机工具_1.03` and `M4Agent_1.03` respectively; core files and the EXE must be identical byte for byte. Source is maintained only under software/; agent/source/ keeps only a migration entry.
