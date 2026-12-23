# Learning log

## 2026-12-22 — Mac setup (Phase 0)

**Did**
- Installed Homebrew, Git, uv, Python 3.12 and 3.15, VS Code, Docker Desktop
- Set up `~/code` (projects) and `~/data` (large datasets)
- Configured Git name/email and an SSH key for GitHub

**Broke**
- Homebrew compiled everything from source (hours) because macOS 14 was no longer supported
- After stopping the install, `git` still pointed to Apple's old version, because Homebrew's Git wasn't linked
- SSH key paste failed on GitHub: I pasted the command instead of the key

**Fixed**
- Installed uv with its standalone installer to get unblocked, then updated macOS and Command Line Tools and reinstalled Homebrew packages
- `brew link git` + `hash -r`; checked with `which git`
- Ran `pbcopy < ~/.ssh/id_ed25519.pub` in Terminal first, then pasted

**Learned**
- PATH: the shell searches folders in order and uses the first match
- Homebrew stores programs in `Cellar` and symlinks them into `bin`
- SSH key pairs: the public key goes to GitHub, the private key never leaves the machine
- ssh-agent + Keychain cache the passphrase; `~/.ssh/config` maps hosts to keys

**Interview notes**
- "Command not found" → check `which <cmd>` and `echo $PATH`; usually the folder isn't on the PATH
- `>` overwrites, `>>` appends
- Don't use the OS Python; use uv for per-project environments and pinned versions
- uv for pure Python projects; conda/bioconda or containers for pipelines that need tools like samtools or STAR
- Test GitHub SSH access with `ssh -T git@github.com`
- Troubleshooting story: read the error, unblock first, then fix the root cause (macOS upgrade)