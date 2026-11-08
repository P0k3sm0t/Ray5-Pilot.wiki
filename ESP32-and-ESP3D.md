# ESP32 and ESP3D

The ESP32 page exposes Ray5 ESP3D information, WebSocket status, EEPROM settings, backups, compare tools, and command boxes.

Use this page for deeper controller/network troubleshooting. Most users should not need it for normal jobs.

## Open ESP32

Use the top navigation:

```text
ESP32
```

## Page sections

| Section | Use |
|---|---|
| Device Overview | Device identity, HTTP read result, fresh WebSocket status and age |
| Wi-Fi & Network | Router/access-point settings returned by the firmware |
| Device Services | ESP32 services; not Pilot's own web-server settings |
| Sensors & Hardware | Firmware-supported hardware fields and ranges |
| Backups & Compare | Create/download/view masked backups and compare non-secret values |
| Advanced Tools | Search all firmware fields, explicitly enable command tools, inspect raw diagnostics |

**Read from device** refreshes device information/settings. **Open native ESP32 page** opens the Ray5's own web UI. The page derives options and validation ranges from the device; unknown firmware-specific fields remain accessible.

## Editing safely

Edits are local drafts until applied and survive category changes. Use **Review changes** to inspect requested changes, then **Apply reviewed changes** to send them. An automatic backup precedes writes. Network-changing edits require acknowledgement because they may disconnect Pilot.

Non-secret values are read back: matching values are verified; failures, missing values, and mismatches stay pending. Passwords require explicit replacement, remain hidden in reviews/diagnostics, and can be reported as accepted, not read-back verified. Discard changes restores the last loaded values.

## EEPROM backups

Ray5 Pilot backs up EEPROM before saves. Keep backups before changing network or ESP3D settings.

Sensitive values are masked in logs/backups where possible, but still treat backup files as private.

A masked backup does not contain a usable copy of stored passwords. Keep credentials separately and confirm a download reached disk before relying on it. Viewing/comparing a backup does not write anything to the Ray5.

## Network-changing settings

Be careful with ESP32 network settings. A wrong value can make the Ray5 harder to reach over Wi-Fi.

If changing network values, make sure you know how to reconnect to the Ray5 directly if needed.

## Command boxes

The page includes separate command tools for:

- G-code commands.
- ESP commands.

Use the Dashboard Live Console for simple GRBL command testing. Use the ESP32 page when troubleshooting ESP3D-specific behavior.

Manual command tools are locked until explicitly enabled in **Advanced Tools**. Commands other than a status query require confirmation. Viewing a section never sends a motion or firmware-write command.

### Status query (`?`)

The command tool collects a fresh live GRBL/WebSocket response instead of treating an HTTP acknowledgement or empty body as a controller state. Overview also shows status age; stale or missing data becomes Unknown. If a fresh report cannot be obtained, inspect connection/PAGEID/WebSocket details and the displayed error. Do not infer Offline from a bare HTTP reply or Idle from an old status line.

## Troubleshooting

| Problem | Fix |
|---|---|
| Native ESP32 page will not open | Check Ray5 IP and network |
| EEPROM load fails | Ray5 ESP3D API may be busy/offline |
| Save is blocked | Backup may have failed or value validation failed |
| Network save is blocked | Network-changing settings require explicit permission |
| WebSocket status fails | Confirm port 8849 and Ray5 connectivity |
| Raw log exposes private info | Do not share full logs without checking/redacting |
