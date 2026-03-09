# super-memory-pluggin v1.2.0 — Specification

> Generated: 2026-03-09
> Phase: 0 - Expansion Complete

---

## Executive Summary

**Problem:** Context Window Amnesia — After many sprints, Claude Code forgets older decisions, requiring engineers to re-explain architecture every session.

**Solution:** A hybrid memory plugin with 5 skills that persist product context across sessions using local markdown storage and/or Supermemory cloud API.

---

## 1. Functional Requirements

### FR-1: memory-init
- Create `.supermemory/` directory structure
- Support three modes: local, supermemory, hybrid
- Validate API key when cloud mode selected
- Generate `product.md` and `config.json`
- Add appropriate entries to `.gitignore`

### FR-2: memory-capture
- Accept content with category: decision, pattern, sprint-note, fact
- Auto-detect content type from natural language
- Local mode: append to appropriate `.md` file
- Supermemory mode: `client.add()` with containerTags
- Hybrid mode: local-first + queue for cloud sync

### FR-3: memory-load
- Detect `.supermemory/` folder
- Always load `product.md`
- Load last N sprint summaries (configurable)
- Semantic search for task-relevant context (cloud mode)
- Respect token budget (default 4000)

### FR-4: memory-query
- Accept natural language questions
- Local mode: keyword search across .md files
- Supermemory mode: semantic vector search
- Hybrid mode: route based on query type

### FR-5: memory-sprint
- Start: create sprint file, set active sprint
- End: generate summary, archive sprint
- Summary: display current/specified sprint activity

---

## 2. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| Performance | Token usage < 10,000 per session |
| Performance | Each skill completes in < 5 min |
| Performance | SKILL.md < 500 lines |
| Quality | Success rate > 85% on test prompts |
| Security | No hardcoded secrets |
| Security | API keys in gitignored config.json |
| Compatibility | macOS + Linux |

---

## 3. Data Models

### 3.1 config.json
```json
{
  "version": "1.2.0",
  "mode": "hybrid | local | supermemory",
  "project": "project-slug",
  "supermemory": {
    "apiKey": "sm_xxx...",
    "containerTag": "project-slug"
  },
  "settings": {
    "autoLoad": true,
    "autoCapture": false,
    "maxContextTokens": 4000,
    "sprintRetention": 5
  }
}
```

### 3.2 product.md Structure
```markdown
# [Project Name] — Product Memory

## Identity
- Name, Type, Domain, Stage

## Tech Stack
- Framework, Language, Database, ORM, Auth, Hosting

## Architecture
- Key architectural decisions

## Key Entities
- Core domain models

## Current Sprint
- Sprint number and focus
```

### 3.3 decisions.md Format
```markdown
## [YYYY-MM-DD] [Title]
**Context:** Why needed
**Decision:** What was decided
**Alternatives Considered:** What else evaluated
**Consequences:** What this means
**Sprint:** N
**Tags:** comma-separated
---
```

### 3.4 Sprint Files
- `sprints/index.json`: Active sprint, sprint metadata
- `sprints/sprint-{N}.md`: Goals, completed items, decisions, summary

---

## 4. File Structure

```
super-memory-pluggin/
├── .claude-plugin/
│   └── plugin.json
├── manifest.json
├── README.md
├── CHANGELOG.md
├── LICENSE
├── skills/
│   ├── memory-init/
│   │   ├── SKILL.md
│   │   ├── references/
│   │   │   ├── local-mode-guide.md
│   │   │   └── supermemory-guide.md
│   │   ├── assets/
│   │   │   ├── product.md.template
│   │   │   └── config.json.template
│   │   └── evals/evals.json
│   ├── memory-capture/
│   │   ├── SKILL.md
│   │   ├── references/capture-patterns.md
│   │   └── evals/evals.json
│   ├── memory-load/
│   │   ├── SKILL.md
│   │   ├── references/context-injection.md
│   │   └── evals/evals.json
│   ├── memory-query/
│   │   ├── SKILL.md
│   │   ├── references/search-strategies.md
│   │   └── evals/evals.json
│   └── memory-sprint/
│       ├── SKILL.md
│       ├── references/sprint-templates.md
│       └── evals/evals.json
```

---

## 5. Supermemory API Integration

### SDK Methods
```typescript
import Supermemory from 'supermemory';

const client = new Supermemory({ apiKey: config.supermemory.apiKey });

// Add memory
await client.add({
  content: "Decision: Use PostgreSQL...",
  containerTags: [config.supermemory.containerTag]
});

// Search
const results = await client.search.documents({
  q: "why PostgreSQL",
  containerTags: [config.supermemory.containerTag]
});

// Profile
const profile = await client.profile({
  containerTag: config.supermemory.containerTag
});
```

### Error Handling
| Error | Action |
|-------|--------|
| AuthenticationError (401) | "API key invalid. Run memory-init to reconfigure." |
| RateLimitError (429) | Fall back to local, queue for retry |
| Network timeout | Save locally, sync when online |

---

## 6. Security

- API key in `.supermemory/config.json` (gitignored)
- No secrets in SKILL.md files
- containerTags isolate project data
- Sensitive content detection before upload
- All API calls via HTTPS

---

## 7. Implementation Priority

### Phase 1: Core Structure
- plugin.json, manifest.json, README.md, LICENSE, CHANGELOG.md

### Phase 2: memory-init
- SKILL.md + references + assets + evals

### Phase 3: memory-capture
- SKILL.md + references + evals

### Phase 4: memory-load
- SKILL.md + references + evals

### Phase 5: memory-query
- SKILL.md + references + evals

### Phase 6: memory-sprint
- SKILL.md + references + evals

---

## 8. Test Prompts (25 total)

### memory-init (5)
1. "setup memory for this project"
2. "init product memory with supermemory"
3. "I want to track this project's decisions"
4. "configure memory storage"
5. "start fresh memory for my-app"

### memory-capture (5)
1. "remember: we chose PostgreSQL for ACID compliance"
2. "save this decision to memory"
3. "capture: authentication uses Better Auth"
4. "remember this pattern for error handling"
5. "add to sprint notes: completed user dashboard"

### memory-load (5)
1. "what do you know about this project?"
2. "load product context"
3. "recall what we decided about authentication"
4. "show me the recent sprint summaries"
5. (auto-trigger test)

### memory-query (5)
1. "why did we choose PostgreSQL over MongoDB?"
2. "when did we add the payment integration?"
3. "what authentication approach did we decide on?"
4. "what patterns do we use for error handling?"
5. "show me decisions from sprint 3"

### memory-sprint (5)
1. "start sprint 5"
2. "end current sprint"
3. "show sprint summary"
4. "what did we accomplish in sprint 4?"
5. "create sprint retrospective"

---

## 9. Success Metrics

| Metric | Target |
|--------|--------|
| Success Rate | > 85% |
| Zero-intervention | > 60% |
| Token Usage | < 10,000 |
| Time per skill | < 5 min |
