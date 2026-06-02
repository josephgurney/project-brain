# How Project Brain Works

A deeper look at the architecture — useful if you want to understand what's running, modify the hook, or adapt the system for your own setup.

---

## The two-layer architecture

```
Layer 1: .brain-hook/ scripts   — committed source; git hooks symlink here
Layer 2: .brain/ files          — private, gitignored; accumulate context over time
```

Everything in `.brain-hook/` is versioned and shared via the repo. Everything in `.brain/` is local and private. The two layers communicate through the filesystem — nothing more complex than that.

---

## The post-commit hook

Lives at `.brain-hook/post-commit` (committed) with `.git/hooks/post-commit` symlinking to it. Git runs the symlink after every successful commit.

**What it does:**
1. Captures the commit hash, message, and diff
2. Handles the first commit gracefully (no `HEAD~1` — uses `git show HEAD` instead)
3. Truncates diffs over 8000 chars
4. Guards against a missing `claude` CLI — fails silently
5. Reads the first 6 lines of `.brain/BRAIN.md` for project context
6. Fires `claude --bare -p "<prompt>"` **asynchronously** — disowned so the terminal returns instantly
7. Writes the annotation to a uniquely named temp file (`.brain/.pending_<hash>`)
8. Acquires a `mkdir`-based lock — atomic on POSIX filesystems
9. Appends the temp file to `HOOK_LOG.md`, removes the temp file, releases the lock
10. Prints `🧠 Brain updated → [hash]`

**Why `--bare`?** Skips CLAUDE.md loading, hooks, plugins, LSP, and all session overhead. The call is fast and self-contained. Without `--bare`, Claude would load the project's own brain instructions during the annotation call — a circular dependency.

**Why async?** Without `&` + `disown`, every commit would hang while waiting for the API response. Running in the background means commit speed is unchanged.

**Why temp file + lock?** Two quick commits produce two concurrent annotation processes. Without locking, both append to `HOOK_LOG.md` simultaneously and interleave their writes. The temp file ensures each annotation is complete before it touches the log. The `mkdir` lock ensures only one process appends at a time. If the lock can't be acquired within 10 seconds, the annotation survives as a `.pending_<hash>` file that `brain-status --recover` can append later.

**Why symlink?** Storing the hook source in `.brain-hook/` (committed) means the hook survives clones, updates when the repo is pulled, and can be version-checked. The symlink in `.git/hooks/` points to it — one indirection, no duplication.

---

## brain-status.sh

Runs at the start of every Claude session (via CLAUDE.md). Checks:

1. **Hook** — exists, is executable, is current version (v2)
2. **`claude` CLI** — available on PATH
3. **HOOK_LOG.md freshness** — updated within the last 7 days; warns if not
4. **Rollup status** — whether BRAIN.md has ever been rolled up; how many commits since the last one (suggests rollup if >50)
5. **Orphaned files** — stale locks (auto-cleaned if >60s old), pending annotation files
6. **Recovery** — `--recover` flag appends all pending files to HOOK_LOG.md under a lock

This replaces the vague "confirm brain is loaded" instruction with something concrete. Claude reads the output and reports issues before starting any task.

---

## pre-push hook

Lives at `.brain-hook/pre-push`, symlinked from `.git/hooks/pre-push`. Runs before every push.

Checks:
- `.brain/` is listed in `.gitignore`
- No `.brain/` files are tracked by git (which would cause them to be pushed)

If either check fails, the push is aborted with instructions for how to fix it.

---

## install-brain.sh

Lives at the repo root. Committed. Run once after cloning on a new machine.

Creates the symlinks:
```
.git/hooks/post-commit  →  ../../.brain-hook/post-commit
.git/hooks/pre-push     →  ../../.brain-hook/pre-push
```

Sets `chmod +x` on all scripts and runs a quick health check (confirms `claude` is on PATH and shows its version).

---

## The .brain/ files

**`HOOK_LOG.md`** — append-only record. Every annotation lands here. Version markers create chapter boundaries for rollups.

**`BRAIN.md`** — distilled intelligence. Updated only during rollups. Each version section is dated so freshness is visible at a glance. Cumulative — new sections append below previous ones.

**`rollup.md`** — standing instruction file. Claude reads this when told to run a rollup. Contains the process, not the content — never needs updating.

---

## How CLAUDE.md connects everything

The skill appends a section to `CLAUDE.md` that tells Claude to:

1. Run `.brain-hook/brain-status.sh` and report the output
2. Address any flagged issues before starting
3. Read both brain files — status output tells it what needs attention

Claude Code reads `CLAUDE.md` at session start. This is what makes the brain check automatic — no manual invocation needed.

---

## The version rollup

Over time, `HOOK_LOG.md` grows. The rollup distils it.

When you cut a release and tell Claude "run the brain rollup":

1. Claude reads `rollup.md` for the process
2. It reads all `HOOK_LOG.md` entries since the last version marker
3. It appends a dated section to `BRAIN.md` with patterns, fragile areas, decisions, and carry-forwards
4. It appends a version marker to `HOOK_LOG.md`

New sessions then load a concise `BRAIN.md` plus only the commits since the last rollup — fast and focused even on long-running projects.

---

## What Claude sees at session start

After a few weeks on an active project, a session might start like this:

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

Then Claude reads:

```
BRAIN.md (v0.1.0 — 2025-11-13):
- Orders endpoint is fragile around rate limits
- DB writes are unprotected against partial failure
- Webhook HMAC comparison was timing-unsafe (fixed in 2f8c01d)

HOOK_LOG.md (since last rollup):
- 9c3d55e: Webhook receiver added; HMAC flag raised
- 2f8c01d: Timing-safe HMAC fix; risk resolved
- ... (4 more)
```

It knows where the landmines are, what was recently changed, and what decisions were made — without you explaining any of it.

---

## Security and privacy

- `.brain/` is gitignored and the `pre-push` hook blocks it from ever being pushed accidentally
- The hook sends commit diffs to Claude via the `claude` CLI — the same data you'd share by asking Claude to review a commit manually
- `--bare` means the annotation call never reads local config, keychain, or CLAUDE.md
- In CI/CD environments, `claude` won't be on PATH and the hook skips silently — annotation is a local developer tool, not a pipeline step
- The version stamp in the hook header (`installed with claude vX.X.X`) gives a reference point if `--bare` behaviour changes in a future Claude Code release
