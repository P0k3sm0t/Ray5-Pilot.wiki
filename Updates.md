# Updates

Ray5 Pilot checks published updates under **Settings > App & Updates**. Checking is separate from installing and does not overwrite the app or firmware. Update checks run independently of loading/saving local settings.

## Where updates appear

Open:

```text
Settings > App & Updates
```

You may see:

- Current version
- Update available status
- Update Ray5 Pilot button
- Download Latest Source link
- Update status message

## In-app update rules

In-app updates are intentionally limited to published GitHub Release assets. Ray5 Pilot checks release metadata and requires a trusted release ZIP and SHA-256 verification.

The checksum verifies the downloaded bytes against release metadata; it is not an independent publisher signature. Only use the configured trusted project/release source.

Branch archives such as `main.zip` are not installed by the in-app updater.

## Recommended update method

1. Finish/stop all machine activity and transfers safely. Back up your Pilot folder, especially local config and unreleased changes.
2. Use the in-app update only when it shows a valid release update.
3. Let Ray5 Pilot close and restart through the updater.
4. Reopen Settings and verify the version.
5. Check Dashboard status before running jobs.

For V2.0.1, the launcher installs the new `imageio-ffmpeg` dependency for camera fallback and timelapse encoding; internet access may be needed on the first run. Back up any existing `session_...` folders before updating and use **Recover Video** to retry old recordings. No firmware update is required.

Applying is blocked during Run/Hold/Jog/Home/Door, uploads, active/armed/saving timelapse, communication-loss safety lockout, or laser-test activity. Duplicate install launches are blocked. Do not clear an alarm/lockout simply to force an update; verify the physical machine first.

## Validation and recovery

Before copying files, the helper waits for the old process to exit, verifies checksum and archive paths, locates the app root, and validates required templates, requirements, requested VERSION, and Python syntax. Unsafe traversal/drive/alternate-stream paths are rejected.

Download/checksum/preflight failures record a failed status and attempt to restart the unchanged app. Copy/dependency failures restore overwritten files and remove newly introduced files. A failed restart launch triggers rollback and an attempt to start the old app. An incomplete rollback does not start mixed application files; backups remain available for manual recovery. Failed attempts do not rotate away older successful backups.

The updater preserves local `config.json`, `.env`, virtual environments, captures/snapshots, jobs, logs and backup/runtime folders. **Pilot's own startup snapshot cleanup is separate** and may still remove snapshots after restart according to config.

On Windows a running launcher may lock its EXE. The helper can retire that image and copy its replacement; a `.bak` may remain until the old launcher closes.

### Recovery limits

- File rollback does not reverse packages pip already changed. Environment repair may still be necessary after a dependency failure.
- Starting a child process does not prove full HTTP/application health. Check the UI and update status after restart.
- Abrupt power loss, arbitrary disk faults, and antivirus interference are not guaranteed recoverable. Keep independent backups.
- Applying a published release can replace local unreleased code. Check for Updates is safe for inspection; do not install over development work without a backup.

On Linux/macOS, start Ray5 Pilot after an update with:

```bash
./start-ray5-pilot.sh
```

If the shell script is not executable after extracting a release ZIP, run:

```bash
chmod +x start-ray5-pilot.sh
```

## Download Latest Source

The source download link is useful for manual inspection or development. It is not the same as an approved in-app release install.

For manual installs, use the release ZIP when available. The release ZIP is built to include the files needed for Windows and Linux/macOS startup, including `platform_utils.py` and `start-ray5-pilot.sh`.

## Troubleshooting

| Problem | Meaning | Fix |
|---|---|---|
| No update shown | You may already be current | Check release page manually if unsure |
| GitHub rate limit/403 | GitHub blocked or limited the check | Try later or check manually |
| Update button missing | No valid release asset/checksum found | Use manual release download |
| Update failed checksum | Download is not trusted | Do not install; download again or report issue |
| App did not restart | Startup or recovery failed | Inspect `update_logs/update_status.json` and logs; use backups/manual recovery before launching if rollback was incomplete |

## Developer packaging checks (not a release)

```powershell
python tools/make_release_zip.py --output-dir build/release-package-test
python -m unittest tools.test_release_zip
python tools/test_release_zip_integration.py
```

Use the project virtual environment with requirements installed. The builder includes current source, web files, launchers and updater; it excludes config, `.env`, local secret lists, caches, logs, snapshots, jobs, backups and temporary files. It validates required files and version, preserves shell executable permissions, and writes a SHA-256 sidecar. Existing outputs require another folder or explicit `--force` to replace.

The integration check creates an isolated test ZIP/extraction and renders the main pages with network access blocked. Neither command publishes a release or installs over the live app. V2.0.0 includes the new camera assets, dependency-setup helper, tests, and audit documentation. A clean install on another physical Windows PC remains unverified; read the release summary for the remaining limitations.
