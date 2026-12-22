# Contributions

## Contribution license

New original contributions submitted from this license change are offered under the [GNU GPLv3 (GPL-3.0-only)](LICENSE). Contributors must have the right to grant that license and preserve attribution and third-party notices. Historical MIT material and contributions retain their [original MIT terms](LICENSE-MIT-LEGACY). Identify the source and scope of separately licensed material in a contribution.

## Content and validation

Organize public content by feature and implementation. Keep experimental firmware releases, delivery manifests and per-run test progress in the research repository; preserve the root README structure without version announcements. Retain official input versions and compatibility identities where technically necessary.

Before making changes, read the READMEs, each standalone method and its validation scope. Each new firmware baseline must record the camera model, original file SHA-256, ELF/CP address mappings, bounded change scope, rollback method and verification evidence. Keep native function replay, full-package validation and hardware testing distinct. The lens AF speed feature must retain its not-yet-hardware-tested status; current FL2/FL3 color differences must not be described as matching official color.

Do not submit complete Sony images, personal camera data, calibrated data, external driver/payload bundles or additional private keys. The existing explicitly published research pair in `keys/published/` is the only private-key exception; do not replace it, and do not use that public identity for production trust. External local resources belong only in ignored directories.

```powershell
python -m pip install -e ".[test,firmware]"
python -m pytest -q
python tools/check_public_tree.py
```

Tests must use synthetic data without camera I/O. Before distributing external binaries, satisfy their actual licensing/source/notice requirements; public GitHub visibility is not redistribution permission.
