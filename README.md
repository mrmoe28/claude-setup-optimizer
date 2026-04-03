# claude-setup-optimizer

A Claude Code plugin that automatically analyzes your configuration files, finds token waste and structural problems, and fixes them with minimal input from you.

## The Problem

Claude Code configuration grows organically. Over time you end up with:
- The same rule in two different files
- A 400-line memory file cataloging tools and agents that `/context` already shows you for free
- Stale memory references pointing to deleted files
- Rules split across `CLAUDE.md` and `rules/` with no real boundary

All of this consumes tokens on every conversation -- silently, invisibly.

## What It Does

Run `/claude-setup-optimizer:optimize-setup` and the plugin will:

1. **Scan** all your config locations in parallel (`CLAUDE.md`, `rules/`, `memory/`, `skills/`)
2. **Detect** seven categories of waste with severity ratings
3. **Report** exactly what it found, which files, how many tokens each wastes
4. **Ask 2-3 questions** to confirm what to fix
5. **Apply** the fixes and show you a before/after token diff

## Detection Rules

| Type | Severity | What It Catches |
|---|---|---|
| Built-in duplication | Critical | Memory files cataloging tools/agents/MCP that `/context` already provides |
| Duplicate rules | High | Same instruction in two or more files |
| Oversized memory | High | Memory files > 100 lines (likely stale or over-documented) |
| Fragmented scope | Medium | Multiple global rule files with no boundary between them |
| Stale references | Medium | `MEMORY.md` entries pointing to deleted files |
| Redundant with system | Medium | Rules that restate Claude Code's default behavior |
| Verbose phrasing | Low | Multi-line rules that could be one line |

## Real Example

Before running this plugin on the author's own setup:

```
~/.claude/CLAUDE.md              203 tokens
~/.claude/rules/workflow.md      211 tokens   ← overlaps with CLAUDE.md
memory/capabilities.md         ~2,000 tokens  ← duplicates /context entirely
memory/MEMORY.md                 127 tokens
─────────────────────────────────────────────
Total:                         ~2,541 tokens per conversation
```

After:

```
~/.claude/CLAUDE.md              ~120 tokens  (merged, deduplicated)
memory/MEMORY.md                  ~80 tokens  (stale entry removed)
─────────────────────────────────────────────
Total:                            ~200 tokens per conversation

Saved: ~2,340 tokens (~92% reduction)
```

## Installation

### Option 1: Local install (development / try it out)

```bash
git clone https://github.com/mrmoe28/claude-setup-optimizer
claude --plugin-dir ./claude-setup-optimizer
```

Then inside Claude Code:
```
/claude-setup-optimizer:optimize-setup
```

### Option 2: Install via plugin directory

Copy the plugin to your Claude Code plugins directory:

```bash
git clone https://github.com/mrmoe28/claude-setup-optimizer ~/.claude/custom-plugins/claude-setup-optimizer
```

Restart Claude Code. The skill will be available as:
```
/claude-setup-optimizer:optimize-setup
```

## Usage

Just run the skill. It will do the rest.

```
/claude-setup-optimizer:optimize-setup
```

Or trigger it naturally:
- "optimize my claude setup"
- "audit my rules files"
- "why is my context filling up so fast"
- "find duplicate rules in my config"

## What It Will Never Do

- Delete or modify files without your explicit approval
- Drop a rule silently during a merge (all unique rules are preserved)
- Touch project-level `CLAUDE.md` files unless you include them in scope
- Make irreversible changes without showing you the diff first

## Contributing

Issues and PRs welcome at [github.com/mrmoe28/claude-setup-optimizer](https://github.com/mrmoe28/claude-setup-optimizer).

## License

MIT
