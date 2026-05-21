# Ray5 Pilot Live Console Guide

The Live Console displays command and status activity and allows sending commands to the Ray5.

---

## What the Console Shows

The console can show:

- Sent commands
- Controller responses
- Status messages
- Errors
- Job/control activity
- Debug/sanitized diagnostics when enabled

Smart auto-scroll keeps the latest output visible unless you scroll up manually.

---

## Sending Commands

Use the command input to send commands such as:

```text
?
$I
$$
$#
$G
M8
M9
G0 X10 Y10
```

Be careful with motion and laser commands.

---

## Useful Commands

Status:

```text
?
```

Identity:

```text
$I
```

GRBL settings:

```text
$$
```

Offsets:

```text
$#
```

Parser state:

```text
$G
```

Air assist on/off if supported:

```text
M8
M9
```

---

## Safety Notes

The console can send direct machine commands. Do not paste unknown G-code into the console.

Avoid commands that:

- Turn on the laser unexpectedly
- Move outside the machine area
- Change settings without backup
- Start jobs unintentionally

Use the emulator for experiments when possible.
