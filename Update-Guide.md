# Ray5 Pilot Update Guide

This guide explains how to update Ray5 Pilot using the built-in update tools or by manually downloading the latest source from GitHub.

Ray5 Pilot supports two update paths:

1. **Built-in update workflow** from the Settings page.
2. **Manual update workflow** using the GitHub source ZIP.

The built-in updater is intended to make normal source/UI updates easier while preserving local configuration and runtime files.

---

## Safety Notice

## v1.1.2 Update Notes

Ray5 Pilot v1.1.2 includes safety and reliability changes around communication loss, SD auto-refresh, camera stream lifecycle, timelapse background processing, final timelapse frames, and Pause/Resume command handling.

After updating, review:

- Status Card Guide for communication-loss safety lockout
- SD Card Files Guide for auto-refresh pause behavior
- Timelapse Card Guide for final frame delay and background stop/build behavior
- Manual Controls Guide for Pause/Resume real-time command behavior

Ray5 Pilot controls a laser engraver.

Do not update while a laser job is running, paused, or actively connected in a way that could affect machine control.

Before updating:

- Stop any running job.
- Make sure the Ray5 is Idle, Offline, or disconnected.
- Do not update while the laser is firing.
- Save any work in your laser software.
- Keep a backup if you have made local source-code changes.
- Keep `config.json` private and backed up.

The update system is designed to preserve configuration and runtime folders, but it is still best to back up important files before testing or applying updates.

---

## What the Built-In Updater Does

The Ray5 Pilot Settings page includes a **Support** card.

It may contain:

- GitHub Repository
- Open an Issue
- Wiki Home
- Check for Updates
- Download Latest Source
- Update Ray5 Pilot

The **Update Ray5 Pilot** button only appears after **Check for Updates** finds a newer version.

The updater does not silently install updates.

The updater only runs after:

1. You click **Check for Updates**.
2. Ray5 Pilot detects a newer main-branch version.
3. You click **Update Ray5 Pilot**.
4. You confirm the warning prompt.

---

## How Check for Updates Works

The **Check for Updates** button compares:

```text
Your local VERSION file
```

against:

```text
https://raw.githubusercontent.com/P0k3sm0t/Ray5-Pilot/main/VERSION
```

This means the update checker looks at the current version number on the GitHub `main` branch.

Example:

```text
Local VERSION: 1.0.9
GitHub main VERSION: 1.0.9.1
```

Result:

```text
Source update available: 1.0.9.1
```

If both versions match:

```text
Ray5 Pilot source is up to date.
```

### Version Format

Ray5 Pilot supports dotted numeric versions such as:

```text
1.0.9
1.0.9.1
1.0.10
1.1.0
v1.0.9.1
```

Examples:

```text
1.0.9 == 1.0.9.0
1.0.9 < 1.0.9.1
1.0.9.1 < 1.0.10
v1.0.9.1 == 1.0.9.1
```

---

## How Download Latest Source Works

The **Download Latest Source** link opens the latest source ZIP from the GitHub `main` branch:

```text
https://github.com/P0k3sm0t/Ray5-Pilot/archive/refs/heads/main.zip
```

This only downloads the source ZIP.

It does not:

- install the update
- replace files
- restart Ray5 Pilot
- change `config.json`
- run any commands

Use this option if you want to update manually.

---

# Built-In Update Workflow

Use this workflow when you want Ray5 Pilot to update itself.

## Step 1: Open Settings

Start Ray5 Pilot and open:

```text
http://127.0.0.1:5050
```

Then go to:

```text
Settings → Support
```

## Step 2: Check for Updates

Click:

```text
Check for Updates
```

If no update is available, Ray5 Pilot will show:

```text
Ray5 Pilot source is up to date.
```

If an update is available, Ray5 Pilot will show an update message and reveal:

```text
Update Ray5 Pilot
```

## Step 3: Click Update Ray5 Pilot

Click:

```text
Update Ray5 Pilot
```

Ray5 Pilot will ask for confirmation.

The confirmation warning explains that Ray5 Pilot will:

- shut down
- back up current files
- download the latest source
- update app files
- restart

Do not continue if a laser job is running.

## Step 4: Confirm the Update

After confirmation:

1. Ray5 Pilot starts `updater.py`.
2. The main `app.py` shuts down.
3. `updater.py` waits for the main app to exit.
4. `updater.py` backs up current source files.
5. `updater.py` downloads the latest `main.zip`.
6. `updater.py` extracts the downloaded ZIP.
7. `updater.py` copies only allowed source/UI files.
8. `updater.py` preserves config and runtime folders.
9. `updater.py` optionally runs `pip install -r requirements.txt`.
10. `updater.py` restarts `app.py`.

On Windows, Ray5 Pilot restarts in a new console window so `CTRL + C` should stop the restarted app normally.

## Step 5: Wait for the Settings Page to Refresh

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

## Step 6: Confirm Update Result

After restart, the Support card should show the last update result.

Success example:

```text
Ray5 Pilot updated successfully to 1.0.9.1.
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

---

# Files the Updater Can Replace

The updater copies only allowlisted Ray5 Pilot source/UI files.

Allowed update files include:

```text
README.md
VERSION
.gitignore
app.py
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

This may contain the downloaded source ZIP and extracted source folder during update.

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

# Manual Update Workflow

Use manual update if:

- You do not want Ray5 Pilot to update itself.
- The built-in updater fails.
- You want to inspect files before replacing them.
- You are using a custom/local modified copy.
- You prefer full control.

## Step 1: Download Latest Source

Open:

```text
https://github.com/P0k3sm0t/Ray5-Pilot/archive/refs/heads/main.zip
```

This downloads the latest source from the GitHub `main` branch.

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

Extract:

```text
Ray5-Pilot-main.zip
```

It will usually create a folder like:

```text
Ray5-Pilot-main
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

Then open Ray5 Pilot and use:

```text
Settings → Support → Check for Updates
```

It should report that Ray5 Pilot source is up to date if your local version matches GitHub main.

---

# Testing the Updater

For local testing, you can temporarily lower the local `VERSION` file.

Example:

```powershell
Set-Content -Path .\VERSION -Value "1.0.9"
```

If GitHub main is:

```text
1.0.9.1
```

then **Check for Updates** should detect:

```text
Source update available: 1.0.9.1
```

After the test, restore or update the version as needed.

## Important Test Warning

Running the actual updater will replace local source files with the current GitHub main source.

Before testing the full update:

- Back up your current folder.
- Make sure your work is committed or saved.
- Do not test while a laser job is running.
- Expect source files to change.

---

# Troubleshooting Built-In Updates

## Update Ray5 Pilot Button Does Not Appear

Check:

- Click **Check for Updates** first.
- Local version must be lower than GitHub main `VERSION`.
- Internet access must be available.
- GitHub raw VERSION URL must be reachable.
- Browser cache may need refresh.

Test URL:

```text
https://raw.githubusercontent.com/P0k3sm0t/Ray5-Pilot/main/VERSION
```

## Check for Updates Says Up to Date When It Should Not

Check local version:

```powershell
Get-Content .\VERSION
```

Check remote version:

```text
https://raw.githubusercontent.com/P0k3sm0t/Ray5-Pilot/main/VERSION
```

Make sure the remote version is actually newer.

Example:

```text
Local: 1.0.9
Remote: 1.0.9.1
```

This should show an update.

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
- GitHub download failed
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

- Use **Check for Updates** before downloading manually.
- Do not update during a laser job.
- Keep backups of important local files.
- Keep `config.json` private.
- Review update logs after testing new updater behavior.
- Use manual update if you have heavily modified local source files.
- Test after updating with a small safe movement or simple job.
- Confirm camera, SD files, and status still work after update.

---

# Summary

Ray5 Pilot supports both built-in and manual update workflows.

Built-in update:

```text
Check for Updates
Update Ray5 Pilot
Confirm
Backup
Download main.zip
Copy allowlisted files
Preserve config/runtime folders
Restart app.py
Show success/failure status
```

Manual update:

```text
Download Latest Source
Stop Ray5 Pilot
Back up current folder
Extract ZIP
Copy source files
Preserve config.json/runtime folders
Install requirements
Start app.py
```

The built-in updater is user-confirmed only. It does not silently update, does not modify `config.json`, and should not run while the Ray5 is actively running or paused.
