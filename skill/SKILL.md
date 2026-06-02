---
name: project-brain
description: "Sets up a persistent project memory system using git hooks and the claude CLI. Works on any coding project in any language. Creates a private .brain/ folder with HOOK_LOG.md (per-commit annotations), BRAIN.md (patterns and fragile areas), and a version rollup system. Wires a post-commit git hook so Claude annotates every commit automatically using claude --bare -p — no external API key required. Hook source is committed to the repo so it survives clones. Updates CLAUDE.md so context loads at every session start. Use whenever someone wants to give Claude persistent memory across sessions, annotate commits with AI, build a self-improving project brain, set up a BRAIN.md or HOOK_LOG.md, or make Claude remember a codebase over time. Triggers for: project brain, hook log, claude memory for my project, annotate my commits, persistent claude context, remember my project, self-improving context, project context file."
---

# Project Brain

Sets up a persistent, private memory system for **any coding project in any language**. Claude annotates every git commit automatically using the `claude` CLI — no external API key or extra credentials needed. Builds a growing knowledge base that loads at the start of every session — deep project context without re-explaining history.

The `.brain/` folder is private and never pushed to the remote repo. The hook source lives in `.brain-hook/` — committed to the repo so it survives clones and `git pull` updates it automatically.

---

## What gets built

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
│   ├── HOOK_LOG.md                ← per-commit Claude annotations (versioned)
│   ├── BRAIN.md                   ← distilled patterns, fragile areas, decisions
│   └── rollup.md                  ← instructions Claude follows at version release
└── .git/hooks/
    ├── post-commit                ← symlink → ../../.brain-hook/post-commit
    └── pre-push                   ← symlink → ../../.brain-hook/pre-push
```

---

## Step 1 — Gather project context

Check the conversation first — extract what's already been described. Only ask what you don't know.

1. **Project name** — what is this codebase?
2. **Stack** — language and key frameworks
3. **Key risk areas** — what breaks most, what's most sensitive? If unsure, infer 3-4 from the stack
4. **Existing CLAUDE.md?** — check before writing

If the user says "just set it up", inspect visible project files (`package.json`, `requirements.txt`, `Gemfile`, `go.mod` etc.) and infer sensible defaults — confirm before writing.

---

## Step 2 — Generate all files

Load `references/templates.md` for the full file templates.

Fill these placeholders across all files:

| Placeholder | Value |
|---|---|
| `{{PROJECT_NAME}}` | e.g. My Shopify Sync |
| `{{PROJECT_DESCRIPTION}}` | e.g. Syncs Shopify orders to a local SQLite database |
| `{{STACK}}` | e.g. Python 3.11, requests, SQLite |
| `{{RISK_AREAS}}` | e.g. API auth tokens, rate limiting, DB writes, webhook validation |
| `{{DATE}}` | Today's date — YYYY-MM-DD |
| `{{CLAUDE_VERSION}}` | Run `claude --version` and use the output |

### Generation order (follow exactly)

1. Add `.brain/` to `.gitignore` (create `.gitignore` if missing)
2. Create `.brain/` directory
3. Write `.brain/HOOK_LOG.md`
4. Write `.brain/BRAIN.md`
5. Write `.brain/rollup.md`
6. Write or update `CLAUDE.md` — if it exists, append brain section and preserve existing content
7. Create `.brain-hook/` directory
8. Write `.brain-hook/post-commit` (fill `{{CLAUDE_VERSION}}` by running `claude --version`)
9. Write `.brain-hook/pre-push`
10. Write `.brain-hook/brain-status.sh`
11. Write `install-brain.sh` at the repo root
12. `chmod +x` all scripts: `.brain-hook/post-commit`, `.brain-hook/pre-push`, `.brain-hook/brain-status.sh`, `install-brain.sh`
13. Check `.git/hooks/post-commit`:
    - Doesn't exist → create symlink: `ln -sf ../../.brain-hook/post-commit .git/hooks/post-commit`
    - Exists, contains `post-commit hook v2` → current, skip
    - Exists with older version → show user the existing content, confirm before replacing, then symlink
14. Create pre-push symlink: `ln -sf ../../.brain-hook/pre-push .git/hooks/pre-push`

---

## Step 3 — Verify the setup

```bash
# Symlinks in place
ls -la .git/hooks/post-commit .git/hooks/pre-push

# .brain is gitignored
git check-ignore -v .brain/

# claude CLI available and --bare working
claude --bare -p "Reply with only the word OK"

# Run brain-status
.brain-hook/brain-status.sh
```

**If `claude --bare -p` doesn't return `OK`:**
> The hook depends on `claude --bare -p` working correctly. Check that Claude Code is installed and authenticated. The output above will help diagnose the problem.

**If symlinks are broken:**
> Run `./install-brain.sh` to recreate them.

---

## Step 4 — Explain the workflow

**Every commit:** Hook fires asynchronously → `claude --bare -p` reads the diff → annotation written to `HOOK_LOG.md` → terminal prints `🧠 Brain updated → [hash]`. Commits are never delayed or blocked.

**Every new session:** CLAUDE.md tells Claude to run `brain-status.sh` first. It reports hook health, log freshness, rollup status, and any pending files — then Claude reads both brain files.

**At each version release:** Tell Claude *"run the brain rollup"* — it reads HOOK_LOG since the last marker, updates BRAIN.md with dated patterns and decisions, and writes a version boundary.

**After cloning on a new machine:** Run `./install-brain.sh` to rewire the hook symlinks. One command, then commits annotate again.

---

## Step 5 — Dry run

Test the annotation immediately:

```bash
.git/hooks/post-commit
```

Wait a moment (async), then check `.brain/HOOK_LOG.md` for a new entry. Show the user the output so they can see the system working before their next real commit.

If the log doesn't update within 30 seconds, run `brain-status.sh` to diagnose.

---

## Edge cases

| Situation | Action |
|---|---|
| No git repo | Warn: run `git init` first |
| No commits yet | Dry run won't work; note hook handles first commit gracefully |
| `claude` not on PATH | Hook prints warning and skips; `brain-status` flags it as an issue |
| GUI git client | Hook may not inherit PATH — advise committing via terminal or running install-brain.sh which sets absolute path |
| Monorepo / very active repo | Offer to add a file-type filter to the hook (e.g. only annotate when `.py` or `.ts` files changed) |
| Windows (no bash) | Suggest WSL or Git Bash |
| Existing CLAUDE.md | Show existing content, confirm before appending |
| Existing post-commit hook (not brain) | Show existing hook, ask user whether to replace or merge logic |
| Orphaned `.brain/.lock` | `brain-status.sh` detects and cleans stale locks automatically |
| Pending annotation files | `brain-status.sh --recover` appends them to HOOK_LOG.md |

---

## Reference files

- `references/templates.md` — all file templates with `{{PLACEHOLDERS}}` ready to fill
