---
name: reflect
description: End-of-session reflection. Writes today's Devlog entry and, only when warranted, appends to learnings.md / backlog.md / decisions.md. Invoke manually at the end of a substantial session — skip for trivial Q&A.
---

# /reflect

> **Vault root:** resolve `$VAULT` = the path after `Root:` in the `## Obsidian Vault` section of `~/.claude/CLAUDE.md` (currently `~/ObsidianVault/vault/`). All vault paths below are relative to `$VAULT`. If no such entry exists, fall back to `~/ObsidianVault/vault/`. (`LEARNINGS` lives under `~/.claude/`, not the vault — leave it home-relative.)

Run when wrapping up a session that produced real work (file edits, design decisions, non-obvious findings). Skip entirely if the session was Q&A, exploration, or a single trivial edit.

## 1. Resolve paths from cwd

Use the project mapping in `~/.claude/CLAUDE.md` and the SessionStart hook's resolved context (you should already know the active project and domain from session start). Set:

- `DEVLOG` = `$VAULT/100-Projects/<project>/Devlog/<YYYY-MM-DD>.md`
- `LEARNINGS` = `~/.claude/skills/<domain>/learnings.md`
- `BACKLOG` = `$VAULT/100-Projects/<project>/Planning/backlog.md`
- `DECISIONS` = `$VAULT/100-Projects/<project>/Design/decisions.md`
- `TEMPLATE` = `$VAULT/_Templates/devlog.md`

If no project mapping exists for the current cwd, stop and tell the user — do not write to a guessed location.

## 2. Decide what to write — gate each artifact

For each artifact below, decide independently. Do NOT write unless the gate passes. Default is "do not write."

| Artifact / Action     | Trigger                                                                                  |
|-----------------------|------------------------------------------------------------------------------------------|
| Devlog                | Session edited code, ran builds, or produced a material design output.                   |
| Learnings             | Session surfaced a non-obvious finding that is project-bound (failure mode, workaround). |
| Backlog               | A tracked task in `backlog.md` was completed, blocked, or newly identified.              |
| Decisions             | An architectural decision was made and is worth recording for future sessions.           |
| Invoke `/vault-workflow:concept` | A concept was defined or explained — promote to `$VAULT/300-Research/Concepts/`.        |
| Invoke `/vault-workflow:promote` | A reusable pattern emerged that applies beyond this project → `$VAULT/200-Engineering/`.        |

Trivial sessions (answering a question, reading code, one-line typo fix) should produce zero writes — report "nothing reflection-worthy" and stop.

When this session's cwd was under `~/.claude`, the project resolves to `Meta` and the domain to `meta` — Devlogs land in `$VAULT/100-Projects/Meta/Devlog/`, learnings in `~/.claude/skills/meta/learnings.md`, cross-cutting patterns in `$VAULT/200-Engineering/Workflow/`.

## 3. Write

- **Devlog**: If `TEMPLATE` exists, base the entry on it. One file per date — if today's Devlog already exists, append a new section rather than overwriting.
- **Learnings**: Append a dated section: `## <YYYY-MM-DD> — <task>` with subheadings `What worked`, `What failed`, `Gotchas`, `Patterns to reuse`. Only include subheadings with real content.
- **Backlog / Decisions**: Append, never rewrite. Keep entries terse.

Never silently create new directories outside the resolved paths above.

## 4. Report

End with a single block listing each file touched and a one-line summary of what was added. If nothing was written, say "Nothing reflection-worthy this session" and stop. Do not pad.
