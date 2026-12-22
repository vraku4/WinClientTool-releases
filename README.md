# Windows Client Tool

A portable maintenance, diagnostics and tuning tool for Windows 10 and 11 (64-bit). One exe, nothing to install. The interface is in English.

**[Download the latest version](https://github.com/vraku4/WinClientTool-releases/releases/latest)**: get `WinClientTool-Portable.exe` from the release page, where you can also read what's new.

This repository holds only the download and this page. The source code is not published here.

## What it does

| Area | What you can do |
|---|---|
| **Dashboard** | See CPU, memory, disk and network live, browse processes and services, and get a list of things that need attention. **Watch** can notify you when a tweak is undone, something new starts with Windows or a disk needs attention |
| **Updates** | Install Windows, winget and Microsoft Store updates, or run all of them plus a cleanup in one go, with a report at the end |
| **Cleanup** | Find temporary files, caches, old logs, large items and duplicate files, and choose what to delete |
| **Disk space** | See which folders and files use a drive |
| **Debloat** | Review every installed app, including leftovers, and remove the ones you don't want |
| **Tweaks** | Change privacy, performance, Explorer, taskbar and other Windows settings, with the current state shown for each, or export them as a PowerShell script with an undo |
| **Quick Fix** | Run common Windows repairs with one click |
| **Game Mode** | Pause background services, tasks and chosen programs while you play, then put them back |
| **Hardware & Tuning** | Check hardware details, temperatures, fans, monitors and stability |
| **Drivers** | List, export and check installed drivers |
| **Network Diagnostics** | Test connectivity, DNS, Wi-Fi, latency and shares, edit the hosts file, and log when the internet dropped |
| **Security & Policies** | Review security settings, firewall rules, certificates, Group Policy and local accounts, and see which apps used the camera or microphone |
| **Diagnose** | Search event logs, servicing logs, crash dumps and reliability records in one place |
| **Startup & Boot** | Control what starts with Windows and see what slows the boot |
| **Reinstall Kit** | Save drivers, the program list, tweaks and settings before you reinstall Windows, and put them back after |
| **Scripts** | Run read-only admin checks or your own scripts, and collect a support bundle |

What you see depends on your hardware and Windows edition.

## How to use it

1. Download `WinClientTool-Portable.exe` from [Releases](https://github.com/vraku4/WinClientTool-releases/releases).
2. Put it in a folder you can write to, for example `C:\Tools`. The app needs that to update itself.
3. Run it. For full functionality, right-click it and choose **Run as administrator**. Without administrator rights, some areas are read-only or unavailable.
4. Pick an area on the left. **Ctrl+K** opens the command palette and **Ctrl+F** searches.

To update everything on the PC, open **Updates > Run All**, tick the stages you want and start the run. It begins at once, without another question, and does not restart Windows by itself.

### Before you change anything

- Create a restore point before large changes. The app has a **System Restore** page for this.
- Many tweaks can be undone from **Tools > Restore Manager**.
- Deleted files and some removed apps or Windows components cannot be brought back that way. Read the description of an item before you apply it.

## App updates

The app checks this page for a newer version at startup and offers to install it. You can also check from **About**, and turn the startup check off in **Settings**.

Before it replaces itself, the app compares the download's size and SHA-256 with the values GitHub publishes. If the new version does not start, it puts the previous one back.

## Windows warnings

The exe is **not digitally signed**, so Windows does not know its publisher:

- **SmartScreen** may show a warning the first time you run it.
- **Smart App Control** (Windows 11) may block it completely. It has blocked test builds of this app. Please don't turn off Windows protection just to run it; a newer build, or the same one some days later, may be accepted.

To check that your download is intact, compare its SHA-256 with the one shown next to the file on the release page:

```powershell
Get-FileHash .\WinClientTool-Portable.exe -Algorithm SHA256
```

## Your data

Settings and history stay on your PC, in `%APPDATA%\WindowsTweaker`. The app also writes session logs next to the exe. Reports, logs and support bundles can contain details such as computer names, user names and network addresses, so look through them before you share them.

## Remove it

Close the app and delete the exe. Its session logs next to the exe can go too. To remove its settings and history, delete `%APPDATA%\WindowsTweaker`. That folder also holds the information used to undo changes, so undo what you want first. Deleting the app does not reverse changes already made to Windows.
