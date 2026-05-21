# Ray5 Pilot Setup and Usage Guide

This guide explains how to set up Ray5 Pilot, connect it to the Longer Ray5, and confirm the main features are working.

---

## What Ray5 Pilot Connects To

Ray5 Pilot talks to the Ray5 ESP32 network controller.

Default Ray5 network services:

```text
HTTP command interface:  http://<ray5-ip>:8848
WebSocket status:        ws://<ray5-ip>:8849/
WebSocket subprotocol:   arduino
```

Ray5 Pilot uses these services for status, manual control, file workflows, GRBL settings, ESP32 EEPROM tools, and command handling.

---

## Basic Setup

1. Connect the Ray5 to your network.
2. Find the Ray5 IP address from the Ray5 screen, router, or ESP32 page.
3. Start Ray5 Pilot.
4. Open the Ray5 Pilot web UI.
5. Go to **Settings**.
6. Set the Ray5 host/IP and ports.
7. Save settings.
8. Return to the Dashboard and confirm status updates.

Typical settings:

```text
Ray5 host:       10.0.0.xxx
HTTP port:       8848
WebSocket port:  8849
```

For emulator testing:

```text
Ray5 host:       127.0.0.1
HTTP port:       8848
WebSocket port:  8849
```

---

## First Connection Test

After setting the IP:

1. Open the Dashboard.
2. Check the status card.
3. Confirm the state is `Idle`, `Offline`, or another meaningful state.
4. Open the Live Console.
5. Send:

```text
?
```

A healthy Ray5-style status response looks similar to:

```text
<Idle|MPos:0.000,0.000,0.000|FS:0,0|Ov:100,100,100>
```

---

## Main Navigation

Ray5 Pilot includes these major pages:

- **Dashboard**: status, manual controls, camera, timelapse, files, jobs, console
- **Settings**: local Ray5 Pilot configuration
- **GRBL**: Ray5/GRBL `$` settings
- **ESP32**: ESP3D info, EEPROM settings, WebSocket status, command tools

The **GRBL** page was previously called Firmware Settings. Internal file/API names may still use `machine_settings` for compatibility.

---

## Recommended First Tests

Use small, safe tests first:

1. Confirm status is updating.
2. Send `?` from the console.
3. Try a very small jog move.
4. Load the GRBL page and read settings.
5. Load the ESP32 page and read ESP3D/EEPROM data.
6. Use the emulator for save/upload testing before experimenting on the real Ray5.

---

## Do Not Test First With Risky Settings

Avoid changing these until you understand the workflow:

- Wi-Fi SSID or password
- Static IP settings
- HTTP port
- Radio mode
- GRBL max travel
- Homing direction
- Steps/mm
- Laser power limits

For ESP32 save testing, a safer test field is:

```text
SD/history
```

For GRBL save testing, use a harmless emulator-only setting first.

---

## Local Configuration

Ray5 Pilot stores local settings in:

```text
config.json
```

This file may contain private IPs, paths, and local preferences. Do not upload it publicly.

Use:

```text
config.example.json
```

as the shareable example configuration.
