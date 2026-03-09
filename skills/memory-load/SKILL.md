---
name: memory-load
description: "Load product context into the current session. Reads product facts, recent decisions, and sprint history. Use at session start or when asking 'what do you know about this project', 'load context', 'recall project', or 'show product memory'."
version: 1.2.0
---

# Memory Load

## Purpose
Inject relevant product context into the current Claude session. Loads product facts, recent decisions, sprint history, and established patterns. Eliminates the need to re-explain your project's architecture every session.

## Prerequisites
- `.supermemory/` directory initialized with at least product.md

## Workflow — Follow these steps IN ORDER

### Step 1: Detect Memory Directory (DO NOT SKIP)

Check if `.supermemory/config.json` exists in project root.

```
IF .supermemory/config.json does NOT exist:
  → Tell user: "No product memory found in this project.
    Say 'init product memory' to start tracking context."
  → STOP. Do not proceed.
```

Read config.json to get:
- `mode`: local / supermemory / hybrid
- `settings.maxContextTokens`: token budget (default 4000)
- `settings.sprintRetention`: how many sprints to load (default 5)
- `project`: project name

### Step 2: Calculate Token Budget

Total budget from config: `maxContextTokens` (default 4000)

Allocate:
```
product.md:        40% (~1600 tokens)
Recent sprints:    30% (~1200 tokens)
Relevant decisions: 20% (~800 tokens)
Patterns:          10% (~400 tokens)
```

Use rough estimate: 1 line ≈ 10 tokens.

### Step 3: Load Core Product Context (ALWAYS)

Read `.supermemory/product.md` in full.

```
IF product.md > 160 lines (exceeds 40% budget):
  → Keep these sections in full:
    - Identity (name, type, domain)
    - Tech Stack
    - Current Sprint
  → Truncate Architecture to first 3 bullets
  → Truncate Key Entities to first 3 bullets
  → Add note: "[Truncated — use 'memory-query' for full details]"
```

Store loaded content for presentation.

### Step 4: Load Sprint Context

Read `.supermemory/sprints/index.json`.

```
IF activeSprint is not null:
  → Read sprints/sprint-{activeSprint}.md in full
  → This is the current sprint — load completely
  → Note: "Active Sprint: [N]"

Load last N completed sprints (N = sprintRetention, default 5):
  → For each completed sprint (newest first):
    → Read only the "## Summary" section (not full file)
    → Stop when 30% token budget reached

IF no sprints exist:
  → Note: "No sprints tracked yet. Start with 'start sprint 1'."
```

### Step 5: Load Relevant Decisions

Determine what decisions to load:

```
IF current task context is available (user mentioned a file or topic):

  IF mode includes supermemory:
    → Note: "Searching for decisions related to [topic]..."
    → Mental model: semantic search for top 3 relevant decisions

  IF mode is "local":
    → Read decisions.md
    → Identify entries that mention keywords from current task
    → Take top 3 matches

ELSE (no specific task context):
  → Read decisions.md
  → Take the first 5 entries (most recent)
  → For each entry, extract only:
    - Title (from ## header)
    - Decision line
    - Date and Sprint
```

Stop when 20% token budget reached.

### Step 6: Load Patterns (if budget allows)

```
Calculate remaining token budget.

IF remaining > 40 tokens (~4 lines):
  → Read patterns.md
  → For each pattern, extract only:
    - Pattern name (from ## header)
    - Purpose (1 line)
  → Stop when budget exhausted

IF remaining < 40 tokens:
  → Skip patterns
  → Note: "Patterns available — use 'show patterns' to view."
```

### Step 7: Augment from Cloud (supermemory/hybrid modes)

```
IF mode is "supermemory" OR "hybrid":

  IF current task context exists:
    → Note: "Checking cloud memory for relevant context..."
    → Mental model: call profile API for project insights
    → Merge cloud insights with local context
    → Cloud fills gaps, does not override local

  IF mode is "hybrid" AND cloud is unreachable:
    → Note: "(Cloud unavailable — using local cache)"
    → Continue with local-only context
```

### Step 8: Present Context Summary

Format and present loaded context:

```markdown
## Product Context Loaded

**Project:** [name] — [one-line description from product.md]
**Stack:** [framework] / [language] / [database] / [ORM]
**Stage:** [MVP/Beta/Production]
**Mode:** [local / supermemory / hybrid]

### Current Sprint [N]: [Title]
> Status: [Active/Completed] | Goals: [X/Y completed]
[If active, show current goals and recent completions]

### Recent Decisions ([count] loaded)
1. **[Decision Title]** ([date]) — [one-line summary]
2. **[Decision Title]** ([date]) — [one-line summary]
3. ...

### Established Patterns ([count] loaded)
- **[Pattern Name]** — [purpose]
- ...

---
Context loaded ([X] tokens). Ask me anything about this project.
```

### Step 9: Handle Special Requests

If user asked for specific scope:

```
"load only decisions" → Skip to Step 5, load decisions only
"show recent sprints" → Skip to Step 4, load sprints only
"what patterns do we use" → Skip to Step 6, load patterns only
"full context" → Load everything, exceed budget if needed
```

## Common Gotchas

- **Empty memory:** If all files are empty/minimal, present what exists and suggest: "Memory is sparse. Use 'remember this' to add context."
- **Large files:** Always respect token budget. Truncate with notice rather than loading everything.
- **First session:** Context will be minimal. That's OK — it grows over time.
- **Cloud timeout:** Fall back gracefully to local without blocking.

## Error Handling

| Error | Level | Action |
|-------|-------|--------|
| No `.supermemory/` | INFO | Suggest running memory-init |
| Empty product.md | INFO | "Product memory is empty. Add context with 'remember this'." |
| Corrupted config.json | BLOCKING | "Config file corrupted. Re-run 'init product memory'." |
| No sprints | INFO | Skip sprint section, mention it's empty |
| Cloud unreachable | WARNING | Fall back to local, note in response |
| Token budget exceeded | INFO | Truncate and note "[Truncated]" |

## Auto-Load Behavior

If `settings.autoLoad` is true in config.json:
- Context can be loaded automatically when starting a session
- User can trigger with any phrase that matches the skill description
- Context persists in Claude's working memory for the session

## References
- Read `references/context-injection.md` for token budget details and truncation strategies
