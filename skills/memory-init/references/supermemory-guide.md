# Supermemory Integration Guide

## Overview

Supermemory provides semantic search, auto fact extraction, and cloud sync for product memory.

## Getting Started

1. Create account at [supermemory.ai](https://supermemory.ai)
2. Generate API key from dashboard
3. API key format: `sm_xxxxxxxxxx`

## SDK Installation (Reference Only)

The plugin uses the Supermemory TypeScript SDK internally:

```typescript
import Supermemory from 'supermemory';

const client = new Supermemory({
  apiKey: 'sm_xxx...',
  timeout: 15000,
  maxRetries: 2
});
```

## Core Methods

### Adding Memory
```typescript
await client.add({
  content: "Decision: Use PostgreSQL for ACID compliance",
  containerTags: ["my-project"]  // Isolates data per project
});
```

### Searching Memory
```typescript
const results = await client.search.documents({
  q: "why PostgreSQL",
  containerTags: ["my-project"]
});
// Returns: { results: [{ content, score, metadata }] }
```

### Getting Profile
```typescript
const profile = await client.profile({
  containerTag: "my-project"
});
// Returns: { static: {...}, dynamic: {...} }
```

## containerTags Strategy

All API calls use `containerTags` to isolate project data:
- Set to project name from config.json
- Different projects never share data
- Safe for multiple projects on same account

## Error Handling

| Error | HTTP | Action |
|-------|------|--------|
| AuthenticationError | 401 | Invalid API key, reconfigure |
| RateLimitError | 429 | Wait and retry, or use local fallback |
| NotFoundError | 404 | Memory not found |
| BadRequestError | 400 | Invalid request format |
| InternalServerError | 5xx | Service unavailable, use local |

## Hybrid Mode Specifics

In hybrid mode:
1. Write to local first (fast, reliable)
2. Queue for cloud sync in `cache/pending.json`
3. Sync to cloud when online
4. Merge results from both sources on search

### Conflict Resolution
- Cloud timestamp wins
- Local version preserved in `cache/conflicts/`
- User notified of conflicts

### Pending Queue
```json
{
  "queue": [
    {
      "id": "pending-001",
      "type": "decision",
      "content": "...",
      "tags": ["database"],
      "createdAt": "2026-03-09T10:00:00Z",
      "retryCount": 0
    }
  ]
}
```

## Advantages Over Local

- **Semantic search**: Find related content even with different wording
- **Auto extraction**: Supermemory extracts facts automatically
- **Cloud sync**: Access from any device
- **Temporal handling**: Tracks how decisions evolve

## API Limits

Check supermemory.ai for current limits:
- Free tier: Limited API calls/month
- Paid tiers: Higher limits, priority support

## Security

- API key stored in gitignored config.json
- All API calls use HTTPS
- Data isolated by containerTags
- No plaintext secrets in SKILL.md files
