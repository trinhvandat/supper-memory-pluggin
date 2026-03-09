# Local Mode Guide

## Overview

Local mode stores all product memory in markdown files within the `.supermemory/` directory. No external services required.

## Directory Structure

```
.supermemory/
├── config.json          # Configuration (mode, settings)
├── product.md           # Core product facts
├── decisions.md         # Architectural decisions log
├── patterns.md          # Established code patterns
└── sprints/
    ├── index.json       # Sprint metadata
    └── sprint-{N}.md    # Individual sprint files
```

## File Formats

### config.json (Local Mode)
```json
{
  "version": "1.2.0",
  "mode": "local",
  "project": "my-project",
  "supermemory": null,
  "settings": {
    "autoLoad": true,
    "autoCapture": false,
    "maxContextTokens": 4000,
    "sprintRetention": 5
  }
}
```

### product.md
Contains core product facts that never expire:
- Identity (name, type, domain, stage)
- Tech stack (framework, database, ORM, etc.)
- Architecture (key decisions, structure)
- Key entities (domain models)
- Current sprint focus

### decisions.md
Append-only log of architectural decisions:
```markdown
## [YYYY-MM-DD] Decision Title
**Context:** Why this decision was needed
**Decision:** What was decided
**Alternatives Considered:** What else was evaluated
**Consequences:** Impact of this decision
**Sprint:** N
**Tags:** relevant, tags, here
---
```

### patterns.md
Established code patterns and conventions:
```markdown
## Pattern Name
**Purpose:** What problem this solves
**Location:** Where it's used
**Example:**
```typescript
// Code example < 15 lines
```
**When to use:** Conditions for applying
**When NOT to use:** Anti-pattern guidance
---
```

### sprints/index.json
```json
{
  "activeSprint": 5,
  "sprints": [
    {
      "number": 5,
      "status": "active",
      "startDate": "2026-03-01T00:00:00Z",
      "endDate": null,
      "title": "Sprint Title"
    }
  ]
}
```

## Search Strategy

Local mode uses keyword-based search:
1. Parse the query for key terms
2. Search across all .md files
3. Rank by keyword frequency and recency
4. Return top 5 matches with source references

## Advantages

- **Free**: No API costs
- **Private**: Data never leaves your machine
- **Offline**: Works without internet
- **Simple**: Just markdown files
- **Git-friendly**: Can commit to version control (except config.json)

## Limitations

- **No semantic search**: Only keyword matching
- **No auto-extraction**: Must manually capture facts
- **No cloud sync**: Data is local only
- **File size growth**: Large files may slow context loading

## Best Practices

1. Keep product.md under 100 lines
2. Archive old decisions when decisions.md exceeds 500 lines
3. Use clear tags for better keyword search
4. Commit markdown files to git for team sharing
5. Add config.json to .gitignore
