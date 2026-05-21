# Ray5 Pilot Troubleshooting

This guide covers common Ray5 Pilot problems and how to diagnose them.

---

## Ray5 Shows Offline

Check:

1. Ray5 is powered on.
2. Ray5 is connected to Wi-Fi.
3. IP address is correct.
4. HTTP port is `8848`.
5. WebSocket port is `8849`.
6. PC and Ray5 are on the same network.
7. Firewall is not blocking traffic.

Test in browser:

```text
http://<ray5-ip>:8848
```

---

## ESP32 Page Shows Offline

If the Ray5 is off or unreachable, the ESP32 page should show a friendly offline message.

Check:

```text
http://<ray5-ip>:8848/command?commandText=%5BESP400%5Djson%3Dyes
```

If that fails, Ray5 Pilot cannot load EEPROM data.

---

## GRBL Page Times Out

If GRBL settings do not load:

1. Confirm Ray5 is online.
2. Try `$$` in the Live Console.
3. Confirm WebSocket status is connected.
4. Check update/app logs.
5. Try the emulator.

---

## Camera Does Not Load

Check:

1. Camera URL.
2. RTSP/HTTP type.
3. Credentials if required.
4. Network access from the PC.
5. Enable/Disable Video state.
6. Camera stream logs.

---

## Upload Fails

Check:

1. Ray5 SD card is inserted.
2. Filename is compatible.
3. File is valid laser G-code.
4. Ray5 is idle.
5. Network connection is stable.
6. Try a shorter filename.
7. Test against the emulator.

---

## Update Does Not Apply

Check `update_logs/`.

Look for:

```text
Copied files: 0
```

If zero files were copied, the update did not apply.

Also check:

- ZIP checksum verified
- Correct source root selected
- Required templates copied
- `VERSION` changed
- App restarted

---

## Port Already In Use

If a service cannot bind to a port:

```powershell
netstat -ano | findstr :8848
netstat -ano | findstr :8849
netstat -ano | findstr :5050
```

Stop the process using the port or change configuration.

---

## Still Stuck

Collect:

- Screenshot of the page
- Console output
- Relevant log file
- Ray5 IP
- Whether emulator or real Ray5 is being used
- Exact action that failed
