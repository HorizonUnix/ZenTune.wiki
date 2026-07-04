# macOS Troubleshooting

Check the daemon logs before anything else, they usually tell you what's wrong. For Linux, see [[Linux Troubleshooting]] instead.

---

## Reading the daemon logs

The launchd job redirects the daemon's stdout and stderr straight to a log file:

```bash
tail -100 /var/log/zentune.log
```

For a live stream:
```bash
tail -f /var/log/zentune.log
```

Every preset apply is logged with its trigger:

```
Applied preset 'Eco' (power source changed from AC to battery).
Applied preset 'Gaming' (selected in the app).
Applied preset 'Balance' (restoring saved settings at startup).
```

For more detail, enable debug logging (toggle **Debug** in Settings, or edit config directly):
```ini
# Assets/config.ini
[Settings]
debug = 1
```

Then restart the daemon:
```bash
sudo launchctl kickstart -k system/com.horizonunix.zentune
```

---

## Daemon issues

### Daemon is not running / TUI says "Not running"

Check the job status:
```bash
sudo launchctl print system/com.horizonunix.zentune
```
Look for `state = running`. If the job isn't loaded at all:
```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/com.horizonunix.zentune.plist
```

If there's no plist at `/Library/LaunchDaemons/com.horizonunix.zentune.plist` yet, the daemon was never installed, launch `zentune` and use **Install / enable daemon** in the setup wizard, or from the Settings tab.

You can also start the daemon by hand (needs root), useful for seeing errors directly:
```bash
sudo /opt/zentune/venv/bin/python3 /opt/zentune/src/Assets/daemon/daemon.py
```

| Log message | Fix |
|--------------------------|-----|
| `No SMU access path is available.` | Neither DirectHW nor the kext-free fallback is usable, see the [backend section](#backend-issues-directhw--iopcibridge) below |
| `Another daemon instance is already running (lock: /var/run/zentune_daemon.lock).` | A previous daemon instance is still running. Kill it: `sudo pkill -f daemon.py` |
| `Cannot bind IPC socket ipc:///var/run/zentune.sock:` | The socket may be stale or held by another process. Run `sudo rm /var/run/zentune.sock` then restart the service |
| `Cannot remove stale socket /var/run/zentune.sock:` | Permission problem on the socket file. Run `sudo rm /var/run/zentune.sock` then restart the service |

### "Version mismatch" warning on startup

Usually happens after an update where the daemon wasn't restarted. Fix:

```bash
sudo launchctl kickstart -k system/com.horizonunix.zentune
```

---

### Daemon starts but exits immediately

Check `/var/log/zentune.log`. If you see `Cannot bind IPC socket` or `Cannot remove stale socket`:

```bash
sudo rm /var/run/zentune.sock
sudo launchctl kickstart -k system/com.horizonunix.zentune
```

Python tracebacks mean something is broken in the install. Quickest fix:

```bash
curl -fsSL https://raw.githubusercontent.com/HorizonUnix/ZenTune/main/install.sh | bash
```

---

### Service keeps restarting / flapping

The launchd job has `KeepAlive: SuccessfulExit = false`, so it relaunches whenever the daemon exits with an error, same idea as systemd's `Restart=on-failure` on Linux. Check `/var/log/zentune.log` to see why it's crashing, the fix depends on the error.

To stop the restart loop and see daemon output directly:
```bash
sudo launchctl bootout system/com.horizonunix.zentune
sudo /opt/zentune/venv/bin/python3 /opt/zentune/src/Assets/daemon/daemon.py
```

---

### TUI can't connect after the daemon is running

Check the socket exists:
```bash
ls -la /var/run/zentune.sock
```

If it's missing, the daemon isn't fully started yet, wait a few seconds.

If it exists but the TUI still can't connect, check permissions. Should be world-writable (daemon sets 666 on it at startup):
```bash
stat /var/run/zentune.sock
```

---

## Backend issues (DirectHW / IOPCIBridge)

> [!NOTE]
> See [[macOS Installation]] for the full DirectHW / IOPCIBridge setup steps. This section is for when the daemon can't find either path, or picks the one you didn't expect.

### Daemon logs "No SMU access path is available"

Neither DirectHW nor the kext-free fallback is usable. Check which one you're missing:

```bash
kextstat | grep DirectHW      # is the kext loaded?
sysctl kern.bootargs          # does it include debug=0x144?
```

If neither is true, install DirectHW (see [[macOS Installation]] §2) or add the `debug=0x144` boot-arg and reboot (§3).

### DirectHW is loaded but tuning still fails

Check SIP allows kexts:
```bash
nvram csr-active-config
```
Should be `%00%08%00%00` (`03080000`). If not, fix it in your bootloader's SIP settings and reboot.

### Kext-free path works for tuning but the Home tab shows no sensor data

Expected. The IOPCIBridge fallback reaches config space only, it can't map physical memory for the PM table. Install DirectHW if you want the live sensor graphs.

### Daemon is using IOPCIBridge but DirectHW is installed

DirectHW is only used if the kext is actually loaded (`kextstat | grep DirectHW`). If it's installed but not loaded, load it per the project's own instructions, then restart the daemon.

---

## Hardware detection issues

ZenTune detects your CPU without `dmidecode` or any external tool. On macOS it reads the CPUID sysctls directly:

```bash
sysctl machdep.cpu.family machdep.cpu.model machdep.cpu.brand_string
```

These come straight from the CPUID instruction, so they're accurate even on a Hackintosh where SMBIOS is spoofed.

### Hardware type shows "Unknown"

CPU was detected but has no SMU command table. Could be: CPU is pre-Zen 1, or too new to be added yet.

Try **Settings -> Re-detect hardware** first. If still Unknown, check the sysctl output above and file a bug with it plus your CPU model name.

### CPU detected as wrong family or codename

Run **Settings -> Re-detect hardware**. If the wrong codename persists, it's a bug in detection logic, file a bug with your CPU model and the `sysctl` output above.

If you just want to pick a different premade preset table without fixing detection, use **Settings -> Edit CPU info** instead, see [[Configuration]].

---

## Preset issues

### Presets apply but the CPU reverts after a few seconds

Something else may be resetting the power limits. Enable **Reapply** in Settings with a short interval:

**Settings** (`7`) -> **Reapply preset periodically** on -> **Reapply interval** = `3`

---

### Presets reset after sleep/resume

The SMU loses state on sleep. Set a resume preset:

**Automations** (`4`) -> **Preset on System Resume** -> pick a preset

The daemon detects wake by comparing wall-clock time (which keeps advancing through sleep) against a monotonic clock (which doesn't), so a gap between them means the machine just woke up. You'll see `Applied preset 'Balance' (woke from suspend after ~28m).` in the logs.

If the resume preset never applies, enable **Apply preset on daemon start** in Settings as a fallback.

---

### Automations aren't switching on AC/battery

At least one of **Preset on Battery Charge** or **Preset on Battery Discharge** needs to be set. There's no separate on/off switch.

Check the daemon is running:
```bash
sudo launchctl print system/com.horizonunix.zentune | grep state
```

Check power source:
```bash
pmset -g batt
```

---

### Applied preset has no effect on performance

Open the **Status** tab (`6`) and check for rejected commands (marked `[!]`). Other possibilities: the CPU is throttling for thermal or VRM reasons, or your CPU family doesn't support a parameter, lines like `some-arg -> not supported on HawkPoint` in the apply output mean exactly that.

---

### Custom preset shows no sections / editor is mostly empty

The editor only shows sections for parameters the CPU's SMU firmware supports. The **System** section (power profile, ASUS modes, CCD affinity) never appears on macOS since it reads Linux-only interfaces (`/sys`, `asus-wmi`, systemd), that's expected, see [[Custom Presets]].

Check detected family:
```bash
grep -i family /opt/zentune/src/Assets/config.ini
```

If Unknown or wrong, fix detection first. If correct but sections are still missing, it's a genuine limitation of that CPU's SMU firmware.

---

## Config and setup issues

### Setup wizard runs every time I start the app

The `Info` section in `config.ini` is missing or incomplete, usually after a bad update, manual config editing that removed required keys, or a first run that got interrupted. Let the wizard run to completion and don't skip hardware detection; `Info` only gets written when detection finishes.

---

### All my settings and custom presets were wiped

If you hit **Reset all** in Settings, that's intentional. If it happened on its own, the `Info` section was broken and the wizard reset the config.

Custom presets live in `Assets/custom.json`. Updates back it up to `/opt/zentune/custom.json.bak`, restore with:
```bash
cp /opt/zentune/custom.json.bak /opt/zentune/src/Assets/custom.json
```

---

### config.ini is not being saved

Check `Assets/` is writable by the user running the TUI:
```bash
ls -la /opt/zentune/src/Assets/
```

The install script chowns `/opt/zentune` to your user. If you installed manually with sudo, fix it:
```bash
sudo chown -R "$USER" /opt/zentune/src
```

---

## Display and terminal issues

Same as Linux, terminal must be at least 50x25, UTF-8 locale, and a real interactive terminal (no piping, no non-interactive shells). See the [[Linux Troubleshooting]] display section for the exact checks; they apply unchanged on macOS.

---

## Service path issues

### Daemon starts but uses the wrong Python or the wrong script path

The plist bakes in absolute paths at install time. If you moved the app, the paths go stale. Launch the TUI once, it detects the mismatch, asks for your password, and rewrites the plist automatically:
```bash
zentune
```

If that doesn't work, regenerate manually:

```bash
sudo launchctl bootout system/com.horizonunix.zentune
sudo tee /Library/LaunchDaemons/com.horizonunix.zentune.plist > /dev/null << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.horizonunix.zentune</string>
  <key>ProgramArguments</key>
  <array>
    <string>/opt/zentune/venv/bin/python3</string>
    <string>/opt/zentune/src/Assets/daemon/daemon.py</string>
  </array>
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <dict>
    <key>SuccessfulExit</key>
    <false/>
  </dict>
  <key>StandardOutPath</key>
  <string>/var/log/zentune.log</string>
  <key>StandardErrorPath</key>
  <string>/var/log/zentune.log</string>
</dict>
</plist>
EOF
sudo chown root:wheel /Library/LaunchDaemons/com.horizonunix.zentune.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/com.horizonunix.zentune.plist
```

---

## Update issues

### Update fails with a permission error

The updater uses `sudo mv` internally to back up and swap the install directory. If sudo isn't available or the prompt fails, it aborts without touching your working install. Re-run the install script to recover:

```bash
curl -fsSL https://raw.githubusercontent.com/HorizonUnix/ZenTune/main/install.sh | bash
```

---

### Update completed but the app is broken / won't start

Config and presets are backed up to `/opt/zentune/config.ini.bak` and `custom.json.bak` (the updater restores them on success). If the new version is broken, re-run the installer:
```bash
curl -fsSL https://raw.githubusercontent.com/HorizonUnix/ZenTune/main/install.sh | bash
```

If an update died halfway, the old app dir may be at `/opt/zentune/src.bak`:
```bash
sudo rm -rf /opt/zentune/src
sudo mv /opt/zentune/src.bak /opt/zentune/src
sudo launchctl kickstart -k system/com.horizonunix.zentune
```

---

## Getting more help

Collect this before opening an issue:

```bash
# OS version
sw_vers

# Python version
python3 --version

# CPU info
sysctl machdep.cpu.family machdep.cpu.model machdep.cpu.brand_string

# Backend state
kextstat | grep DirectHW
sysctl kern.bootargs

# Daemon logs
tail -100 /var/log/zentune.log

# App config
cat /opt/zentune/src/Assets/config.ini
```

Open an issue on [GitHub](https://github.com/HorizonUnix/ZenTune/issues) with this output and a description of what you were doing.
