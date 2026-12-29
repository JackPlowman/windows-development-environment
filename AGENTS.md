# Windows Development Environment — AI Agent Instructions

## Project Overview

Personal Windows dotfiles, Git Bash (`oh-my-bash`) configuration, Oh My Posh prompt theme, shell helper scripts, and Warp terminal launch configurations.

## Key Files

- `development-environment/`: directory copied to `$HOME` via `just install-dotfiles` (`xcopy development-environment $HOME /E /I /Y`), containing:
  - `.bashrc` and `.bash_profile`: Git Bash configuration, `oh-my-bash` plugins, `zoxide`, `oh-my-posh`, and aliases.
  - `oh-my-posh.json`: Oh My Posh prompt configuration.
  - `scripts/`: `box.sh`, `checkout_main_and_pull.sh`, `commit_and_push.sh`, `rebase_and_push.sh`, `remove_all_branches_except_default.sh`, and `update_and_push.sh`.
- `warp_launch_configurations/dev.yaml`: Warp terminal launch layout (`Dev` workspace tabs for `projects`, `RepoOrchestrator`, and `RepoOrchestratorState`).
- `Justfile`, `.pre-commit-config.yaml`, and `.github/tool-configurations/`: local automation, `prek` hooks, and centralized linter/scanner configs.

## Commands & Workflows

### Dotfiles

```bash
just install-dotfiles     # Copy development-environment/ to $HOME via xcopy
just clean-dotfiles       # Remove $HOME/.bashrc and $HOME/.bash_profile
```

### Repo-Wide Checks (Root `Justfile`)

```bash
just prettier-check       # Check formatting across the repo
just prettier-format      # Format files with Prettier
just format               # Format Justfile
just format-check         # Check Justfile formatting
just editorconfig-check   # Validate .editorconfig compliance
just gitleaks-detect      # Secret scanning
just actionlint-check     # GitHub Actions syntax/lint checks
just zizmor-check         # GitHub Actions security audit (--persona=auditor)
just prek-check           # Validate .pre-commit-config.yaml
just actions-lock-check   # Verify .github/workflows/actions.lock
just install-git-hooks    # Install git hooks via prek
just update               # Relock actions and update prek hooks
```

## Conventions & Safety

- **Public repository:** Never commit secrets, tokens, or private keys.
- **Alias/script consistency:** Keep aliases in `development-environment/.bashrc` (for example `project` and `master`) aligned with the scripts present under `development-environment/scripts/`.
- **CI & git hygiene:** Keep GitHub Actions SHA-pinned and tracked in `.github/workflows/actions.lock`, use LF (`\n`) line endings with a single trailing newline, signed commits, and squash-merge PRs.
