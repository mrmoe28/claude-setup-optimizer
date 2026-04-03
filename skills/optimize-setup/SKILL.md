---
name: optimize-setup
description: This skill should be used when the user asks to "optimize my claude setup", "reduce token usage", "audit my rules", "clean up my claude config", "find duplicate rules", "why is my context full", "streamline my configuration", "check for wasted tokens", or wants to analyze and fix their Claude Code configuration files.
version: 1.0.0
---

# Claude Setup Optimizer

Automatically analyze a Claude Code configuration, detect inefficiencies, and apply fixes with minimal user input.

## What This Skill Does

Scan all configuration files in `~/.claude/`, identify token waste and structural problems, present a clear report, ask 2-3 targeted questions, then apply the approved fixes.

The goal: maximum configuration signal, minimum token cost.

## Phase 1 -- Scan

Launch three `setup-analyzer` agents in parallel to scan all configuration areas simultaneously:

```
Agent 1: area = "global"   → scans ~/.claude/CLAUDE.md + project CLAUDE.md files
Agent 2: area = "rules"    → scans ~/.claude/rules/*.md
Agent 3: area = "memory"   → scans ~/.claude/projects/*/memory/ tree
```

If standalone skills exist, also launch:
```
Agent 4: area = "skills"   → scans ~/.claude/skills/*/SKILL.md
```

Collect all agent results and merge the findings arrays. Deduplicate any cross-cutting findings.

To run each agent, pass a message: `Scan the [area] area of Claude Code configuration at ~/.claude/ and return a JSON findings report.`

## Phase 2 -- Analyze

After collecting all findings, classify each by detection type. See `references/detection-rules.md` for detailed patterns for each type.

Quick classification guide:

| Finding Type | Severity | Common Signal |
|---|---|---|
| `builtin_duplication` | Critical | Memory file with tool/agent/skill/MCP catalog |
| `duplicate_rules` | High | Same instruction in 2+ files |
| `oversized_memory` | High | Memory file > 100 lines |
| `fragmented_scope` | Medium | 2+ global rule files with identical scope |
| `stale_reference` | Medium | MEMORY.md entry pointing to deleted file |
| `redundant_with_system` | Medium | Rule restating Claude Code defaults |
| `verbose_phrasing` | Low | 3-line rule expressible in 1 line |

Compute totals:
- `total_tokens_scanned`: sum of estimated_tokens across all files
- `total_tokens_recoverable`: sum of estimated_tokens_wasted across all findings
- `recovery_percent`: (recoverable / scanned) * 100

## Phase 3 -- Report

Present a structured report to the user. Format it clearly:

```
CLAUDE SETUP OPTIMIZER -- ANALYSIS REPORT
==========================================

Files scanned: N  |  Total tokens: X  |  Recoverable: Y (~Z%)

CRITICAL
--------
[finding description] -- FILE -- X tokens
[suggested fix]

HIGH
----
...

MEDIUM / LOW
------------
...

SUMMARY
-------
Applying all fixes would reduce your configuration from X to ~Y tokens (Z% reduction).
```

Do not apply any changes yet. Present the report first.

## Phase 4 -- Confirm

After presenting the report, ask the minimum number of questions needed based on what was found. Never ask more than 3 questions.

**Question logic (only ask if relevant):**

1. If `fragmented_scope` or `duplicate_rules` found across multiple files:
   > "Merge [file A] and [file B] into a single [CLAUDE.md / rules file]? All unique rules will be preserved, duplicates removed."

2. If `builtin_duplication` or `oversized_memory` found:
   > "Delete [list of files] that duplicate information already available via /context and ToolSearch? These account for ~X tokens per conversation."

3. Final confirmation (always):
   > "Apply all approved changes? A backup summary will be shown before anything is deleted."

If there is only one category of fix, skip to the final confirmation directly.

## Phase 5 -- Apply

For each approved fix, execute in this order:

### Merging files
1. Read all source files to be merged
2. Extract all unique rules/instructions
3. Deduplicate: if two rules express the same constraint, keep the more concise version
4. Write the merged output to the target file (typically `~/.claude/CLAUDE.md`)
5. Delete the now-redundant source files

### Deleting redundant memory files
1. Read MEMORY.md
2. Remove entries for files being deleted
3. Delete the memory files
4. Write the updated MEMORY.md

### Fixing stale references
1. Read MEMORY.md
2. Remove entries for files that do not exist
3. Write the updated MEMORY.md

### After all fixes
Display a before/after summary:

```
CHANGES APPLIED
===============
Before: N files, ~X tokens
After:  M files, ~Y tokens
Saved:  ~Z tokens per conversation

Files modified: [list]
Files deleted:  [list]
```

## Rules for This Skill

- Never delete or modify files without explicit user approval from Phase 4
- When merging rules, preserve all unique behavioral guidance -- never silently drop a rule
- When two rules conflict, surface the conflict to the user rather than choosing
- Show the before/after diff for any merged file before applying
- Do not touch project-level CLAUDE.md files unless the user explicitly includes them in scope
- If a fix would be destructive or irreversible, say so before applying

## Additional Resources

- **`references/detection-rules.md`** -- Detailed patterns, regex hints, and examples for each detection type
