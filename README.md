Roblox Spoofer — Deep Clean & Reinstaller
A single-file Python utility for Windows that performs a complete wipe of Roblox from a machine and then automatically reinstalls the latest Roblox Player.

⚠️ Disclaimer
This tool is intended for your own machine only — for example, when Roblox is corrupted beyond repair, updates keep failing, or you want a fully fresh install. It permanently deletes:

Roblox Player and Roblox Studio (all versions)
The Microsoft Store version of Roblox
All caches, logs, plugins, screenshots and saved places
All Roblox registry keys and protocol handlers
This action cannot be undone. Make sure you know your Roblox login credentials before running it, since all local session data will be gone.

Features
✅ Self-elevates to Administrator via UAC (no need to right-click)
✅ Kills all Roblox-related processes before deleting
✅ Removes every Roblox folder: %LOCALAPPDATA%\Roblox, %APPDATA%\Roblox, LocalLow, Store packages, Program Files, temp installers
✅ Removes every Roblox registry key: roblox:// / roblox-player:// protocol handlers, uninstall entries, HKLM + HKCU traces
✅ Uninstalls the Microsoft Store (Appx) version
✅ Removes Roblox scheduled tasks
✅ Fetches the current client version GUID from clientsettingscdn.roblox.com
✅ Downloads the official bootstrapper from setup.rbxcdn.com (with setup-ec.rbxcdn.com and roblox.com fallbacks)
✅ Pure Python standard library — zero dependencies
Requirements


OS	Windows 10 / 11
Python	3.8+
Privileges	Administrator (requested automatically)
Packages	None (stdlib only)
Installation
bash



git clone https://github.com/YOUR_USERNAME/roblox-spoofer.git
cd roblox-spoofer
Or just download roblox_spoofer.py directly.

Usage
bash



# Interactive (asks for confirmation)
python roblox_spoofer.py

# Skip confirmation
python roblox_spoofer.py --yes

# Clean only, don't reinstall
python roblox_spoofer.py --no-reinstall

# Combine
python roblox_spoofer.py --yes --no-reinstall
You can also double-click the file — it will trigger the UAC prompt itself.

What you'll see



==================================================================
  ROBLOX SPOOFER - deep clean + reinstall
==================================================================
[*] Killing Roblox processes...
[*] Folders removed : 4
[*] Registry keys   : 9
[*] All Roblox files removed - machine is clean.
------------------------------------------------------------------
[*] Latest version GUID: version-a6be0dc9d0dd480e
[*] Downloading Roblox Player installer...
    downloading 100%  (4.8/4.8 MB)
[*] Done. Finish the installation in the Roblox window,
    then log in with your account.
==================================================================
Command-line options


Flag	Description
--yes / -y	Skip the YES confirmation prompt
--no-reinstall	Only clean, skip downloading/launching the installer
How it works
Elevation — ShellExecuteW with the runas verb relaunches the script as Administrator.
Process kill — taskkill /F /T /IM on every known Roblox executable (Player, Studio, crash handler, bootstrapper, Store host).
Wipe — shutil.rmtree with attribute-stripping (attrib -R -H -S) and a rd /s /q retry loop for locked files, followed by a second pass.
Registry — reg delete for all known keys, plus dynamic discovery of roblox* protocol classes and Uninstall entries.
Reinstall — Fetches clientVersionUpload from the version API, downloads version-<GUID>-RobloxPlayerLauncher.exe from the official CDN, and launches it.
Troubleshooting


Problem	Fix
locked / access denied on some folders	Hyperion/antivirus still holds handles. Reboot and run again.
HTTP Error 403 on download	The script already rotates hosts and falls back to roblox.com. If all fail, download from https://www.roblox.com/download manually.
UAC prompt doesn't appear	Run your terminal already "as administrator".
UnicodeDecodeError in older copies	Fixed in current version — pull the latest file.
License
MIT — see LICENSE [blocked].

Contributing
Issues and PRs welcome. Please test on a VM or a machine you don't mind wiping before submitting changes.
