# JOT Skills

[![Donate to my  efforts at ko-fi.com][🖇kofi-img]][🖇kofi] [![License: MIT][📄license-img]][📄license-ref]

GitHub-only and Linear-only Claude Code skills that port the `jot` CLI loop — capture brain-dumps into well-formed tracker issues, decide what to work on next, and keep the backlog tidy. Each skill is a single `SKILL.md` invoked from inside Claude Code.

Clone this repo, then install whichever skill you need into `~/.claude/skills/` (see below).

## The two skills

| Skill | Tracker | Source | Auth | Primary unit |
|---|---|---|---|---|
| `jot-gh` | GitHub | [gh/SKILL.md](gh/SKILL.md) | `gh auth login` | repo |
| `jot-linear` | Linear | [linear/SKILL.md](linear/SKILL.md) | Linear MCP (OAuth) | team |

Both expose the same command surface (`capture`, `next`, `tidy`, `ask`, `assign`, `reprioritize`, `status`, `clear-plan`, `undo`, `help`). The mechanics differ because GitHub uses the `gh` CLI and labels-as-priority, while Linear uses its official MCP server and a native priority field.

## Quick start

Clone the repo and install whichever skill you need (or both):

```bash
git clone https://github.com/andresd/jot-skills.git
cd jot-skills

# GitHub
cp -r gh ~/.claude/skills/jot-gh

# Linear
cp -r linear ~/.claude/skills/jot-linear
```

Verify auth, then invoke the skill from any Claude Code session:

```
/jot-gh capture this: search returns 500 on empty query
/jot-linear ask how many issues are open in ENG
```

That's it. Skills load on demand — no Claude Code restart needed.

## Prerequisites

### `jot-gh`

- [`gh`](https://cli.github.com/) CLI installed and authed: `gh auth login`
- `jq` on PATH (used to parse `gh --json` output)
- Run from inside a git repo, or pass `--repo OWNER/REPO` explicitly

Verify with:

```bash
gh auth status && command -v jq
```

### `jot-linear`

- The official Linear MCP server, configured in Claude Code:
  ```bash
  claude mcp add linear --transport sse https://mcp.linear.app/sse
  ```
  The first call opens an OAuth flow in the browser. The MCP transport handles auth — no API key needed.
- Optionally set a default team:
  ```bash
  export LINEAR_DEFAULT_TEAM=ENG
  ```

Verify the MCP is connected:

```bash
claude mcp list
# `linear` should appear with status: connected
```

## Installing

The skills are personal (user-scope), so they install into `~/.claude/skills/`. Run these from inside your clone of this repo:

```bash
# Install jot-gh
cp -r gh ~/.claude/skills/jot-gh

# Install jot-linear
cp -r linear ~/.claude/skills/jot-linear

# Confirm — should show jot-gh and/or jot-linear among the listed skills
ls ~/.claude/skills/
```

The directory name (`jot-gh`, `jot-linear`) is what you'll type in invocations; the `name:` field in each SKILL.md frontmatter must match.

To update after `git pull`:

```bash
cp gh/SKILL.md ~/.claude/skills/jot-gh/SKILL.md
cp linear/SKILL.md ~/.claude/skills/jot-linear/SKILL.md
```

Or use a symlink (so `git pull` propagates without re-copying):

```bash
REPO=$(pwd)  # from inside your clone
rm -rf ~/.claude/skills/jot-gh ~/.claude/skills/jot-linear
ln -s "$REPO/gh" ~/.claude/skills/jot-gh
ln -s "$REPO/linear" ~/.claude/skills/jot-linear
```

## Using

### Invocation forms

Each skill accepts three forms:

| Form | Example |
|---|---|
| Slash command | `/jot-gh capture this: login is broken` |
| Prefix | `jot: capture this: login is broken` |
| Natural language | `"capture this: login is broken"` |

The natural-language form auto-triggers when you mention "capture this:", "what should I work on next", "tidy the backlog", and similar phrases — see each skill's `When to invoke` section for the full list.

### Command reference

Both skills support the same ten commands. The flags below are GitHub-flavored; the Linear equivalents use `--team TEAM_KEY` in place of `--repo OWNER/REPO`.

| Command | What it does |
|---|---|
| `capture <text>` | Turn a brain-dump into a well-formed issue. Dedup-checks first; offers to comment on the existing issue if it looks like a duplicate. |
| `next [--for @user] [-n N] [--commit]` | Top-N ranked open issues to work on, with a one-line rationale each. `--commit` labels them `jot-today`. Multi-repo (or multi-team) by default. |
| `tidy` | Interactive backlog hygiene: duplicates, stale issues (>30d), stale assignments (>14d), missing priority. Single repo/team only. |
| `ask <question>` | Natural-language Q&A over the backlog with issue-link citations. Read-only. |
| `assign <NL intent>` | Bulk reassign by intent (e.g. `assign all open auth bugs to @alice`). Single repo/team only. |
| `reprioritize <NL intent>` | Bulk priority change (e.g. `reprioritize all launch-blocker label to P0` for GitHub, `to Urgent` for Linear). Single repo/team only. |
| `status [--team]` | Show today's plan (issues labeled `jot-today` assigned to you). `--team` shows the whole team's plan in one repo/team. |
| `clear-plan` | Remove `jot-today` from all your currently-planned issues. |
| `undo` | Reverse the most recent skill write within the last 24 hours. One action per invocation. |
| `help` | Print the command list. |

### Examples

```text
# GitHub
/jot-gh capture this: search returns 500 on empty query
/jot-gh next -n 3 --commit
/jot-gh tidy --repo andresd/jot
/jot-gh assign all open auth bugs to @alice --repo andresd/jot
/jot-gh ask what's blocked on Stripe?

# Linear
/jot-linear capture this: onboarding flow drops users after step 2
/jot-linear next -n 5
/jot-linear tidy --team ENG
/jot-linear reprioritize @bob's open issues to High --team ENG
/jot-linear status
```

## When to use which

If both skills are installed, Claude picks based on cues in your message:

- **Explicit prefix wins:** `/jot-gh`, `/jot-linear`, `linear:`, `jot-linear:` always route correctly.
- **"in Linear" or a Linear identifier** (`ENG-123`, `OPS-7`) routes to `jot-linear`.
- **Inside a git repo and no Linear cue** routes to `jot-gh` by default.
- **Ambiguous** — Claude will ask.

If you're a single-tracker shop, install only the skill you use to avoid the disambiguation step entirely.

## Memory files

Both skills load a memory file before any LLM-y step (field extraction, ranking, dedup). Use it to encode team-specific rules: glossary, priority defaults, label conventions, "all bugs filed by @alice are P1".

| Skill | Memory path | Scope |
|---|---|---|
| `jot-gh` | `.github/jot.md` (in the target repo) | Per repo, version-controlled |
| `jot-linear` | `~/.config/jot-linear/<team-key>.md` | Per team, local-only |

Both are capped at ~4 KB. If memory rules conflict with what you explicitly asked for in this turn, the explicit request wins.

## What lives on your machine

Both skills write small files outside `~/.claude/skills/`:

| Path | Purpose | Safe to delete? |
|---|---|---|
| `~/.cache/jot-gh/<owner>__<repo>.json` | 10-min issue digest cache (GitHub) | Yes |
| `~/.cache/jot-gh/actions.jsonl` | Last 100 actions, used by `undo` | Yes (loses undo history) |
| `~/.cache/jot-linear/<team-key>.json` | 10-min issue digest cache (Linear) | Yes |
| `~/.cache/jot-linear/actions.jsonl` | Last 100 actions, used by `undo` | Yes (loses undo history) |
| `~/.config/jot-linear/<team-key>.md` | Linear team memory | Yes (loses your team rules) |

No auth tokens are stored. `jot-gh` reads `gh`'s credential store; `jot-linear` delegates to the Linear MCP transport, which owns the OAuth token.

## Uninstalling

```bash
rm -rf ~/.claude/skills/jot-gh
rm -rf ~/.claude/skills/jot-linear

# Optional — wipe caches and memory files
rm -rf ~/.cache/jot-gh ~/.cache/jot-linear ~/.config/jot-linear
```

The skills disappear from the available-skills list on the next Claude Code interaction.

## Caveats

- **`tidy`, `assign`, `reprioritize` are single repo/team only.** Bulk edits across many repos or teams are too noisy to review safely.
- **`undo` is best-effort.** If the issue's state changed between your action and the undo (someone else closed it, the label was removed by an automation), the undo aborts with an explanation rather than forcing the inverse.
- **No priority labels in Linear.** `jot-linear` uses Linear's native `priority` field (Urgent/High/Medium/Low). The skill maps `P0..P3` mentions to it but the displayed value uses Linear's names.
- **Rate limits are sequential.** Bulk writes do not parallelize. GitHub's limit is 5k requests/hr authed; Linear's rate limiting is handled by the MCP transport — stop on any rate-limit error and retry after the indicated window.
- **Skills run inside Claude Code.** They do not work as a standalone CLI — you cannot invoke them from a plain terminal. For terminal use, see the full [`jot` CLI](https://github.com/andresd/jot).

## License

MIT — see [LICENSE](LICENSE). Use, modify, and redistribute freely; just keep the copyright notice. No warranty.

## Support

These skills are free and will stay that way. If they save you time and you want to say thanks, [tip on Ko-fi](https://ko-fi.com/andresd) — donations are appreciated but never required.

A "Sponsor" button linking to the same page also appears at the top of the repo on GitHub.

## Contributing

Issues and pull requests welcome. Keep changes small and focused — each skill is intentionally a single `SKILL.md`, so changes are easy to review. For substantial new features, open an issue first to align on scope.

[🖇kofi]: https://ko-fi.com/andresd
[🖇kofi-img]: https://img.shields.io/badge/Donate-Ko--fi-FF5E5B?logo=kofi&logoColor=white
[📄license-ref]: LICENSE
[📄license-img]: https://img.shields.io/badge/License-MIT-yellow.svg
