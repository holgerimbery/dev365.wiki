# Graphical Interface

`Start-DevSetupGui.ps1` is a window (WPF, no extra dependencies) in front of the same scripts described in the [Command-Line Reference](Command-Line-Reference). It runs on Windows PowerShell 5.1 and PowerShell 7.

```powershell
.\Start-DevSetupGui.ps1 [-Root <path>]
```

| Switch | Description |
| --- | --- |
| `-Root` | Initial data folder. Default: `$env:DEVSETUP_DATA_ROOT`, otherwise `C:\Dev\setup-data`. Can be changed in the window. |

## Window

| Control | Maps to |
| --- | --- |
| **Data folder** | `-Root` |
| **Legacy PS root** | `-LegacyRoot` (Migrate) |
| **WSL distros** | `-Distribution`, comma-separated; empty means all installed (Capture WSL) |
| **Posh theme** | `-ThemePath` (Capture Oh My Posh) |
| **Preview only** (on by default) | `-DryRun` |
| **Restore / Update options** | `-SkipApps`, `-SkipRust`, `-SkipRuby`, `-SkipSettings`, `-SkipLinks`, `-SkipModules`, `-SkipWsl`, `-SkipPosh` |

Buttons: Initialize data folder, Capture configs, Capture WSL, Capture Oh My Posh, Capture WinML, Save + drift, Check (read-only), Restore, Update apps, Migrate profile, Modules and Help. They run the same actions as `Start-DevSetup.ps1 -Action ...`; Restore and Update use `Install-DevSetup.ps1`.

## Behaviour

- Each action runs in a separate PowerShell process; its output appears live in the log pane together with the exact command and the exit code (`0` success, `1` failure, `2` manual or elevated action still required).
- With **Preview only** off, modifying actions ask for confirmation first. Check, Modules and Help never modify anything.
- **Cancel running** stops the current action. Closing the window while an action runs asks first.
- The window never elevates itself. It shows whether it is elevated; start PowerShell as administrator for machine settings, Visual C++ tools and symlinks.
