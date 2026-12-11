# VictoriaMetrics internal skills

Claude Code skills used internally by the VictoriaMetrics team. Each top-level directory with a `SKILL.md` is one skill:

- [`vm-writing-changelog`](vm-writing-changelog/SKILL.md): review changelog entries or write a new one (`docs/**/CHANGELOG*.md`).
- [`vm-writing-commit-messages`](vm-writing-commit-messages/SKILL.md): write a commit message for the change.
- [`vm-writing-go-code`](vm-writing-go-code/SKILL.md): write or review Go code following the VictoriaMetrics code style.

## Installation

### Using `npx skills`

```sh
npx skills add https://github.com/makasim/victoriametrics-internal-skills --skill vm-writing-changelog
npx skills add https://github.com/makasim/victoriametrics-internal-skills --skill vm-writing-commit-messages
npx skills add https://github.com/makasim/victoriametrics-internal-skills --skill vm-writing-go-code
```

### From a local clone

Clone the repo and symlink the skills, so `git pull` keeps them up to date.

#### Using the script

```sh
# All projects (user-level): ~/.claude/skills
./symlink.sh

# A single repository: <repo>/.claude/skills
./symlink.sh ~/path/to/VictoriaMetrics/.claude/skills
```

The script links every skill directory into the target dir (creating it if needed), updates existing symlinks, and skips anything that already exists and isn't a symlink.

#### Manually

```sh
# User-level
mkdir -p ~/.claude/skills
ln -s "$(pwd)/vm-writing-changelog" ~/.claude/skills/vm-writing-changelog
ln -s "$(pwd)/vm-writing-commit-messages" ~/.claude/skills/vm-writing-commit-messages
ln -s "$(pwd)/vm-writing-go-code" ~/.claude/skills/vm-writing-go-code

# Repository-level
mkdir -p ~/path/to/VictoriaMetrics/.claude/skills
ln -s "$(pwd)/vm-writing-changelog" ~/path/to/VictoriaMetrics/.claude/skills/vm-writing-changelog
ln -s "$(pwd)/vm-writing-commit-messages" ~/path/to/VictoriaMetrics/.claude/skills/vm-writing-commit-messages
ln -s "$(pwd)/vm-writing-go-code" ~/path/to/VictoriaMetrics/.claude/skills/vm-writing-go-code
```

Restart Claude Code (or start a new session) to pick up new skills.
