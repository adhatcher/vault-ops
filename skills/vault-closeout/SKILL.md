---
name: vault-closeout
description: When a stretch of work on a project or area in Aaron's Obsidian vault is finished, review it end to end. Fold finished and confirmed tasks into their milestone note and delete them, condense finished plans, confirm there is a current user manual or runbook, make configuration findable by title, capture decisions as ADRs, move history out of reference docs, and propose verification. Proposes first and writes only what the user approves. Use when work, a task, or a session is done, or when the user asks to clean up, close out, or wrap up a project or area.
argument-hint: "<project or area> [--since YYYY-MM-DD]"
---

# /vault-closeout

Close out a stretch of work so it leaves a usable manual, findable reference and recorded decisions, not just history.

Arguments: $ARGUMENTS

1. Read `${CLAUDE_PLUGIN_ROOT}/skills/vault-ops/SKILL.md` (hard rules, write flow, MCP gotchas).
2. Read the Vault Schema note in the vault: `01 Projects/Obsidian Knowledge System/Operations/Vault Schema.md`.
3. Follow `${CLAUDE_PLUGIN_ROOT}/skills/vault-ops/references/closeout.md` exactly.

All vault writes go through the Obsidian MCP. Archive before overwriting (confirmed tasks are the exception: they are summarized into the milestone note and trashed). Lint before writing. Read back after writing.
