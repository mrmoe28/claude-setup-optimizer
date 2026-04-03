# Detection Rules Reference

Detailed patterns, heuristics, and examples for each detection type used by the optimize-setup skill.

---

## 1. `builtin_duplication` (Critical)

**What it is:** A memory or rules file that manually catalogs information Claude Code already provides dynamically at zero token cost.

**Why it's critical:** These files can be 200-500+ lines, consuming 1,500-3,000+ tokens per conversation, for information that is always available and always up to date via `/context` and `ToolSearch`.

**Detection signals -- flag a file if it contains 3+ of:**
- Sections titled "Tools", "Built-in Tools", "Available Tools"
- Sections titled "Agents", "Available Agents", "Specialized Agents"
- Sections titled "Skills", "Available Skills", "Slash Commands"
- Sections titled "MCP", "MCP Integrations", "MCP Servers"
- Tables with columns like `Tool | Purpose`, `Agent | Purpose`, `Skill | Trigger`
- Lists of tool names like `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Bash`, `Agent`, `Skill`
- Lists of agent types like `general-purpose`, `Explore`, `Plan`, `coding-agent`, `debugging-agent`
- Lists of MCP prefixes like `mcp__`, `mcp__slack`, `mcp__gmail`, `mcp__supabase`
- "Quick Decision Guide" or "When to use X" reference tables for built-in tools

**What to keep vs. delete:**
- DELETE: Any file whose primary content is a catalog of tools/agents/skills/MCP the system already knows
- KEEP: Memory files that document user-specific preferences, project history, or behavioral feedback
- KEEP: Any file with a `type: feedback` or `type: user` frontmatter indicating real learned context

**Token estimation for these files:** `line_count * 7` (rough average for structured markdown with tables)

---

## 2. `duplicate_rules` (High)

**What it is:** The same behavioral instruction appears in two or more files, consuming tokens twice.

**Detection approach:**
1. Extract all bullet points from all rule/config files
2. For each pair of rules, check semantic similarity:
   - Exact match after lowercasing and stripping punctuation
   - Substring match (one rule contains the other)
   - Keyword overlap: if 3+ key verbs/nouns match, flag for review

**Common duplicate pairs found in practice:**

| File A rule | File B rule | Verdict |
|---|---|---|
| "Inspect the relevant code and files before making claims" | "Inspect the repo structure and read relevant files before making changes" | Duplicate -- same constraint |
| "Make the smallest correct change" | "Prefer small, verifiable changes over large speculative refactors" | Duplicate -- same constraint |
| "Reuse existing architecture and patterns" | "Do not touch unrelated code while implementing a feature or fix" | Similar but distinct -- keep both |
| "Verify the result before reporting it" | "Each change should be testable in isolation where possible" | Similar but distinct -- keep both |

**Key verbs to match on:**
`inspect`, `read`, `check`, `verify`, `confirm`, `small`, `minimal`, `scope`, `reuse`, `existing`, `unrelated`, `ask before`, `destructive`

**When merging duplicates:**
- Keep the more concise version
- If both versions have unique qualifiers, write a single merged rule that preserves both
- Never silently drop a rule -- show the merge to the user

---

## 3. `fragmented_scope` (Medium)

**What it is:** Two or more files that both apply to the same scope (e.g., both are global rule files) with no meaningful boundary between them.

**Detection signals:**
- `~/.claude/CLAUDE.md` exists AND `~/.claude/rules/*.md` files exist
- Both cover behavioral execution rules (not domain-specific knowledge)
- Neither file has a header or scope declaration that distinguishes it from the other
- The rules in both files use the same level of specificity (all general, or all workflow-specific)

**Legitimate reasons to have multiple files (do NOT flag these):**
- One is global, one is project-specific (different directories)
- One covers a specific domain the other doesn't (e.g., a Python-specific rules file)
- One is a feedback/memory file with `type: feedback` frontmatter

**When to suggest a merge:**
Flag when 2+ files in `~/.claude/rules/` cover the same behavioral domain as `~/.claude/CLAUDE.md` with no clear specialization.

---

## 4. `stale_reference` (Medium)

**What it is:** An entry in `MEMORY.md` (or any memory index) that points to a file that no longer exists.

**Detection:**
1. Read `MEMORY.md`
2. Extract all markdown links: `[Title](filename.md)`
3. For each linked filename, check if the file exists in the same directory
4. Flag any link where the target file is missing

**Fix:** Remove the stale line from `MEMORY.md`. No content is lost since the file is already gone.

---

## 5. `redundant_with_system` (Medium)

**What it is:** A rule that restates behavior Claude Code already does by default, wasting tokens on a no-op instruction.

**Detection -- flag rules that say:**
- "Use the Read tool to read files" (Claude Code already prefers Read over cat)
- "Use the Edit tool to edit files" (Claude Code already prefers Edit over sed)
- "Use Grep instead of grep" (Claude Code already prefers Grep)
- "Do not use destructive commands without asking" (already a default safety behavior)
- "Create a git commit when asked" (default behavior)
- "Follow the existing code style" (default behavior)
- "Do not make up file paths" (default behavior)

**Nuance:** If a rule adds a *specific qualifier* that changes the default behavior, keep it. The redundancy check is for pure restatements only.

---

## 6. `oversized_memory` (High)

**What it is:** A memory file that has grown too large, likely storing information that should be derived from the codebase or that has gone stale.

**Thresholds:**
- `type: user` or `type: feedback` memory: flag if > 100 lines
- `type: project` memory: flag if > 80 lines (project state changes fast, long = likely stale)
- `type: reference` memory: flag if > 150 lines (should be a pointer, not a document)
- Any memory file > 200 lines: always flag regardless of type

**What to ask the user:**
- For user/feedback memory: "This file is X lines. Would you like to review and trim it?"
- For project memory: "This project memory is X lines and may contain stale state. Review and trim?"
- Do NOT auto-delete oversized memory files -- they may contain valuable context

---

## 7. `verbose_phrasing` (Low)

**What it is:** A rule that uses 3+ lines to express something expressible in 1 line, wasting tokens on prose.

**Examples:**

Verbose (3 lines, ~20 tokens):
```
When you start working on a task, you should first inspect
the repository structure and read the relevant files before
making any claims or changes to the codebase.
```

Concise (1 line, ~8 tokens):
```
Read relevant code before making claims or changes.
```

**Detection heuristic:**
- Flag any bullet point rule that spans more than 2 lines
- Flag any rule containing phrases like "you should", "you need to", "it is important to", "make sure to", "always remember to"
- These phrases add no information -- the rule already implies the instruction

**When suggesting a rewrite:**
Show the original and the proposed condensed version side by side. Let the user approve the rewrite.

---

## Token Estimation Formula

For estimating token counts without running a tokenizer:

```
estimated_tokens = word_count * 1.3
```

Where `word_count` is the number of space-separated words in the file.

For files with heavy markdown structure (tables, code blocks):
```
estimated_tokens = word_count * 1.5
```

For files that are mostly bullet points:
```
estimated_tokens = word_count * 1.2
```

**Quick estimates by line count:**
- 10 lines plain text ≈ 80 tokens
- 50 lines plain text ≈ 400 tokens
- 100 lines plain text ≈ 800 tokens
- 400 lines with tables ≈ 3,000 tokens

---

## Configuration Locations to Scan

All paths below use `~` as the user home directory.

| Location | What It Contains |
|---|---|
| `~/.claude/CLAUDE.md` | Primary global rules |
| `~/.claude/rules/*.md` | Additional global rules |
| `~/.claude/projects/*/memory/MEMORY.md` | Per-project memory indexes |
| `~/.claude/projects/*/memory/*.md` | Individual memory files |
| `~/.claude/skills/*/SKILL.md` | Standalone user skills |
| `~/.claude/custom-plugins/*/skills/*/SKILL.md` | Custom plugin skills |
| `<repo>/.claude/CLAUDE.md` | Project-local overrides (scan only if user requests) |

**On Windows**, `~` resolves to `C:\Users\<username>`. Use `$HOME` or the actual path.

---

## Report Severity Ordering

Always present findings in this order: Critical → High → Medium → Low

Within each severity level, order by estimated tokens wasted (highest first).

Never combine severity levels in the same section of the report.
