# Launcher Options

This page explains the ways to start Ray5 Pilot on Windows, Linux, and macOS.

All launch methods start the same app. The launcher only changes how Ray5 Pilot is opened and how the Python environment is prepared.

Python 3.10+ must already be installed and available on PATH. The EXE is not a standalone bundled application. Keep the complete extracted folder together. First startup needs internet access for dependencies; the Windows BAT currently checks/upgrades pip and installs requirements on every launch.

## Option 1: Manual Python launch

Use this when troubleshooting because the console stays visible.

Open Command Prompt or PowerShell inside the Ray5 Pilot folder and run:

```cmd
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
if not exist config.json copy config.example.json config.json
python app.py
```

On later starts, activate the existing `.venv` and run `python app.py`. A manual launch does not install dependencies or automatically open the browser. Do not overwrite a personal config with the example.

Then open:

```text
http://127.0.0.1:5050
```

Keep the terminal window open. Closing it stops Ray5 Pilot.

## Option 2: BAT launcher

The release includes:

```text
Start_Ray5_Pilot.bat
```

Use this for normal Windows startup when you want a simple double-click launcher.

The BAT launcher is useful because it shows startup errors in a console window. If the browser does not open or the app fails to start, read the BAT window first.

It creates `.venv` when missing, activates it, checks/upgrades pip, installs `requirements.txt`, creates `config.json` only if absent, opens the default browser, and runs `app.py` from that environment. Dependency failures stop startup with an error; Python itself is not installed by the BAT.

## Option 3: EXE launcher

Some releases include:

```text
Ray5 Pilot.exe
```

The EXE is a convenience launcher. It does not replace the Ray5 Pilot source files and does not change how the laser is controlled.

The current EXE delegates to `Start_Ray5_Pilot.bat`, sharing the same `.venv` and dependency setup. An older EXE may still launch a global Python directly. For `ModuleNotFoundError: No module named 'cv2'`, use the BAT from the extracted folder, or install requirements/run with `.venv\Scripts\python.exe`. Merely installing OpenCV into a different interpreter will not repair an old EXE's interpreter choice.

## Option 4: Linux/macOS shell launcher

The release includes:

```text
start-ray5-pilot.sh
```

Use this for Linux or macOS startup from a terminal. From inside the Ray5 Pilot folder, make the script executable if needed:

```bash
chmod +x start-ray5-pilot.sh
```

Then run:

```bash
./start-ray5-pilot.sh
```

The shell launcher creates `.venv` if needed, checks that pip works inside the virtual environment, installs requirements, creates `config.json` from `config.example.json` if missing, opens the web UI when possible, and starts `app.py`.

On Debian, Ubuntu, Zorin, Linux Mint, and similar systems, Python may be installed without venv support. If the launcher reports that pip or ensurepip is missing, install venv support first:

```bash
sudo apt update
sudo apt install python3-venv python3-pip
```

If a broken `.venv` was already created, remove it and run the launcher again:

```bash
rm -rf .venv
./start-ray5-pilot.sh
```

## Option 5: Linux/macOS manual Python launch

Use this when troubleshooting on Linux or macOS because the terminal output stays visible. From inside the Ray5 Pilot folder, run:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python app.py
```

Then open:

```text
http://127.0.0.1:5050
```

If you do not want to use a virtual environment, you can run `python3 app.py` directly after installing requirements, but a `.venv` is recommended so Ray5 Pilot dependencies stay isolated from the system Python.

## Desktop shortcut

You can create a desktop shortcut to the BAT, EXE, or shell launcher. Keep the shortcut pointing to the launcher inside the Ray5 Pilot folder so relative paths continue to work.

## How to read launcher problems

| Symptom | Meaning | Fix |
|---|---|---|
| Browser opens but page fails | App may not have started | Check the console window |
| `python` or `python3` not found | Python is missing from PATH | Install Python or use full Python path |
| `.venv/bin/python: No module named pip` | Broken Linux/macOS virtual environment | Install `python3-venv`, remove `.venv`, rerun launcher |
| `Permission denied` on `.sh` | Shell launcher is not executable | Run `chmod +x start-ray5-pilot.sh` |
| Module import error | Requirements are missing | Run `pip install -r requirements.txt` |
| Port already in use | Another Ray5 Pilot copy is running | Close the old console or change port |
| Window opens then closes | Startup crashed | Start with manual Python launch to see the error |

## Troubleshooting

If Ray5 Pilot will not start, use manual Python launch first. It gives the clearest error output.

In V2.0.0 only the app opens the browser after readiness; do not add another browser-open command to a custom launcher. Disable **Settings > App & Updates > Web UI > Open browser on startup** for headless use.

If the app starts but cannot reach the Ray5, the launcher is not the problem. Go to [Status Card](Status-Card), [Settings](Settings), and [Troubleshooting](Troubleshooting).

### Browser address and readiness

The app opens the configured host/port once an HTTP readiness check succeeds. Loopback is used for browser access when the server binds to all interfaces. Set `web_ui.open_browser_on_start: false` to disable automatic opening. If the OS has no usable browser, open the configured URL manually.

The BAT and shell launcher use `tools/prepare_environment.py` to cache successful setup in `.venv`. Unchanged requirements, package versions, and valid imports skip pip/network setup. Missing/broken/changed dependencies trigger setup again. Python must already be installed; the first install needs network access. The launcher no longer forces a pip upgrade on every start.

Do not start a second copy on a port already used by your working Pilot. A clean-install test should use a separate extracted folder, fresh `.venv`, sanitized config, and another port, with the test copy's browser URL adjusted accordingly.

Packaging, checksum, updater extraction, and offline page checks are part of V2.0.0 validation. A clean installation on a different physical Windows PC is still not established by local tests. Python and the complete extracted folder remain required.
