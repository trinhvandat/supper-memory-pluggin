---
name: memory-capture
description: "Save decisions, patterns, facts, and sprint notes to product memory. Captures context for future sessions. Use whenever saying 'remember this', 'capture this decision', 'save to memory', 'add to sprint notes', or 'remember this pattern'."
version: 2.0.0
---

# Memory Capture

## Purpose
Save important context to product memory so Claude remembers it in future sessions. Captures architectural decisions, code patterns, product facts, and sprint notes. Takes < 1 minute per capture.

## Prerequisites
- `.supermemory/` directory initialized (run `memory-init` first)

## Workflow — Follow these steps IN ORDER

### Step 1: Validate Setup (DO NOT SKIP)

Check if `.supermemory/config.json` exists.

```
IF .supermemory/config.json does NOT exist:
  → STOP. Tell user: "Product memory not initialized.
    Say 'init product memory' to set it up first."
  → Do NOT proceed.
```

Read config.json to get:
- `mode`: local / supermemory / hybrid
- `project`: project name for containerTag
- `supermemory.apiKey`: if cloud mode

### Step 2: Extract Content to Save

Parse the user's message to identify what they want to save.

**Look for explicit content:**
- "remember: [content]" → save everything after "remember:"
- "capture: [content]" → save everything after "capture:"
- "save this decision: [content]" → save as decision

**Look for implicit content:**
- If user just said "remember this" after discussing something, extract the key points from the recent conversation context.

```
IF no clear content can be identified:
  → Ask: "What specifically should I remember? Please describe the decision, pattern, or fact."
  → Wait for response before proceeding.
```

### Step 3: Detect Content Category

Classify the content into one of 4 categories:

```
Parse content for category signals:

**Explicit Capture Triggers:**
remember, capture, save, note, record, log this, store this, keep track, don't forget, jot down

**Decision Signals:**
decide, decided, chose, choose, selected, picked, went with, opted for, settling on, concluded, determined
+ reasoning ("because", "since", "over", "instead of")

**Pattern Signals:**
pattern, convention, standard, always use, best practice, the way we do, our approach, boilerplate, template

**Sprint Signals:**
completed, done, shipped, finished, delivered, released, launched, merged, deployed, wrapped up

**Fact Signals:**
we use, built with, powered by, our setup, configured with, our stack, our architecture

IF contains decision signals AND reasoning:
   → Category: DECISION

ELSE IF contains pattern signals:
   → Category: PATTERN

ELSE IF contains sprint signals AND active sprint exists in sprints/index.json:
   → Category: SPRINT-NOTE

ELSE IF contains fact signals:
   → Category: FACT

ELSE:
   → Ask user: "What type of memory is this?
     A) Decision — we chose X because Y
     B) Pattern — we always do X this way
     C) Sprint note — we completed X in this sprint
     D) Product fact — our product uses X"
   → Wait for response.
```

### Step 3a: False Positive Prevention

Before capturing, verify the signal is intentional:

```
1. Signal keyword must be:
   - At sentence start, OR
   - After a colon separator (e.g., "remember: X"), OR
   - Part of a clear command phrase

2. Skip capture if keyword appears inside:
   - Code blocks (``` or single backticks)
   - Quoted text ("..." or '...')
   - File paths or URLs

3. Reject incidental mentions:
   - "I forget the exact number" → NOT a capture trigger
   - "Don't forget: use tabs" → IS a capture trigger
   - "The function remembers state" → NOT a capture trigger
   - "Remember this pattern: X" → IS a capture trigger
```

### Step 4: Format Content

Read `references/capture-patterns.md` for detailed format guidance.

**For DECISION:**
```markdown
## [TODAY'S DATE] [Short Title extracted from content]
**Context:** [Why this decision was needed — extract or ask]
**Decision:** [What was decided]
**Alternatives Considered:** [If mentioned, otherwise omit]
**Consequences:** [What this means — extract or ask]
**Sprint:** [Active sprint number from index.json, or "N/A"]
**Tags:** [Extract relevant keywords, lowercase, comma-separated]
---
```

**For PATTERN:**
```markdown
## [Pattern Name]
**Purpose:** [What this pattern solves]
**Location:** [File paths if mentioned]
**Example:**
```[language]
[Code example if provided, < 15 lines]
```
**When to use:** [Conditions]
---
```

**For SPRINT-NOTE:**
```markdown
- [x] [Brief description of what was completed] ([TODAY'S DATE])
```

**For FACT:**
Update the relevant section in product.md (Tech Stack, Architecture, etc.)

### Step 5: Check for Duplicates

Before saving, check last 5 entries in the target file.

```
Read last 5 entries from target file.
Compare semantically with new content.

IF very similar entry exists (same decision/pattern):
  → Ask: "This seems similar to an existing entry:
    '[first 50 chars of existing entry]...'
    Save anyway? (yes/no)"
  → IF no → STOP, do not save.
```

### Step 6: Save to Local Storage

```
IF mode is "local" OR "hybrid":

  For DECISION:
    → Read .supermemory/decisions.md
    → PREPEND new entry after the header (newest first)
    → Write back to decisions.md

  For PATTERN:
    → Read .supermemory/patterns.md
    → APPEND new entry
    → Write back to patterns.md

  For SPRINT-NOTE:
    → Read sprints/index.json to get activeSprint number
    → IF no active sprint:
        Tell user: "No active sprint. Start one with 'start sprint N'."
        STOP.
    → Read .supermemory/sprints/sprint-{N}.md
    → Add entry under "## Completed" section
    → Write back

  For FACT:
    → Read .supermemory/product.md
    → Identify the relevant section to update
    → Merge new info (don't overwrite, add to existing)
    → Write back
```

### Step 7: Save to Cloud (supermemory/hybrid modes)

```
IF mode is "supermemory" OR "hybrid":

  Prepare API call:
    content = formatted entry from Step 4
    containerTags = [config.project]

  For mental model (Claude doesn't actually call APIs, but instructs user):
    → Note: "This will sync to Supermemory cloud for semantic search."

  IF mode is "hybrid":
    → Also add to .supermemory/cache/pending.json for tracking:
      {
        "id": "pending-[timestamp]",
        "type": "[category]",
        "content": "[content]",
        "tags": [extracted tags],
        "createdAt": "[ISO datetime]",
        "retryCount": 0
      }
```

### Step 8: Confirm Save

Tell user what was saved:

```
✓ Saved [CATEGORY] to [LOCATION]:
"[First 80 characters of content]..."

[IF hybrid mode]: Queued for cloud sync.
[IF sprint-note]: Added to Sprint [N].

What's next?
- "remember: [another item]" → save more
- "load product context" → see all memories
- "show recent decisions" → list recent saves
```

## Common Gotchas

- **Secrets in content:** If content appears to contain API keys, passwords, or tokens (regex patterns like `sk_`, `password=`, etc.), warn: "This content appears to contain a secret. Remove it before saving to memory."
- **Very long content:** If content > 500 words, ask: "This is quite long. Should I summarize it, or save the full content?"
- **No active sprint for sprint-note:** Prompt user to start a sprint first.
- **Duplicate detection:** Always check recent entries to avoid exact duplicates.

## Error Handling

| Error | Level | Action |
|-------|-------|--------|
| No `.supermemory/` | BLOCKING | "Run 'init product memory' first." |
| File too large (>500 lines) | INFO | "decisions.md is getting large. Consider archiving older entries." |
| No active sprint | WARNING | "No active sprint. Start one with 'start sprint N'." |
| Cloud sync fails | WARNING | Save locally, queue for retry (hybrid) |
| Empty content | BLOCKING | "What should I remember? Please specify." |

## References
- Read `references/capture-patterns.md` for detailed format guidance per category
