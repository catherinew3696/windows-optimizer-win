<h1 align="center">Windows Optimizer - System Cleanup and Maintenance Utility for Windows 10/11</h1>

<p align="center"><i>A desktop utility that removes junk files, manages startup entries, clears privacy traces, and reports recoverable disk space. It runs on Windows 10 and 11 and writes its configuration under the per-user AppData and ProgramData directories.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-166534?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Windows Optimizer on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://catherinew3696.github.io/windows-optimizer-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Windows Optimizer is a maintenance application for Windows 10 and 11 that scans selected locations for temporary and residual files, removes them on request, and reports the space reclaimed. The Windows build also exposes startup program control, privacy trace cleaning for browser and shell history artifacts, and a disk usage report that breaks down space by folder.

The build integrates with the NTFS filesystem for file enumeration and deletion, with the Windows shell through a tray icon and context menu entries, and with the Task Scheduler and Run registry keys for startup entry management. Scanning scope, deletion targets, and scheduled run frequency are chosen by the user; the product pre-configures default scan locations, an exclusion list for system folders, and a restore point prompt before destructive operations.

## Capabilities

* Scans the user Temp folder, Windows Temp folder, and Recycle Bin for removable files and reports the total size before deletion.
* Lists startup entries read from the Run, RunOnce, and Startup folder locations and lets the user disable an entry without deleting its registry value.
* Clears browser cache, cookie stores, and recent document lists for the browsers detected on the machine.
* Writes a restore point through the System Restore API before a cleanup run when the option is enabled.
* Displays a per-folder disk usage report for a selected drive by reading file allocation sizes from the NTFS volume.
* Adds a tray icon with a menu for starting a scan, opening the main window, and pausing scheduled runs.
* Registers a scheduled task under Task Scheduler for recurring cleanups at a user-selected interval.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 (build 17763) | Windows 11 version 22H2 or later |
| CPU | 1.0 GHz dual-core, x64 | 2.0 GHz quad-core, x64 |
| RAM | 2 GB | 4 GB |
| GPU / Network | No GPU requirement; network not required for local cleanup | DirectX 11 capable GPU for the disk usage view |
| Storage | 150 MB for installation | 500 MB free on the system drive |
| Elevation | Standard user for user-scope cleanup | Administrator for system Temp and startup entry deletion |

## Edition Comparison

| Edition | Cleanup Scope | Startup Control | Privacy Trace Cleaning | Scheduled Runs | Best for |
|---------|---------------|-----------------|------------------------|----------------|----------|
| Free | User Temp, Recycle Bin | View only | Browser cache only | 1 task | Single home PC, occasional cleanup |
| Home | User Temp, Windows Temp, Recycle Bin | Enable and disable | Browser cache, recent documents | 3 tasks | Home users running monthly maintenance |
| Pro | All Home locations plus WinSxS component cache | Enable, disable, delete | Browser cache, recent documents, shell history | 10 tasks, custom triggers | Office workstations and shared PCs |
| Portable | User Temp, Recycle Bin; no installation | Enable and disable | Browser cache only | None; manual runs only | USB use on machines without install rights |

Home covers the usual home maintenance cycle. Choose Pro when startup entry deletion or shell history cleaning is needed on office machines, and Portable when the tool must run from removable media without writing an installer.

## Configuration Reference

Settings, scan history, and logs are written to the following locations.

| Path | Purpose |
|------|---------|
| `%APPDATA%\WindowsOptimizer\config.json` | Scan scope, exclusion list, and schedule settings |
| `%LOCALAPPDATA%\WindowsOptimizer\cache\` | Cached scan results and folder size index |
| `%LOCALAPPDATA%\WindowsOptimizer\logs\` | Per-run cleanup and error logs |
| `%PROGRAMDATA%\WindowsOptimizer\exclusions.json` | Machine-wide exclusion list applied to all user accounts |
| `%PROGRAMDATA%\WindowsOptimizer\tasks\` | Scheduled task definitions registered with Task Scheduler |

## Everyday Usage

* Launch the tray icon, select Scan, and pick the drive or folder set from the scope dialog.
* Review the file list, clear any category you want to keep, and press Clean to delete and record the reclaimed size.
* Open the Startup tab, select an entry, and choose Disable to move it out of the boot path without removing the registry value.
* Open Settings, enable Create restore point before cleanup, and set the scheduled run interval to weekly.

## FAQ

### Does Windows Optimizer delete files permanently or move them to the Recycle Bin?

Cleanup runs delete files directly by default. Enabling the Send to Recycle Bin option in Settings routes deletions through the shell and keeps them recoverable until the Recycle Bin is emptied.

### Which browsers does privacy trace cleaning cover?

The cleaner detects installed copies of Edge, Chrome, Firefox, and Brave and clears their cache and history stores. Detection runs at startup and results are listed under the Privacy tab.

### Can startup entry control break an application?

Disabling an entry removes it from the boot path but leaves the underlying Run value or shortcut in place, so re-enabling restores the previous behavior. Deletion of an entry is a separate action available in the Pro edition.

### What happens if a scheduled cleanup runs while the PC is asleep?

The scheduled task is registered with the Task Scheduler wake and missed-run settings. If the machine was off at the trigger time, the run starts at the next boot and the log records the delay.

## Notes

Windows, Windows 10, and Windows 11 are trademarks of Microsoft Corporation. Windows Optimizer is an independent utility and is not affiliated with or endorsed by Microsoft.