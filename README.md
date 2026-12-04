<div align="center">

# roblox-spoofer

**Complete Roblox wipe & automatic reinstall for Windows.**

[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-blue)]()
[![Python](https://img.shields.io/badge/python-3.8%2B-informational)]()
[![Dependencies](https://img.shields.io/badge/dependencies-none-success)]()
[![License](https://img.shields.io/badge/license-MIT-green)]()

</div>

---

When Roblox is corrupted beyond repair, updates keep failing, or you just want a
factory-fresh install — this script nukes **everything** Roblox related and pulls
down the latest official client in one run.

## What it does

| Phase | Details |
|:------|:--------|
| **Elevate** | Relaunches itself as Administrator via UAC |
| **Kill** | Terminates all Roblox processes (Player, Studio, crash handler, bootstrapper, Store host) |
| **Wipe** | Deletes every Roblox folder — `%LOCALAPPDATA%\Roblox`, `%APPDATA%\Roblox`, `LocalLow`, Store packages, Program Files, temp installers |
| **Registry** | Removes all keys: `roblox://` protocol handlers, uninstall entries, HKLM + HKCU traces |
| **Store** | Uninstalls the Microsoft Store (Appx) version |
| **Tasks** | Removes Roblox scheduled tasks |
| **Reinstall** | Fetches the current version GUID from Roblox's API, downloads the official bootstrapper from the CDN and launches it |

> **Zero dependencies.** Pure Python standard library, single file.

## Quick start

```bash
git clone https://github.com/YOUR_USERNAME/roblox-spoofer.git
cd roblox-spoofer
python roblox_spoofer.py
```

The script requests admin rights on its own — no need to right-click.

### CLI options

```text
python roblox_spoofer.py [OPTIONS]

  --yes, -y          skip the confirmation prompt
  --no-reinstall     clean only, don't download / launch the installer
```

### Example output

```
==================================================================
  ROBLOX SPOOFER - deep clean + reinstall
==================================================================
[*] Latest version GUID: version-a6be0dc9d0dd480e
[*] Folders removed : 4
[*] Registry keys   : 9
[*] All Roblox files removed - machine is clean.
[*] Downloading Roblox Player installer...
    downloading 100%  (4.8/4.8 MB)
[*] Done.
```

## ⚠️ Read before running

- **Everything is deleted permanently.** There is no undo.
- All local session data is wiped — know your **Roblox login credentials** first.
- Use on **your own machine** only.

## Troubleshooting

| Problem | Solution |
|:--------|:---------|
| `locked / access denied` on some folders | Antivirus / Hyperion still holds file handles. Reboot, run again. |
| `HTTP 403` on download | The script rotates between `setup.rbxcdn.com`, `setup-ec.rbxcdn.com` and roblox.com automatically. Worst case: grab the installer from [roblox.com/download](https://www.roblox.com/download). |
| UAC prompt never appears | Launch your terminal as Administrator and rerun. |

## Requirements

- Windows 10 / 11
- Python 3.8 or newer

## License

[MIT](LICENSE)
