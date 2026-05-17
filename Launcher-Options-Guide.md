# Ray5 Pilot Launcher Options Guide

This guide explains the different ways to start Ray5 Pilot, including manual Python launch, BAT launcher files, and the optional `Ray5 Pilot.exe` launcher.

Ray5 Pilot is a local Flask web controller. The launcher options are only ways to start the app more easily. They do not replace Python, the project files, or the required dependencies unless a future full installer is created.

---

## Safety Notice

Ray5 Pilot controls a laser engraver.

Before launching and using Ray5 Pilot:

- Make sure the laser is supervised.
- Do not expose Ray5 Pilot to the internet.
- Confirm the Ray5 is not running unexpectedly.
- Keep eye protection and fire safety available.
- Stop any active laser job before updating or changing launch files.

---

## Launcher Options Overview

Ray5 Pilot can be started in several ways:

1. Manual Python launch
2. BAT file launcher
3. Optional `Ray5 Pilot.exe` launcher
4. Desktop shortcut to the EXE or BAT file

Each option starts the same Ray5 Pilot app.

---

## Option 1: Manual Python Launch

Manual launch is the most direct method.

Open PowerShell or Command Prompt in the Ray5 Pilot folder and run:

```cmd
python app.py
```

Then open:

```text
http://127.0.0.1:5050
```

### When to Use Manual Launch

Use manual launch when:

- troubleshooting
- testing code changes
- reading console output
- verifying Python/dependency problems
- running from a fresh clone

### Pros

- Simple
- Easy to debug
- Shows console output clearly
- Does not require extra launcher files

### Cons

- Requires opening a terminal manually
- Requires typing the command
- Less convenient for daily use

---

## Option 2: BAT File Launcher

A BAT file can start Ray5 Pilot with one double-click.

A simple BAT launcher may look like:

```bat
@echo off
cd /d "%~dp0"
python app.py
pause
```

This changes to the folder where the BAT file is located and starts Ray5 Pilot.

### When to Use a BAT File

Use a BAT file when:

- you want a simple one-click launch
- you want the console to stay visible
- you want easy editing
- you do not need a compiled launcher

### Pros

- Easy to create
- Easy to inspect
- Easy to edit
- Good for troubleshooting
- No build step required

### Cons

- Looks less polished than an EXE
- May trigger Windows warnings depending on system settings
- Requires Python to be available on PATH or adjusted in the BAT file

---

## Option 3: Ray5 Pilot.exe Launcher

`Ray5 Pilot.exe` is an optional launcher executable.

It is intended as a convenience launcher, not a full installed application.

The EXE launcher starts Ray5 Pilot from the project folder and opens the browser.

Expected file name:

```text
Ray5 Pilot.exe
```

Recommended location:

```text
Ray5-Pilot\Ray5 Pilot.exe
```

It should be kept in the project root near:

```text
app.py
VERSION
requirements.txt
```

### What the EXE Launcher Does

The launcher is expected to:

1. Start `app.py` from the Ray5 Pilot folder.
2. Keep a visible console window open.
3. Open the browser to:

```text
http://127.0.0.1:5050
```

4. Show errors if `app.py` cannot be found or Python cannot start.

### What the EXE Launcher Does Not Do

The launcher does not replace a full installer.

It does not:

- install Python
- install dependencies by itself
- create `config.json` by itself
- bundle all Ray5 Pilot source code by itself
- replace the project folder
- replace updates from GitHub

Python and requirements are still needed unless the launcher is later redesigned as a full bundled application.

---

## Creating a Desktop Shortcut

To create a desktop shortcut for the EXE:

1. Find `Ray5 Pilot.exe` in the Ray5 Pilot folder.
2. Right-click it.
3. Choose **Show more options** if needed.
4. Choose **Send to → Desktop (create shortcut)**.
5. Use the desktop shortcut to start Ray5 Pilot.

You can also right-click the shortcut and rename it to:

```text
Ray5 Pilot
```

---

## Recommended Daily Use

For normal daily use:

```text
Double-click Ray5 Pilot.exe
```

or:

```text
Double-click the desktop shortcut
```

For troubleshooting:

```text
python app.py
```

Manual Python launch is still the best troubleshooting method because it removes the launcher as a possible source of problems.

---

## GitHub Notes for the EXE Launcher

If `Ray5 Pilot.exe` is included in the GitHub repository, `.gitignore` must allow that specific file.

Recommended approach:

```gitignore
*.exe
!/Ray5 Pilot.exe
```

This keeps general EXE/build artifacts ignored but allows the official root launcher.

Keep build artifacts ignored:

```gitignore
build/
dist/
*.spec
```

This means Git can track:

```text
Ray5 Pilot.exe
```

but still ignore:

```text
build/
dist/
other random .exe files
PyInstaller spec files
```

---

## Updating the EXE Launcher

If the launcher code changes, rebuild the EXE and replace the root file:

```text
Ray5 Pilot.exe
```

Then commit the updated EXE if you want GitHub users to receive it.

If the app source changes but launcher behavior does not change, the EXE may not need to be rebuilt.

---

## Launcher and Self-Update Behavior

The built-in Ray5 Pilot updater updates allowlisted source/UI files.

Depending on the current updater allowlist, it may or may not update:

```text
Ray5 Pilot.exe
```

If `Ray5 Pilot.exe` is not in the updater allowlist, users may need to download the updated launcher manually or receive it through GitHub.

This is often safer because the app can update source files without trying to replace a running launcher executable.

---

## Troubleshooting

### EXE Does Not Start

Try:

1. Open PowerShell in the Ray5 Pilot folder.
2. Run:

```cmd
python app.py
```

If manual launch fails too, the issue is likely Python/dependencies/config, not the EXE launcher.

### Browser Does Not Open

Open manually:

```text
http://127.0.0.1:5050
```

### Console Opens and Closes Immediately

Start from PowerShell to see errors:

```powershell
cd "C:\Path\To\Ray5-Pilot"
.\Ray5\ Pilot.exe
```

Or run manual Python launch:

```cmd
python app.py
```

### Python Not Found

Install Python or make sure Python is available on PATH.

Test:

```cmd
python --version
```

### Dependencies Missing

Install requirements:

```cmd
python -m pip install -r requirements.txt
```

### Wrong Folder

The EXE should be in the Ray5 Pilot root folder near `app.py`.

If moved elsewhere, it may not find the app.

---

## Best Practices

- Keep `Ray5 Pilot.exe` in the project root.
- Keep the console visible for logs.
- Use manual `python app.py` when debugging.
- Keep build folders ignored.
- Only allow the official root EXE in `.gitignore`.
- Do not commit personal config or runtime files with the launcher.
- Rebuild the EXE only when launcher behavior changes.

---

## Summary

Ray5 Pilot can be launched several ways:

```text
python app.py
BAT launcher
Ray5 Pilot.exe launcher
Desktop shortcut
```

The EXE launcher is a convenience launcher, not a full installer. It makes startup easier while still using the Ray5 Pilot project files, Python, and installed requirements.
