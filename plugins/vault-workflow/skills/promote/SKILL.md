---
name: promote
description: Extract reusable patterns from a devlog and write them as proper reference notes in 200-Engineering/. Use after a session produces a gotcha, idiom, or pattern worth finding again later. Bridges project-specific devlogs to cross-project knowledge.
---

# /promote

> **Vault root:** resolve `$VAULT` = the path after `Root:` in the `## Obsidian Vault` section of `~/.claude/CLAUDE.md` (currently `~/ObsidianVault/vault/`). All vault paths below are relative to `$VAULT`. If no such entry exists, fall back to `~/ObsidianVault/vault/`.

Turn a one-off discovery into a searchable, reusable note.

## When to invoke
- A devlog (just written or older) contains a pattern, gotcha, or workaround that will be useful again
- The insight is not project-bound — it applies to future Godot / Python / ML / automation work generally
- The insight is non-obvious — would not be re-derived in 30 seconds by reading docs

Trivial mechanics belong in the devlog. Promote what you'd actually want to grep for later.

## Steps

### 1. Identify candidates
Read the source devlog. List candidate patterns — one line each — and show them to the user before writing. Common shapes:

- "When X, do Y because Z" (idiom)
- "Avoid X — it causes Y" (gotcha)
- "Pattern: <name> — used when <situation>" (reusable structure)

If the user says "skip" for any, drop it. Don't promote what isn't worth finding again.

### 2. Pick the home for each
Subfolders under `$VAULT/200-Engineering/`:
- `Godot/` — GDScript idioms, scene patterns, Godot-specific gotchas
- `Python/` — Python / PyTorch / general scripting patterns
- `SystemDesign/` — architecture patterns, language-independent decisions
- `Workflow/` — Claude Code config, hook patterns, skill design, vault automation

If no subfolder fits, propose creating a new one rather than dumping into the wrong category.

### 3. Write each pattern
Filename: `<Pattern-Name>.md` (Hyphenated-Case, matching neighbors).

Frontmatter:
```yaml
---
title: <Pattern Name>
tags: [pattern, <area>]
date_created: <YYYY-MM-DD>
source: "[[<source-devlog-name>]]"
---
```

Body — four sections, terse:

```markdown
# <Pattern Name>

## What
<1–2 sentences — what the pattern is>

## When to use
<bulleted list of trigger situations>

## How
<concrete code or steps; include a snippet if applicable>

## Why
<the underlying reason — what makes this work / what would break without it>
```

### 4. Wire backlinks
End the file with `## Source` linking back: `Extracted from [[<devlog-name>]] on <YYYY-MM-DD>.`

### 5. Report
List each pattern file written with target folder. Stop.

## Anti-patterns
- Don't promote everything. Most devlog content is project-specific or already obvious. Three good patterns > ten thin ones.
- Don't duplicate existing patterns. Grep `$VAULT/200-Engineering/<area>/` for the topic before writing.
- Don't write tutorials. Patterns are reference, not pedagogy.
- Don't promote project-bound insights (e.g. "the EnemySpawner script in ShadowAndSteel needs X"). Those stay in the project's devlog or Design folder.
