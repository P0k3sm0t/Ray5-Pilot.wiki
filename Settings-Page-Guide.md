# Ray5 Pilot Settings Page Guide

The Settings page controls Ray5 Pilot's local configuration. These settings affect how Ray5 Pilot connects to the Ray5, handles jobs, manages files, shows camera feeds, and applies safety behavior.

Settings are saved locally in `config.json`.

---

## Important Notes

- `config.json` is local and private.
- Do not upload `config.json` to GitHub.
- Use `config.example.json` for shared defaults.
- Changing the wrong connection settings can make Ray5 Pilot appear offline until corrected.

---

## Major Settings Areas

The Settings page includes configuration for:

1. Ray5 network connection
2. Web UI behavior
3. Camera and video feed
4. Camera processing and deskew
5. Camera overlay alignment
6. Imported Jobs
7. Framing
8. Manual Controls
9. SD Files
10. Timelapse
11. Upload behavior
12. Job control
13. Status and live status polling
14. Live Console
15. Safety behavior
16. Support and update checks

---

## Ray5 Network Settings

These settings tell Ray5 Pilot how to reach the Ray5:

```text
Ray5 host / IP
HTTP port
WebSocket port
```

Typical Ray5 ports:

```text
HTTP:      8848
WebSocket: 8849
```

For emulator testing:

```text
Host:      127.0.0.1
HTTP:      8848
WebSocket: 8849
```

---

## Camera Settings

Camera settings control the camera stream, snapshot handling, overlay alignment, and processing.

Use the camera guides for details:

- [Video / Camera Card Guide](Video---Camera-Card-Guide)
- [Camera Overlay Configuration and Setup Guide](Camera-overlay-configuration-and-setup-guide)

---

## Imported Jobs and Watched Folder Settings

These settings control where Ray5 Pilot watches for G-code files and how imported jobs are handled.

See:

- [Imported Jobs and Watched Folder Guide](Imported-Jobs-and-Watched-Folder-Guide)

---

## Upload and SD Settings

These settings affect direct upload, filename compatibility, file refresh behavior, and SD card actions.

See:

- [SD Card Files Guide](SD-Card-Files-Guide)
- [Upload and Filename Compatibility Guide](Upload-and-Filename-Compatibility-Guide)

---

## Timelapse Settings

Timelapse settings control capture intervals, job-mode behavior, and final-frame timing.

See:

- [Timelapse Card Guide](Timelapse-Card-Guide)

---

## Support and Updates

The Support area checks for published GitHub releases and can apply official update packages.

See:

- [Update Guide](Update-Guide)
