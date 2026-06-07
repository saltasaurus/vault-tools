---
name: inbox-review
description: Triage the 000-Inbox/ folder. Walk through each captured note and decide whether to promote, route, or discard. Run periodically (weekly-ish) to keep the inbox from becoming a graveyard.
---

# /inbox-review

> **Vault root:** resolve `$VAULT` = the path after `Root:` in the `## Obsidian Vault` section of `~/.claude/CLAUDE.md` (currently `~/ObsidianVault/vault/`). All vault paths below are relative to `$VAULT`. If no such entry exists, fall back to `~/ObsidianVault/vault/`.

Process accumulated `$VAULT/000-Inbox/` captures so the inbox stays a queue, not storage.

## Steps

### 1. List inbox
Read every `.md` file in `$VAULT/000-Inbox/`. Show the user each note's title and a one-line snippet (first non-frontmatter line). If the inbox is empty, say so and stop.

### 2. For each note, decide a disposition

Options:

| Disposition         | What to do                                                                                              |
|---------------------|---------------------------------------------------------------------------------------------------------|
| **Concept**         | Invoke `/vault-workflow:concept` to write it to `$VAULT/300-Research/Concepts/`, then delete the inbox note. |
| **Pattern**         | Invoke `/vault-workflow:promote` (or write directly to `$VAULT/200-Engineering/<area>/`), then delete.  |
| **Task**            | Append to the relevant project's `$VAULT/100-Projects/<project>/Planning/backlog.md`, then delete.      |
| **Paper**           | Move to `$VAULT/300-Research/Papers/` with `status/unread` tag.                                          |
| **Keep**            | Not ready to triage. Leave it.                                                                          |
| **Discard**         | No longer relevant. Delete.                                                                             |

Ask the user per-note by default. If the user says "go fast" or "use your judgment", batch-decide and report.

### 3. Delete after disposition
Once a note has been moved, promoted, or discarded, remove it from `$VAULT/000-Inbox/`. The inbox should net to fewer items after a review session.

### 4. Report
End with a summary: N notes triaged, broken down by disposition (`2 → Concept, 1 → Task, 3 → Discard, 1 → Keep`).

## Anti-patterns
- Don't leave notes in the inbox by default. The inbox is a triage queue, not storage.
- Don't promote shallow captures. If a note is too thin to flesh out into a real concept or pattern, discard it — it didn't survive triage.
- Don't promote captures to projects they don't belong to. Match the tag/topic to an existing project; if none fits, the right disposition is probably "Discard" or "Keep".
