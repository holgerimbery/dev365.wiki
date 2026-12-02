# PowerShell Profile and Modules

## Migrating an old multi-device profile

The old setup used a shared bootstrap profile pointing at `$HOME\.powershell\Profile\profile.ps1` and local modules under `$HOME\.powershell\Modules`.

1. Initialize the data folder, then preview: `.\Start-DevSetup.ps1 -Action Migrate -DryRun`.
2. Run `.\Start-DevSetup.ps1 -Action Migrate`. Shared customization is copied to the data folder, machine-specific customization to `C:\Dev\PowerShell\Profile\profile.custom.ps1`, existing profiles are backed up and the current host profile is linked to the toolkit profile. A different existing customization or malformed managed markers stop the migration.
3. Reopen PowerShell and verify. Old module folders, `powershell.config.json` and the execution policy are untouched.

Use `-LegacyRoot` for a non-default legacy root and `-ProfilePath` for another profile. The link points to a local script; re-create it on each machine. Back up `profile.custom.ps1` separately.

## Modules

- **Shared** modules use the CurrentUser Documents module path (possibly OneDrive-backed).
- **Local** modules use `C:\Dev\PowerShell\Modules`, searched first. `$HOME\.powershell\Modules` stays discoverable.
- `config\shared-modules.json` in the data folder lists modules to restore (starts empty):

```json
[
  { "Name": "Terminal-Icons", "RequiredVersion": "0.11.0" },
  { "Name": "Pester", "RequiredVersion": "" }
]
```

```powershell
Import-Module .\DevSetup.psm1 -DisableNameChecking
Save-DevModule -Name Terminal-Icons -Scope Shared -DryRun
Save-DevModule -Name Terminal-Icons -Scope Local -RequiredVersion 0.11.0
Save-LocalPSModule -Name Pester -RequiredVersion 5.7.1
```

### Inspecting OneDrive modules

```powershell
Get-OneDrivePSModules | Format-List
Get-OneDrivePSModules -Online | Format-List
Get-OneDrivePSModules -DisabledModulesPath 'C:\path\Modules.Disabled'
```

Read-only: modules are not imported, moved or deleted. It shows versions, dependencies, whether a non-OneDrive copy exists and reinstall guidance. `-Online` queries PSGallery.

PowerToys provides CommandNotFound; Oh My Posh is an executable; the WinGet client module is installed with CurrentUser scope if needed.
