---
name: handoff
description: Persist durable session knowledge as markdown files in ~/Desktop/handoffs/ (indexed by QMD as the "ai-agents-handoffs" collection, read by future agents as long-term memory). Use whenever the user says "handoff", "save a handoff", "note this for future sessions", "instructions for other agents", or sends a bare /handoff. Also use to update an existing handoff by name or topic.
---

# Handoff

Handoffs are long-term memory for future agents in any session, not a status log. Run `mkdir -p ~/Desktop/handoffs` first.

## Reading the user's input

- The word `draft` anywhere in the request: show the proposed file name and full content, and write only after the user confirms. Strip `draft` before reading the rest.
- Quoted text: content to include verbatim.
- Unquoted text: directives that shape the handoff, not content. Examples: focus or topic, what to include or exclude, file name, task vs knowledge handoff. Apply them on top of the inference rules below.
- No input: infer everything from the session.

## 1. If the user names an existing handoff file or topic, or one already covers this topic → update

List `~/Desktop/handoffs/`, find the matching file (if qmd mcp or cli is available use it), read it. Never create a duplicate. Refresh the "as of" date.

Always show the diff, with or without `draft`:

1. Copy the original to `/tmp/handoff-<file-name>.bak`.
2. Write the full new version to `/tmp/handoff-<file-name>`.
3. Run `diff -u /tmp/handoff-<file-name>.bak /tmp/handoff-<file-name>` and show the output inside a ```diff fenced block, so removed and added lines render in color.
4. Without `draft`: move the new version over the original right away, and mention the backup path. If the user says "undo", restore the backup.
5. With `draft`: ask the user to confirm, edit, or skip before moving. On skip, delete both temp files.

The QMD index is refreshed manually, so after an update it still returns the previous version. Use that as a second fallback if the backup is gone, but always read the file on disk for current content.

## 2. Otherwise → infer from the session

Collect only what a future agent needs.

Include:
- Verified facts with evidence: file paths and line numbers, API shapes, cause-effect chains, conventions, command results
- Decisions and rationale, including rejected alternatives and why
- Caveats and traps found during investigation
- Unfinished work: open questions, who owes an answer, proposed next steps
- Explicit instructions for future agents ("do not X", "prefer Y")

Exclude (stale as soon as someone replies or pushes):
- CI, label, and review-count snapshots
- Message-drafting iterations and conversation ping-pong
- Claims that were refuted during the session

## 3. Write directly

Unless the user said `draft`, write new files right away (updates follow section 1). Then show the path and the full written content so the user can request corrections afterwards. Apply corrections by editing the file in place.

## Lifecycle

Handoffs are either task handoffs (goal + steps + validation, for work not
yet done) or knowledge handoffs (facts, decisions, conventions).

- Task handoffs must state their own completion condition, e.g. "when X is
  validated, delete this file". On completion, first salvage any durable
  knowledge (decisions, conventions, traps) into a knowledge handoff,
  then delete the task file. Never leave completed work orders behind:
  they describe a world that no longer exists and mislead future agents.
- Knowledge handoffs are never deleted on completion. Update them in
  place and refresh the as-of date.
- If you happen to create a task handoff (meaning its contents are only tasks or goals) point it out at the top, like e.g. '** This is totally a task handoff **', so the next agent will know it has to check or ask the user if he wants to check it, and remove it if the conditions were satisfied.
- If the handoff you are creating is only knowledge point it out clearly at the top: '** This is a knowledge handoff ** '

## File conventions

- Kebab-case name, prefixed with the Jira/bug/PR ID or topic when applicable, e.g. `OCPBUGS-80938-pr-17347-review.md`, `secrets-migration-lessons.md`
- H1 title with the topic, then a `Status:` line with `as of YYYY-MM-DD` so staleness is detectable
- Plain markdown with clear section headers, one topic per file, no raw logs or dumps
- Mark unverified assumptions as assumptions
