# Testing with the Ray5 Emulator

The Ray5 Emulator is useful for testing Ray5 Pilot behavior without connecting to the real laser.

The emulator is on GitHub here:

```text
https://github.com/P0k3sm0t/ray5-emulator
```

## What it is useful for

Use the emulator to test:

- UI behavior.
- Status parsing.
- Upload flow logic.
- SD file list behavior.
- Basic command flow.
- Release checks that should not require real hardware.

## What it cannot prove

The emulator cannot fully prove:

- Real laser safety.
- Actual motion behavior.
- Real Ray5 firmware quirks.
- Camera alignment.
- Physical air assist/pump behavior.
- Electrical or network problems on the real machine.

## Recommended test approach

1. Test UI and non-hardware workflows with the emulator.
2. Test connection and status against the real Ray5.
3. Test movement with laser off.
4. Test a small safe job.
5. Only then trust the workflow for real jobs.

Use a separate config/project copy for emulator testing rather than overwriting a working machine setup. Set the test Ray5 host to `127.0.0.1` and the emulator's HTTP port (normally 8848); Pilot uses its WebSocket status interface separately (normally 8849, path `/`, subprotocol `arduino`). Never send raw Tibbo/LightBurn G-code to the HTTP port. This page documents Pilot's API client, not the separate bridge.

## Offline regression and packaging tests

With requirements installed in the project environment:

```powershell
python -m unittest discover -s tools -p 'test_*.py'
node tools/test_dashboard_reads.cjs
python tools/test_release_zip_integration.py
```

The Python tests use temporary files and mocked hardware calls. The dashboard read test verifies request coalescing, timeouts, and independent action requests. Packaging builds an ignored test ZIP, checks current file bytes/checksum, validates updater extraction, and renders the four main pages with network blocked. None installs an update over your working Pilot or publishes a release.

The optional Settings/GRBL/ESP32/Dashboard `.cjs` UI suites use isolated local API fixtures, Playwright, and Chromium. Set `PLAYWRIGHT_MODULE` / `PLAYWRIGHT_CHROMIUM` when using existing installations. Their firmware writes and laser actions are mocked, not hardware verification.

`test_firmware_pages_live_readonly.cjs` and `test_motion_stop_live.cjs` are separate opt-in real-hardware tools. Never enable their live-test environment flags in routine automation; motion/recovery testing needs explicit supervision and authorization. The incomplete clean EXE first-run test is not covered by the packaging smoke test.

## Troubleshooting emulator tests

| Problem | Fix |
|---|---|
| Ray5 Pilot cannot connect | Check emulator host/port settings |
| Upload result differs from real Ray5 | Real firmware may behave differently |
| Status looks too clean | Emulator may not simulate every Ray5 state |
| Feature works in emulator but not hardware | Verify with the real Ray5 before release |
