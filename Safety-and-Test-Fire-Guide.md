# Safety and Test Fire Guide

Ray5 Pilot controls a laser engraver. Treat every motion or laser command as potentially hazardous.

---

## General Laser Safety

Always:

- Supervise the machine.
- Use proper eye protection.
- Keep flammable materials away.
- Use ventilation.
- Keep air assist working when needed.
- Keep a fire extinguisher nearby.
- Know how to stop the machine.

Never leave a laser job unattended.

---

## Test Fire Safety

If your setup includes test-fire controls, use them only with:

- Very low power
- Short duration
- Proper focus
- Safe material
- Fire-safe workspace
- Full attention

Do not test-fire on reflective, unknown, or unsafe material.

---

## Stop / Abort Behavior

Stop Job defaults to:

```text
M5 + Ctrl-X soft reset
```

This turns off laser output and resets the controller.

After a reset, verify machine position and state before continuing.

---

## Clear Alarm / Unlock

Unlock / Clear Alarm uses:

```text
M5 + $X
```

Only unlock after checking why the alarm occurred.

---

## Communication Loss

If communication is lost during a possible active job, Ray5 Pilot may lock out risky controls and show a warning.

Do not assume the job stopped just because the UI lost connection.

Check the physical machine and Ray5 screen.

---

## G-code Safety Scanner

Ray5 Pilot includes a safety scanner that can reject clearly incompatible G-code, especially 3D-printer style files.

This helps, but it is not a guarantee. Review files before running.
