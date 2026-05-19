# Ray5 Pilot Update Guide

This guide explains how to update Ray5 Pilot using the built-in update workflow or by manually downloading source from GitHub.

Ray5 Pilot supports two update paths:

1. **Built-in update workflow** from the Settings page for official tagged releases.
2. **Manual source workflow** for beta/testing builds or fully manual updates.

The built-in updater is intended for normal stable updates. It preserves local configuration and runtime files, and it only installs intentionally published GitHub Release ZIP assets that pass SHA-256 verification.

---

## Safety Notice

Ray5 Pilot controls a laser engraver.

Do not update while a laser job is running, paused, actively firing, or in a state where restarting Ray5 Pilot could affect machine control.

Before updating:

- Stop any running job.
- Make sure the Ray5 is Idle, Offline, or disconnected.
- Do not update while the laser is firing.
- Save any work in your laser software.
- Keep a backup if you have made local source-code changes.
- Keep `config.json` private and backed up.

The update system is designed to preserve configuration and runtime folders, but it is still best to back up important files before testing or applying updates.

---

## Current Update Model

Official in-app updates now use **tagged GitHub Releases**.

The in-app updater does **not** install from:

```text
main.zip
refs/heads/main
GitHub automatic source archive links
intermediate main-branch commits
```

This means users only receive intentionally published release packages through the built-in updater.

If someone wants to try beta/experimental code between official releases, they should use the manual source workflow instead.

---

## What the Settings Support Card Shows

The Ray5 Pilot Settings page includes a **Support** card.

The left side contains useful project/support links:

- GitHub Repository
- Open an Issue
- Wiki Home
- Longer support

The right side contains update information/actions:

- Version
- Update available
- Update Ray5 Pilot
- Download Latest Source
- status/update message

The manual **Check for Updates** button was removed.

Update checks happen automatically:

- once at startup
- when the Settings page opens
- periodically while Settings remains open, using stale-safe cached checks

The **Update Ray5 Pilot** button appears only when an update is available **and** the release package is installable.

---

## How Update Checking Works

Ray5 Pilot checks the latest GitHub Release metadata:

```text
https://api.github.com/repos/P0k3sm0t/Ray5-Pilot/releases/latest
```

It compares:

```text
local VERSION
```

against the latest release tag, for example:

```text
V1.1.5
```

If the latest release tag is newer than the local `VERSION`, Ray5 Pilot reports an update is available.

The update check is allowed to show that an update exists even if in-app installation is blocked because the release package or checksum metadata is missing.

---

## Installability Requirements

For **Update Ray5 Pilot** to appear, the latest GitHub Release must include an uploaded release ZIP asset, for example:

```text
Ray5-Pilot-v1.1.5.zip
```

The release must also provide a valid SHA-256 checksum from either:

1. a matching sidecar checksum asset, preferred:

```text
Ray5-Pilot-v1.1.5.zip.sha256.txt
```

2. or GitHub release asset digest metadata:

```text
digest: sha256:<hash>
```

Ray5 Pilot accepts common sidecar formats such as:

```text
<hash>
<hash>  Ray5-Pilot-v1.1.5.zip
SHA256=<hash>
sha256:<hash>
```

If no valid checksum is available:

- `update_available` may still be true
- `checksum_available` will be false
- `update_installable` will be false
- the Update Ray5 Pilot button will remain hidden
- the status message will explain that install is blocked because the release ZIP/checksum metadata is missing

This is not an internet failure. It means the release is missing install metadata.

---

## Built-In Update Workflow

Use this workflow when you want Ray5 Pilot to update itself to an official tagged release.

### Step 1: Open Settings

Start Ray5 Pilot and open:

```text
http://127.0.0.1:5050
```

Then go to:

```text
Settings → Support
```

### Step 2: Wait for Update Status

The Support card refreshes update status automatically.

If no update is available, Ray5 Pilot will show that it is up to date.

If an update is available and installable, Ray5 Pilot will show:

```text
Update Ray5 Pilot
```

If an update is available but not installable, the card will explain that the release ZIP/checksum metadata is missing or incomplete.

### Step 3: Click Update Ray5 Pilot

Click:

```text
Update Ray5 Pilot
```

Ray5 Pilot will ask for confirmation.

The confirmation warning explains that Ray5 Pilot will:

- shut down
- back up current files
- download the tagged release ZIP asset
- verify SHA-256
- update allowlisted app files
- restart

Do not continue if a laser job is running.

### Step 4: Confirm the Update

After confirmation:

1. Ray5 Pilot starts `updater.py`.
2. The main `app.py` shuts down.
3. `updater.py` waits for the main app to exit.
4. `updater.py` backs up current source files.
5. `updater.py` downloads the official GitHub Release ZIP asset.
6. `updater.py` verifies the ZIP SHA-256 using `--expected-sha256`.
7. `updater.py` extracts the downloaded ZIP.
8. `updater.py` copies only allowed source/UI files.
9. `updater.py` preserves config and runtime folders.
10. `updater.py` optionally runs `pip install -r requirements.txt`.
11. `updater.py` restarts `app.py`.

On Windows, Ray5 Pilot restarts in a new console window so `CTRL + C` should stop the restarted app normally.

### Step 5: Wait for the Settings Page to Refresh

After update starts, the Settings page will show:

```text
Updating Ray5 Pilot. The app will restart. This page will refresh automatically when Ray5 Pilot is back online.
```

The browser will try to reconnect to Ray5 Pilot.

Current behavior:

```text
Initial wait: 3 seconds
Poll interval: 2 seconds
Timeout: 120 seconds
```

When Ray5 Pilot is reachable again, the Settings page reloads.

If it does not reconnect automatically, refresh the page manually after Ray5 Pilot restarts.

### Step 6: Confirm Update Result

After restart, the Support card should show the last update result.

Success example:

```text
Ray5 Pilot updated successfully to 1.1.5.
```

Failure example:

```text
Ray5 Pilot update failed. See update log.
```

The update result is stored locally at:

```text
update_logs/update_status.json
```

---

# What the Updater Preserves

The updater is designed to preserve local/private files and runtime output.

It should not overwrite or delete:

```text
config.json
.venv/
.git/
.github/
logs/
camera_captures/
imported_jobs/
watched_gcode/
rejected_jobs/
timelapse/
Ray5 Pilot.exe
launcher.py
build_launcher.bat
build/
dist/
*.spec
tmp_app_out.log
tmp_app_err.log
real runtime files
```

`Ray5 Pilot.exe` may be included in release ZIP assets for user convenience, but it does not need to be tracked in git source history.

---

# Files the Updater Can Replace

The updater copies only allowlisted Ray5 Pilot source/UI files.

Allowed update files include:

```text
README.md
VERSION
.gitignore
app.py
updater.py
camera_manager.py
config.example.json
config_manager.py
ray5_client.py
job_manager.py
console_log.py
calibrate_camera.py
ray5_status_monitor.py
gcode_safety.py
requirements.txt
tools/safety_check.py
tools/secret_terms.local.example.txt
web/templates/index.html
web/templates/setup.html
web/templates/camera_calibration.html
web/templates/machine_settings.html
web/static/app.js
web/static/setup.js
web/static/machine_settings.js
web/static/style.css
web/static/favicon.ico
web/static/favicon.svg
web/static/camera_placeholder.svg
```

This keeps update behavior predictable and helps avoid copying runtime or private files.

---

# Update Backup Folders and Logs

The updater creates local update folders.

These are ignored by Git and should not be uploaded.

## update_work

Temporary download/extract folder:

```text
update_work/
```

This may contain the downloaded release ZIP, checksum sidecar, and extracted release folder during update.

## update_backups

Backup folder:

```text
update_backups/
```

Backup folders may look like:

```text
update_backups/update_YYYYMMDD_HHMMSS/
```

These contain backed-up source files from before the update.

## update_logs

Update log/status folder:

```text
update_logs/
```

This may contain:

```text
update_YYYYMMDD_HHMMSS.log
update_status.json
```

Use this folder when troubleshooting update problems.

---

# Manual Source Workflow

Use manual source updates if:

- You do not want Ray5 Pilot to update itself.
- The built-in updater fails.
- You want to inspect files before replacing them.
- You are using a custom/local modified copy.
- You want to try beta/experimental code between official releases.
- You prefer full control.

## Step 1: Download Source

For stable releases, use the GitHub Release page and download the uploaded release ZIP asset.

For beta/experimental testing, download the main-branch source ZIP:

```text
https://github.com/P0k3sm0t/Ray5-Pilot/archive/refs/heads/main.zip
```

Manual source downloads are not the same thing as the in-app updater package.

## Step 2: Stop Ray5 Pilot

In the Ray5 Pilot console window, press:

```text
CTRL + C
```

If Ray5 Pilot was restarted by the updater, use the new Ray5 Pilot console window.

Do not update files while Ray5 Pilot is running.

## Step 3: Back Up Your Current Folder

Before replacing files, make a backup of your current Ray5 Pilot folder.

Example:

```text
Ray5-Pilot-backup-before-update
```

At minimum, preserve:

```text
config.json
camera_captures/
timelapse/
imported_jobs/
watched_gcode/
rejected_jobs/
logs/
```

## Step 4: Extract the ZIP

Extract the downloaded ZIP.

GitHub main branch source archives usually create a folder like:

```text
Ray5-Pilot-main
```

Release ZIP assets usually create a folder like:

```text
Ray5-Pilot-v1.1.5
```

## Step 5: Copy Updated Source Files

Copy source/UI files from the extracted folder into your Ray5 Pilot folder.

Do not copy private/runtime files over your current setup.

Safe files to copy are similar to the updater allowlist:

```text
README.md
VERSION
.gitignore
app.py
updater.py
camera_manager.py
config.example.json
config_manager.py
ray5_client.py
job_manager.py
console_log.py
calibrate_camera.py
ray5_status_monitor.py
gcode_safety.py
requirements.txt
tools/
web/
```

Be careful with:

```text
config.json
```

Do not overwrite your local `config.json`.

## Step 6: Install Requirements

If `requirements.txt` changed, run:

```cmd
python -m pip install -r requirements.txt
```

This is usually safe to run even if requirements did not change.

## Step 7: Start Ray5 Pilot

From the Ray5 Pilot folder, run:

```cmd
python app.py
```

Then open:

```text
http://127.0.0.1:5050
```

## Step 8: Confirm Version

Check the local `VERSION` file:

```cmd
type VERSION
```

or in PowerShell:

```powershell
Get-Content .\VERSION
```

Then open:

```text
Settings → Support
```

The Support card should report that Ray5 Pilot is up to date if your local version matches the latest GitHub Release tag.

---

# Testing the Updater

For local testing, you can temporarily lower the local `VERSION` file.

Example:

```powershell
Set-Content -Path .\VERSION -Value "1.1.4"
```

If the latest GitHub Release is:

```text
V1.1.5
```

then the Support card or API should detect:

```text
Update available: 1.1.5
```

The install button appears only if the release ZIP and checksum metadata are available.

Useful API check:

```powershell
curl.exe -L "http://127.0.0.1:5050/api/github/check-updates?mode=refresh&force=true"
```

Expected when testing from an older local version:

```json
"update_available": true
"checksum_available": true
"update_installable": true
"checksum_source": "sidecar"
```

After the test, restore or update the version as needed.

## Important Test Warning

Running the actual updater will replace local source files with the current tagged release ZIP asset.

Before testing the full update:

- Back up your current folder.
- Make sure your work is committed or saved.
- Do not test while a laser job is running.
- Expect source files to change.

---

# Troubleshooting Built-In Updates

## Update Ray5 Pilot Button Does Not Appear

Check:

- Local version must be lower than the latest GitHub Release tag.
- The latest GitHub Release must include an uploaded `Ray5-Pilot-vX.X.X.zip` asset.
- The release should include a matching `Ray5-Pilot-vX.X.X.zip.sha256.txt` asset, or GitHub must expose release asset digest metadata.
- Internet access must be available.
- GitHub Releases API must be reachable.
- Browser cache may need refresh.
- The Support card may still be using a cached result; force refresh with the API command above.

## Update Check Says Up to Date When It Should Not

Check local version:

```powershell
Get-Content .\VERSION
```

Check the latest release:

```powershell
curl.exe -L "https://api.github.com/repos/P0k3sm0t/Ray5-Pilot/releases/latest" | rg -n "tag_name|name|browser_download_url|digest"
```

Make sure the latest release tag is actually newer.

Example:

```text
Local: 1.1.4
Latest release tag: V1.1.5
```

This should show an update.

## Update Available But Install Button Does Not Appear

This usually means the release exists but is not installable.

Check that the latest GitHub Release has:

```text
Ray5-Pilot-vX.X.X.zip
Ray5-Pilot-vX.X.X.zip.sha256.txt
```

or that the release asset includes GitHub digest metadata:

```text
digest: sha256:<hash>
```

If the ZIP or checksum metadata is missing, Ray5 Pilot should show an update-available message but keep the install button hidden.

## Update Check Was Rate-Limited

If GitHub returns HTTP 403/rate-limit, Ray5 Pilot should show a rate-limit message instead of a false internet-access warning.

Wait and try again later.

## Update Starts But Browser Does Not Refresh

Wait up to 120 seconds.

If it still does not refresh:

1. Check whether Ray5 Pilot restarted.
2. Open:

```text
http://127.0.0.1:5050/setup
```

3. Check the updater log:

```text
update_logs/update_YYYYMMDD_HHMMSS.log
```

4. Check:

```text
update_logs/update_status.json
```

## Update Fails

Check:

```text
update_logs/update_status.json
```

Then check the matching log file listed inside it.

Common causes:

- No internet connection
- GitHub API or download failed
- GitHub API rate limit
- release ZIP asset missing
- checksum sidecar/digest missing
- checksum mismatch
- ZIP extraction failed
- File permission issue
- App files locked
- `pip install` warning/failure
- Python executable path issue

## App Restarts But CTRL+C Does Not Work

Current expected behavior on Windows is that the updater restarts Ray5 Pilot in a new console window.

Use `CTRL + C` in the new Ray5 Pilot console window.

If it still does not work:

- Click inside the new console first.
- Try `CTRL + BREAK` if your keyboard supports it.
- Close the console window as a fallback.
- Report the update log and console behavior.

## Update Blocked Because Ray5 Is Running or Paused

Ray5 Pilot should block updates when the Ray5 appears to be in:

```text
Run
Hold
```

Stop the job and wait for the machine to become Idle or disconnect before updating.

---

# Recommended Update Practices

- Let the Support card refresh update status before updating.
- Do not update during a laser job.
- Keep backups of important local files.
- Keep `config.json` private.
- Review update logs after testing new updater behavior.
- Use manual source updates if you have heavily modified local source files.
- Use manual source downloads for beta/experimental builds between official releases.
- Test after updating with a small safe movement or simple job.
- Confirm camera, SD files, and status still work after update.

---

# Summary

Ray5 Pilot supports both built-in and manual update workflows.

Built-in update:

```text
Open Settings → Support
Wait for automatic update check
Update Ray5 Pilot
Confirm
Backup
Download tagged release ZIP asset
Verify SHA-256
Copy allowlisted files
Preserve config/runtime folders
Restart app.py
Show success/failure status
```

Manual update:

```text
Download source or release ZIP manually
Stop Ray5 Pilot
Back up current folder
Extract ZIP
Copy source files
Preserve config.json/runtime folders
Install requirements
Start app.py
```

The built-in updater is user-confirmed only. It does not silently update, does not modify `config.json`, and should not run while the Ray5 is actively running or paused.
