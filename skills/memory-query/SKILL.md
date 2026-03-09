---
name: memory-query
description: "Search product memory with natural language questions. Finds decisions, patterns, and sprint history. Use when asking 'why did we choose X', 'when did we decide Y', 'what patterns do we use', 'show me decisions from sprint N', or 'what was the reason for'."
version: 1.2.0
---

# Memory Query

## Purpose
Search product memory using natural language questions. Find past decisions, patterns, and sprint history without reading through all files manually. Answers questions like "why did we choose X" or "when did we decide Y".

## Prerequisites
- `.supermemory/` directory initialized
- Some content captured (decisions, patterns, facts)

## Workflow — Follow these steps IN ORDER

### Step 1: Validate Setup (DO NOT SKIP)

Check if `.supermemory/config.json` exists.

```
IF .supermemory/config.json does NOT exist:
  → Tell user: "No product memory found.
    Say 'init product memory' to start tracking."
  → STOP.
```

Read config.json to get mode.

### Step 2: Parse Query Intent

Classify the user's question into a query type:

```
DECISION QUERY — search decisions.md:
  - "why did we..."
  - "what was the reason for..."
  - "why [technology/approach]..."
  - "what did we decide about..."
  Example: "Why did we choose PostgreSQL over MongoDB?"

TEMPORAL QUERY — search by date/sprint:
  - "when did we..."
  - "what sprint did we..."
  - "how long ago..."
  Example: "When did we add the payment integration?"

PATTERN QUERY — search patterns.md:
  - "what pattern do we use for..."
  - "how do we handle..."
  - "what's our approach to..."
  Example: "What pattern do we use for error handling?"

SPRINT QUERY — search specific sprint file:
  - "show me sprint [N]"
  - "what did we accomplish in sprint..."
  - "sprint [N] summary"
  Example: "What did we accomplish in sprint 3?"

FACT QUERY — search product.md:
  - "what do we use for..."
  - "what's our [technology]..."
  - "what database/framework/etc..."
  Example: "What database do we use?"

GENERAL QUERY — search all files:
  - Any question that doesn't fit above
  - "tell me about...", "find...", "search for..."
```

### Step 3: Determine Search Target

Based on query type from Step 2:

```
DECISION QUERY → Primary: decisions.md
TEMPORAL QUERY → Primary: sprints/*.md + decisions.md (dates)
PATTERN QUERY → Primary: patterns.md
SPRINT QUERY → Primary: sprints/sprint-{N}.md
FACT QUERY → Primary: product.md
GENERAL QUERY → All: product.md, decisions.md, patterns.md, sprints/
```

### Step 4: Execute Search

**For LOCAL mode:**
```
1. Read the target file(s) from Step 3
2. Extract keywords from user's query
3. Search file contents for keyword matches
4. For each match, note:
   - The entry/section containing the match
   - Location (file, line/section)
   - Date if available
5. Rank by:
   - Keyword frequency (more matches = higher)
   - Recency (newer entries = higher)
   - Section relevance (title match > body match)
6. Take top 5 results
```

**For SUPERMEMORY mode:**
```
1. Note: "Searching cloud memory..."
2. Mental model: semantic search via client.search.documents({
     q: userQuery,
     containerTags: [projectTag]
   })
3. Process results:
   - Filter by relevance score > 0.5
   - Extract content and metadata
4. Take top 5 results
```

**For HYBRID mode:**
```
1. Classify query type:
   - Exact phrase / sprint number → LOCAL search (faster)
   - Semantic "why" / "reason" → CLOUD search (smarter)
   - Unclear → Execute BOTH, merge results

2. Execute appropriate search(es)

3. IF both searches run:
   - Merge results
   - Deduplicate by content similarity
   - Re-rank by combined relevance

4. IF cloud fails:
   - Fall back to local
   - Note: "(Cloud unavailable — local results only)"
```

### Step 5: Format Results

**If results found:**
```markdown
### Results for "[user's query]"

**1. [Title or first line]**
Source: [file name] | [Date if available] | Sprint [N if available]
> [Relevant excerpt, 2-3 lines]
> [Highlight the part that answers the question]

**2. [Title or first line]**
Source: [file name] | [Date]
> [Relevant excerpt]

**3. ...**

---
Found [N] results.
- "show more about result 1" → expand details
- "search for [different terms]" → try another query
```

**If no results found:**
```markdown
### No results for "[user's query]"

This might be because:
- The topic hasn't been captured yet
- Different terminology was used when storing

**Try:**
- Rephrase: "[suggest alternative wording]"
- Broader search: "[suggest broader query]"
- Capture it now: "remember: [topic]"

**Available memories:**
- [X] decisions captured
- [Y] patterns captured
- [Z] sprint notes
```

### Step 6: Offer Follow-up Actions

After presenting results:

```
What would you like to do?
- "show full details on [result N]"
- "search for [related topic]"
- "remember: [new related fact]"
- "update this decision" (if result is outdated)
```

## Query Examples

| User asks | Query type | Searches |
|-----------|------------|----------|
| "why PostgreSQL" | DECISION | decisions.md |
| "when did we add auth" | TEMPORAL | decisions.md dates, sprints |
| "error handling pattern" | PATTERN | patterns.md |
| "sprint 3 summary" | SPRINT | sprints/sprint-3.md |
| "what ORM" | FACT | product.md |
| "tell me about caching" | GENERAL | all files |

## Common Gotchas

- **No results for valid query:** Try synonyms. "auth" vs "authentication" vs "login"
- **Too many results:** Ask user to narrow down: "Authentication for API or frontend?"
- **Sprint doesn't exist:** List available sprints: "Sprints 1-5 available."
- **Empty memory:** All files are empty. Suggest using memory-capture first.

## Error Handling

| Error | Level | Action |
|-------|-------|--------|
| No `.supermemory/` | BLOCKING | Suggest memory-init |
| Empty target file | INFO | "No [decisions/patterns] captured yet." |
| Sprint not found | INFO | "Sprint [N] not found. Available: [list]" |
| Cloud search timeout | WARNING | Fall back to local |
| Ambiguous query | INFO | Ask for clarification |

## Search Tips (Tell User if Stuck)

1. **Be specific:** "PostgreSQL" finds more than "database"
2. **Use query type:** "Why X" for decisions, "How X" for patterns
3. **Include context:** "authentication in sprint 3" narrows results
4. **Try synonyms:** "auth" vs "authentication" vs "login"

## References
- Read `references/search-strategies.md` for detailed search algorithms and query routing
