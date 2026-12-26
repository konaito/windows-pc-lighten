---
name: windows-pc-lighten
description: "Optimize and lighten slow or bloated Windows PCs using open-source tools and PowerShell scripts. Use when the user wants to speed up a Windows machine, remove bloatware, clean disk, disable unnecessary startups/services, or prepare scripts for Claude Code / family PC maintenance."
type: workflow
lifecycle: active
---

# Windows PC Lighten — Safe-to-Aggressive Optimization

Use this skill to diagnose and lighten heavy Windows 10/11 PCs with open-source tools and scriptable steps. Prefer CLI/PowerShell approaches that work well with Claude Code. Always prioritize restore points and staged changes, especially for family or shared machines.

## Core Workflow

1. **Backup & safety first**
   - Create a System Restore Point.
   - Confirm important data is backed up.
   - Recommend having Windows installation media ready for recovery.

2. **Diagnose**
   - Run or generate PowerShell to list startup apps, services, disk usage, and heavy processes.
   - Use WinDirStat (or equivalent) to visualize disk space.
   - Check disk health with CrystalDiskInfo if available.
   - Identify whether the bottleneck is startup bloat, low disk space, RAM pressure, or HDD.

3. **Safe tier (recommended starting point)**
   - Disable unnecessary startup items (Task Manager or Autoruns).
   - Clean temporary files and caches with BleachBit (enable winapp2.ini for broader coverage) or built-in Disk Cleanup / Storage Sense.
   - Uninstall unused software via `winget`.
   - Set visual effects to Best Performance and switch to High Performance power plan.

4. **Aggressive tier**
   - Launch Chris Titus Tech WinUtil (`irm https://christitus.com/win | iex`) and apply Standard or carefully reviewed Advanced presets.
   - Run Win11Debloat (`irm "https://debloat.raphi.re" | iex`) for app removal, telemetry, ads, and Copilot/Recall disabling.
   - Supplement with optimizerDuck or Winhance for GUI-guided additional tweaks.
   - Disable non-essential services and scheduled tasks.
   - Optionally apply CompactOS (`compact /compactOS:always`).

5. **Verify & iterate**
   - Reboot and re-measure process count, memory, and startup time.
   - Keep changes staged; revert via restore point or tool undo if something breaks.

## Key Tools (OSS / Trusted)

| Tool | Purpose | Notes |
|------|---------|-------|
| BleachBit | Junk/cache cleanup | GPL, CLI support, winapp2.ini |
| WinUtil (Chris Titus) | Debloat + tweaks | PowerShell, presets Minimal/Standard/Advanced |
| Win11Debloat | App removal + privacy | PowerShell, good undo support |
| Autoruns (Sysinternals) | Deep startup control | Microsoft-signed |
| WinDirStat | Disk visualization | Open source |
| CrystalDiskInfo | Disk health | S.M.A.R.T. |
| winget | Package management | Built-in |

## Claude Code / Scripting Guidance

Prefer generating PowerShell that:
- Creates a restore point first.
- Lists current state before changes.
- Applies one category of changes at a time.
- Includes basic verification after reboot.

Example launchers:
```powershell
# WinUtil
irm https://christitus.com/win | iex

# Win11Debloat
irm "https://debloat.raphi.re" | iex
```

## Risk Notes

- Aggressive debloat rarely reduces RAM usage by more than a few hundred MB.
- Biggest gains usually come from startup reduction + disk cleanup + removing unused software.
- Avoid Tiny11-style custom ISOs as the primary OS on a daily family PC (update and compatibility risks).
- If the machine has a mechanical HDD or ≤4–8 GB RAM, hardware upgrades (SSD, RAM) will outperform software tweaks.
- Never disable Windows Update or Defender on a machine that needs security updates.

## When to Escalate

- Persistent slowness after cleanup → check for malware (Windows Defender full scan), failing disk, or thermal throttling.
- User wants a full reset → recommend clean install + WinUtil post-setup rather than extreme debloat scripts.
