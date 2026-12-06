# Hackintosh Bluetooth Fix (macOS Tahoe / Sleep & Wake)

A lightweight, **zero-dependency** macOS `LaunchAgent` fix for Hackintosh systems where Bluetooth crashes (`bluetoothd` / `ExcUserFault`) or disconnects headphones after boot or waking from sleep — especially on **8 GB RAM** systems running **macOS Tahoe (26.x)** with **Full SIP enabled**.

### Why this is better than the old Sleepwatcher method
- **No Homebrew or third-party tools required**
- **No `sudo` or `visudo` edits**
- **100% SIP-safe** (`csr-active-config = 00000000`)
- **~0% CPU usage** (`Background` process type with `LowPriorityIO`)
- **Survives reboots and macOS updates** automatically via `launchd`

---

## Quick Setup (10 Seconds)

Open **Terminal** (`Cmd + Space` → type `Terminal`) and paste the entire block below:

```bash
mkdir -p ~/Library/LaunchAgents
cat << 'EOF' > ~/Library/LaunchAgents/com.local.warmbluetoothd.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Label</key>
	<string>com.local.warmbluetoothd</string>
	<key>ProgramArguments</key>
	<array>
		<string>/bin/sh</string>
		<string>-c</string>
		<string>/bin/cat /usr/sbin/bluetoothd &gt; /dev/null</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>StartInterval</key>
	<integer>120</integer>
	<key>ProcessType</key>
	<string>Background</string>
	<key>LowPriorityIO</key>
	<true/>
</dict>
</plist>
EOF
launchctl bootout "gui/$(id -u)/com.local.warmbluetoothd" 2>/dev/null || true
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/com.local.warmbluetoothd.plist
```

That's it! The helper starts immediately and will run automatically on every login.

---

## How It Works

On 8 GB RAM Hackintosh systems with Full SIP enabled (especially on macOS Tahoe 26.x), macOS can evict compressed `bluetoothd` binary pages (`decmpfs`) from memory under memory pressure or after deep S3 sleep, triggering `ExcUserFault` crashes in `bluetoothd` right when Bluetooth headphones or peripherals reconnect.

This tiny `LaunchAgent` reads `/usr/sbin/bluetoothd` into `/dev/null` every 120 seconds at lowest I/O priority (`LowPriorityIO`, `Background`), keeping its pages warm in the file cache without ever killing or interrupting active Bluetooth connections.

> **Tip for Intel Wi-Fi/BT cards (e.g. AX200 / AX210):** Make sure your Bluetooth USB port is mapped as **Internal (`255`)** in your USB map. After waking from deep S3 sleep, wait ~10–15 seconds for the card to reload its Bluetooth firmware automatically.

---

## Verify It's Running

Check that the LaunchAgent is loaded and active:

```bash
launchctl print "gui/$(id -u)/com.local.warmbluetoothd" | grep -E "state =|runs =|run interval ="
```

You should see `runs = 1` (or higher) and `run interval = 120 seconds`.

---

## Uninstall

To completely remove the helper:

```bash
launchctl bootout "gui/$(id -u)/com.local.warmbluetoothd"
rm -f ~/Library/LaunchAgents/com.local.warmbluetoothd.plist
```

---

<details>
<summary><b>Legacy Method (Older macOS — Force-restart <code>bluetoothd</code> via Homebrew + Sleepwatcher)</b></summary>

If you are on an older macOS version where `bluetoothd` hangs completely after sleep and needs a hard restart on every wake:

1. **Install Homebrew & Sleepwatcher:**
   ```bash
   brew install sleepwatcher
   brew services start sleepwatcher
   ```
2. **Allow passwordless `bluetoothd` restart (`sudo EDITOR=nano visudo`):**
   ```text
   %admin ALL=(ALL) NOPASSWD: /usr/bin/pkill bluetoothd
   ```
3. **Create `~/.wakeup`:**
   ```bash
   cat << 'EOF' > ~/.wakeup
   #!/bin/bash
   sudo /usr/bin/pkill bluetoothd
   EOF
   chmod +x ~/.wakeup
   ```

</details>

---

<p align="center">
  <a href="https://buymeacoffee.com/ieu8wenfjg"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20ConradZn-9E3CE8?style=for-the-badge&logo=buy-me-a-coffee&logoColor=white" alt="Buy Me a Coffee" /></a>
</p>
