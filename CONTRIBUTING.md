# Contributing

Project Brain is a Claude Code skill — a Markdown-based instruction file that tells Claude how to set up a persistent memory system using git hooks and the Claude API.

Contributions are welcome. Here's how the project is structured and how to contribute effectively.

---

## What's in scope

- Improvements to the skill logic in `skill/SKILL.md`
- Better or more flexible file templates in `skill/references/templates.md`
- Bug fixes or improvements to the `annotate.py` annotator template
- Bug fixes or improvements to the `post-commit` hook template
- Documentation improvements
- Example output in `examples/`
- Edge case handling (Windows, monorepos, large diffs, etc.)

## What's out of scope

- Replacing the Claude API with other LLM providers (this is a Claude Code skill — that's intentional)
- Adding a GUI or web interface
- Making `.brain/` pushable to remotes (the local-only design is intentional)

---

## How to contribute

1. Fork the repo
2. Create a branch: `git checkout -b your-change`
3. Make your changes
4. Test the skill by installing it locally and running `/project-brain` in a test project
5. Open a pull request with a clear description of what changed and why

---

## Testing the skill

To test a local change to the skill:

```bash
# Install locally
cp -r skill/project-brain ~/.claude/skills/

# Open Claude Code in a test project
cd /path/to/test-project
claude

# Invoke the skill
/project-brain
```

Walk through the full setup flow and verify:
- All `.brain/` files are created correctly
- The post-commit hook is executable and fires on commit
- The dry run (`python3 ~/.brain-hook/annotate.py ...`) produces a valid annotation
- `CLAUDE.md` is updated correctly (appended if it exists, created if not)

---

## Skill file conventions

`SKILL.md` uses a specific format understood by the Claude Code skill system:

- The YAML frontmatter (`name`, `description`) must be kept accurate — the `description` is what Claude uses to decide when to trigger the skill
- Step numbers in the skill body are important — Claude follows them in order
- Edge case tables should remain exhaustive
- Keep instructions precise and Claude-addressable: write as if you're briefing a developer, not writing marketing copy

---

## Reporting issues

Open a GitHub issue with:
- What you expected to happen
- What actually happened
- Your OS, Python version, and Claude Code version
- Any relevant terminal output
