# Command-Line Reference

## Common behaviour

- **`-DryRun`** and PowerShell's **`-WhatIf`** are equivalent: nothing is written, installed, downloaded, changed or logged, and no WSL distribution is started. Read-only checks may still query installed programs.
- **`-Root`** selects the **data folder** (not the script folder). Default: `$env:DEVSETUP_DATA_ROOT` if set, otherwise `C:\Dev\setup-data`. It must be outside any Git working tree and the toolkit directory and cannot use a junction or symlink in its path. Set `DEVSETUP_DATA_ROOT` to an absolute path *before starting PowerShell* to change it everywhere.
- Replaced files get timestamped backups. Scripts never elevate themselves or change the execution policy.

---

## `Start-DevSetup.ps1`

Guided CLI and menu. Supports `-WhatIf`.

```powershell
.\Start-DevSetup.ps1 [-Root <path>] [-Action <name>] [-LegacyRoot <path>] [-ProfilePath <path>]
                     [-Distribution <name[]>] [-ThemePath <path>] [-DryRun]
```

| Switch | Description |
| --- | --- |
| `-Root` | Data folder (see above). |
| `-Action` | One of `Menu` (default), `Initialize`, `Save`, `Check`, `Restore`, `Update`, `Migrate`, `Modules`, `CaptureConfig`, `CaptureWSL`, `CapturePosh`, `CaptureWinML`, `Help`. Anything but `Menu` runs once and exits. |
| `-LegacyRoot` | Old multi-device PowerShell root used by `Migrate`. Default `$HOME\.powershell`. |
| `-ProfilePath` | Profile file to link/migrate. Default: `$PROFILE.CurrentUserCurrentHost`. |
| `-Distribution` | WSL distribution name(s) for `CaptureWSL`. Default: all installed distributions. |
| `-ThemePath` | Oh My Posh theme file for `CapturePosh`. |
| `-DryRun` | Preview only. Also `-WhatIf`. |

### Actions

| Action | Menu | What it does |
| --- | --- | --- |
| `Initialize` | `1` | Creates the data folder from generic templates; never overwrites existing files. |
| `CaptureConfig` | `2` | Captures mapped Terminal, Git and SSH **config** files (review for secrets). |
| `Save` | `3` | Saves Cargo/Rust, manual-install, WSL, Oh My Posh and WinML metadata and shows app drift. `-Commit`/`-Push` are refused. |
| `Check` | `4` | Read-only: drift, missing apps, links and tool health. |
| `Restore` | `5` | Installs/ensures missing tools, settings and links (same as `Install-DevSetup.ps1`). |
| `Update` | `6` | Like restore, and upgrades **only curated apps**. |
| `Migrate` | `7` | Migrates the old multi-device PowerShell profile. |
| `Modules` | `8` | Shows local-module help and inventories OneDrive modules. |
| `Help` | `9` | Prints built-in help. |
| `CaptureWSL` | `A` | Captures `.wslconfig` and each distro's `/etc/wsl.conf` (starts distros as root). |
| `CapturePosh` | `B` | Captures the Oh My Posh theme. |
| `CaptureWinML` | `C` | Captures WinML package and cached model names/versions (no binaries). |
| – | `P` | Toggle preview mode. |
| – | `Q` | Quit. |

In the menu, modifying actions require typing `YES` unless preview is on.

### Examples

```powershell
.\Start-DevSetup.ps1
.\Start-DevSetup.ps1 -Action Initialize -DryRun
.\Start-DevSetup.ps1 -Action Check -Root D:\setup-data
.\Start-DevSetup.ps1 -Action CaptureWSL -Distribution Ubuntu-24.04
.\Start-DevSetup.ps1 -Action CapturePosh -ThemePath C:\path\my-theme.omp.json
.\Start-DevSetup.ps1 -Action Migrate -WhatIf
```

---

## `Install-DevSetup.ps1`

Restores the setup from the data folder. Supports `-WhatIf`.

```powershell
.\Install-DevSetup.ps1 [-Root <path>] [-ProfilePath <path>] [-UpdateApps]
                       [-SkipApps] [-SkipRust] [-SkipRuby] [-SkipSettings] [-SkipLinks]
                       [-SkipModules] [-SkipWsl] [-SkipPosh] [-DryRun]
```

| Switch | Description |
| --- | --- |
| `-Root` | Data folder. |
| `-ProfilePath` | Profile path to link. A non-empty existing profile must be migrated first. |
| `-UpdateApps` | Upgrade only curated apps from `apps.txt`. |
| `-SkipApps` | Skip WinGet app installation. |
| `-SkipRust` | Skip Rust toolchain/crates. |
| `-SkipRuby` | Skip Ruby/gems. |
| `-SkipSettings` | Skip Windows settings. |
| `-SkipLinks` | Skip config symlinks (links need Developer Mode or elevation). |
| `-SkipModules` | Skip shared PowerShell modules. |
| `-SkipWsl` | Skip WSL configuration restore. |
| `-SkipPosh` | Skip Oh My Posh restore. |
| `-DryRun` | Preview only. |

**Exit codes:** `0` success or preview, `1` failure, `2` elevation or manual action still required.

Run in an elevated shell for machine settings, Visual C++ tools and symlinks. A summary (Installed, Skipped, Failed, ActionsNeeded, ManualItems, Preview, Log) is printed; the log is `%TEMP%\DevSetup-*.log`.

---

## `Set-WindowsSettings.ps1`

Applies only a fixed list of Windows 11 settings (file extensions, hidden files, Explorer launch target, taskbar alignment, dark theme, long paths, developer mode). It never imports registry hives. Machine-scope settings need elevation.

```powershell
.\Set-WindowsSettings.ps1 [-NoRestartExplorer] [-DryRun]
```

| Switch | Description |
| --- | --- |
| `-NoRestartExplorer` | Do not restart Explorer after changing Explorer/taskbar settings. |
| `-DryRun` / `-WhatIf` | Preview only. |

---

## `Start-DevSetupGui.ps1`

Windows GUI front end; see [Graphical Interface](Graphical-Interface). Parameter: `-Root <path>` (initial data folder).

---

## `Test-Toolkit.ps1`

Runs the offline Pester 5 tests. No parameters. Exit code `1` if any test fails. See [Testing](Testing).

---

## Module functions

Load with `Import-Module .\DevSetup.psm1 -DisableNameChecking`. All support `-DryRun`/`-WhatIf` unless noted; `-Root` defaults as above. Use `Get-Help <function> -Full` for details.

| Function | Parameters | Purpose |
| --- | --- | --- |
| `Initialize-DevData` | `-Root` | Create the data folder from templates. |
| `Initialize-AppList` | `-Root`, `-Force` | Seed `apps.txt` from installed WinGet packages (`-Force` replaces, after backing up). |
| `Test-DevSetup` | `-Root`, `-Missing`, `-Health` | Report drift; `-Missing` lists missing apps, `-Health` checks tools. |
| `Save-DevSetup` | `-Root`, `-Commit`, `-Push`, `-Reviewed` | Save inventories. `-Commit`/`-Push`/`-Reviewed` are accepted but any commit/push is refused. |
| `Save-ManualInstalls` | `-Root`, `-NoFilter` | Record programs not managed by WinGet; `-NoFilter` disables the skip patterns. |
| `Save-CargoTools` | `-Root` | Record Cargo crates and Rust toolchains. |
| `Save-ConfigFiles` | `-Root`, `-ProfilePath` | Capture mapped config files. |
| `Set-ConfigLinks` | `-Root`, `-ProfilePath`, `-OnlyProfile` | Create/repair config symlinks; `-OnlyProfile` handles only the profile link. |
| `Save-WslSettings` / `Restore-WslSettings` | `-Root`, `-Distribution`, `-UserProfile` | Capture/apply WSL configuration. |
| `Save-OhMyPoshSettings` | `-Root`, `-ThemePath` | Capture the Oh My Posh theme. |
| `Restore-OhMyPoshSettings` | `-Root` | Restore the Oh My Posh theme. |
| `Save-WinMLSettings` | `-Root`, `-ModelRoot` | Inventory WinML packages and models. `-ModelRoot` default `$HOME\.copilot\azureml-models`. |
| `Test-WinMLSettings` | `-Root` | Report saved WinML models/providers. |
| `Save-DevModule` | `-Name`, `-Scope Shared\|Local`, `-RequiredVersion`, `-Prerelease`, `-AcceptLicense`, `-LocalRoot` | Save reviewed gallery modules into the shared CurrentUser path or `C:\Dev\PowerShell\Modules`. |
| `Save-LocalPSModule` | `-Name`, `-RequiredVersion`, `-Prerelease`, `-AcceptLicense`, `-Destination` | Save modules locally (default `C:\Dev\PowerShell\Modules`); refuses OneDrive destinations. |
| `Get-DevModulePath` | `-Scope`, `-LocalRoot` | Resolve the module path for a scope (no preview switch). |
| `Get-OneDrivePSModules` | `-DisabledModulesPath`, `-Online` | Inventory OneDrive active/disabled modules without importing them; `-Online` also queries PSGallery. |
| `Show-LocalModuleHelp` | – | Explain local module installation. |
| `Migrate-PowerShellSetup` | `-Root`, `-LegacyRoot`, `-ProfilePath`, `-LocalRoot` | Migrate the old shared profile. |
| `Restore-JekyllRepos` | `-DevRoot` | Opt-in `bundle install` for Jekyll repos under `C:\Dev`; executes trusted Gemfiles. Not part of the default restore. |
| `Install-DevSetup` | same as `Install-DevSetup.ps1` | Restore engine; returns a summary object. |
| `Get-WslDistributions` | – | List installed WSL distributions. |
