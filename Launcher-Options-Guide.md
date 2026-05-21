# Ray5 Pilot Launcher Options Guide

Ray5 Pilot can be started with portable launcher options, including a BAT file and a Windows EXE launcher when provided.

---

## Python Launch

From the project folder:

```bash
python app.py
```

This starts the Flask web app and opens the Ray5 Pilot interface depending on launcher behavior.

---

## BAT Launcher

A BAT launcher can:

- Start Ray5 Pilot
- Use the configured Python executable
- Open the browser
- Keep the console visible for logs

This is useful for debugging.

---

## EXE Launcher

A Windows EXE launcher can provide a simpler start experience.

The EXE is included in release packages when available:

```text
Ray5 Pilot.exe
```

---

## CTRL+C Behavior

When running from a console, `Ctrl+C` can stop the server.

If an updater restarts Ray5 Pilot, it may launch a new console so `Ctrl+C` works normally.

---

## Troubleshooting Launch

If Ray5 Pilot does not start:

1. Confirm Python is installed.
2. Confirm requirements are installed.
3. Try `python app.py` directly.
4. Check console output.
5. Confirm port `5050` is not already in use.
6. Check antivirus/security software if the EXE is blocked.
