# Dotfiles

GNU `stow` to create symlink
```
./init.sh
```

### Agents (Copilot + Claude Code)
Shared instructions live in `agents/.agents/AGENTS.md` and skills in
`agents/.agents/skills/`. The `copilot` and `claude` stow packages are just
symlinks into them (`~/.copilot/copilot-instructions.md`, `~/.claude/CLAUDE.md`,
`~/.claude/skills`), so edit once and both tools pick it up.

### Bin scripts
A single `dot` entrypoint dispatches to the scripts in `bin/bin/commands/`.
```
dot                # list all commands
dot hello          # run a script
dot pretty 3       # forward args to the script
```

To add a new script: drop an executable in `bin/bin/commands/` with a
`# desc: ...` comment on line 2 (after the shebang) — `dot` and tab-completion
pick it up automatically.

Machine-local scripts that shouldn't live in this repo (e.g. work-specific
ones) go in `~/work/bin` — `dot` and tab-completion pick that folder up too
when it exists.

Set `G_BRANCH_PREFIX` (for example, `export G_BRANCH_PREFIX="name/"`) to
prefill the editable name when creating a branch with `dot g switch` or
`dot g draft`. On the default branch, `dot g draft` asks for a branch name
and commit message, then commits all staged, unstaged, and untracked changes
before creating the draft PR.

### Brew
Install homebrew packages listed in Brewfile
```
brew bundle
```

Dump installed brew packages
```
brew bundle dump -f --describe
```

### Fonts
Meslo Nerd fonts taken from powerlevel10k [repo](https://github.com/romkatv/powerlevel10k/blob/master/font.md) 

