# Ray5 Pilot ESP32 / ESP3D Guide

The ESP32 page reads and edits Ray5 ESP32 / ESP3D information and EEPROM settings.

It is designed for advanced users who need to inspect network, ESP3D, EEPROM, and controller-side settings exposed by the Ray5 ESP32 interface.

---

## What the ESP32 Page Shows

The ESP32 page includes:

- ESP3D firmware/info card
- WebSocket status summary
- EEPROM settings table
- Backup and save controls
- G-code command box
- ESP command box
- Raw log / advanced sections

---

## Ray5 ESP32 Interfaces

Ray5 Pilot uses the Ray5 ESP32 network layer.

Typical endpoints:

```text
HTTP command endpoint: http://<ray5-ip>:8848/command?commandText=<command>
WebSocket status:      ws://<ray5-ip>:8849/
Subprotocol:           arduino
```

This Ray5 uses `commandText=` for both normal G-code commands and ESP commands.

---

## ESP3D Info

The ESP32 page reads ESP3D info with:

```text
[ESP800]json=yes
```

Typical info includes:

- Firmware version
- Firmware target
- Hardware type
- Hostname
- Axis count
- WebSocket port
- WebSocket IPs
- SD connection info
- Authentication status

---

## EEPROM Settings

The ESP32 page reads EEPROM settings with:

```text
[ESP400]json=yes
```

The EEPROM table can include settings such as:

```text
Sta/SSID
Sta/Password
Sta/IPMode
Sta/IP
AP/SSID
AP/Password
AP/IP
Http/Port
Telnet/Port
Radio/Mode
SD/history
Flame/Value
```

Sensitive values such as passwords are masked in the UI and logs.

---

## Editing EEPROM Settings

The ESP32 settings table opens ready to edit.

Input types are based on the EEPROM setting type:

- `S` = string
- `I` = integer
- `A` = IP address
- `B` = option/dropdown value

Only changed fields are sent during save.

---

## Saving EEPROM Settings

Ray5 Pilot saves ESP32 EEPROM settings using:

```text
[ESP401]P=<path_or_index> T=<type> V=<value> json=yes
```

Example:

```text
[ESP401]P=SD/history T=S V=Test_History json=yes
```

Ray5 Pilot tries to save by path first and can fall back to index when needed.

---

## Automatic Backups

Before saving EEPROM changes, Ray5 Pilot creates a local backup automatically.

Default backup folder:

```text
backups/esp32/
```

Manual **Download Backup** creates a user copy through the browser. Automatic backups are stored locally before settings are written.

Backup retention keeps the newest backups and deletes older matching backup files. The default is:

```text
max_keep_backups = 15
```

---

## Safe Test Setting

A safer ESP32 test setting is:

```text
SD/history
```

Example test value:

```text
Test_History
```

Avoid testing first with:

- Wi-Fi SSID
- Wi-Fi password
- Static IP
- Gateway
- HTTP port
- Radio mode
- AP password

Those can affect network access.

---

## Offline Behavior

If the Ray5 is off or unreachable, the ESP32 page should remain open and show friendly offline/timeout messages instead of a white Flask error page.

Common offline causes:

- Ray5 is off
- Wrong IP address
- Port blocked
- Ray5 changed networks
- WebSocket not available

---

## Command Boxes

The ESP32 page includes:

### G-code Command Box

Uses `commandText=` for normal commands:

```text
?
$I
$$
$#
G0 X10 Y10
M8
M9
```

### ESP Command Box

Also uses the Ray5 command endpoint:

```text
[ESP800]json=yes
[ESP400]json=yes
[ESP410]json=yes
```

---

## Emulator Testing

The Ray5 emulator supports ESP800, ESP400, ESP401, EEPROM persistence, WebSocket status, and command testing.

Use emulator testing before changing risky settings on the real Ray5.
