# Capture Patterns Guide

## Content Categories

### 1. Decisions
Architectural and technical decisions with rationale.

**Trigger signals:**
- "decide", "decided", "chose", "choose", "picked", "selected"
- "because", "rationale", "reason"
- "instead of", "over", "vs"

**Format (ADR-style):**
```markdown
## [YYYY-MM-DD] [Short Title]
**Context:** [1-2 sentences on why this decision was needed]
**Decision:** [What was decided]
**Alternatives Considered:**
- [Option A] — [why rejected]
- [Option B] — [why rejected]
**Consequences:** [What this means going forward]
**Sprint:** [N]
**Tags:** [comma-separated]
---
```

**Example:**
```markdown
## 2026-03-09 Database Selection
**Context:** Need persistent storage for user data with complex queries.
**Decision:** Use PostgreSQL with Drizzle ORM.
**Alternatives Considered:**
- MongoDB — rejected: need ACID transactions
- MySQL — rejected: PostgreSQL has better JSON support
**Consequences:** Must manage database migrations, get Supabase or self-host.
**Sprint:** 2
**Tags:** database, infrastructure, postgres, drizzle
---
```

### 2. Patterns
Established code patterns and conventions.

**Trigger signals:**
- "pattern", "convention", "standard", "always use"
- "the way we", "how we", "approach for"

**Format:**
```markdown
## [Pattern Name]
**Purpose:** [What problem this solves]
**Location:** [File paths where used]
**Example:**
```typescript
// < 15 lines of code
```
**When to use:** [Conditions]
**When NOT to use:** [Anti-pattern cases]
---
```

### 3. Sprint Notes
Progress and accomplishments during a sprint.

**Trigger signals:**
- "sprint", "completed", "done", "shipped", "finished"
- "accomplished", "delivered", "released"

**Action:** Append to active sprint file under "## Completed" section.

### 4. Product Facts
Core information about the product.

**Trigger signals:**
- "stack", "using", "architecture", "tech"
- "product is", "app does", "system handles"

**Action:** Update relevant section in product.md.

## Auto-Detection Logic

```
IF content contains decision signals
  AND contains "because" or alternatives
  → Category: decision

ELSE IF content contains pattern signals
  AND contains code example or "how we"
  → Category: pattern

ELSE IF content contains sprint signals
  AND active sprint exists
  → Category: sprint-note

ELSE IF content contains product signals
  → Category: fact

ELSE
  → Ask user to clarify category
```

## Best Practices

1. **Be specific**: "Use PostgreSQL" is better than "use a database"
2. **Include rationale**: Always capture WHY, not just WHAT
3. **Tag consistently**: Use lowercase, singular tags (e.g., "database" not "Databases")
4. **Keep it concise**: One decision/pattern per capture
5. **Reference sprints**: Include sprint number for temporal context

## Content to Avoid

- Secrets, API keys, passwords
- Personal information (PII)
- Temporary debugging notes
- Meeting chatter without decisions
- Duplicate entries (check last 5 first)

## Size Guidelines

| Category | Max Length |
|----------|------------|
| Decision | 500 words |
| Pattern | 300 words + 15 lines code |
| Sprint note | 200 words |
| Product fact | 100 words |
