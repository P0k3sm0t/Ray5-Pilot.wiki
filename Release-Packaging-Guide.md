# Release Packaging Guide

This guide explains how Ray5 Pilot release ZIP files are built.

---

## Release Script

Ray5 Pilot includes a release packaging script:

```text
tools/make_release_zip.py
```

Run it from the project root:

```bash
python tools/make_release_zip.py
```

---

## Version Source

The release script reads the version from:

```text
VERSION
```

If `VERSION` contains:

```text
1.1.9
```

the script creates:

```text
dist/Ray5-Pilot-v1.1.9.zip
dist/Ray5-Pilot-v1.1.9.zip.sha256.txt
```

The ZIP contains one top-level folder:

```text
Ray5-Pilot-v1.1.9/
```

This structure helps older updaters find the correct app root.

---

## Included Files

The release ZIP includes required app files such as:

- `Ray5 Pilot.exe`
- `VERSION`
- `app.py`
- `config.example.json`
- `web/`
- `tools/`
- support Python files
- requirements and other needed source files

---

## Excluded Files

The release ZIP excludes development and runtime files such as:

```text
.git/
__pycache__/
*.pyc
backups/
logs/
camera_captures/
timelapse/
watched_gcode/
imported_jobs/
rejected_jobs/
config.json
build/
dist/ junk
```

`config.json` is intentionally excluded because it is local/private.

---

## SHA256 File

The script also creates a checksum file:

```text
Ray5-Pilot-vX.Y.Z.zip.sha256.txt
```

The file format is:

```text
<sha256_hash>  Ray5-Pilot-vX.Y.Z.zip
```

Users can verify with PowerShell:

```powershell
Get-FileHash .\Ray5-Pilot-vX.Y.Z.zip -Algorithm SHA256
```

---

## GitHub Release Upload

Upload both files to the GitHub release:

```text
Ray5-Pilot-vX.Y.Z.zip
Ray5-Pilot-vX.Y.Z.zip.sha256.txt
```

GitHub will also add automatic source ZIP/TAR files. Ray5 Pilot users should use the Ray5 Pilot release ZIP asset, not GitHub's automatic source archive.

---

## After Packaging

After packaging, the `dist/` folder may exist. If your safety check expects a clean tree, remove `dist/` after uploading release assets.
