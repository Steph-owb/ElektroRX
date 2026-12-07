# Releases

The compiled ElektroRX package is distributed as a **GitHub Release**, not committed to the repository.

To publish a new version:
1. Build `ElektroRX-x.y.z-win64.zip` from the private source tree (`build_release.bat`).
2. Draft a new Release here, tag `vX.Y.Z`, and attach that zip and its `.sha256` file.
3. Update `README.md`, `CHANGELOG.md` and `docs/` if needed.

Users download the zip, check its SHA-256, unzip anywhere, and run `ElektroRX.exe`.
