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
