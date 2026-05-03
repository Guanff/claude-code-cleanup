# Cleanup — Claude Code Session Artifact Cleaner

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-6C47FF)](https://claude.ai/code)

A Claude Code skill that scans, confirms, and removes temporary files generated
during coding sessions. Think of it as a smart `rm -rf` that knows what's safe
to delete and what isn't.

## Why?

Every Claude Code session generates artifacts:

- `node_modules/` from a one-off `npm install docx` to create a Word document
- `.playwright-mcp/` browser logs from a UI test
- `demo.docx` / `output.pdf` from document generation skills
- `__pycache__/`, `.pytest_cache/` from Python scripting
- `tmpclaude-*-cwd/` and `nul` files from Claude Code bugs on Windows

These accumulate silently. Before you know it, your project has megabytes of
garbage. This skill finds and removes them — safely, with confirmation and
rollback.

## Quick Start

```bash
# Install the skill
git clone https://github.com/YOUR_USERNAME/claude-code-cleanup.git ~/.claude/skills/cleanup
```

Then in Claude Code, simply say:

```
cleanup
```

Or any of: `"clean"`, `"tidy up"`, `"清理"`, `"提交前清理"`.

## What It Detects

| Category | Examples |
|----------|----------|
| One-off npm deps | `node_modules/` + `package.json` with only a utility dep |
| Generated documents | `demo.docx`, `output.pdf`, `test.pptx` |
| MCP session logs | `.playwright-mcp/`, `console-*.log` |
| Empty scaffolding | `package.json` with no real project structure |
| Python cache | `__pycache__/`, `*.pyc`, `.pytest_cache/` |
| OS junk | `.DS_Store`, `Thumbs.db`, `desktop.ini` |
| Claude Code temp | `tmpclaude-*-cwd/`, `nul` files (Windows bug) |
| Test artifacts | `coverage/`, `.nyc_output/`, `htmlcov/` |
| Build artifacts | `dist/`, `build/`, `*.egg-info/` |
| CC session plans | `.claude/plans/` |
| Empty directories | Any dir with no files |

## What It NEVER Touches

- `.git/` — version history
- Source directories (`src/`, `app/`, `lib/`, etc.)
- Real project config (`pyproject.toml`, `Cargo.toml`, `go.mod`, etc.)
- `.claude/settings.json` — your configuration
- `.claude/scheduled_tasks.json` — active cron jobs
- `.env` — environment files
- `README.md`, `LICENSE`, `CHANGELOG.md`
- Anything tracked by git

## How It Works

```
Step 1: Scan     →  List all candidate files with reasons
Step 2: Confirm  →  AskUserQuestion for approval
Step 3: Execute  →  Delete + self-check (git status, npm ls, etc.)
Step 4: Evolve   →  (Optional) Invoke darwin-skill for self-improvement
Step 5: Report   →  Structured summary with sizes and status
```

## Example

```
> cleanup

Scan results:

[DEPRECATED] node_modules/ (8.9 MB) — installed for docx, not a real project
[DEPRECATED] package.json (294 B) — scaffolding for one-off docx generation
[DEPRECATED] package-lock.json (8 KB) — lock file for scaffolding
[DEPRECATED] demo.docx (12 KB) — generated test document
[DEPRECATED] .playwright-mcp/ (12 KB) — browser session logs
[DEPRECATED] __pycache__/ (1.2 MB) — Python bytecode cache

Delete these files? → Delete All

✓ Freed: 10.2 MB
✓ Self-check: git status clean, no tracked files deleted
✓ Darwin: skipped (not installed)
```

## Optional: Self-Evolution with Darwin

If you have [darwin-skill](https://github.com/alchaincyf/darwin-skill) installed,
cleanup will automatically invoke it after each run to improve its detection
patterns based on your deletion history. Without it, cleanup works fine — just
without the continuous learning loop.

## Installation

```bash
# Clone to user skills (available in all projects)
git clone https://github.com/YOUR_USERNAME/claude-code-cleanup.git \
  ~/.claude/skills/cleanup

# Or clone to project skills (project-specific)
git clone https://github.com/YOUR_USERNAME/claude-code-cleanup.git \
  .claude/skills/cleanup
```

## FAQ

### Does this delete source code?

No. Source directories (`src/`, `app/`, `lib/`, `components/`, etc.) are
explicitly excluded. Anything tracked by git is also protected.

### What if something important gets deleted?

Cleanup checks `git status` after every deletion. If a git-tracked file was
removed, it immediately alerts you and offers to restore via `git checkout`.

### Can I undo a cleanup?

If your project is under git: `git checkout -- [file]` restores tracked files.
For untracked files, cleanup only deletes what you explicitly approved — so
you can recover from your own backups or recreate them.

### Does this work on Windows?

Yes. The skill includes special handling for Windows-specific issues like
`nul` files and `tmpclaude-*` directories.

### What's the difference between this and `.gitignore`?

`.gitignore` prevents files from being committed to git. Cleanup actually
deletes them from disk to free space and reduce clutter.

## License

MIT — see [LICENSE](LICENSE) for details.

## Related

- [Claude Code](https://claude.ai/code) — the AI coding assistant
- [darwin-skill](https://github.com/alchaincyf/darwin-skill) — autonomous skill optimizer
- [Claude Code issue #17783](https://github.com/anthropics/claude-code/issues/17783) — Windows temp file bug
- [Claude Code issue #11963](https://github.com/anthropics/claude-code/issues/11963) — auto-cleanup feature request
