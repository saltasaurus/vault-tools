---
name: concept
description: Freeze a concept just explained in chat into a proper note in 300-Research/Concepts/. Use when a definition, formula, or mental model came up that's worth preserving. Builds the vault's knowledge graph as a side effect of conversation.
---

# /concept

> **Vault root:** resolve `$VAULT` = the path after `Root:` in the `## Obsidian Vault` section of `~/.claude/CLAUDE.md` (currently `~/ObsidianVault/vault/`). All vault paths below are relative to `$VAULT`. If no such entry exists, fall back to `~/ObsidianVault/vault/`.

## When to invoke
- A concept was just defined or explained in this session (e.g. "what's the PPO clip objective", "explain mixed-precision training")
- The explanation is substantive — intuition + at least one equation OR a clear "where it appears" anchor
- The concept is not already a note in `$VAULT/300-Research/Concepts/` (grep first)

If the explanation was thin or the concept is already present, say so and stop. Better to skip than to write a stub.

## Steps

### 1. Pick the name
- Match the style of existing notes — check filenames in `$VAULT/300-Research/Concepts/` before deciding.
- File path: `$VAULT/300-Research/Concepts/<Concept-Name>.md`
- If the file exists: do NOT overwrite. Ask whether to skip, rename, or append a new section.

### 2. Base on the template
Read `$VAULT/_Templates/concept.md` first to match the current schema. Typical sections:
- Formal Definition
- Intuition
- Key Equations (use LaTeX: `$inline$` or `$$display$$`)
- Where It Appears
- Related Concepts (use `[[wikilinks]]`)

Only include sections with real content. An empty "Key Equations" heading is worse than no heading.

### 3. Wire backlinks
Before writing, grep `$VAULT/300-Research/Concepts/` for related concept names and link them with `[[Name]]`. A node with no neighbors is dead weight — spend the 30 seconds.

### 4. Frontmatter
```yaml
---
title: <Concept Name>
tags: [concept, <domain>]
date_created: <YYYY-MM-DD>
---
```
Domain tags match existing notes: `ml`, `rl`, `dpo`, `optimization`, `nlp`, `godot`, etc.

### 5. Report
One block: file path written, neighbors linked (list them), and a one-line summary. Stop.

## Anti-patterns
- Don't write stubs. If the explanation didn't include intuition + equation OR a concrete "where it appears", you don't have enough yet.
- Don't duplicate existing concepts. Grep before writing.
- Don't invent links to concept files that don't exist. `[[Foo]]` to a missing note is a broken link, not a TODO.
