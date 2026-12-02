# Configuration Capture

All captured files go to the **data folder**, never into Git.

## Mapped config files (`-Action CaptureConfig`)

`config\links.json` maps source files to targets (Windows Terminal settings, `.gitconfig`, SSH `config`, the PowerShell profile). Capture copies those files into the data folder; restore links them back. Review captured files for secrets. SSH keys are never captured.

## WSL

```powershell
.\Start-DevSetup.ps1 -Action CaptureWSL -DryRun
.\Start-DevSetup.ps1 -Action CaptureWSL -Distribution Ubuntu-24.04
```

Without `-Distribution`, all installed distributions are read. `%USERPROFILE%\.wslconfig` and each distro's `/etc/wsl.conf` are saved to `config\wsl-settings.json`. Distributions are started as root to read them. Snapshots of unselected distributions are retained.

Restore copies `.wslconfig` (timestamped backup) and applies each saved `/etc/wsl.conf` to a matching distro as root (backing up the existing file), refusing symlink targets. Missing WSL or distros are reported. Absent saved files never delete existing ones. WSL is never shut down automatically.

Not included: distributions, Linux home directories, packages, shell profiles, SSH keys, credentials, models.

## Oh My Posh

Menu `B` captures the known local theme or records the named fallback `jandedobbeleer`. For another theme:

```powershell
.\Start-DevSetup.ps1 -Action CapturePosh -ThemePath C:\path\my-theme.omp.json
```

The toolkit's profile reads the saved theme from the data folder. Install Oh My Posh separately and verify the theme loads.

## WinML and Copilot app models

Menu `C` / `-Action CaptureWinML` writes cached model **names and versions** and installed WinML package identities to `config\winml-models.json`. Binaries, accounts, tokens, conversations and private app settings are not read. Record non-secret preferences in `winml-preferences.txt` and reapply them manually; models must be re-downloaded in the app.
