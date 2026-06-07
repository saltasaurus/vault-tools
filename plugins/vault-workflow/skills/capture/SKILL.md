---
name: capture
description: Quick-capture a stray thought or tangent to the vault inbox. Use when the user says "remember this", "capture this", "investigate later", or surfaces an idea worth preserving but not pursuing now. Friction-minimum — no template, no triage, no follow-up suggestions.
---

# /capture

> **Vault root:** resolve `$VAULT` = the path after `Root:` in the `## Obsidian Vault` section of `~/.claude/CLAUDE.md` (currently `~/ObsidianVault/vault/`). All vault paths below are relative to `$VAULT`. If no such entry exists, fall back to `~/ObsidianVault/vault/`.

Save a stray thought to `$VAULT/000-Inbox/`. Do not pad. Do not classify. Just preserve.

## Steps

### 1. Pick a slug
Short kebab-case from the topic (3–6 words).

File path: `$VAULT/000-Inbox/<YYYY-MM-DD>-<slug>.md`.

If a file with that name already exists today, append `-2`, `-3`, etc.

### 2. Frontmatter
```yaml
---
tags: [inbox]
date_created: <YYYY-MM-DD>
source: <one-line context — what session or topic this came out of>
---
```

### 3. Body — two short sections only
```markdown
# <Title>

<1–3 sentences of the idea itself, in the user's voice as much as possible>

## Why I captured this

<1–2 sentences — what would make this worth pursuing later>
```

### 4. Report
One line: `Captured to <path>`. Stop. Do not suggest next steps. The whole point is no friction.

## Anti-patterns
- Don't try to flesh the idea out. That's what `/vault-workflow:inbox-review` is for.
- Don't add to a project's `Planning/` folder unless the user explicitly says so — the inbox is the right home for un-triaged thoughts.
- Don't tag with anything besides `inbox`. Triage adds tags later.
- Don't ask follow-up questions. If the idea is too vague to slug, ask once for a title and stop.
