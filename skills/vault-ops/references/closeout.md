# /vault-closeout

Run when a stretch of work on a project or area is finished. It makes sure the work left behind more than history: finished and confirmed tasks are folded into their milestone note and deleted, there is a usable user manual or runbook for what was built or changed, the configuration someone will look up later is findable by title, and the decisions made along the way are in ADRs.

Arguments: `<project or area> [--since YYYY-MM-DD]`. If no scope is given, ask which project or area the work was in. `--since` defaults to the `closed_out` date on the scope's `00 … Index`; with no date there, the whole scope is reviewed.

The test this procedure must pass: six months from now, someone asks "what alerts are configured?" or "why is it set up this way?" and finds the answer from the index in two clicks, without reading session history.

Read-only until Phase 4. Nothing is written without the user's approval of the proposal.

## Phase 0: Scope and sources

1. Identify the scope root (`01 Projects/<Name>` or `02 Areas/<Name>`) and its `00 … Index`.
2. Find the sources of truth outside the vault. Look in the index, the overview and the reference notes for a code repository path, a `docs/adr/` folder, or a config location. When a repository is the source of truth:
   - The vault notes are its manual. The repo wins on facts.
   - What the work changed is in the repo's history: `git -C <repo> log --since <date> --oneline origin/<default>` and the merged PRs. Use that, not only the vault, to decide what the manual must cover. Read the default branch with `git show origin/<default>:<path>`; never check out or modify the user's working tree. If you did not fetch, say how fresh the ref is (date of its last commit).
   - Repository ADRs (`docs/adr/`) and runbooks are linked, not copied: the index's `## Reference` section points at them, and they count as the scope's reference set. The scan's "no runbook" and "no ADR" gaps do not apply when the index links them.
   - When the repo has `docs/adr/`, a new ADR belongs in the repo, which is outside the vault. Propose it as a repo task (a branch and PR under that repo's own rules); do not write it into the vault. Stale repo docs are reported the same way. If the repo has no ADR folder, vault ADRs go in the scope's `Decisions/` folder and cite the repo files that implement them.
   - A vault note that copies a repo document (a spec, a design) drifts. Propose replacing the copy with a link and a short summary, or mark it `superseded`.
3. **Notes governed by other tooling.** Some notes have their own edit rules, for example a project's rulings note that only its architect role edits, with text tracked by a build tool so any edit blocks dependent tasks. Read a note's own "how this works" section before proposing an edit. For those notes, propose the change as a task for the owning role and record the drift in the index; do not edit them in a closeout.
4. **Concurrent edits.** The scan lists notes modified in the last 24 hours. Unless you modified them in this session, assume another session may be working there: name them, and mark every proposal row that touches them as waiting on the user.

## Phase 1: Scan

```bash
uv run --script ${CLAUDE_PLUGIN_ROOT}/skills/vault-ops/scripts/vault_lint.py closeout "<scope>" [--since YYYY-MM-DD]
```

It reports, for the scope: notes changed since the last closeout, finished tasks and records (delete candidates, whatever their size or date), other finished notes not yet condensed, the reference set with `verified` dates, ADRs, dated or incident headings inside reference docs, structural gaps (no runbook, no accepted ADR, no `## Reference` section in the index) and lint findings at warn and above. Add `--json` to process it.

The scan finds candidates; it does not judge them. Read the changed notes before concluding anything.

## Phase 2: Review

Work through the changed notes and answer each question below with evidence (note path, heading, repo file). Record what you would do; do not write yet.

### A. Finished work

- **Finished tasks are deleted, not condensed.** Every task the scan lists as a delete candidate (any size, changed or not, including ones condensed in an earlier closeout) gets the review gate in `task-close.md` Phase 1. Evidence may sit in a sibling task's records or the milestone note (one PASS often covers several tasks); cite where you found it. A task that passes is **confirmed** and becomes a Delete row, together with its records notes and any `_Archive` originals of them. A task that fails the gate stays, and the row says what is missing.
- Milestone, plan and handoff notes that are done and large are condense candidates. They are not deleted: the milestone note is where deleted tasks leave their summary.
- Tasks still `open` or `pending` whose work is merged, and duplicate task IDs: the scan does not catch these, so look for them in milestone notes and the repo history.
- Plans and roadmaps whose work is finished but whose `status` still says `draft` or `in-progress`: propose the status change, citing what shows it is done. Proof is a merged commit or PR on the default branch that implements it, plus a deploy record or the user's confirmation that it is live. Code that exists but may not be deployed is "implemented, not confirmed live"; say so and let the user decide.

### B. User manual or runbook

For each system, feature or procedure the work built or changed (from the changed notes, and from the repo history when there is a repo):

- Is there an `active` runbook that tells someone how to use, operate and recover it **as it is now**? Compare it against the changed notes and, when there is one, the repository.
- A `draft` runbook that covers it: list what stands between it and `active` (missing sections, unverified claims). Promotion to `active` is the user's call.
- Nothing covers it: propose a new runbook from `templates/runbook.md`, starting at `status: draft`.

### C. Current-state reference, findable by title

Configuration people look up later (alert rules and thresholds, schedules, ports, paths, contact points, retention, which secret lives where — never the secret itself) must sit in a note or a top-level section whose **title says what it is**. If it is buried inside a troubleshooting runbook, an incident write-up or a plan, propose moving it to a reference note or its own section, and leave a link behind.

The scan cannot see this. Read each reference doc in scope, draft or active, and list the configuration it states. Where the same thing (an alert list, a port map, a backup schedule) is stated in two notes, or in a note and the repo, compare them: counts, names, thresholds. A mismatch is the most important finding a closeout can make. Report the differences, and treat the source of truth (repo, then live system) as right.

### D. Decisions

Read the changed history, handoff, plan and runbook notes for decisions: "chose", "decided", "instead of", "dropped", "because", "rejected", "trade-off". For each one that still binds how the system works:

- Covered by an ADR already (vault or repository): make sure the notes link to it.
- Not covered: propose an ADR (`/vault-note-new adr`), or an amendment to an existing ADR when it narrows or extends one. One line per decision: what was chosen, over what, and why.
- A decision that only mattered during the work does not need an ADR; it belongs in the task's summary line in the milestone note's `Gate record` (`task-close.md`, "Closing by deletion"), since the task note itself is deleted.

### E. History out of reference docs

For each item the scan lists under "history inside reference docs" (and anything similar you see): incident timelines, "done on <date>" setup logs and dated open-item lists go to a dated `History/` note. The reference doc keeps the lasting lesson (a known failure and its fix) and a link to the history note.

### F. Overlap and supersession

When a newer note covers what an older reference doc covers, propose one of: point the older doc's section at the newer note, or mark the older doc `superseded` with `superseded_by`. Two docs must not both claim to be the list of the same thing.

Often the newer note is still a `draft` (the scan lists these under "reference docs not yet active") while the stale one is `active`, so the reference set points readers at the wrong doc. Propose both halves together: replace the stale section with a link right away (that is safe even before promotion), and list what the draft needs to become `active`, usually a verification (G).

### G. Verification

List reference docs whose `verified` is `never` or stale, including drafts you propose to promote; those need a check most. For each, propose a concrete read-only check: compare with the repository, query the live API, or read the config over SSH. Run checks only with the user's approval, and never change a system to make a doc true. Set `verified` only for what was actually checked, and say what was checked in the note's change log.

### H. Index

The scope's `00 … Index` should open with a `## Reference` section listing the reference set (active runbooks, reference notes, accepted ADRs) before the working-memory collections, and every note in scope should be indexed.

## Phase 3: Propose

Present one table, grouped by action, every row with its evidence:

| Action | Note | What and why |
|---|---|---|
| Delete | GL-86 (+ 2 records, 1 `_Archive` original) | confirmed: PR #35 PASS in records; summary line goes to M9 `_Milestone` Gate record |
| Condense | … | finished plan; 14 KB |
| Status | … | plan finished: merged in …; set `done` |
| Write runbook | … | nothing documents how to … |
| Move to reference | … | alert thresholds are buried under `## Alerting` in … |
| ADR | … | chose Grafana alerting over Alertmanager (source: …) |
| Move to History | … | `## Incident 2026-11-01` |
| Replace section with link | … | `## Alerting` lists the old rule set; the current list is … |
| Supersede | … | covered by … since … |
| Verify | … | never verified; check against `grafana/alerts/rules.py` |
| Index | … | add `## Reference` section |

Lint findings: include only those on notes changed in this closeout or on notes you propose to edit. The scan counts the rest separately; mention the count and point at `/vault-lint`, but do not widen the closeout to fix them.

Then ask which rows to apply. Rows that touch notes flagged in Phase 0 as concurrently edited are listed but marked as waiting on the user.

## Phase 4: Apply (approved rows only)

- Deleting confirmed tasks: follow `task-close.md` "Closing by deletion". Approving the Delete rows is the user's confirmation for those deletions; list the exact notes in each row so the approval covers exactly them.
- Condensing milestones, plans and handoffs: follow `task-close.md` Phases 2 to 5.
- New notes: follow `note-new.md`; new runbooks and ADRs start at `draft` and `proposed`.
- Edits and moves: follow `mcp-write-flow.md`, archive first, prefer `vault_patch` on a heading over rewriting a note. When content moves, the destination is written and read back before the source section is removed.
- Each edited reference doc gets `updated` bumped and a `## Change log` line.

## Phase 5: Record

1. Set `closed_out: <today>` on the scope's `00 … Index` with `vault_patch` (frontmatter target). The next closeout starts from there.
2. Re-run the scan and lint the scope; written notes must have no `error` findings.

## Report

- What was deleted (to the trash), condensed, written, moved, superseded and verified (paths), and which milestone notes received the summaries of deleted tasks.
- Which proposals the user declined or left for later, and the remaining gaps from the scan.
- What could not be verified, and why.
- Notes skipped because another session was editing them.
