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

At the start of every session, Claude runs a health check, reads both brain files, and confirms what it knows before touching any task — no re-explaining history.

The `.brain/` folder is gitignored and never pushed. The hook source lives in `.brain-hook/` — committed to the repo — so it survives clones and updates automatically on `git pull`.

---

## Requirements

- [Claude Code](https://claude.ai/code) installed and on your PATH
- Git repo (or `git init` one)

No API key. No Python. No external dependencies.

---

## Installation

### 1. Install the skill

Copy the `skill/` folder into your Claude Code skills directory:

```bash
cp -r skill/project-brain ~/.claude/skills/
```

### 2. Set up the brain

Open Claude Code in your project:

```
/project-brain
```

Claude will ask a few questions about your project (name, stack, key risk areas) and set everything up — or infer sensible defaults if you say "just set it up".

### 3. After cloning on a new machine

The hook source is committed, but the symlink needs to be rewired:

```bash
./install-brain.sh
```

That's the only step. Takes two seconds.

---

## What gets created

```
your-project/
├── CLAUDE.md                      ← updated to run brain-status at session start
├── .gitignore                     ← .brain/ entry added
├── install-brain.sh               ← run after cloning to wire up hooks
├── .brain-hook/                   ← committed — hook source and tooling
│   ├── post-commit                ← annotation hook logic
│   ├── pre-push                   ← prevents .brain/ being pushed accidentally
│   └── brain-status.sh            ← health checker and recovery tool
├── .brain/                        ← gitignored — private local data
│   ├── HOOK_LOG.md
│   ├── BRAIN.md
│   └── rollup.md
└── .git/hooks/
    ├── post-commit                ← symlink → ../../.brain-hook/post-commit
    └── pre-push                   ← symlink → ../../.brain-hook/pre-push
```

---

## The workflow

**Every commit:**
Hook fires asynchronously → `claude --bare -p` reads the diff → annotation written to `HOOK_LOG.md` → terminal prints `🧠 Brain updated → [hash]`

Commits are never delayed — the annotation runs in the background.

**Every new session:**
Claude runs `brain-status.sh` first. It reports hook health, log freshness, rollup status, and any pending files. Then Claude reads both brain files before starting any task.

**At each version release:**
Tell Claude `run the brain rollup` — it reads `HOOK_LOG.md` since the last version marker, updates `BRAIN.md` with dated patterns and decisions, and writes a chapter boundary.

**On a new machine after cloning:**
Run `./install-brain.sh`. Done.

---

## Brain status

Check brain health at any time:

```bash
.brain-hook/brain-status.sh
```

Output:

```
🧠 Project Brain Status
───────────────────────
✅ Hook installed (v2)
✅ claude CLI available
✅ HOOK_LOG.md updated recently (2025-11-19)
✅ Last rollup: v0.1.0 RELEASED 2025-11-13 — rollup complete
   6 commit(s) since last rollup
───────────────────────
✅ Brain healthy
```

If pending annotations are stuck (e.g. after a lock timeout):

```bash
.brain-hook/brain-status.sh --recover
```

---

## Example annotation

After a commit, Claude writes something like this to `HOOK_LOG.md`:

```
---
[2025-11-19 14:52] 2f8c01d
fix: timing-safe HMAC comparison

**What changed:** Replaced == with hmac.compare_digest() in validate_signature().
Added startup check for SHOPIFY_WEBHOOK_SECRET with a clear error on missing env var.
**Why it matters:** Closes a timing attack vector on the webhook validation path.
Startup check prevents silent failures when the secret is not set.
**Risk flags:** None introduced. Previous risk flag resolved.
**Watch areas:** src/webhooks/receiver.py → validate_signature()
```

---

## Version rollup

When you cut a release, tell Claude `run the brain rollup`. It reads everything since the last marker, updates `BRAIN.md` with a dated version section, and stamps `HOOK_LOG.md` with a boundary so the next rollup only reads new commits.

---

## Edge cases

| Situation | What happens |
|---|---|
| Hook missing after clone | `brain-status` flags it; run `./install-brain.sh` |
| `claude` not on PATH | Hook prints a warning and skips; `brain-status` flags it as an issue |
| GUI git client | Hook may not inherit PATH — commit via terminal instead |
| Concurrent rapid commits | Temp file + `mkdir` lock prevents write corruption |
| Lock file orphaned | `brain-status` detects stale locks (>60s) and cleans them automatically |
| Pending annotations stuck | `brain-status.sh --recover` appends them |
| `.brain/` accidentally staged | `pre-push` hook blocks the push and explains how to fix it |
| Hook is outdated | `brain-status` detects old version and prompts to upgrade |
| Windows | Use WSL or Git Bash |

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
