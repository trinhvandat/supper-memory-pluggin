---
name: memory-sprint
description: "Manage sprint lifecycle: start, end, and summarize sprints. Tracks goals, decisions, and accomplishments per sprint. Use when saying 'start sprint N', 'end sprint', 'close sprint', 'sprint summary', 'what did we accomplish', or 'sprint retrospective'."
version: 1.2.0
---

# Memory Sprint

## Purpose
Manage sprint lifecycle — start new sprints, end current sprints, and generate summaries. Tracks goals, accomplishments, and decisions per sprint, making it easy to see progress over time.

## Prerequisites
- `.supermemory/` directory initialized
- sprints/index.json exists

## Workflow — Follow these steps IN ORDER

### Step 1: Validate Setup (DO NOT SKIP)

Check if `.supermemory/config.json` exists.

```
IF .supermemory/config.json does NOT exist:
  → Tell user: "Product memory not initialized.
    Say 'init product memory' to set it up first."
  → STOP.
```

Read `.supermemory/sprints/index.json` to get:
- `activeSprint`: current active sprint number (or null)
- `sprints`: array of sprint metadata

### Step 2: Detect Action

Parse user's message to determine the action:

```
"start sprint [N]" OR "begin sprint" OR "new sprint"
  → ACTION: START
  → Extract sprint number if provided

"end sprint" OR "close sprint" OR "finish sprint" OR "complete sprint"
  → ACTION: END

"sprint summary" OR "show sprint" OR "what did we accomplish"
OR "sprint [N] summary" OR "sprint retrospective"
  → ACTION: SUMMARY
  → Extract sprint number if provided

IF ambiguous:
  → Ask: "What would you like to do?
    A) Start a new sprint
    B) End the current sprint
    C) See a sprint summary"
  → Wait for response.
```

---

## ACTION: START

### Start Step 1: Check for Active Sprint

```
IF activeSprint is not null:
  → Tell user: "Sprint [N] is currently active.
    Would you like to:
    A) End Sprint [N] first, then start new one
    B) Keep Sprint [N] active (cancel)"

  IF user chooses A:
    → Execute END action first
    → Then continue with START

  IF user chooses B:
    → STOP.
```

### Start Step 2: Determine Sprint Number

```
IF user specified a number (e.g., "start sprint 5"):
  → Use that number
  → Check if sprint-{N}.md already exists:
    IF exists → "Sprint [N] already exists. Use next number: [N+1]?"

ELSE (no number specified):
  → Find highest sprint number in index.json
  → New sprint = highest + 1
  → IF no sprints exist → Start with 1
  → Confirm: "Starting Sprint [N]. Correct?"
```

### Start Step 3: Gather Sprint Info

Ask user:
```
"What's the focus of Sprint [N]?"
(e.g., "User Dashboard & Notifications", "Payment Integration")
```

Then ask:
```
"List 3 goals for this sprint (or say 'skip' to add later):"
```

### Start Step 4: Create Sprint File

Read `references/sprint-templates.md` for template.

Create `.supermemory/sprints/sprint-{N}.md`:

```markdown
# Sprint [N]: [Title from user]

> Status: Active
> Start: [TODAY's DATE ISO format]
> End: In Progress

## Goals
- [ ] [Goal 1 from user]
- [ ] [Goal 2 from user]
- [ ] [Goal 3 from user]

## Completed
(Items will be added as work progresses)

## In Progress

## Decisions Made
(Link to decisions.md entries made during this sprint)

## Patterns Established
(Link to patterns.md entries created during this sprint)

## Notes

## Summary
(Generated when sprint ends)
```

### Start Step 5: Update Index

Update `.supermemory/sprints/index.json`:

```json
{
  "activeSprint": [N],
  "sprints": [
    {
      "number": [N],
      "status": "active",
      "startDate": "[TODAY ISO]",
      "endDate": null,
      "title": "[Title from user]"
    },
    ...existing sprints
  ]
}
```

### Start Step 6: Confirm

```
✓ Sprint [N] started: "[Title]"

Goals:
- [ ] [Goal 1]
- [ ] [Goal 2]
- [ ] [Goal 3]

Track progress:
- "remember: completed [task]" → adds to Completed
- "add sprint note: [note]" → adds to Notes
- "end sprint" → close and generate summary
```

---

## ACTION: END

### End Step 1: Check Active Sprint

```
IF activeSprint is null:
  → Tell user: "No active sprint to end.
    Recent sprints: [list from index.json]
    Start a new one with 'start sprint [N]'."
  → STOP.
```

Get active sprint number N.

### End Step 2: Read Sprint File

Read `.supermemory/sprints/sprint-{N}.md`.

Gather:
- Goals (count completed vs total)
- Completed items
- Decisions made (cross-reference decisions.md by sprint tag)
- Patterns established (cross-reference patterns.md)

### End Step 3: Generate Summary

Create a 3-5 sentence summary:

```markdown
## Summary
Sprint [N] achieved [X of Y] goals over [duration from start to today].
The main focus was [title], and we successfully [key accomplishment from Completed].

Key deliverables: [list 2-3 main items from Completed].

[If blockers existed]: We overcame [blocker] by [resolution].
[If items incomplete]: [Z] goals carry over to the next sprint: [list].
```

### End Step 4: Checkpoint

**CHECKPOINT:** Present summary to user:

```
Sprint [N] Summary Preview:

[Generated summary]

Goals: [X/Y] completed
Duration: [start date] to [today]

Does this look right? Any changes before I save?
(yes/edit/add more)
```

Wait for confirmation.

### End Step 5: Update Sprint File

Update `.supermemory/sprints/sprint-{N}.md`:
- Change Status to "Completed"
- Set End date to today
- Add the Summary section

### End Step 6: Update Index

Update `.supermemory/sprints/index.json`:
- Set `activeSprint` to `null`
- Update sprint entry: `status: "completed"`, `endDate: [today]`

### End Step 7: Confirm

```
✓ Sprint [N] completed and archived.

Summary saved to sprints/sprint-[N].md

What's next?
- "start sprint [N+1]" → begin new sprint
- "show sprint [N] summary" → view full details
- "what did we accomplish in sprint [N]" → detailed review
```

---

## ACTION: SUMMARY

### Summary Step 1: Determine Which Sprint

```
IF user specified sprint number (e.g., "sprint 3 summary"):
  → Use that number
  → Check if sprint-{N}.md exists
  → IF not exists: "Sprint [N] not found. Available: [list]"

ELSE IF "current sprint" or no number:
  → IF activeSprint exists: use activeSprint
  → ELSE: use most recent completed sprint

ELSE IF "last sprint" or "previous sprint":
  → Use second-most-recent sprint from index.json
```

### Summary Step 2: Read Sprint File

Read `.supermemory/sprints/sprint-{N}.md`.

### Summary Step 3: Present Summary

```markdown
## Sprint [N]: [Title]

**Status:** [Active/Completed]
**Duration:** [start date] to [end date or "ongoing"]
**Goals:** [X/Y] completed

### Goals
- [x] [Completed goal]
- [x] [Completed goal]
- [ ] [Incomplete goal]

### Key Accomplishments
- [Item from Completed section]
- [Item from Completed section]

### Decisions Made
- [Decision title] ([date])

### Summary
[Summary section content, or "In progress" if active]

---
- "show full sprint file" → see all details
- "end sprint" → close if active
- "show sprint [N-1]" → see previous sprint
```

---

## Common Gotchas

- **Starting when sprint active:** Always check and offer to close first
- **Sprint number gaps:** Allowed but noted: "Note: sprints 3-4 are missing"
- **Long-running sprint:** If sprint > 30 days old when loading context, suggest: "Sprint [N] has been active for [X] days. Consider closing it."
- **No goals provided:** Create empty Goals section, remind user to add later
- **"End and start":** User says "end sprint and start new one" — chain both actions

## Error Handling

| Error | Level | Action |
|-------|-------|--------|
| No `.supermemory/` | BLOCKING | Suggest memory-init |
| No active sprint (end) | INFO | List recent sprints |
| Sprint file not found | WARNING | "Sprint [N] not found. Available: [list]" |
| Sprint number exists (start) | BLOCKING | Suggest next number |
| No sprints exist (summary) | INFO | "No sprints tracked. Start with 'start sprint 1'." |

## References
- Read `references/sprint-templates.md` for sprint file templates and summary generation guidelines
