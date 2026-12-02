# Security and Privacy

- **Code vs. data:** scripts and generic templates belong in Git; your inventory, settings and custom profiles live in the data folder (default `C:\Dev\setup-data`), outside any Git working tree. `Save-DevSetup -Commit/-Push` is refused.
- **Protect the data folder:** it can contain usernames, paths, commands or secrets. Back it up privately, access-controlled and preferably encrypted; the toolkit does not encrypt it. Review captures before backing up.
- **Never captured:** SSH keys, tokens, credentials, Copilot app databases, accounts, model binaries.
- **Never put** passwords, tokens, SSH keys or license keys in `manual-notes.md` or the data folder.
- **No silent privilege changes:** no self-elevation, no execution-policy changes; admin-only steps show guidance.
- **Safe by default:** `-DryRun`/`-WhatIf` for every action; replaced files get timestamped backups; WSL is never shut down automatically.
- **Root safety:** the data root must not be inside a Git repository or the toolkit directory, and cannot traverse junctions/symlinks.
