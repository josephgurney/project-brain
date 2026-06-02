---
name: project-brain
description: "Sets up a persistent project memory system using git hooks and the claude CLI. Works on any coding project in any language. Creates a private .brain/ folder with HOOK_LOG.md (per-commit annotations), BRAIN.md (patterns and fragile areas), and a version rollup system. Wires a post-commit git hook so Claude annotates every commit automatically using claude --bare -p — no external API key required. Updates CLAUDE.md so context loads at every session start. Use whenever someone wants to give Claude persistent memory across sessions, annotate commits with AI, build a self-improving project brain, set up a BRAIN.md or HOOK_LOG.md, or make Claude remember a codebase over time. Triggers for: project brain, hook log, claude memory for my project, annotate my commits, persistent claude context, remember my project, self-improving context, project context file."
---

# Project Brain

Sets up a persistent, private memory system for **any coding project in any language**. Claude annotates every git commit automatically using the `claude` CLI — no external API key or extra credentials needed. Builds a growing knowledge base that loads at the start of every session — deep project context without re-explaining history.

The `.brain/` folder never gets pushed to the remote repo. It lives only in your local workspace.

---

## What gets built

```
your-project/
├── CLAUDE.md                    ← updated to auto-load brain on session start
├── .gitignore                   ← .brain/ entry added
├── .brain/
│   ├── HOOK_LOG.md              ← per-commit Claude annotations (versioned)
│   ├── BRAIN.md                 ← distilled patterns, fragile areas, decisions
│   └── rollup.md                ← instructions Claude follows at version release
└── .git/hooks/
    └── post-commit              ← calls `claude --bare -p` to annotate every commit
```

No external API key required. The hook uses the `claude` CLI that's already authenticated as part of Claude Code. Runs asynchronously — commits are never delayed.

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

| Placeholder | Example |
|---|---|
| `{{PROJECT_NAME}}` | My Shopify Sync |
| `{{PROJECT_DESCRIPTION}}` | Syncs Shopify orders to a local SQLite database |
| `{{STACK}}` | Python 3.11, requests, SQLite |
| `{{RISK_AREAS}}` | API auth tokens, rate limiting, DB writes, webhook validation |

### Generation order (follow exactly)

1. Add `.brain/` to `.gitignore` (create if missing)
2. Create `.brain/` directory
3. Write `.brain/HOOK_LOG.md`
4. Write `.brain/BRAIN.md`
5. Write `.brain/rollup.md`
6. Write or update `CLAUDE.md` — if it exists, append brain section and preserve existing content
7. Check `.git/hooks/post-commit`:
   - If it doesn't exist → write it and `chmod +x`
   - If it exists and contains `# Project Brain — post-commit hook v2` → it's current, skip
   - If it exists but has an older version comment or no version comment → show the user the existing hook, confirm before overwriting, then write and `chmod +x`

---

## Step 3 — Verify the setup

```bash
# Hook is executable
ls -la .git/hooks/post-commit

# .brain is gitignored
git check-ignore -v .brain/

# claude CLI is available
claude --version
```

**If `claude` is not found:**
> The hook requires the Claude Code CLI. Install it from https://claude.ai/code and ensure it's on your PATH.

---

## Step 4 — Explain the workflow

**Every commit:** Hook fires asynchronously → `claude --bare -p` reads the diff → annotation written to `HOOK_LOG.md` → terminal prints `🧠 Brain updated → [hash]`. Hook fails silently so commits are never blocked or delayed.

**Every new session:** CLAUDE.md instructs Claude to read both brain files before starting. Automatic — no manual loading needed.

**At each version release:** Tell Claude *"run the brain rollup"* — it reads HOOK_LOG since the last marker, updates BRAIN.md with patterns and decisions, and writes a version marker as a chapter boundary.

---

## Step 5 — Dry run

Test the annotation immediately by firing the hook against the latest commit:

```bash
.git/hooks/post-commit
```

Wait a moment (it runs async), then check `.brain/HOOK_LOG.md` for the new entry. Show the user the output so they can see the system working before their next real commit.

---

## Edge cases

| Situation | Action |
|---|---|
| No git repo | Warn: run `git init` first |
| No commits yet | Dry run won't work; note hook handles first commit gracefully |
| `claude` not on PATH | Hook prints a warning and skips — install Claude Code CLI and ensure it's on PATH |
| Monorepo / very active repo | Offer file-type filter in hook (e.g. only annotate when `.py` or `.ts` files changed) |
| Windows (no bash) | Suggest WSL or Git Bash |
| Existing CLAUDE.md | Show existing content, confirm before appending |
| GUI git client | Hook may not inherit PATH — advise committing via terminal or setting PATH in hook |

---

## Reference files

- `references/templates.md` — all file templates with `{{PLACEHOLDERS}}` ready to fill
