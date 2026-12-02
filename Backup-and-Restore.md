# Backup and Restore

## Back up the old machine

Do this **before** copying `C:\Dev` or wiping the machine. Adjust the toolkit path if needed.

1. Start the menu:

   ```powershell
   cd C:\Dev\github\dev365
   .\Start-DevSetup.ps1
   ```

2. Optionally press `P` to preview. Turn preview off, choose `1` (Initialize) and confirm with `YES`. Existing files are not overwritten.
3. Review `apps.txt` and `config\shared-modules.json` in the data folder. They are curated restore lists, **not** automatic backups of everything installed. Menu `4` shows app drift. Portable apps and manual steps belong in `manual-notes.md`. `Initialize-AppList -Root C:\Dev\setup-data -Force` can seed installed WinGet packages (existing list is backed up). `skip-patterns.txt` uses case-insensitive wildcards.
4. Choose `2` to capture mapped Terminal, Git and SSH config files, then `3` to save inventories, WSL, Oh My Posh and WinML metadata. Review warnings.
5. If you use the old multi-device PowerShell profile, run the [migration](PowerShell-Profile-and-Modules) first.
6. Make a separate protected backup (private, access-controlled, preferably encrypted) of the data folder, the toolkit code and machine-local files such as `C:\Dev\PowerShell\Profile\profile.custom.ps1`. A copy on the same disk is not a disaster backup.

**Not backed up:** full WSL distributions or Linux files, SSH keys, standard Documents-based PowerShell modules, model binaries, Copilot app preferences.

Rust: the verified package is `Rustlang.Rustup`. `cargo-tools.txt` records crate names, `rust-toolchain.txt` records toolchains and components (not crate versions, targets or rustup configuration).

## Restore on a new machine

1. Restore the protected backup to the matching paths (at minimum the data folder, toolkit code and needed `C:\Dev\PowerShell` files). With a custom data root, restore it outside Git and set `DEVSETUP_DATA_ROOT` before starting PowerShell.
2. Install App Installer/WinGet, Git (if cloning) and WSL plus matching distributions if you want their configuration restored.
3. Open an **elevated PowerShell** (links need Developer Mode or elevation; machine settings and Visual C++ tools need elevation):

   ```powershell
   cd C:\Dev\github\dev365
   .\Install-DevSetup.ps1 -DryRun
   .\Install-DevSetup.ps1
   ```

   Do not initialize an empty data folder in place of restoring your saved data.
4. Inspect the summary and `%TEMP%\DevSetup-*.log`, resolve failures or manual actions, reopen PowerShell and verify profile, prompt, modules, apps and links. Explorer restarts only when relevant settings change.
5. Restore WSL data from its separate backup if applicable, reapply Copilot/WinML preferences, download listed models and complete `manual-notes.md`. Restart WSL yourself when safe (`wsl --shutdown` stops all distributions).

Windows Backup complements this kit for theme, wallpaper, language, Wi-Fi and Store apps. A complete fresh-VM restore has not been validated; test on a disposable VM before wiping a disk.

See [Command-Line Reference](Command-Line-Reference) for every switch.
