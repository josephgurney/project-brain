# Project Brain

A Claude Code skill that gives any coding project persistent memory — Claude annotates every git commit automatically, building a knowledge base that loads at the start of every session.

Inspired by OpenAI Codex Hooks. Built for Claude Code.

---

## What it does

Every time you commit, Claude reads the diff and writes a structured annotation to a private `.brain/` folder inside your project:

```
.brain/
├── HOOK_LOG.md   ← per-commit Claude annotations
├── BRAIN.md      ← distilled patterns, fragile areas, decisions
└── rollup.md     ← instructions Claude follows at version release
```

At the start of every new session, Claude reads both files and confirms it's loaded — no re-explaining history, no starting from scratch.

The `.brain/` folder is gitignored and never pushed to the remote. It lives only on your machine.

---

## Requirements

- [Claude Code](https://claude.ai/code) installed
- Git repo (or `git init` one)
- Anthropic API key (`ANTHROPIC_API_KEY` set in your shell)
- Python 3 with the `anthropic` SDK (`pip install anthropic`)

---

## Installation

### 1. Install the skill

Copy the `skill/` folder into your Claude Code skills directory:

```bash
# Find your skills directory
ls ~/.claude/skills/

# Copy the skill
cp -r skill/project-brain ~/.claude/skills/
```

Or if you're using a project-level skills directory, copy it there instead.

### 2. Use the skill

Open Claude Code inside your project and type:

```
/project-brain
```

Claude will ask a few questions about your project (name, stack, key risk areas) and set everything up — or infer sensible defaults if you say "just set it up".

---

## What gets created

```
your-project/
├── CLAUDE.md                    ← updated to auto-load brain on session start
├── .gitignore                   ← .brain/ entry added
├── .brain/
│   ├── HOOK_LOG.md              ← per-commit Claude annotations (versioned)
│   ├── BRAIN.md                 ← distilled patterns, fragile areas, decisions
│   └── rollup.md                ← instructions Claude follows at version release
└── .git/hooks/
    └── post-commit              ← fires Claude annotation on every commit

~/.brain-hook/
    └── annotate.py              ← reusable annotator — works across ALL your projects
```

The annotator lives in your home directory so it's shared across every project you set up.

---

## The workflow

**Every commit:**
Hook fires → Claude reads the diff → annotation written to `HOOK_LOG.md` → terminal prints `🧠 Brain updated → [hash]`

The hook fails silently so commits are never blocked.

**Every new session:**
`CLAUDE.md` instructs Claude to read both brain files before starting any task. No manual loading needed.

**At each version release:**
Tell Claude `run the brain rollup` — it reads `HOOK_LOG.md` since the last version marker, updates `BRAIN.md` with patterns and decisions, and writes a chapter boundary.

---

## Example annotation

After a commit, Claude writes something like this to `HOOK_LOG.md`:

```
---
[2025-11-14 09:32] a3f91bc
fix: rate limit handling on orders endpoint

**What changed:** Added exponential backoff to the orders API client with a 3-retry cap and jitter.
**Why it matters:** Previously a 429 would propagate as an unhandled exception, crashing the sync job.
**Risk flags:** Retry logic introduces up to 30s additional latency on failure paths — monitor job timeout settings.
**Watch areas:** src/api/orders.py → fetch_orders(), config/retry.py
```

---

## Version rollup

When you cut a release, tell Claude `run the brain rollup`. It reads everything since the last marker and updates `BRAIN.md` with:

- Patterns noticed (files touched repeatedly, recurring fix types)
- Fragile areas (anything flagged in HOOK_LOG more than once)
- Decisions made and why
- Carry-forwards (specific, actionable debt)

Then it stamps `HOOK_LOG.md` with a version boundary so the next rollup only reads new commits.

---

## Edge cases

| Situation | What happens |
|---|---|
| No API key set | Hook prints a warning and skips — commit still succeeds |
| `annotate.py` missing | Hook prints a warning and skips |
| First commit (no HEAD~1) | Hook uses `git show HEAD` instead |
| Very large diff | Diff is truncated to 8000 chars before sending |
| Monorepo / very active repo | Claude can add a file-type filter to the hook |
| Windows | Use WSL or Git Bash |
| Existing `CLAUDE.md` | Claude appends the brain section and preserves your existing content |

---

## Repository layout

```
project-brain/
├── README.md
├── HOW-IT-WORKS.md
├── CONTRIBUTING.md
├── skill/
│   ├── SKILL.md              ← the Claude Code skill definition
│   └── references/
│       └── templates.md      ← file templates with placeholders
└── examples/
    └── sample-brain/         ← example output so you know what to expect
```

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Licence

MIT
