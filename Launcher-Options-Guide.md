# Ray5 Pilot Launcher Options Guide

This guide explains the different ways to start Ray5 Pilot on Windows.

Ray5 Pilot can be started manually with Python, with the included BAT launcher, or with the optional `Ray5 Pilot.exe` launcher.

---

## Safety Notice

Ray5 Pilot controls a laser engraver. Start Ray5 Pilot only when the machine is safe to control and supervised.

Do not expose Ray5 Pilot to the internet. The default local address is intended for local use:

```text
http://127.0.0.1:5050
```

---

## Launcher Options

Ray5 Pilot supports these startup methods:

- Manual Python launch
- BAT launcher
- Optional EXE launcher

All options start the same Ray5 Pilot app. The launchers are convenience tools; they do not change Ray5 Pilot's machine-control behavior.

---

## Option 1: Manual Python Launch

Use this option when troubleshooting or when you want full control over the command line.

Open Command Prompt or Terminal in the Ray5 Pilot folder and run:

```cmd
python app.py
```

Then open:

```text
http://127.0.0.1:5050
```

Leave the console window open while using Ray5 Pilot.

To stop Ray5 Pilot, click inside the console window and press:

```text
CTRL + C
```

---

## Option 2: BAT Launcher

The BAT launcher is a simple Windows batch file that starts Ray5 Pilot from the project folder.

Typical file:

```text
Start_Ray5_Pilot.bat
```

The BAT launcher:

- starts Ray5 Pilot with Python
- keeps a console window visible
- shows logs and errors
- is easy to inspect or edit
- is useful for troubleshooting

If Ray5 Pilot fails to start, the BAT window usually shows the error.

---

## Option 3: EXE Launcher

The optional root launcher file is:

```text
Ray5 Pilot.exe
```

The EXE launcher is a convenience launcher for daily startup. It starts Ray5 Pilot from the project folder, keeps a console window available for logs, and opens the web interface.

The EXE launcher is **not** a full standalone installer.

Python, the Ray5 Pilot project files, and the required dependencies are still needed unless a future packaged installer is provided.

---

## What the EXE Launcher Does

The EXE launcher is intended to:

- start Ray5 Pilot more easily
- avoid manually opening Command Prompt
- keep logs visible in a console window
- open the local Ray5 Pilot web page
- make daily use simpler

It does not replace the Ray5 Pilot source files.

---

## What the EXE Launcher Does Not Do

The EXE launcher does not:

- install Python
- install requirements automatically
- include `config.json`
- include private camera or Ray5 settings
- package Ray5 Pilot as a complete standalone app
- bypass normal safety behavior
- change update behavior
- change machine-control behavior

---

## Release ZIP Notes

Ray5 Pilot's `.gitignore` can ignore general EXE/build artifacts while still allowing the official launcher to be distributed in release ZIP assets.

Expected behavior:

```text
Ray5 Pilot.exe does not need to be tracked in git source history
Ray5 Pilot.exe may be included in official release ZIP assets
build/ and dist/ remain ignored
*.spec remains ignored
temporary launcher/build files remain ignored
```

This keeps the repository clean while still allowing the official launcher file to be distributed to users.

---

## Recommended Daily Use

For normal use:

1. Double-click `Ray5 Pilot.exe` or run `Start_Ray5_Pilot.bat`.
2. Wait for the console to show Ray5 Pilot starting.
3. Open the web interface if it does not open automatically.
4. Keep the console window open.
5. Stop Ray5 Pilot with `CTRL + C` when finished.

---

## Troubleshooting

### Ray5 Pilot Does Not Start

Try:

```cmd
python app.py
```

If manual launch works but the launcher does not, the launcher path or Python environment may need to be checked.

### Browser Does Not Open

Open manually:

```text
http://127.0.0.1:5050
```

### Console Closes Immediately

Start manually from Command Prompt so the error remains visible:

```cmd
python app.py
```

### Requirements Are Missing

Install requirements from the Ray5 Pilot folder:

```cmd
python -m pip install -r requirements.txt
```

---

## Related Guides

- [Setup and Usage Guide](https://github.com/P0k3sm0t/Ray5-Pilot/wiki/Setup-and-Usage-Guide)
- [Update Guide](https://github.com/P0k3sm0t/Ray5-Pilot/wiki/Update-Guide)
- [Troubleshooting Guide](https://github.com/P0k3sm0t/Ray5-Pilot/wiki/Troubleshoot)
