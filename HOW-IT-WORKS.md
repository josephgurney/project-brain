# How Project Brain Works

A deeper look at the architecture — useful if you want to understand what's running, modify the hook, or adapt the system for your own setup.

---

## The three-layer architecture

```
Layer 1: post-commit hook      — triggers on every git commit
Layer 2: annotate.py           — calls Claude API and formats the annotation
Layer 3: .brain/ files         — accumulate context across the project's lifetime
```

These three layers are deliberately decoupled. The hook knows nothing about Claude — it just calls a Python script. The Python script knows nothing about git — it receives a hash, a message, and a diff as arguments. The `.brain/` files know nothing about either — they're just Markdown files Claude reads.

---

## The post-commit hook

Lives at `.git/hooks/post-commit`. Git runs it automatically after every successful commit.

What it does:
1. Captures the commit hash, message, and diff
2. Handles the first commit gracefully (no `HEAD~1` yet — uses `git show HEAD` instead)
3. Guards against a missing `annotate.py` or missing `ANTHROPIC_API_KEY` — fails silently so commits are never blocked
4. Calls `annotate.py` with the three values as arguments
5. Appends the returned annotation to `.brain/HOOK_LOG.md`
6. Prints `🧠 Brain updated → [hash]` to the terminal

The hook lives inside `.git/` and is therefore not committed to the repo — it's local-only, like `.brain/` itself.

---

## annotate.py

Lives at `~/.brain-hook/annotate.py` — your home directory, not inside any project. This means the same file works across every project you set up.

What it does:
1. Reads `.brain/BRAIN.md` from the current working directory to get project context (name, stack, known risk areas)
2. Truncates very large diffs to 8000 chars to stay within reasonable token limits
3. Calls `claude-sonnet-4-5` via the Anthropic Python SDK
4. Returns a structured annotation in this format:
   - **What changed:** 1-2 sentences, specific and technical
   - **Why it matters:** impact on system behaviour or stability
   - **Risk flags:** concrete risks introduced (auth, data integrity, performance, API contracts) — or "none"
   - **Watch areas:** exact files/functions to check first if something breaks

The script is short (around 60 lines) and straightforward to modify. If you want to change the annotation format, the model, or the token limit, edit this file.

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
- `annotate.py` sends commit diffs to the Anthropic API — the same data you'd share by asking Claude to review a commit manually
- If you work on sensitive code, review the diff before committing as you normally would; the hook doesn't add any new exposure beyond what a manual Claude review would involve
- The `ANTHROPIC_API_KEY` guard in the hook means annotation is skipped if the key isn't available in the shell environment — this also means the hook won't fire in CI/CD environments unless you explicitly set the key there (which you probably don't want)
