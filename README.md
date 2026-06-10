# codex-review

A [Claude Code](https://claude.com/claude-code) skill that runs your local
**[Codex CLI](https://github.com/openai/codex)** as an independent code reviewer.

One Claude session binds to one persistent Codex conversation, so review rounds
keep context: Codex reads the project's `AGENTS.md`/`CLAUDE.md` once, then
*resumes* on later rounds instead of reloading the codebase or re-receiving the
background each time. A `--standalone` mode handles one-off reviews unrelated to
the current session.

## Why

A second model catches what the first misses. In practice Codex has flagged real
regressions that an inline self-review passed as GO. Running it through a skill
makes that a one-liner and keeps the reviewer's memory across rounds, so
"did you fix what I flagged?" actually works.

## Install

This is a plain Claude Code skill — drop the folder into your global skills dir:

```bash
git clone https://github.com/just2d/codex-review-skill.git ~/.claude/skills/codex-review
chmod +x ~/.claude/skills/codex-review/review.sh
```

That's it. The skill is now available in any project. Invoke it with
`/codex-review` or let the agent run `review.sh` directly.

### Requirements

- The **Codex CLI** installed locally. The skill discovers it automatically:
  `$CODEX_BIN` → `codex` on `PATH` → common install locations. If it's somewhere
  unusual, set `CODEX_BIN=/path/to/codex`. **No hardcoded paths** — safe to share
  across machines.

## Usage

```bash
# Review uncommitted changes; resume this session's Codex thread (or bootstrap one)
bash ~/.claude/skills/codex-review/review.sh

# Add a focus
bash ~/.claude/skills/codex-review/review.sh "focus on the capture invariant"

# Review the branch vs a base ref instead of uncommitted changes
bash ~/.claude/skills/codex-review/review.sh --base main

# One-off review, NOT tied to the current session (e.g. a different repo)
bash ~/.claude/skills/codex-review/review.sh --standalone "review this for portability bugs"

# Force a fresh session-bound thread after a major context shift
bash ~/.claude/skills/codex-review/review.sh --new
```

## Modes

| Mode | Flag | Binding | Persistence |
|------|------|---------|-------------|
| Session-bound (default) | *(none)* | `CLAUDE_CODE_SESSION_ID` + repo path → thread id | yes (`~/.cache/claude-codex-review/`) |
| Standalone | `--standalone` | none | none (ephemeral) |

Modifiers: `--new` (force fresh session thread), `--base <ref>` (diff vs ref).

## Notes

- **Read-only.** Codex runs under a read-only sandbox; it never applies changes
  or publishes. You apply fixes yourself after relaying findings.
- Reviews the current working tree, so apply your edits first, then review.
- A run takes a few minutes — background it (in Claude Code, `run_in_background`).
- Output ends in a `**Verdict: GO**` / `**Verdict: NO-GO**` line, with must-fix
  issues listed separately from optional nits.

## License

MIT
