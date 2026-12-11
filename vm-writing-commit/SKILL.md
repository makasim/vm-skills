---
name: vm-writing-commit
description: >-
  Writes Git commit messages. Activates when the user asks to write
  a commit message, draft a commit message, or similar.
allowed-tools: Bash(bash *git-base.sh), Bash(git diff:*), Bash(git status:*), Bash(git log:*), Bash(git branch --show-current)
---

<!-- Copied from https://github.com/ghostty-org/ghostty/blob/main/.agents/skills/writing-commit-messages/SKILL.md and adapted for VictoriaMetrics. -->

# Writing Commit Messages

Write commit messages that follow commit style guidelines for the project.

## Format

```
<subsystem>: <summary>

<reference issues/PRs/etc.>

<long form description>
```

## Rules

### Subject line

- **Subsystem prefix**: Use a short, lowercase identifier for the
  area of code changed (e.g., `app/vmselect`, `dashboards`, `lib/httpserver`).
  Determine this from the file paths in the diff.
  Use a nested subsystem with `/` when the change is limited to it.
- **Summary**: Lowercase start (not capitalized), imperative mood,
  no trailing period. Keep it concise—ideally under 60 characters
  total for the whole subject line.

### References

- If the change relates to a GitHub issue, PR, or discussion, list
  the relevant absolute links, each on its own line starting with
  `Related to`, `Fixes` or `PR`. Separate them from the subject
  by a blank line. E.g. `Fixes https://github.com/VictoriaMetrics/VictoriaMetrics/issues/11961`.
- If there are no references, omit this section entirely (no blank
  line).

### Long form description

- Describe **what changed**, **what the previous behavior was**,
  and **how the new behavior works** at a high level.
- Use plain prose, not bullet points. Wrap lines at ~72 characters.
- Focus on the _why_ and _how_ rather than restating the diff.
- Keep the tone direct and technical without filler phrases.
- Don't exceed a handful of paragraphs; less is more.

## Workflow

- Find the base: run `bash ${CLAUDE_SKILL_DIR}/git-base.sh`; the first line is the base.
  If there is no output, ask the user to type `<remote>/<branch>`.
- Read the changes: `git diff <base>...HEAD` plus uncommitted changes.
  By default, write the message for this whole change. Cover only the uncommitted
  changes when the user explicitly asks for that.
- Identify the subsystem from the changed file paths.
- Identify any referenced issues/PRs from the diff context or
  branch name.
- Draft the commit message following the format above.
- Show the message to the user. Don't commit or push; leave that to the user.
- Don't mention Claude or AI in the message, e.g. no `Co-Authored-By` trailer.
