# Search Strategies Guide

## Query Classification

### Decision Queries
**Patterns:**
- "why did we..." → search decisions.md
- "what was the reason for..."
- "why [technology/approach]..."

**Example:** "Why did we choose PostgreSQL over MongoDB?"

### Temporal Queries
**Patterns:**
- "when did we..." → search by date
- "what sprint did we..."
- "how long ago..."

**Example:** "When did we add the payment integration?"

### Pattern Queries
**Patterns:**
- "what pattern do we use for..."
- "how do we handle..."
- "what's our approach to..."

**Example:** "What pattern do we use for error handling?"

### Sprint Queries
**Patterns:**
- "show me sprint [N]"
- "what did we accomplish in..."
- "sprint [N] summary"

**Example:** "What did we accomplish in sprint 3?"

### Fact Queries
**Patterns:**
- "what do we use for..."
- "what's our [technology]..."
- "what database/framework/etc..."

**Example:** "What database do we use?"

## Search Routing

### Local Mode Search
```
1. Parse query for keywords
2. Determine target files:
   - Decision query → decisions.md
   - Pattern query → patterns.md
   - Sprint query → sprints/sprint-{N}.md
   - Fact query → product.md
   - General → all files
3. Read target files
4. Match keywords (case-insensitive)
5. Rank by:
   - Keyword frequency
   - Recency (newer = higher)
   - Section relevance
6. Return top 5 matches
```

### Supermemory Mode Search
```
1. Call client.search.documents({
     q: userQuery,
     containerTags: [projectTag]
   })
2. Process results:
   - Extract content, score, metadata
   - Filter by relevance threshold (score > 0.5)
3. Return top 5 results
```

### Hybrid Mode Search
```
1. Classify query type:
   - Exact/temporal → route to local (faster)
   - Semantic/why → route to supermemory (smarter)

2. IF local route:
   Execute local search

3. IF supermemory route:
   Execute cloud search
   Fall back to local if cloud fails

4. IF unclear:
   Execute both, merge and dedupe results
```

## Query Type Detection

```
Query contains:
  "exactly", "specific", "sprint N" → EXACT (local)
  "why", "reason", "because" → SEMANTIC (cloud)
  "when", "date", "how long" → TEMPORAL (local)
  "show me", "list" → EXACT (local)
  Default → SEMANTIC (cloud) if available, else local
```

## Result Formatting

### Standard Result Format
```markdown
### Results for "[query]"

**1. [Title/First line]** — [source file] ([date])
> [Relevant excerpt, 2-3 lines]
[Relevance: High/Medium/Low]

**2. [Title/First line]** — [source file] ([date])
> [Relevant excerpt]
[Relevance: High/Medium/Low]

...

---
Found [N] results. Want me to show more details on any of these?
```

### No Results Format
```markdown
No memories found matching "[query]".

This might be because:
- The decision hasn't been captured yet
- Different terminology was used when storing

**Suggestions:**
- Try rephrasing: "[alternative query]"
- Capture the missing context: "remember [topic]"
- Check available memories: "show recent decisions"
```

## Search Tips

1. **Be specific:** "PostgreSQL" finds more than "database"
2. **Use the right query type:** "Why X" for decisions, "How X" for patterns
3. **Include context:** "authentication in sprint 3" narrows results
4. **Try synonyms:** If "auth" fails, try "authentication" or "login"

## Performance Notes

- Local search: < 1 second for files under 1000 lines
- Cloud search: 1-3 seconds depending on network
- Hybrid: Local results shown first, cloud results merged in
- Cache frequently searched results in conversation context
