# dotfiles

GNU Stow repo: each top-level directory is a package whose tree mirrors `$HOME`. `./bootstrap install` stows the packages listed in `PACKAGES` in `bootstrap`.

## Editing configs

- Edit the file inside its package; the path under `~` is a symlink back into this repo.
- New file or package: add a new package to `PACKAGES` and to the README's Packages table, then run `./bootstrap restow`. Done when `./bootstrap install -n` reports no conflicts.
- Files a package keeps out of `~` go in its `.stow-local-ignore` (example: `git/`).
- Repo-root `.claude/` holds this repo's project settings. `claude/.claude/` is the stowed global `~/.claude`: the global `CLAUDE.md` and `settings.json` for every project.

## Skills and rules

Source of truth is `skillshare/.config/skillshare/skills/` (skills) and `skillshare/.config/skillshare/extras/rules/` (rules). `skillshare sync` fans them out to `~/.claude/skills`, `~/.codex/skills`, and `~/.claude/rules`, overwriting the targets, so edit the source and then sync. The `skillshare` skill covers the CLI.

## Commits

Scope is the package name: `chore(tmux): ...`, `feat(skillshare): ...`.

## Pull requests

Push branches only to the `fork` remote (`ronmo1/dotfiles-1`), never to `origin` (`ronmorgen/dotfiles`). Open the PR from the fork against upstream `main`:

```bash
git push -u fork <branch>
gh pr create --repo ronmorgen/dotfiles --base main --head ronmo1:<branch>
```
