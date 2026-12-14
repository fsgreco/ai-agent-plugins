---
name: scrum
description: Log daily standup entries to ~/Desktop/scrum/. Supports inference mode (suggests an entry based on conversation context), direct logging, and listing today's entries.
when_to_use: Use whenever the user says "log this", "scrum", "note for standup", "daily log", "what did I do today", "add that to my standup notes", "log what I just did", or wants to record or review work done for standup. Also trigger on bare /scrum with no arguments to infer an entry from conversation context.
allowed-tools:
  - Bash(echo * >> ~/Desktop/scrum/*)
---

# Scrum Daily Log

Today's log file is `~/Desktop/scrum/<today's date in YYYY-MM-DD>.md`.

## 1. If the user says "list" → read only

Read today's log file. If it doesn't exist or is empty, say "No entries for today." Done. This mode never creates or modifies files.

## Before logging an entry

Ensure the scrum directory and today's file exist by running:

```bash
mkdir -p ~/Desktop/scrum && touch ~/Desktop/scrum/$(date +%Y-%m-%d).md
```

## Reading the user's input

- The word `draft` anywhere in the request: propose the entry and append only after the user confirms, edits, or skips. Strip `draft` before reading the rest.
- Quoted text: the entry itself, logged verbatim.
- Unquoted text: directives that shape the inferred entry (focus, artifact to mention, wording), not the entry itself.
- No input: infer the entry from the conversation.

## 2. If the user provides quoted text → direct log

Append `- <text>` to today's log file. Show the entry added. Done.

## 3. Otherwise → infer from context

1. Look at the current conversation context and apply any directives.
2. Write a one-line summary of the work done, under 100 characters, focusing on what was done and which artifact (PR, file, ticket).
3. Read today's log file. If an entry already covers the same work, edit that line in place to reflect the new progress instead of appending a near-duplicate, and say so.
4. Otherwise, unless the user said `draft`, append `- <summary>` to today's log file right away and show the entry added. The user may request corrections afterwards: edit that line in place.

## Example entries

```
- reviewed PR #16555, suggested null safety fix in isConditionFailing
- migrated cluster-settings cypress test to playwright
- triaged CI failures on PR #16420, all unrelated
```
