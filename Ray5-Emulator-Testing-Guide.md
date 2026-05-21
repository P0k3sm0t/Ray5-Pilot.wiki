# Ray5 Emulator Testing Guide

The Ray5 emulator is a local test target for Ray5 Pilot and bridge development.

It emulates the Ray5 ESP32 / GRBL-style network behavior so you can test without powering on the real laser.

Ray5 Emulator is here: https://github.com/P0k3sm0t/ray5-emulator

---

## Emulator Ports

Default emulator services:

```text
HTTP:      http://127.0.0.1:8848
WebSocket: ws://127.0.0.1:8849/
Subprotocol: arduino
```

---

## Point Ray5 Pilot to the Emulator

In Ray5 Pilot Settings:

```text
Ray5 host:       127.0.0.1
HTTP port:       8848
WebSocket port:  8849
```

Start the emulator, then open Ray5 Pilot.

---

## What You Can Test

The emulator can be used to test:

- Dashboard status
- Manual movement
- GRBL settings read/save
- ESP32 ESP3D info
- ESP32 EEPROM read/save
- SD file lists
- Upload only
- Upload + Run
- Command box
- Offline development workflows

---

## GRBL Settings Testing

Use the GRBL page to:

1. Read settings.
2. Change a harmless value.
3. Save.
4. Refresh.
5. Confirm the value persists.

The emulator can persist GRBL setting state depending on configuration.

---

## ESP32 EEPROM Testing

Use the ESP32 page to test EEPROM saves.

A safe field is:

```text
SD/history
```

Example:

```text
Test_History
```

Refresh after save to confirm the value persists.

---

## Upload / Run Testing

Test file workflows by uploading a `.gc` file and running:

```text
$sd/run=/filename.gc
```

The emulator can simulate `Run` status and return to `Idle`.

---

## Resetting Emulator State

If persistence is enabled, emulator state may be stored in files such as:

```text
emulator_eeprom_state.json
emulator_grbl_settings_state.json
emulator_uploads/
```

Delete these files/folders and restart the emulator to reset mock state.

---

## Why Use the Emulator

Use the emulator when:

- The real Ray5 is off
- You are testing UI changes
- You are testing updater behavior
- You are testing settings save behavior
- You want to avoid repeated power cycling
- You want safe repeatable development data
