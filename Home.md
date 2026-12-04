# Windows Dev Setup Kit

The toolkit saves and restores selected Windows development settings: curated WinGet apps, Rust/Ruby tooling, Windows Terminal/Git/SSH config, selected Windows settings, WSL configuration, Oh My Posh, WinML model metadata and the PowerShell profile and modules.

Windows 11 and PowerShell 7 are preferred; Windows PowerShell 5.1 is supported. Nothing is installed or changed until you run a modifying action, and every action supports a preview (`-DryRun` / `-WhatIf`).

## Pages

- [Command-Line Reference](Command-Line-Reference) – every script, switch, parameter, menu entry and exit code
- [Graphical Interface](Graphical-Interface) – the `Start-DevSetupGui.ps1` window
- [Backup and Restore](Backup-and-Restore) – step-by-step workflow for the old and the new machine
- [Configuration Capture](Configuration-Capture) – WSL, Oh My Posh, WinML and mapped config files
- [PowerShell Profile and Modules](PowerShell-Profile-and-Modules) – migration, module handling, OneDrive inspection
- [Security and Privacy](Security-and-Privacy) – code versus personal data, what is never captured
- [Testing](Testing) – running the Pester tests

## Concept: code and data are separate

| Part | Location | In Git? |
| --- | --- | --- |
| Scripts and generic templates | the cloned repository | yes |
| Machine-specific data (app list, config snapshots, custom profiles) | data folder, default `C:\Dev\setup-data` | **no** |
| Machine-local modules and custom profile | `C:\Dev\PowerShell` | no |

## License

Released under the MIT License; see `LICENSE` in the repository.
