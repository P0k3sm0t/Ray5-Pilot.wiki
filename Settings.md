# Settings

The Settings page controls Ray5 Pilot's local app configuration. It writes to `config.json` in the Ray5 Pilot folder.

Do not upload `config.json` to GitHub because it may contain private network details or camera URLs.

## Open Settings

Use the top navigation:

```text
Settings
```

Save with **Save settings** in the bottom save bar. Switching categories keeps pending edits. **Discard changes** restores the last loaded or successfully saved values; a save error leaves edits pending so you can retry. Changing the Web UI host/port requires a restart.

## Category navigation

| Category | What it controls |
|---|---|
| Connection | Ray5 host/HTTP connection and live WebSocket status |
| Camera & Alignment | Camera connection, deskew/postprocess, overlay alignment, snapshots/history |
| Jobs & Files | Watched/imported folders, upload compatibility, SD file behavior |
| Motion & Framing | Workspace limits, frame defaults, jog and preset values |
| Safety & Job Control | Test-fire limits, Stop/recovery, G-code scanner, console confirmations |
| App & Updates | Pilot's Web UI, timelapse, support and update checks |
| Advanced | Diagnostic logging and status-source options |

On small screens the category buttons wrap above the settings. Less-used options are in expandable groups. Every category changes Pilot's local config; GRBL and ESP32 remain separate device-settings pages.

## Field reference

The following names describe the groups inside those categories, not separate navigation pages.

### Ray5 Network

Use this for the Ray5 IP/host and connection settings.

Check this card when the Status card says the Ray5 is offline or HTTP is not reachable.

WebSocket ping tuning is under **Connection > Live machine status > Advanced connection tuning**:

- **WebSocket Ping Interval** — automatic WebSocket ping interval in seconds. Use `0` to disable automatic pings.
- **WebSocket Ping Timeout** — seconds to wait for a WebSocket ping response when pings are enabled.

The default ping interval is `0`, which keeps automatic WebSocket pings disabled. This reduces extra traffic to the Ray5 ESP32 during long jobs.

### Web UI

Controls the Ray5 Pilot web server host and port.

**Open browser on startup** (`web_ui.open_browser_on_start`) opens the configured address once the server is ready. Disable it for headless use; restart Pilot to apply. The V2.0.0 launchers no longer open a second hardcoded 5050 tab.

**Active Job Poll Interval** is under **Connection > Live machine status > Advanced connection tuning**, not Web UI. It controls status polling while running, holding, jogging, or door-active; the default is `4.0` seconds.

Recommended local-only host:

```text
127.0.0.1
```

Do not expose Ray5 Pilot to the internet. If you bind to `0.0.0.0`, devices on your LAN may be able to reach the UI.

### Camera

Set the camera URL used by the Dashboard video card, snapshots, overlay, and timelapse.

Use Camera Test on the Dashboard after changing this.

### Camera Processing / Deskew

Controls processed snapshot output. This is used for overlay images like `latest.jpg`.

Useful settings include:

- Deskew enabled
- Deskew source points
- Output width/height
- Postprocess enabled
- Final size
- DPI
- Overlay guides
- Cross, border, and corner marks
- Rotation: `90` is counter-clockwise; `270` is clockwise.

Final pixels and DPI determine the intended imported size: `pixels / DPI * 25.4` gives millimeters. For example, 1700 pixels at 143.93 DPI is approximately 300 mm. Verify the image size in the laser software; DPI metadata is not a substitute for geometric calibration.

When physical overlay width/height are configured, Pilot derives output DPI from those dimensions. Check those fields as well as postprocess DPI when troubleshooting import scale.

### Snapshots & History

Under **Camera & Alignment**, select the output folder and whether timestamped history is saved. The default folder is `camera_captures/`. With history enabled, `keep_last: 0` means unlimited timestamped history. Capture-time retention never removes the two latest images, but **startup cleanup is separate and can remove old/latest snapshots**. Save any images you need to keep elsewhere before restarting. Cleanup-on-capture applies when history is off.

### Camera Overlay Alignment

Fine-tunes overlay alignment after the main camera calibration is close.

Use this when the overlay image is close but the actual burn lands slightly offset.

### Imported Jobs

Controls local imported job storage and watched folder behavior.

Use this if files are not appearing in Imported Jobs or if the watched folder is not importing.

### Framing

Controls generated frame behavior.

Frame settings affect how Ray5 Pilot moves around the job bounds for preview/framing. Keep workspace min/max correct so framing stays inside the usable bed.

Review frame margin and feed before moving. Invalid/nonfinite numbers and nonpositive feeds are rejected. Parsed bounds are a convenience, not proof that arbitrary G-code stays inside the machine limits.

The SD Frame action shares `framing.margin_mm`, `framing.feedrate`, and machine workspace limits with the existing planner, but always enforces laser-off framing and workspace validation. It also requires a successful read of the actual SD file and fresh live Idle status. Disabling an imported-frame validation setting does not bypass these SD checks. See [SD Card Files](SD-Card-Files). Calibration-page presentation changes do not change these settings or machine coordinates.

### Manual Controls

Controls jog step/feed defaults, preset move position, and manual control behavior.

### SD Files

Controls SD file list behavior.

Common options include:

- Auto-refresh
- Refresh interval
- Start actions
- Download actions
- Delete actions
- Preview support if firmware supports it

### Timelapse

Controls timelapse capture behavior.

Important options:

- Enable timelapse
- Snapshot interval
- Final frame delay after job ends
- Playback FPS
- Image source: processed overlay or raw camera frame

When enabled, Upload + Run and SD Start can arm timelapse automatically. Run starts capture, Hold pauses, Run resumes, and Idle stops/saves.

### Upload

Controls how files are uploaded to the Ray5 SD card.

Recommended default behavior is to preserve original file content unless troubleshooting.

Options include:

- Preserve original file content
- Sanitize filenames
- Auto-shorten long Ray5 filenames
- Optional screen-compatible rewrite
- Optional M4 to M3 conversion
- Force extension
- Normalize line endings
- G-code safety scanner

### Job Control

Controls Pause/Resume/Stop behavior.

Default Stop behavior is intended to send laser off first, then abort with a soft reset when allowed.

Important options:

- Stop mode
- Allow soft reset stop
- Send laser off before stop
- Unlock after reset
- Refresh status after stop

### Status / Live Status

Controls WebSocket live status and related status behavior.

Known Ray5 live status settings normally include:

```text
Port: 8849
Path: /
Subprotocol: arduino
```

Keep debug status logging off unless troubleshooting because it can create noisy logs.

For long-job stability, slow active-job polling and keep automatic WebSocket pings disabled unless troubleshooting. These controls are together under **Connection > Live machine status**.

### Live Console

Controls whether the Dashboard console can send raw commands.

Options:

- Enable raw console command sender
- Confirm dangerous raw commands

Keep confirmation on if the command sender is enabled.

### Safety

Controls low-power timed test fire.

Keep test fire disabled unless you are actively using it. Test fire still emits laser light.

### Support / Update

Shows project links and update state.

Use GitHub Issues for bugs and feature requests. **App & Updates** checks published releases independently of loading/saving settings. Applying updates is blocked during machine activity, uploads, timelapse recording/saving, communication-loss lockout, and laser-test activity. See [Updates](Updates) for backup, recovery, and preservation limits.

## Troubleshooting Settings

| Problem | Fix |
|---|---|
| Changes do not apply | Click Save settings, read any validation error, then refresh Dashboard; restart for Web UI host/port changes |
| App cannot reach Ray5 | Check Ray5 Network IP/host |
| Camera does not work | Check Camera URL, then run Test Camera |
| Live status not working | Check Status / Live Status WebSocket settings |
| SD list is missing | Check SD Files options and Ray5 connection |
| Test Fire button disabled | Enable test fire in Safety settings |
| Console sender missing | Enable raw console command sender |
| Update not offered | Only tagged release ZIP assets with valid checksum are installed in-app |
