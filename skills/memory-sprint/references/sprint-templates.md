# Sprint Templates

## Sprint File Template

File: `.supermemory/sprints/sprint-{N}.md`

```markdown
# Sprint [N]: [Title]

> Status: [Active | Completed]
> Start: [YYYY-MM-DD]
> End: [YYYY-MM-DD | "In Progress"]

## Goals
- [ ] [Goal 1 — specific, measurable]
- [ ] [Goal 2]
- [ ] [Goal 3]

## Completed
- [x] [Completed item with brief description] ([date])
- [x] [Another completed item]

## In Progress
- [ ] [Item currently being worked on]

## Decisions Made
- [Link to decision in decisions.md or brief summary]
- See: [YYYY-MM-DD] [Decision Title]

## Patterns Established
- [Link to pattern in patterns.md or brief summary]
- See: [Pattern Name]

## Blockers / Issues
- [Any blockers encountered]
- [How they were resolved or status]

## Notes
- [Relevant observations]
- [Technical debt identified]
- [Ideas for future sprints]

## Summary
[3-5 sentence summary of sprint outcomes. Written at sprint end.]
[What was the main achievement? What challenges were overcome?]
[What carries over to the next sprint?]
```

## Index File Template

File: `.supermemory/sprints/index.json`

```json
{
  "activeSprint": null,
  "sprints": []
}
```

After sprints are added:
```json
{
  "activeSprint": 5,
  "sprints": [
    {
      "number": 5,
      "status": "active",
      "startDate": "2026-03-01T00:00:00Z",
      "endDate": null,
      "title": "User Dashboard & Notifications"
    },
    {
      "number": 4,
      "status": "completed",
      "startDate": "2026-02-15T00:00:00Z",
      "endDate": "2026-02-28T00:00:00Z",
      "title": "Payment Integration"
    },
    {
      "number": 3,
      "status": "completed",
      "startDate": "2026-02-01T00:00:00Z",
      "endDate": "2026-02-14T00:00:00Z",
      "title": "Authentication System"
    }
  ]
}
```

## Sprint Start Checklist

When starting a new sprint:
1. Verify no active sprint (or close it first)
2. Ask for sprint title/focus
3. Ask for 3 sprint goals
4. Create sprint-{N}.md from template
5. Update index.json with new sprint
6. Optionally sync to Supermemory

## Sprint End Checklist

When ending a sprint:
1. Review Goals section — mark completed/incomplete
2. Ensure Completed section is up to date
3. Link any decisions made during sprint
4. Link any patterns established
5. Generate Summary section:
   - Main accomplishments
   - Challenges faced
   - Carryover items
6. Update index.json:
   - Set status to "completed"
   - Set endDate
   - Set activeSprint to null
7. Optionally sync summary to Supermemory

## Sprint Summary Generation

When generating the summary, consider:

**Accomplishments:**
- Count completed goals (X of Y)
- List major features/fixes shipped
- Note any unexpected wins

**Challenges:**
- Blockers encountered
- How they were resolved
- Time lost to issues

**Metrics (if available):**
- Lines of code changed
- Files modified
- PRs merged

**Carryover:**
- Incomplete goals
- Tech debt identified
- Ideas for next sprint

**Template:**
```markdown
## Summary
Sprint [N] achieved [X of Y] goals over [duration]. The main focus was
[sprint title], and we successfully [key accomplishment].

Key deliverables: [list 2-3 main items].

Challenges included [brief description], which [how resolved].

[X items] carry over to the next sprint: [list items].
```

## Sprint Duration Guidelines

| Sprint Type | Duration | Use Case |
|-------------|----------|----------|
| Standard | 2 weeks | Most projects |
| Short | 1 week | Rapid iteration, MVPs |
| Long | 3-4 weeks | Complex features, research |

## Sprint Numbering

- Sequential integers: 1, 2, 3, ...
- Gaps are allowed but noted: "Note: sprints 3-4 missing"
- No negative numbers or zero
- Maximum practical: ~100 (archive older sprints)
