# Ray5 Pilot Manual Controls Guide

The Manual Controls area provides jog movement, preset moves, homing/unlock actions, pause/resume, and stop/abort controls.

---

## Safety First

Manual controls move the laser head. Before using them:

- Confirm the machine is clear.
- Confirm no job is actively running unless the control is meant for that state.
- Keep the laser supervised.
- Use small moves first.
- Do not jog into clamps, material, or the frame.

---

## Jog Controls

The jog pad sends movement commands to the Ray5. Depending on configuration, moves may use absolute or jog-style commands.

Common move types:

```text
G0 X... Y...
$J=...
```

Use small step sizes when testing.

---

## Preset Move Button

The preset move button sends a configured move. Use it for a known safe position, such as a camera alignment point or parking area.

Verify the configured target before using it.

---

## Homing

Homing sends the Ray5 homing command, usually:

```text
$H
```

Only home when the machine is clear and homing behavior is safe.

---

## Pause and Resume

Pause and Resume use GRBL real-time behavior where supported.

Pause should stop or hold job execution. Resume should continue when safe.

Always check the Ray5 screen and physical machine before resuming.

---

## Stop / Abort

Stop Job defaults to:

```text
M5 + Ctrl-X soft reset
```

This turns off laser output and resets the controller.

Use Stop/Abort when a job must be interrupted immediately. After a soft reset, the machine may need re-homing or position verification.

---

## Unlock / Clear Alarm

Unlock / Clear Alarm uses:

```text
M5 + $X
```

This turns off laser output first, then clears the alarm/unlock state.

Only unlock after verifying why the alarm occurred.

---

## Communication-Loss Lockout

If Ray5 Pilot loses communication during a possible active job, manual controls may be blocked until the state is verified.

This is intentional. It helps prevent sending commands blindly after a connection problem.
