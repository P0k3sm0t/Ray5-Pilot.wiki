# Ray5 Pilot Safety and Test Fire Guide

This guide explains Ray5 Pilot safety-related settings and how to use the **Test Fire** feature carefully.

Ray5 Pilot controls a laser engraver. A laser engraver can cause eye injury, burns, fire, smoke exposure, property damage, or equipment damage if used incorrectly.

---

## General Safety Warning

Always supervise laser operation.

Before running jobs or using Test Fire:

- Wear proper laser eye protection for your laser wavelength.
- Use an enclosure when possible.
- Keep air assist working.
- Use ventilation or filtration.
- Keep fire safety equipment nearby.
- Never leave the laser unattended.
- Keep reflective objects away from the beam path.
- Confirm material is laser-safe.
- Confirm the file is laser G-code, not 3D-printer G-code.
- Confirm the laser is focused correctly.
- Confirm machine movement is unobstructed.
- Keep access to physical power cutoff.

Ray5 Pilot software controls are helpful, but they are not a substitute for direct supervision and physical safety controls.

---

## Safety Areas in Ray5 Pilot

Safety-related controls are found in several places:

```text
Settings → Safety
Settings → Job Control
Settings → Upload → G-code Safety Scanner
Dashboard → Manual Controls
Dashboard → Status
Dashboard → Live Console
```

Important safety controls include:

- Enable test fire
- Test fire power
- Test fire duration
- Stop Job behavior
- Laser off before stop
- G-code safety scanner
- Dangerous raw command confirmation
- Manual Controls Stop Job
- Status card alarm/laser state
- Machine Settings warnings

---

## Settings → Safety

The Safety card controls low-power Test Fire behavior.

Common fields:

```text
Enable test fire
Test fire power (S value)
Test fire duration (ms)
```

The Safety card also includes reminders that Test Fire emits laser light and requires eye/fire safety.

---

## Enable Test Fire

Setting:

```text
Enable test fire
```

When enabled, the Dashboard shows or allows the Test Fire button.

Recommended default:

```text
Disabled unless needed
```

Keep Test Fire disabled when not actively testing.

---

## Test Fire Power (S Value)

Setting:

```text
Test fire power (S value)
```

This controls the laser S-value sent during Test Fire.

Example:

```text
50
```

Ray5 Pilot sends this directly as an M4 S-value.

Allowed range may be:

```text
0 to 500
```

Known working values can vary by machine.

Start low. Do not assume another user's S-value is safe for your setup.

---

## Test Fire Duration

Setting:

```text
Test fire duration (ms)
```

This controls how long the laser stays on during Test Fire before Ray5 Pilot sends laser off.

Example:

```text
2000
```

means 2000 milliseconds, or 2 seconds.

Allowed range may be:

```text
up to 5000 ms
```

Use short durations when testing.

---

## What Test Fire Sends

Ray5 Pilot's Test Fire behavior is intended to briefly fire the laser and then force it off.

Typical behavior:

```text
M4 S<configured value>
wait configured duration
M5
```

Example:

```text
M4 S50
wait 2000 ms
M5
```

`M5` turns laser output off.

---

## When to Use Test Fire

Use Test Fire for limited, supervised testing such as:

- Confirming the laser responds.
- Checking very low-power marking.
- Verifying focus on safe test material.
- Confirming laser output after setup changes.

Use safer alternatives when possible.

Do not use Test Fire as a normal engraving/cutting workflow.

---

## Test Fire Safe Procedure

1. Place safe test material under the laser.
2. Confirm the area is clear.
3. Wear proper eye protection.
4. Turn on enclosure/ventilation/air assist as needed.
5. Confirm Test Fire power is low.
6. Confirm duration is short.
7. Keep your hand near physical power cutoff.
8. Click Test Fire once.
9. Confirm Ray5 Pilot sends laser off.
10. Inspect the result.
11. Disable Test Fire again if no longer needed.

---

## What Not To Do With Test Fire

Do not:

- Test fire into open air.
- Test fire onto reflective material.
- Test fire near flammable clutter.
- Use high S-values casually.
- Use long durations casually.
- Leave Test Fire enabled permanently.
- Use Test Fire while a job is running.
- Use Test Fire as a substitute for a proper job file.

---

## Stop Job Safety

Stop behavior is configured in:

```text
Settings → Job Control
```

Common Stop behavior:

```text
M5
Ctrl-X soft reset
```

This is intended to turn laser output off and abort the current run.

Recommended safety-related options:

```text
Send laser off before stop: enabled
Allow soft reset stop: enabled if Stop should abort jobs
Refresh status after stop: enabled
```

Always test Stop behavior with a safe test job before relying on it.

---

## Pause vs Stop

Pause and Stop are not the same.

### Pause

Pause/hold may temporarily pause motion but keep the job resumable.

Use Pause when you intend to continue the job.

### Stop

Stop/Abort is intended to end the job.

Use Stop when something is wrong or the job should not continue.

For urgent safety issues, physical power cutoff may still be necessary.

---

## Unlock / Clear Alarm Safety

The Dashboard has:

```text
Unlock / Clear Alarm
```

Use it only after resolving the cause of the alarm.

Possible alarm causes:

- Limit triggered
- Bad position
- Motion problem
- Controller reset
- Door/safety state
- Homing issue

Do not blindly unlock alarms repeatedly.

---

## G-code Safety Scanner

Ray5 Pilot includes a G-code safety scanner under:

```text
Settings → Upload
```

Important settings:

```text
Reject 3D-printer G-code
G-code safety scan lines
Allow unknown G-code
```

The scanner helps block obvious 3D-printer slicer files.

Examples of printer-only commands:

```text
M104
M109
M140
M190
G1 E...
```

The scanner is helpful but not perfect. Always inspect files yourself.

---

## Live Console Safety

The Live Console can send manual commands.

Dangerous examples include:

```text
M3 S...
M4 S...
$RST=...
G0 X...
G1 X...
```

Use the Dashboard buttons and Settings pages instead of raw console commands whenever possible.

Recommended:

```text
Use Test Fire instead of raw M3/M4 laser-on commands.
Use Machine Settings page instead of random $ commands.
Use Manual Controls instead of hand-typed jog commands.
```

---

## Machine Settings Safety

Machine Settings can affect:

- steps/mm
- max travel
- speed
- acceleration
- homing
- limits
- laser mode
- power behavior

Always:

```text
Refresh from Ray5
Download Backup
Change one setting
Save
Refresh again
Test carefully
```

Do not change machine settings randomly.

---

## Camera and Overlay Safety

Camera overlay is helpful for alignment, but it is not a safety system.

Before running a job:

- Confirm overlay calibration.
- Confirm material position.
- Confirm frame/job bounds.
- Confirm the overlay image is not included in output.
- Verify the real machine path.

Do not rely on the camera view alone.

---

## Update Safety

Do not update Ray5 Pilot while a laser job is running or paused.

Ray5 Pilot should block updates if it detects the Ray5 in:

```text
Run
Hold
```

Before updating:

- Stop jobs.
- Confirm Ray5 is Idle/Offline.
- Back up important files.
- Let the app restart fully.

---

## Recommended Safety Checklist Before Running a Job

Before pressing Upload + Run or Start:

```text
Ray5 supervised
Eye protection ready
Fire safety nearby
Air assist/ventilation ready
Material safe
File verified as laser G-code
Work area clear
Machine state safe
Alarm clear
Laser value 0 before start
Frame/job position checked
Stop Job available
```

---

## Emergency Behavior

If something goes wrong:

1. Use **Stop Job** if reachable.
2. Use physical power cutoff if needed.
3. Do not wait for software if there is fire or unsafe laser output.
4. After stopping, investigate logs/status.
5. Do not resume until the cause is understood.

---

## Troubleshooting Test Fire

### Test Fire Button Missing

Check:

```text
Settings → Safety → Enable test fire
```

### Test Fire Does Nothing

Check:

- Ray5 is online.
- PAGEID captured.
- Machine not in Alarm/Door/Hold/Offline.
- Test Fire enabled.
- S-value is not zero.
- Duration is valid.
- Laser is focused and connected.

### Test Fire Stays On

Ray5 Pilot should send `M5` after the configured duration.

If laser output does not stop:

- Use Stop Job.
- Send M5 if console is safe/reachable.
- Use physical power cutoff immediately if needed.
- Do not continue testing until resolved.

### Test Fire Too Strong

Lower the S-value and/or duration.

Use safe test material.

---

## Best Practices

- Keep Test Fire disabled unless needed.
- Use the lowest useful S-value.
- Use the shortest useful duration.
- Test on safe material.
- Keep M5/Stop/power cutoff available.
- Use Frame before running jobs.
- Verify every new workflow with a small low-risk test.
- Do not expose Ray5 Pilot to the internet.

---

## Summary

Ray5 Pilot includes useful safety controls, but the operator is responsible for safe laser use.

Use:

```text
Safety card for Test Fire limits
Job Control for Stop behavior
Upload scanner for blocking printer G-code
Status card for machine state
Manual Controls carefully
Machine Settings cautiously
Live Console only when needed
```

If you are unsure whether an action is safe, do not run it.
