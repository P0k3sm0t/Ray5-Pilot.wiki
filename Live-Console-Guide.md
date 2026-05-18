# Ray5 Pilot Live Console Guide

This guide explains how to use the Ray5 Pilot **Live Console**, what kinds of commands you can send, what you should avoid sending, and how to use the console safely.

The Live Console is intended for troubleshooting and advanced control. It can send direct GRBL/Ray5/ESP3D-style commands to the laser controller, so it should be used carefully.

---

## Safety Warning

## v1.1.2 Safety Notes

During communication-loss safety lockout, do not use the Live Console to guess at the machine state. First verify the Ray5 screen and the physical machine.

Ray5 Pilot does not automatically send laser-on, resume, test-fire, or job-start commands after reconnecting. The Live Console remains powerful, so use it carefully during recovery.

Pause/Resume from the UI uses GRBL real-time commands `!` and `~`. Those commands may not return normal `ok` text even when the machine responds correctly.

Ray5 Pilot controls a laser engraver.

The Live Console can send commands that may:

- Move the laser head
- Turn the laser on
- Stop or reset the controller
- Unlock alarms
- Start files
- Change machine state
- Affect safety-critical behavior

Only send commands you understand.

Always supervise the laser, use proper eye protection, keep fire safety equipment nearby, and test with safe low-risk commands first.

Do not use the Live Console as a replacement for proper machine setup, job preview, or safe operating habits.

---

## What the Live Console Is

The Live Console is a dashboard tool for viewing Ray5 Pilot activity and optionally sending manual commands.

It can be useful for:

- Checking controller responses
- Troubleshooting Ray5 communication
- Sending simple GRBL commands
- Testing ESP3D command routing
- Watching logs while using buttons in the UI
- Verifying whether the Ray5 responds with `ok`
- Debugging SD card, status, camera, and command behavior

The console can show Ray5 Pilot logs and command results.

---

## Where the Live Console Is Located

The Live Console is on the Ray5 Pilot Dashboard.

In the current Dashboard layout, it appears near the bottom as a full-width card.

The raw command sender can be enabled or disabled from:

```text
Settings → Live Console
```

---

## Live Console Settings

The Live Console behavior is controlled in the Settings page.

### Enable raw console command sender

Allows manual GRBL/Ray5 commands from the Live Console.

If disabled, the console can still be useful for logs, but manual command sending is not available.

### Confirm dangerous raw commands

Prompts before sending commands that may move, fire, unlock, reset, or run files.

Recommended: enabled.

This helps prevent accidental dangerous commands.

---

## What You Can Send

You can usually send simple GRBL-style commands and Ray5/ESP3D commands that the controller understands.

Examples below are informational. Your firmware may respond differently.

---

## Safe Diagnostic Commands

These are good first tests because they normally do not move the machine or fire the laser.

### Show GRBL settings

```text
$$
```

Used to request controller settings.

Depending on ESP3D/Ray5 behavior, the immediate response may only be:

```text
ok
```

and the actual settings may arrive asynchronously through the WebSocket/log stream.

### Show parser state

```text
$G
```

Shows modal parser state, such as units, distance mode, and motion mode.

### Show build/info

```text
$I
```

Shows controller build or firmware information if supported.

### Status report

```text
?
```

Requests current machine status if supported.

Expected style may look like:

```text
<Idle|MPos:0.000,355.000|FS:0,0|WCO:0.000,0.000>
```

### Check current position

```text
M114
```

May work on some firmware, but GRBL-style controllers may not support it.

---

## Motion Commands

Motion commands can move the laser head. Use with caution.

Before sending motion commands:

- Make sure the laser is off.
- Make sure the machine has room to move.
- Use small distances first.
- Keep your hand near the physical power switch if needed.
- Do not send motion commands while a job is running unless you fully understand the state.

### Relative jog command

Example:

```text
$J=G91 G21 X10 F500
```

Meaning:

```text
$J=  GRBL jog command
G91  relative movement
G21  millimeters
X10  move X positive 10 mm
F500 feedrate
```

### Diagonal jog command

Example:

```text
$J=G91 G21 X10 Y10 F500
```

This moves X and Y together.

### Small reverse jog

```text
$J=G91 G21 X-5 F500
```

### Absolute move example

```text
G21
G90
G0 X100 Y100 F1000
```

This tells the machine to use millimeters, absolute coordinates, and move to X100 Y100.

Use absolute moves only when you are sure the coordinate system and work area are correct.

---

## Laser-Off Commands

Laser-off commands are generally safe and useful.

### Turn laser off

```text
M5
```

Use this to force laser output off.

Ray5 Pilot also uses `M5` before some safety-sensitive actions.

---

## Alarm and Reset Commands

Use these carefully.

### Unlock alarm

```text
$X
```

Unlocks GRBL alarm state.

Only use after the cause of the alarm is understood and resolved.

### Soft reset

Ray5 Pilot Stop/Abort may use Ctrl-X soft reset internally.

In text form, this may not be easy to type directly into a browser input. Use the UI Stop Job button unless you know exactly how the console sends control characters.

Soft reset can interrupt the current job and reset controller state.

---

## Laser-On Commands

Laser-on commands are dangerous.

Do not send laser-on commands unless you are intentionally testing on a fire-safe surface with proper eye protection and supervision.

Examples of laser-on style commands:

```text
M3 S50
M4 S50
```

Where `S` is the laser power value.

Ray5 Pilot's Test Fire feature is safer for brief controlled laser tests because it sends laser on for a configured duration and then sends `M5`.

Recommended:

```text
Use the Test Fire button instead of raw laser-on console commands.
```

If you do send a laser-on command manually, be ready to send:

```text
M5
```

immediately.

---

## File and SD Commands

Some firmware supports SD/file commands or ESP3D commands through the command endpoint.

Use Ray5 Pilot's built-in buttons instead when possible:

- Imported Jobs → Upload
- Imported Jobs → Upload + Run
- SD Card Files → Refresh
- SD Card Files → Start
- SD Card Files → Delete

Manual file commands can be firmware-specific and may start jobs unexpectedly.

Avoid sending file-run commands from the console unless you fully understand the command and current machine state.

---

## What You Should Not Send

Do not send commands you do not understand.

Avoid experimenting with commands that can permanently change settings, reset the controller, or move/fire unexpectedly.

### Do not send unknown reset commands

Avoid commands like:

```text
$RST=$
$RST=#
$RST=*
```

These can reset controller settings, coordinate systems, or stored values depending on firmware.

Use Firmware Settings backup tools before changing controller settings.

### Do not send random `$` commands

Some `$` commands change persistent settings.

Example:

```text
$130=395
```

This changes the X max travel value.

Use the Firmware Settings page for settings changes because it shows the current value, lets you download a backup, validates input, and saves only changed rows.

### Do not send 3D-printer commands

Avoid commands intended for 3D printers, such as:

```text
M104
M109
M140
M190
G1 E10
```

These are not laser workflow commands and may be unsupported or unsafe.

### Do not paste entire G-code jobs into the console

The console is not the right place to run full jobs.

Use:

```text
Imported Jobs
SD Card Files
Upload
Upload + Run
```

instead.

### Do not send laser-on commands casually

Avoid raw laser fire commands such as:

```text
M3 S500
M4 S500
```

unless you are intentionally testing and have safety controls in place.

Use the Test Fire button for controlled low-power timed testing.

### Do not expose the console over the internet

If Ray5 Pilot is bound to `0.0.0.0`, LAN devices may access the UI.

Do not expose Ray5 Pilot to the internet. No authentication is currently included.

---

## Safer Alternatives to Raw Console Commands

Use Ray5 Pilot UI buttons whenever possible.

| Task | Safer UI option |
|---|---|
| Move the laser head | Manual Controls jog pad |
| Move diagonally | Manual Controls diagonal buttons |
| Move to center | Manual Controls Center button |
| Move to preset | Go To Preset |
| Home the machine | Home button |
| Turn laser off / stop job | Stop Job |
| Unlock alarm | Unlock / Clear Alarm |
| Test laser output | Test Fire |
| Upload a file | Imported Jobs or SD Card Files |
| Start a file | Upload + Run or SD Card Files Start |
| Change controller settings | Firmware Settings page |
| Check/update config | Settings page |

---

## Recommended First Console Tests

When testing the console, start with read-only or low-risk commands.

1. Open the Dashboard.
2. Confirm Ray5 is Online.
3. Open the Live Console.
4. Send:

```text
$$
```

5. Watch for `ok` or settings output.
6. Send:

```text
?
```

7. Confirm status response if supported.
8. Send:

```text
M5
```

9. Confirm the command returns `ok` or completes without error.

Only move on to motion commands after these basic tests.

---

## Recommended Motion Test

Use a small move first.

1. Make sure the laser is off.
2. Make sure the head has room to move.
3. Send:

```text
$J=G91 G21 X1 F500
```

4. Confirm the head moves 1 mm.
5. Send:

```text
$J=G91 G21 X-1 F500
```

6. Confirm it moves back.

Do not start with large moves.

---

## Understanding Responses

Common responses may include:

### ok

```text
ok
```

Command accepted.

### error

```text
error:...
```

The controller rejected the command or the command was invalid.

### ALARM

```text
ALARM:...
```

The controller is in an alarm state.

Resolve the cause before unlocking.

### Status line

```text
<Idle|MPos:0.000,355.000|FS:0,0|WCO:0.000,0.000>
```

Shows machine state and position.

Common fields:

```text
Idle / Run / Hold / Alarm
MPos = machine position
WCO  = work coordinate offset
FS   = feed/spindle or feed/laser values
```

---

## Troubleshooting Console Problems

### Command Returns Nothing

Try:

- Confirm Ray5 is online.
- Confirm Ray5 HTTP reachable is Yes.
- Confirm PAGEID captured is Yes.
- Check Live Console logs.
- Try a simple command like `M5` or `$$`.
- Restart Ray5 Pilot.
- Power-cycle the Ray5.

### Command Returns ok but Nothing Happens

Some commands only request information or change state without visible movement.

For example:

```text
$$
```

may return `ok` immediately and output settings asynchronously.

### Movement Command Does Not Move

Check:

- Machine is not in Alarm.
- Machine is not in Door state.
- Machine is not disconnected.
- Feedrate is valid.
- Jog command syntax is valid.
- The move does not exceed soft limits.
- The machine is homed or positioned as expected.

### Console Shows Permission or Safety Confirmation

If dangerous command confirmation is enabled, Ray5 Pilot may ask before sending certain commands.

This is expected.

---

## Good Console Habits

- Send one command at a time.
- Start with read-only commands.
- Use small jog moves.
- Keep laser-off command `M5` ready.
- Prefer UI buttons for normal operation.
- Do not paste unknown code from the internet.
- Do not paste full jobs into the console.
- Keep logs/screenshots when troubleshooting.
- Mask private URLs, usernames, and passwords before sharing logs.

---

## When to Use the Live Console

Use it for:

- Diagnostics
- Confirming command routing
- Checking controller responses
- Testing simple GRBL commands
- Debugging Ray5/ESP3D behavior
- Sending safe one-off commands

Avoid it for:

- Normal job running
- Large file execution
- Random firmware changes
- Laser firing tests that should use Test Fire
- Firmware setting edits that should use Firmware Settings

---

## Summary

The Live Console is powerful, but it should be treated as an advanced troubleshooting tool.

Best practice:

```text
Use Dashboard controls for normal work.
Use Firmware Settings for controller settings.
Use Imported Jobs / SD Files for running jobs.
Use Live Console for diagnostics and careful one-command tests.
```

If you are unsure what a command does, do not send it.
