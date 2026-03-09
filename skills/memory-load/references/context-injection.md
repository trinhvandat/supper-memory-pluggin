# Context Injection Guide

## Token Budget Strategy

Default budget: 4000 tokens (configurable via `maxContextTokens`)

### Allocation
| Source | Allocation | ~Tokens |
|--------|------------|---------|
| product.md | 40% | 1600 |
| Recent sprints | 30% | 1200 |
| Relevant decisions | 20% | 800 |
| Patterns | 10% | 400 |

### Token Estimation
- 1 word ≈ 1.3 tokens
- 100 lines ≈ 700-1000 tokens
- Typical product.md (50 lines) ≈ 400 tokens

## Loading Priority

### Always Load (product.md)
1. Identity section (name, type, domain)
2. Tech Stack section
3. Current Sprint section
4. Architecture section (if budget allows)
5. Key Entities (if budget allows)

**Truncation:** If product.md exceeds 40% budget, keep:
- Identity (always)
- Tech Stack (always)
- Current Sprint (always)
- First 3 architecture bullets
- "[Truncated — use memory-query for details]"

### Sprint Context
1. Active sprint file (full content if active)
2. Last N completed sprints (Summary section only)
   - N = settings.sprintRetention (default: 5)
   - Most recent first

**Truncation:** Load sprints until 30% budget reached, then stop.

### Relevant Decisions
**With task context:**
- Supermemory mode: semantic search top 3
- Local mode: keyword match from task description

**Without task context:**
- Load last 5 decisions from decisions.md

**Truncation:** Only load decision title + 1-line summary if full content exceeds budget.

### Patterns
Only loaded if remaining budget > 200 tokens.
Load most recently added patterns first.

## Context Presentation Format

```markdown
## Product Context Loaded

**Project:** [name] — [one-line description]
**Stack:** [framework] / [language] / [database]
**Current Sprint:** [N] — [focus]
**Mode:** [local / supermemory / hybrid]

### Recent Decisions ([count])
1. [Decision title] ([date])
2. [Decision title] ([date])
...

### Active Sprint [N]: [Title]
Goals: [X/Y completed]
- [Recent accomplishment]
...

### Patterns ([count] loaded)
- [Pattern name]: [one-line purpose]
...

---
Context loaded. Ask me anything about this project.
```

## Triggering Context Load

### Automatic (autoLoad: true)
Context is loaded when:
- User's first message mentions the project
- User asks about project context
- User starts working on a file in the project

### Manual
User says:
- "load product context"
- "what do you know about this project"
- "recall project context"

## Handling Missing Data

| Scenario | Response |
|----------|----------|
| No .supermemory/ folder | "No product memory found. Say 'init product memory' to start." |
| Empty product.md | "Product memory exists but is empty. Use 'remember this' to add context." |
| No active sprint | Load only completed sprint summaries |
| No decisions | Skip decisions section, mention it's empty |
| Cloud unreachable | Fall back to local, note in response |

## Performance Tips

1. **First session:** Files will be mostly empty. Load quickly, suggest capturing.
2. **Large files:** Use truncation, don't block on loading everything.
3. **Hybrid mode:** Load local first (fast), augment with cloud in background.
4. **Repeated loads:** Claude can refer to already-loaded context without reloading.
