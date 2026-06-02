# How Project Brain Works

A deeper look at the architecture — useful if you want to understand what's running, modify the hook, or adapt the system for your own setup.

---

## The two-layer architecture

```
Layer 1: post-commit hook   — triggers on every git commit, calls claude --bare -p
Layer 2: .brain/ files      — accumulate context across the project's lifetime
```

These two layers are deliberately decoupled. The hook handles triggering and writing; the `.brain/` files are just Markdown that Claude reads. No separate annotator script, no home-directory install, no credentials beyond the Claude Code session that's already running.

---

## The post-commit hook

Lives at `.git/hooks/post-commit`. Git runs it automatically after every successful commit.

What it does:
1. Captures the commit hash, message, and diff
2. Handles the first commit gracefully (no `HEAD~1` yet — uses `git show HEAD` instead)
3. Truncates diffs larger than 8000 chars
4. Guards against a missing `claude` CLI — fails silently so commits are never blocked
5. Reads project context from `.brain/BRAIN.md` (first 6 lines)
6. Fires `claude --bare -p "<prompt>"` **asynchronously** — the process is disowned so the terminal returns immediately
7. When the annotation completes, writes it to a uniquely named temp file (`.brain/.pending_<hash>`)
8. Acquires a `mkdir`-based lock on `.brain/.lock` — atomic on POSIX filesystems, safe for concurrent commits
9. Appends the temp file to `HOOK_LOG.md`, deletes the temp file, releases the lock
10. Prints `🧠 Brain updated → [hash]`

**Why temp file + lock?** Running async means two quick commits can produce two annotation processes in parallel. Without locking, both would append to `HOOK_LOG.md` simultaneously, interleaving their writes and corrupting entries. The temp file ensures each annotation is complete before it touches the log. The `mkdir` lock ensures only one process appends at a time. If the lock can't be acquired within 10 seconds, the annotation is left as a `.pending_<hash>` file rather than lost.

The hook lives inside `.git/` and is therefore not committed to the repo — it's local-only, like `.brain/` itself.

**Why `--bare`?** This flag tells Claude Code to skip CLAUDE.md auto-discovery, hooks, plugins, LSP, and all session overhead. The annotation call is fast, self-contained, and doesn't inherit the project's own brain instructions — which would create a circular dependency.

**Why async?** Without `&` + `disown`, the terminal would hang after every commit waiting for the Claude API response. Running in the background means commit speed is unchanged.

---

## The .brain/ files

Three files, each with a distinct role:

**`HOOK_LOG.md`** — the append-only record. Every annotation lands here. Version markers (`=== v1.0.0 RELEASED [date] ===`) are written during rollups to create chapter boundaries. Think of it as the project's git log, with Claude's observations attached to each commit.

**`BRAIN.md`** — the distilled intelligence layer. Not updated on every commit — only updated during rollups. This is what Claude reads at session start to understand the project's history. It contains patterns, fragile areas, and decisions that have accumulated over multiple commits. It's cumulative — each version's section is appended below the previous one, not overwritten.

**`rollup.md`** — a standing instruction file. When you tell Claude "run the brain rollup", it reads this file and follows the steps inside. It doesn't need to be updated — it contains the process, not the content.

---

## How CLAUDE.md connects everything

When the skill sets up a project, it appends a section to `CLAUDE.md` that instructs Claude to:

1. Read `HOOK_LOG.md` at the start of every session
2. Read `BRAIN.md` at the start of every session
3. Briefly confirm both are loaded before starting any task

Claude Code reads `CLAUDE.md` automatically at session start. This is the mechanism that makes the brain load without any manual action.

---

## The version rollup process

Over time, `HOOK_LOG.md` grows long. The rollup process distils it.

When you cut a release and tell Claude "run the brain rollup":

1. Claude reads `rollup.md` to get the process
2. It reads all `HOOK_LOG.md` entries since the last version marker
3. It synthesises patterns, fragile areas, decisions, and carry-forwards into `BRAIN.md`
4. It appends a version marker to `HOOK_LOG.md`

After a rollup, new sessions load a concise `BRAIN.md` (distilled) plus only the latest commits in `HOOK_LOG.md` (since the last version marker). The system stays fast and focused even on long-running projects.

---

## What Claude sees at session start

After a few weeks on an active project, the context might look like:

```
BRAIN.md:
- v1.0.0: Orders endpoint is fragile around rate limits; DB writes are the most sensitive path
- v1.1.0: Auth token refresh introduced in this version — watch token expiry edge cases
- v1.2.0: Webhook validation refactored; old HMAC logic removed

HOOK_LOG.md (since last rollup):
- a3f91bc: Added exponential backoff; risk flag on job timeout settings
- 7c2d44e: Migrated to new auth client; Watch areas: src/auth/client.py
- 9a1b82f: Fixed webhook signature bug; Risk: timing-sensitive HMAC comparison
```

Claude reads this before touching any task. It knows where the landmines are, what was recently changed, and what decisions were made — without you having to explain any of it.

---

## Security and privacy

- `.brain/` is gitignored and never leaves your machine
- The hook sends commit diffs to Claude via the `claude` CLI — the same data you'd share by asking Claude to review a commit manually
- If you work on sensitive code, review the diff before committing as you normally would; the hook doesn't add any new exposure beyond what a manual Claude review would involve
- In CI/CD environments, `claude` won't be on PATH and the hook will skip silently — annotation is a local developer tool, not a pipeline step
