# Dashboard and Status Guide

The Dashboard status area shows Ray5 connection state, machine state, position, safety warnings, and job-related status.

---

## What the Status Card Shows

The status card can show:

- Connection state
- Ray5 machine state such as `Idle`, `Run`, `Hold`, `Alarm`, or `Offline`
- Live machine position
- Work position when available
- Feed/spindle values
- Communication warnings
- Safety lockout messages
- Recently active job warnings

Ray5 Pilot reads status from the Ray5 ESP32 WebSocket and command/status responses.

---

## MPos and WPos

Ray5 Pilot may display:

```text
MPos = machine position
WPos = work position
WCO  = work coordinate offset
```

Some Ray5 status messages include only `MPos`. If `WPos` cannot be calculated, Ray5 Pilot shows the available position data and leaves unavailable fields blank.

---

## Communication Loss Behavior

If Ray5 Pilot loses communication during a possible active or recently started job, it shows a safety warning and may lock out risky controls.

This is intentional.

Before sending commands after a communication loss:

1. Check the Ray5 screen.
2. Confirm the laser is not firing.
3. Confirm motion has stopped.
4. Verify the machine state.
5. Clear or unlock only when safe.

---

## Offline State

If the Ray5 is powered off or unreachable, Ray5 Pilot should stay in the UI and show an offline or timeout message instead of crashing.

Common causes:

- Ray5 is powered off
- Wrong IP address
- Ray5 moved to a new IP
- Port `8848` or `8849` is blocked
- Network changed
- WebSocket disconnected

---

## Useful Console Checks

From the Live Console:

```text
?
$I
$$
$#
```

Use these to check status, identity, settings, and offsets.

---

## Emulator Testing

The Ray5 emulator can be used to test Dashboard status without the real laser powered on.

Set Ray5 Pilot to:

```text
Host: 127.0.0.1
HTTP Port: 8848
WebSocket Port: 8849
```

Then start the emulator and open the Dashboard.
