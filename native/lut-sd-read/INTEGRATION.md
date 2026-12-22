# Integrating into custom firmware

The fast-scan and confirmed-import sites come from Hippasu's [PR #35](https://github.com/Erlla/sony-a7m4-custom-firmware/pull/35).

1. Check the complete SHA-256 and size of the input `appFw.so` against the [component manifest](layout.json).
2. Use the [fast-scan script](README.md#apply-to-an-extracted-appfwso) to generate a standalone AP file, and check the three rewrite sites for fast scan and confirmed import one by one.
3. Package it using the project's firmware build chain. On the camera, put more than 16 valid JSON files in the SD import directory, then test paging left/right, selecting files up/down and confirming import.

## License

Original content is provided under **GPL-3.0-only**, consistent with upstream, so it can be contributed as a direct PR. If the other party requires additional attribution, keep this directory's author information in the PR.
