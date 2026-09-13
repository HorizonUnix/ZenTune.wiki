# macOS Troubleshooting

When diagnosing runtime issues with ZenTune on macOS, inspect `/var/log/zentune.log` first. The launchd daemon logs all initialization steps, SMU backend selection, preset application receipts, and IPC message errors.

---

## 1. Inspecting daemon logs

The `com.horizonunix.zentune` launchd service directs `StandardOutPath` and `StandardErrorPath` directly to `/var/log/zentune.log`.

Inspect the latest 100 entries:
```bash
tail -100 /var/log/zentune.log
```

To stream live logs during preset switching or sleep/wake events:
```bash
tail -f /var/log/zentune.log
```

Every preset execution logs its trigger and hardware receipt:
```
Applied preset 'Eco' (power source changed from AC to battery).
Applied preset 'Gaming' (selected in the app).
Applied preset 'Balanced' (restoring saved settings at startup).
```

### Enabling verbose debug logging

To log individual SMU opcodes, sysctl queries, and IPC payload transactions, enable `debug = 1` in `config.ini`:

```ini
# /opt/zentune/src/Assets/config.ini
[Settings]
debug = 1
```

Restart the background daemon via `launchctl`:
```bash
sudo launchctl kickstart -k system/com.horizonunix.zentune
```

---

## 2. SMU hardware backend troubleshooting

ZenTune interrogates the hardware layer in `Assets/core/hardware.py` using `check_macos_backend()`. It strictly evaluates two backends:

```
1. Priority 1: zenmaster.directhw (DirectHW.kext)
2. Priority 2: zenmaster.iopci (IOPCIBridge with debug=0x144 boot-arg)
```

### 2.1 "No SMU access path is available"

If the daemon logs this error on startup, neither backend satisfied initialization criteria:

1. **Verify DirectHW kext status**:
   ```bash
   kextstat | grep -i directhw
   ```
   If empty, the extension is not loaded.
2. **Verify boot-args for IOPCI fallback**:
   ```bash
   sysctl kern.bootargs
   ```
   If `debug=0x144` is absent, the kext-free fallback is rejected.
3. **Resolution**:
   - To use DirectHW: Deploy `DirectHW.kext` into your OpenCore EFI and enable it in `config.plist`. Set SIP `csr-active-config` to `<03080000>` to allow third-party kernel extensions.
   - To use IOPCIBridge: Add `debug=0x144` to `boot-args` in OpenCore `config.plist` and reboot.

### 2.2 DirectHW is loaded but tuning fails or CLI sensor inspection errors

1. **SIP enforcement**:
   Confirm that SIP permits kernel extensions:
   ```bash
   nvram csr-active-config
   ```
   The value must correspond to `03080000` (or `%03%08%00%00`). If SIP is fully enabled (`00000000`), macOS blocks raw physical memory mapping calls from the user client.
2. **Kext version mismatch**:
   Ensure you are using a 64-bit build of DirectHW compatible with your macOS release.
3. **CLI PM table inspection**:
   DirectHW grants physical memory access for raw PM table telemetry via CLI:
   ```bash
   sudo /opt/zentune/venv/bin/zenmaster --sensors
   sudo /opt/zentune/venv/bin/zenmaster --table
   ```

### 2.3 Home tab sensor graphs are absent on macOS

This behavior is by design:
- In the ZenTune TUI (`Assets/tui/tabs/homeView.py`), live sensor graphing is Linux-only (`if plat.IS_MACOS: active = []`). On macOS, the Home tab renders exclusively as a quick navigation menu.
- `DirectHW.kext` enables kernel-level SMU mailbox commands and physical memory mapping for the CLI inspection tools (`zenmaster --sensors`), but TUI live graph plotting is not implemented for Darwin.
- Under the kext-free `zenmaster.iopci` fallback (using `IOPCIBridge` with `debug=0x144`), SMU mailbox commands and hardware tuning function fully, while physical memory mapping is unavailable.

---

## 3. launchd service management & process issues

macOS manages ZenTune as a root system daemon registered under the label `com.horizonunix.zentune`.

### 3.1 Inspecting service state

Check service execution details:
```bash
sudo launchctl print system/com.horizonunix.zentune
```

Inspect the output for:
- `state = running`: Daemon is active.
- `pid = <number>`: Process ID of the running Python daemon.
- `last exit code = <number>`: If non-zero, check `/var/log/zentune.log` for Python tracebacks.

### 3.2 Service lifecycle commands

- **Start / Load**:
  ```bash
  sudo launchctl bootstrap system /Library/LaunchDaemons/com.horizonunix.zentune.plist
  ```
- **Stop / Unload**:
  ```bash
  sudo launchctl bootout system/com.horizonunix.zentune
  ```
- **Restart**:
  ```bash
  sudo launchctl kickstart -k system/com.horizonunix.zentune
  ```

### 3.3 Service flapping / crash loops

The plist specifies:
```xml
<key>KeepAlive</key>
<dict>
  <key>SuccessfulExit</key>
  <false/>
</dict>
```

If the daemon crashes on startup, launchd relaunches it continuously. To stop the restart loop and capture immediate terminal output:

```bash
sudo launchctl bootout system/com.horizonunix.zentune
sudo /opt/zentune/venv/bin/python3 /opt/zentune/src/Assets/daemon/daemon.py
```

Review any Python exception traces displayed in the terminal.

---

## 4. Daemon IPC socket & lock file issues

### 4.1 TUI displays "Daemon: Not running" while process is active

1. Confirm the socket exists at `/var/run/zentune.sock`:
   ```bash
   ls -l /var/run/zentune.sock
   ```
2. Confirm permissions:
   The daemon establishes mode `0o666` (`srw-rw-rw-`) on initialization. If permissions are restricted:
   ```bash
   sudo chmod 666 /var/run/zentune.sock
   ```
3. Recovering from stale locks or uncleaned sockets:
   If the daemon was terminated abruptly, clear stale runtime artifacts and restart:
   ```bash
   sudo rm -f /var/run/zentune.sock /var/run/zentune_daemon.lock
   sudo launchctl kickstart -k system/com.horizonunix.zentune
   ```

---

## 5. Hardware detection on Hackintosh

ZenTune avoids `dmidecode` on macOS, querying CPUID registers directly via `sysctl`:

```bash
sysctl machdep.cpu.family machdep.cpu.model machdep.cpu.brand_string
```

Because these values originate from processor CPUID instructions rather than SMBIOS tables, spoofed motherboard or Mac model identifiers do not distort detection.

### 5.1 Processor detected as "Unknown"

If hardware detection identifies the processor as `Unknown`:
1. Navigate to **Settings** (`7`) -> **Re-detect hardware**.
2. If detection still fails, verify CPU stepping and family against supported Zen generations (Zen 1 through Zen 5).
3. To assign a preset profile manually without hardware re-detection, edit `[Info]` in `/opt/zentune/src/Assets/config.ini`.

---

## 6. Automations & power source detection

Automations rely on macOS power telemetry and system timers:

### 6.1 AC vs Battery profile switching

ZenTune reads power source metrics through `pmset`:
```bash
pmset -g batt
```

If the daemon fails to trigger on power state transitions:
1. Verify that **Preset on Battery Charge** or **Preset on Battery Discharge** is assigned in **Automations** (`4`).
2. Verify that battery telemetry is recognized by macOS (battery percentage and charging status must be visible in Menu Bar or `pmset`).

### 6.2 System sleep and wake detection

Hardware SMU registers reset when the machine enters sleep.
- ZenTune detects resume by tracking divergence between monotonic clock time (which pauses during sleep) and real-time wall clock advance.
- When wake occurs, ZenTune logs `Applied preset '<name>' (woke from suspend after ~<duration>).`
- A 5.0-second post-suspend stabilization delay is enforced before SMU commands execute, preventing conflicts with macOS power management initialization.

---

## 7. Diagnostics collection

When seeking assistance on GitHub issues, compile the following diagnostic summary:

```bash
# macOS release and kernel
sw_vers
uname -a

# Python environment
python3 --version
/opt/zentune/venv/bin/python3 --version

# Hardware CPUID
sysctl machdep.cpu.family machdep.cpu.model machdep.cpu.brand_string

# SMU backend state
kextstat | grep -i directhw || echo "DirectHW not loaded"
sysctl kern.bootargs
nvram csr-active-config 2>/dev/null

# launchd service status
sudo launchctl print system/com.horizonunix.zentune | grep -E "state =|pid ="

# Recent daemon logs
tail -40 /var/log/zentune.log
```
