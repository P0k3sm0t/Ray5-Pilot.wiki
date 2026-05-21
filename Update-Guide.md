# Ray5 Pilot Update Guide

Ray5 Pilot supports updating from official GitHub release packages.

The updater is designed to install intentional release ZIP assets, preserve local configuration, and verify release checksums.

---

## Before Updating

Do not update while a laser job is running, paused, firing, or in an uncertain state.

Before updating:

1. Stop any running job.
2. Confirm the Ray5 is idle or disconnected.
3. Save work in other software.
4. Keep important local files backed up.
5. Do not upload or share `config.json`.

---

## Built-In Update Workflow

The Settings page Support area can check for updates.

The update flow:

1. Checks the latest GitHub release.
2. Finds the release ZIP asset.
3. Downloads the ZIP.
4. Verifies SHA-256 checksum.
5. Backs up files before copying.
6. Applies allowed files.
7. Installs requirements if needed.
8. Restarts Ray5 Pilot.

---

## Release Assets

Official release assets include:

```text
Ray5-Pilot-vX.Y.Z.zip
Ray5-Pilot-vX.Y.Z.zip.sha256.txt
```

The checksum file contains:

```text
<sha256_hash>  Ray5-Pilot-vX.Y.Z.zip
```

The updater verifies the ZIP before applying it.

---

## What Is Preserved

The updater is designed to preserve local runtime files such as:

- `config.json`
- backups
- logs
- camera captures
- timelapse files
- watched/imported/rejected job folders

---

## Backup Folder

Update backups are stored under:

```text
backups/updates/
```

Backup retention keeps the newest configured number of update backups.

---

## Manual Update

Manual update is useful for testing or recovery.

General steps:

1. Download the release ZIP from GitHub.
2. Verify checksum if desired.
3. Stop Ray5 Pilot.
4. Back up your current folder.
5. Extract the release.
6. Copy files carefully without overwriting `config.json`.
7. Start Ray5 Pilot.

---

## Troubleshooting Updates

If an update appears to complete but files do not change:

1. Check `update_logs/`.
2. Look for `Copied files`.
3. Confirm copied files is greater than zero.
4. Confirm the selected source root is the release folder, not `tools/`.
5. Confirm `VERSION` changed.
6. Confirm required templates are present.

If the app does not start after update, use the update backup folder to restore files.
