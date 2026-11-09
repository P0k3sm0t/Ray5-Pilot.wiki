# Manual Controls

Manual Controls are on the Dashboard. They are for jogging, homing, air assist, pausing, resuming, stopping, unlocking, and low-power test fire.

In **Workspace**, the controls sit beside the camera feed with Connection Status underneath. The four diagonal pad corners use arrows. Laser Test is expandable; Stop Job remains in the global top action bar even when another dashboard view is selected.

## Controls

| Control | Use |
|---|---|
| Step | Jog distance in millimeters |
| Feedrate | Jog speed/feedrate |
| X/Y arrow pad | Jog in single-axis or diagonal moves |
| Center | Move to configured bed center |
| Home | Home all axes |
| Go To Preset | Move to the configured preset X/Y position |
| Unlock / Clear Alarm | Send unlock/clear alarm behavior |
| Air On / Air Off | Toggle air assist/pump commands |
| Pause | Feed hold/pause |
| Resume | Cycle start/resume |
| Stop Job | Stop/abort based on Job Control settings |
| Test Fire | Timed low-power laser test, if enabled |

## How to use safely

1. Check the Status card first.
2. Confirm the laser is off.
3. Use small jog steps near the edges.
4. Keep your hand away from the machine while jogging.
5. Do not use Test Fire unless eye/fire safety is ready.

## Stop behavior

Stop behavior depends on **Settings > Safety & Job Control > Job Control**. The configured default sequence is:

1. Send laser off.
2. Abort/reset the job if soft reset stop is allowed.
3. Refresh status.

If Stop is set to hold-only, it behaves more like Pause.

Stop cancels the unsent remainder of an existing frame/command batch and stays callable during a pending manual action. It cannot retract commands already accepted by the controller, and an in-flight HTTP call can delay delivery. Always retain a physical means to stop the machine.

Some Ray5 firmware obeys Ctrl-X but returns HTTP 200 with the bare body `Error`. Pilot recognizes that narrow reset-only reply; it does not ignore HTTP failures, timeouts, invalid commands, prefixed firmware errors, or a failed `M5` precondition. A Stop result is not proof of physical standstill: inspect the laser and status.

Soft reset can leave Alarm/locked state. Use Unlock/Home only after confirming safe travel; do not expect motion to resume automatically. When configured to force laser off before jogging, a failed `M5` prevents the jog. Invalid/nonfinite distances and feeds are rejected.

## Air assist status in V2.0.0

Air On/Air Off still send the configured commands (normally M8/M9). Cached accessory reports older than the last command cannot undo the requested state. Once accessory reporting is observed, a fresh report with no `A:F` confirms Off, instead of leaving a stale On indicator that appears to require a second click. No blind duplicate M9 was added. Controller flags are not an electrical measurement; inspect the physical pump safely if it disagrees.

## Troubleshooting

| Problem | Check |
|---|---|
| Jog does not move | Ray5 may be offline, alarmed, or locked |
| Home fails | Machine may need unlock or homing support may differ |
| Air buttons do nothing | Confirm your Ray5 pump/air control responds to M8/M9 |
| Pause/Resume response looks odd | GRBL real-time commands may not return normal `ok` text |
| Stop holds rather than aborts | Check whether Stop mode is hold-only; inspect the machine and use physical stop if network delivery fails |
| Test Fire disabled | Enable it in Settings > Safety |
