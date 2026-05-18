# Ray5 Pilot Manual Controls Guide

This guide explains the Ray5 Pilot **Manual Controls** card, including jog movement, diagonal moves, Center, Home, Go To Preset, Unlock / Clear Alarm, air assist controls, Pause / Resume / Stop Job, and Test Fire.

The Manual Controls card is powerful because it can move the laser head and send machine-control commands. Use it carefully.

---

## Safety Notice

Ray5 Pilot controls a laser engraver.

Before using Manual Controls:

- Make sure the laser is supervised.
- Keep eye protection and fire safety in place.
- Make sure the laser head has room to move.
- Use small movement steps when testing.
- Keep the laser off unless intentionally using Test Fire.
- Do not jog while a job is running unless you understand the machine state.
- Do not use Test Fire on unsafe material.
- Keep access to physical power control.

If anything behaves unexpectedly, stop and investigate before continuing.

---

## Where Manual Controls Are Located

The Manual Controls card is on the Ray5 Pilot Dashboard.

In the current Dashboard layout, it appears in the same row as:

```text
Status | Video / Camera | Manual Controls
```

---

## What the Manual Controls Card Does

The Manual Controls card provides quick machine-control actions:

- Set jog step distance
- Set jog feedrate
- Jog X/Y directions
- Jog diagonally
- Move to center
- Home the machine
- Move to a configured preset position
- Unlock / Clear Alarm
- Air On / Air Off
- Pause / Resume
- Stop Job
- Test Fire, if enabled

---

## Step Size

The **Step (mm)** selector controls how far the laser head moves with each jog button press.

Common values may include:

```text
1 mm
5 mm
10 mm
25 mm
100 mm
```

Use small values when testing or working near edges.

Recommended first test:

```text
1 mm or 5 mm
```

Use larger steps only when you know there is enough room to move safely.

---

## Feedrate

The **Feedrate** selector controls movement speed for jog commands.

Lower feedrates move slower. Higher feedrates move faster.

Use conservative feedrates when testing.

Example:

```text
500
```

If the machine sounds rough, skips, or moves too aggressively, lower the feedrate.

---

## Jog Pad Layout

The jog pad uses a 3x3 layout:

```text
↖     Y+     ↗
X-  Center  X+
↙     Y-     ↘
```

### Y+

Moves the laser head in the positive Y direction.

### Y-

Moves the laser head in the negative Y direction.

### X+

Moves the laser head in the positive X direction.

### X-

Moves the laser head in the negative X direction.

### Diagonal Buttons

The diagonal buttons move X and Y together in one jog command.

Examples:

```text
↖ = X- and Y+
↗ = X+ and Y+
↙ = X- and Y-
↘ = X+ and Y-
```

Ray5 Pilot sends one combined XY jog request for diagonal moves.

Example concept:

```text
$J=G91 G21 X10 Y10 F500
```

This is better than sending two separate single-axis jogs because the machine moves diagonally as one motion.

---

## Center Button

The **Center** button moves the laser head to the configured center of the work area.

Example:

```text
390 mm x 360 mm work area
Center = X195 Y180
```

The center position is based on configured machine limits / bed dimensions.

Use Center when:

- You want to quickly move to the middle of the bed.
- You are checking camera framing.
- You are positioning for a center-based workflow.

Safety checks:

- Make sure the path to center is clear.
- Make sure the laser is off.
- Make sure configured machine dimensions are correct.

---

## Home Button

The **Home** button runs the configured Home All behavior.

Homing behavior depends on your Ray5 firmware and settings.

Use Home when:

- You need to establish a known machine position.
- The machine was just powered on.
- Position seems unreliable.

Do not home if the laser head or frame is obstructed.

---

## Go To Preset

The **Go To Preset** button moves the laser head to a configured X/Y position.

The Dashboard label may say:

```text
Go To Preset
```

The helper text should read:

```text
Preset moves to configured X/Y position.
```

Preset location is configured in:

```text
Settings → Manual Controls
```

Common preset uses:

- Move to a preferred loading position.
- Move to a camera/alignment position.
- Move near the front or back of the work area.

Example:

```text
Preset X = 0
Preset Y = 355
```

Only use coordinates that are inside the safe machine area.

---

## Unlock / Clear Alarm

The **Unlock / Clear Alarm** button attempts to clear the Ray5 alarm state.

Use it only after the cause of the alarm is understood and resolved.

Typical unlock command behavior may include:

```text
M5
$X
```

This helps make sure laser output is off before unlocking.

Do not repeatedly unlock an alarm without checking why the alarm happened.

---

## Air On / Air Off

If supported by your Ray5 setup, **Air On** and **Air Off** control air assist.

Use air assist when cutting or engraving material that benefits from airflow.

Air assist can help with:

- Cleaner cuts
- Reduced smoke at the cut
- Reduced flare-ups
- Better lens protection

Behavior depends on your hardware and firmware support.

---

## Pause

The **Pause** button sends the configured pause/hold behavior.

Use Pause when:

- You need to temporarily stop a job.
- You want to inspect progress.
- You need to pause before making a decision.

Do not assume Pause is the same as Stop. The laser/controller state may remain ready to resume.

---

## Resume

The **Resume** button attempts to resume a paused job.

Before resuming:

- Confirm the machine is safe.
- Confirm material did not move.
- Confirm the laser path is clear.
- Confirm the job is still the one you intend to continue.

---

## Pause / Resume Real-Time Command Behavior

Pause and Resume use GRBL real-time commands:

```text
Pause  = !  feed hold
Resume = ~  cycle start
```

Some Ray5/ESP3D responses to these real-time commands may be empty or may not return a normal `ok` payload even when the machine responds correctly.

Ray5 Pilot treats Pause/Resume as successful when the command is successfully sent at the HTTP/transport level. Real connection failures, timeouts, or unreachable Ray5 errors still report as failures.

This prevents misleading messages such as:

```text
Error: Resume sent.
Error: Error
```

Stop Job remains the main safety stop/abort control.

## Stop Job

The **Stop Job** button is used to stop/abort the current job.

Ray5 Pilot's default Stop behavior may use:

```text
M5
Ctrl-X soft reset
```

Meaning:

- `M5` turns laser output off.
- Ctrl-X soft reset aborts the current run.

Stop behavior is configured in:

```text
Settings → Job Control
```

Use Stop Job when a job needs to be aborted.

Keep physical power control available as a backup. Software stop is helpful, but the laser should always be supervised.

---

## Laser Test / Test Fire

The **Test Fire** button performs a low-power, timed laser fire when enabled.

It is controlled by:

```text
Settings → Safety
```

Common settings:

```text
Enable test fire
Test fire power (S value)
Test fire duration (ms)
```

Example:

```text
S50
2000 ms
```

Ray5 Pilot sends a laser-on command for the configured duration and then sends:

```text
M5
```

to turn the laser off.

## Test Fire Warning

Test Fire still emits laser light.

Before using Test Fire:

- Wear proper eye protection.
- Use a safe target material.
- Keep fire safety nearby.
- Use low power.
- Use short duration.
- Keep supervision.
- Never test fire into open air or reflective surfaces.

Keep Test Fire disabled unless needed.

---

## Recommended First Manual Control Test

1. Power on the Ray5.
2. Open Ray5 Pilot Dashboard.
3. Confirm Status card shows Online / Idle if possible.
4. Set Step to:

```text
1 mm
```

5. Set Feedrate to a conservative value.
6. Click X+.
7. Confirm the head moves slightly.
8. Click X- to move back.
9. Repeat with Y+ and Y-.
10. Try one diagonal move only after single-axis jogs work.

Do not start with large moves.

---

## Firmware Settings Link

For controller-level `$` values, use the Firmware Settings page. It was previously labeled Machine Settings.

## Troubleshooting

### Jog Button Does Nothing

Check:

- Ray5 is powered on.
- Ray5 HTTP reachable is Yes.
- PAGEID captured is Yes.
- Machine is not in Alarm.
- Machine is not in Door state.
- Machine is not disconnected.
- Step and feedrate are valid.

### Diagonal Jog Does Not Move Diagonally

Check that Ray5 Pilot is sending one combined XY jog command.

Expected concept:

```text
$J=G91 G21 X<dx> Y<dy> F<feedrate>
```

### Center Moves to the Wrong Place

Check:

- Machine max X
- Machine max Y
- Machine min X
- Machine min Y
- Bed/work-area dimensions

These are configured in Settings and/or machine limit settings.

### Preset Goes to the Wrong Place

Check:

```text
Settings → Manual Controls → Preset X / Preset Y
```

Make sure the preset is inside the safe work area.

### Stop Job Does Not Stop

Check:

```text
Settings → Job Control
```

Confirm Stop mode, soft reset stop, and laser-off-before-stop behavior.

Always have a physical way to stop power.

---

## Best Practices

- Use small jog steps near edges.
- Keep the laser off while jogging.
- Confirm machine position before large moves.
- Use Center and Preset only after machine limits are correct.
- Use Unlock only after resolving the alarm cause.
- Keep Test Fire disabled unless needed.
- Use Frame before running jobs.
- Supervise all movement and laser output.

---

## Summary

Manual Controls are used for quick machine movement and job-control actions.

Use them for:

```text
Jogging
Diagonal movement
Center movement
Homing
Preset movement
Unlocking alarms
Air assist control
Pause / Resume / Stop
Low-power Test Fire
```

Use caution. These controls can move the machine and affect laser operation.
