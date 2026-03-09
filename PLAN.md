# PLAN.md — super-memory-pluggin v1.2.0

> Created: 2026-03-09
> Status: PENDING APPROVAL
> Blueprint Compliance: Checked ✓

---

## 1. Objective

### What
Build a Claude Code plugin that solves the "Context Window Amnesia" problem for long-running engineering projects.

### Why
- Engineers work on products across many sprints (1, 2, 3... 10+)
- In early sprints, Claude Code works efficiently (fresh context)
- After many sprints, Claude "forgets" older decisions, architecture, patterns
- This causes: repeated explanations, inconsistent decisions, loss of institutional knowledge

### Solution
A hybrid memory system that:
1. **Local mode** - Markdown-based, offline, private, free
2. **Supermemory mode** - Semantic search, cloud sync, auto fact extraction
3. **Smart features** - Auto-detect best mode, migration tools, local cache + cloud sync

---

## 2. Blueprint Compliance Check

| Requirement | Status |
|-------------|--------|
| plugin.json in .claude-plugin/ | Will create |
| manifest.json at root | Will create |
| README.md | Will create |
| CHANGELOG.md | Will create |
| LICENSE | Will create |
| skills/ directory structure | Will create |
| Each SKILL.md < 500 lines | Will ensure |
| Each reference < 300 lines | Will ensure |
| evals/evals.json per skill | Will create |

---

## 3. Target User & Domain

### Domain
- **Primary:** Developer Productivity / AI-Assisted Engineering
- **Sub-domain:** Long-term Project Context Management
- **Technology:** Claude Code, Supermemory API, Local Markdown Storage

### Target User Persona

```yaml
persona_primary:
  name: "Product Engineer"
  role: Full-stack developer working on SaaS products
  experience: Mid-to-senior (3-8 years)
  tools: Claude Code, VS Code, GitHub
  pain: "After sprint 10, Claude forgets everything from sprint 1-5. I have to re-explain architecture every session."
  goal: "Claude should remember product context as well as I do, even after 20 sprints."
  willingness_to_pay: $29-49 one-time or $9/month
```

---

## 4. Scope

### Files to CREATE

```
super-memory-pluggin/
├── .claude-plugin/
│   └── plugin.json                    # Plugin metadata
├── manifest.json                      # Skills registry
├── README.md                          # User documentation
├── CHANGELOG.md                       # Version history
├── LICENSE                            # Source Available license
├── skills/
│   ├── memory-init/
│   │   ├── SKILL.md                   # Initialize product memory
│   │   ├── references/
│   │   │   ├── local-mode-guide.md    # Local storage setup
│   │   │   └── supermemory-guide.md   # Supermemory API setup
│   │   ├── assets/
│   │   │   ├── product.md.template    # Product memory template
│   │   │   └── config.json.template   # Config file template
│   │   └── evals/
│   │       └── evals.json             # Test cases
│   │
│   ├── memory-capture/
│   │   ├── SKILL.md                   # Save context to memory
│   │   ├── references/
│   │   │   └── capture-patterns.md    # What/how to capture
│   │   └── evals/
│   │       └── evals.json
│   │
│   ├── memory-load/
│   │   ├── SKILL.md                   # Auto-inject context on session start
│   │   ├── references/
│   │   │   └── context-injection.md   # How to inject context
│   │   └── evals/
│   │       └── evals.json
│   │
│   ├── memory-query/
│   │   ├── SKILL.md                   # Search product history
│   │   ├── references/
│   │   │   └── search-strategies.md   # Local vs semantic search
│   │   └── evals/
│   │       └── evals.json
│   │
│   └── memory-sprint/
│       ├── SKILL.md                   # Sprint lifecycle management
│       ├── references/
│       │   └── sprint-templates.md    # Sprint summary templates
│       └── evals/
│           └── evals.json
```

### Files to MODIFY
- `CLAUDE.md` - Already exists, may need minor updates

### Files NOT to touch
- `.omc/` directory - Plugin state, not part of plugin
- `.claude/` directory - Local settings

---

## 5. Skill Design

### 5.1 memory-init

| Aspect | Details |
|--------|---------|
| Purpose | Initialize product memory for a new project |
| Trigger phrases | "init product memory", "setup memory", "start tracking this project" |
| Input | Project name, storage mode (local/supermemory/hybrid) |
| Output | `.supermemory/` folder with config and initial files |
| Time saved | 30 min → 2 min |

**Workflow:**
1. Ask: Local mode, Supermemory mode, or Hybrid?
2. If Supermemory: Ask for API key, validate
3. Create `.supermemory/` directory structure
4. Create initial `product.md` with project facts
5. Create `config.json` with mode settings
6. Verify setup

### 5.2 memory-capture

| Aspect | Details |
|--------|---------|
| Purpose | Save important context to memory |
| Trigger phrases | "remember this", "save to memory", "capture this decision" |
| Input | Content to save, category (decision/pattern/sprint/fact) |
| Output | Content saved to appropriate location |
| Time saved | Manual note-taking → instant |

**Workflow:**
1. Detect content type (decision, pattern, fact, sprint note)
2. If local mode: Append to appropriate .md file
3. If supermemory mode: `client.add()` with tags
4. If hybrid: Both local cache + cloud sync
5. Confirm save with summary

### 5.3 memory-load

| Aspect | Details |
|--------|---------|
| Purpose | Auto-inject relevant context on session start |
| Trigger phrases | "load product context", "what do you know about this project" |
| Input | Current task/file (optional) |
| Output | Relevant context injected into conversation |
| Time saved | Re-explaining → instant recall |

**Workflow:**
1. Detect `.supermemory/` folder
2. Load `product.md` (always)
3. Load recent sprint summaries (last 3)
4. If supermemory mode: Semantic search for relevant context
5. If current task provided: Filter for relevant decisions
6. Present context summary to user

### 5.4 memory-query

| Aspect | Details |
|--------|---------|
| Purpose | Search product history |
| Trigger phrases | "why did we...", "when did we decide...", "what was the reason for..." |
| Input | Natural language question |
| Output | Relevant memories with context |
| Time saved | Searching git history → instant answer |

**Workflow:**
1. Parse question intent
2. If local mode: Keyword search across .md files
3. If supermemory mode: `client.search.memories()` with semantic search
4. Rank and format results
5. Present with source references

### 5.5 memory-sprint

| Aspect | Details |
|--------|---------|
| Purpose | Sprint lifecycle management |
| Trigger phrases | "start sprint X", "end sprint", "sprint summary" |
| Input | Sprint action (start/end/summary) |
| Output | Sprint boundary marked, summary generated |
| Time saved | Manual tracking → automated |

**Workflow:**
1. Detect action (start/end/summary)
2. If start: Create sprint file, set active sprint
3. If end: Generate summary from session, archive sprint
4. If summary: Show current sprint activity
5. Update sprint index

---

## 6. Storage Architecture

### 6.1 Local Mode Structure

```
.supermemory/
├── config.json              # Mode, API keys, settings
├── product.md               # Core product facts (never expires)
├── decisions.md             # Architectural decisions log
├── patterns.md              # Established code patterns
├── sprints/
│   ├── index.json           # Sprint metadata
│   ├── sprint-1.md          # Sprint 1 summary
│   ├── sprint-2.md          # Sprint 2 summary
│   └── ...
└── cache/
    ├── last-sync.json       # Last supermemory sync time
    └── pending.json         # Offline captures to sync
```

### 6.2 Config Schema

```json
{
  "version": "1.2.0",
  "mode": "hybrid",
  "project": "my-saas-app",
  "supermemory": {
    "apiKey": "sm_xxx...",
    "projectId": "uuid"
  },
  "settings": {
    "autoLoad": true,
    "autoCapture": false,
    "maxContextTokens": 4000,
    "sprintRetention": 5
  }
}
```

### 6.3 Supermemory Integration

```typescript
// SDK usage
import { Supermemory } from "supermemory";

const client = new Supermemory({
  apiKey: config.supermemory.apiKey
});

// Save memory
await client.add({
  content: "Decision: Use PostgreSQL for ACID compliance",
  tags: ["decision", "database", "sprint-3"],
  project: config.project
});

// Search memories
const results = await client.search.memories({
  query: "why PostgreSQL",
  project: config.project,
  limit: 5
});

// Get profile
const profile = await client.profile({
  project: config.project
});
```

---

## 7. Smart Features (v1.2.0)

### 7.1 Auto-Detect Best Mode

```
Query Type          → Best Mode
────────────────────────────────
Exact phrase search → Local (faster)
Semantic question   → Supermemory (smarter)
Recent sprint       → Local (faster)
Cross-sprint search → Supermemory (smarter)
Offline             → Local (only option)
```

### 7.2 Migration Tool

```
local → supermemory:
  1. Read all .md files in .supermemory/
  2. Parse into structured memories
  3. Upload via client.add() with tags
  4. Verify upload count
  5. Keep local as backup

supermemory → local:
  1. Export via client.search.memories() (all)
  2. Write to .md files by category
  3. Update config.json mode
```

### 7.3 Hybrid Sync

```
On memory-capture:
  1. Save to local immediately (fast)
  2. Queue for supermemory sync
  3. Background sync when online

On memory-load:
  1. Read local cache first (fast)
  2. Fetch supermemory updates in background
  3. Merge and present

On conflict:
  - Supermemory timestamp wins
  - Local preserved in .supermemory/conflicts/
```

---

## 8. Testing Plan

### 8.1 Test Prompts (per skill)

**memory-init:**
1. "setup memory for this project"
2. "init product memory with supermemory"
3. "I want to track this project's decisions"
4. "configure memory storage"
5. "start fresh memory for my-app"

**memory-capture:**
1. "remember: we chose PostgreSQL for ACID compliance"
2. "save this decision to memory"
3. "capture: authentication uses Better Auth with session strategy"
4. "remember this pattern for error handling"
5. "add to sprint notes: completed user dashboard"

**memory-load:**
1. "what do you know about this project?"
2. "load product context"
3. "recall what we decided about authentication"
4. "show me the recent sprint summaries"
5. (auto-trigger on session start)

**memory-query:**
1. "why did we choose PostgreSQL over MongoDB?"
2. "when did we add the payment integration?"
3. "what authentication approach did we decide on?"
4. "what patterns do we use for error handling?"
5. "show me decisions from sprint 3"

**memory-sprint:**
1. "start sprint 5"
2. "end current sprint"
3. "show sprint summary"
4. "what did we accomplish in sprint 4?"
5. "create sprint retrospective"

### 8.2 Edge Cases to Test

- [ ] Project without .supermemory/ folder
- [ ] Invalid/expired Supermemory API key
- [ ] Offline mode with pending sync
- [ ] Very large product.md (>1000 lines)
- [ ] Multiple projects in same directory
- [ ] Git worktree setup
- [ ] Monorepo with multiple products

---

## 9. Implementation Checklist

### Phase 1: Core Structure
- [ ] Create plugin.json
- [ ] Create manifest.json
- [ ] Create README.md
- [ ] Create LICENSE
- [ ] Create CHANGELOG.md

### Phase 2: memory-init skill
- [ ] Create SKILL.md
- [ ] Create references/local-mode-guide.md
- [ ] Create references/supermemory-guide.md
- [ ] Create assets/product.md.template
- [ ] Create assets/config.json.template
- [ ] Create evals/evals.json

### Phase 3: memory-capture skill
- [ ] Create SKILL.md
- [ ] Create references/capture-patterns.md
- [ ] Create evals/evals.json

### Phase 4: memory-load skill
- [ ] Create SKILL.md
- [ ] Create references/context-injection.md
- [ ] Create evals/evals.json

### Phase 5: memory-query skill
- [ ] Create SKILL.md
- [ ] Create references/search-strategies.md
- [ ] Create evals/evals.json

### Phase 6: memory-sprint skill
- [ ] Create SKILL.md
- [ ] Create references/sprint-templates.md
- [ ] Create evals/evals.json

### Phase 7: Quality Assurance
- [ ] All SKILL.md < 500 lines
- [ ] All references < 300 lines
- [ ] Run all test prompts
- [ ] Test on 2 real projects
- [ ] Security checklist pass

---

## 10. Success Metrics

| Metric | Target |
|--------|--------|
| Success Rate | > 85% on test prompts |
| Zero-intervention Rate | > 60% |
| Token Usage | < 10,000 per session |
| Time-to-complete | < 5 min per skill |
| User Satisfaction | > 4.0/5 |

---

## 11. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Supermemory API changes | High | Abstract behind interface, version lock |
| Large memory files slow Claude | Medium | Pagination, summary layers |
| User loses API key | Medium | Local cache preserves data |
| Context injection too large | Medium | Token budget, smart filtering |

---

## 12. Open Questions

1. **Supermemory pricing** - Need to verify free tier limits
2. **Team sharing** - Should we support shared memories across team members?
3. **Auto-capture** - Should Claude auto-save decisions without explicit trigger?

---

## APPROVAL REQUEST

This plan covers:
- 5 skills with full SKILL.md, references, and evals
- Hybrid architecture (local + Supermemory + smart features)
- Complete testing plan with 25+ test prompts
- Blueprint-compliant structure

**Ready to proceed with implementation?**

- [X] Approved - Start implementation (Original plan completed)
- [ ] Needs changes - See comments below

---

# UPDATE PLAN: Add Auto-Capture Configuration to memory-init

> Date: 2026-03-09
> Plugin: super-memory-pluggin v1.0.0 → v2.0.0
> Type: [X] Feature Add
> Status: PENDING USER APPROVAL

---

## 1. Current State Summary (Audit)

**Skills Inventory:**
| Skill | Version | Lines | Status | Notes |
|-------|---------|-------|--------|-------|
| memory-init | 1.3.0 | 350 | ✅ Active | Core initialization skill |
| memory-capture | 2.0.0 | ~400 | ✅ Active | Recently updated with expanded triggers |
| memory-load | 1.x | ? | ✅ Active | Context loading |
| memory-query | 1.x | ? | ✅ Active | Natural language search |
| memory-sprint | 1.x | ? | ✅ Active | Sprint management |

**Dependency Map:**
- memory-init → foundational (all other skills depend on it)
- memory-capture → depends on memory-init (needs config.json)
- memory-load → depends on memory-init (reads .supermemory/)
- memory-query → depends on memory-init (reads .supermemory/)
- memory-sprint → depends on memory-init (reads/writes sprints/)

**Health Check:**
- ✅ SKILL.md files follow standards
- ✅ manifest.json matches skills
- ✅ CHANGELOG.md up to date (v2.0.0 entry for memory-capture)
- ✅ References exist in proper locations

**Issues Detected:**
- None critical
- memory-init SKILL.md is 350 lines (within acceptable range < 500)

---

## 2. What Changes and Why

### Need:
Add auto-capture configuration during memory initialization to support the new auto-capture feature (part of v2.0.0 release). This allows users to configure automatic memory capture of significant tool actions (Edit, Write, Bash commands) during the init flow.

### Proposed Solution:
1. Update version to 2.0.0 (coordinated with memory-capture v2.0.0)
2. Add Step 7a (after creating product.md) to configure auto-capture settings
3. Add Step 8a to create events/ directory structure when auto-capture is enabled
4. Add Step 8b to create preferences.json file
5. Update Step 10 verification output to include new files
6. Update next steps message to mention auto-capture configuration

---

## 3. Impact Analysis

### Files MODIFIED:
| File | What Changes | Risk | Backward Compatible? |
|------|-------------|------|---------------------|
| skills/memory-init/SKILL.md | Add Steps 7a, 8a, 8b; update Steps 10, frontmatter | Low | ✅ Yes (additive only) |

### Files CREATED:
None (templates already exist in assets/)

### Files NOT TOUCHED (and why):
| File | Reason |
|------|--------|
| skills/memory-capture/* | Already updated to v2.0.0 |
| skills/memory-load/* | Unrelated to init changes |
| skills/memory-query/* | Unrelated to init changes |
| skills/memory-sprint/* | Unrelated to init changes |
| manifest.json | Skill descriptions unchanged (may need timestamp update) |
| assets/config.json.template | Already has autoCapture fields |
| references/* | No new reference content needed |

### Skills AFFECTED by this change:
| Skill | How Affected | Action Needed |
|-------|-------------|---------------|
| memory-init | Direct change | Update + test |
| memory-capture | Indirectly benefits (reads autoCapture config) | Regression test |
| All others | No impact | None |

---

## 4. Backward Compatibility

### Will existing users be affected?
- [X] No — purely additive change

**Why backward compatible:**
- New steps are optional (user can choose "No" to auto-capture)
- Default behavior (autoCapture.enabled = false) matches current behavior
- Existing config.json files without autoCapture fields will work (skills check for presence)
- No changes to file structure for users who skip auto-capture
- Old SKILL.md workflow still works if user skips new steps

**Migration steps for existing users:**
None required. Users who already ran memory-init can:
- Manually add autoCapture settings to config.json if desired
- Or re-run memory-init (Step 1 check prevents overwrite/data loss)

---

## 5. Testing Plan

### Existing functionality (regression):
- [ ] Test: "init memory for this project" → should work as before, allowing opt-out of auto-capture
- [ ] Test: "setup memory with local mode" → Step 7a offers auto-capture but allows skip
- [ ] Test: "init memory with supermemory cloud" → All existing steps complete successfully

### New/changed functionality:
- [ ] Test: "init memory" + choose auto-capture option A (enable) → creates events/ directory
- [ ] Test: "init memory" + choose auto-capture option B (no) → no events/ directory
- [ ] Test: "init memory" + choose auto-capture option C (configure) → guides through custom config
- [ ] Test: Verify preferences.json is created in all paths
- [ ] Test: Verify Step 10 output lists all new files correctly
- [ ] Test: Auto-capture config in config.json has correct structure

---

## 6. Version Bump

Current: v1.3.0
New: v2.0.0

Reason: **Major** version bump because:
- Coordinated release with memory-capture v2.0.0
- Adds significant new feature (auto-capture configuration)
- Part of plugin-wide v2.0.0 milestone
- User-visible feature addition that changes initialization flow

**Note:** While technically backward compatible (no breaking changes), the coordinated v2.0.0 release across memory-init and memory-capture signifies a major feature milestone for the entire plugin.

---

## 7. Implementation Steps (in order)

1. [ ] Update frontmatter: version 1.3.0 → 2.0.0
2. [ ] Add Step 7a: Configure Auto-Capture (after Step 7: Create product.md)
   - User prompt with options A/B/C
   - Conditional logic based on user choice
   - Set autoCapture.enabled in config
3. [ ] Add Step 8a: Create Events Directory (conditional on autoCapture.enabled)
   - Create .supermemory/events/
   - Create .supermemory/events/index.json with initial structure
4. [ ] Add Step 8b: Create Preferences File (always created)
   - Create .supermemory/preferences.json with initial structure
5. [ ] Renumber subsequent steps if needed (Step 8 → 9, Step 9 → 10, etc.)
6. [ ] Update Step 10: Verify and Confirm
   - Add preferences.json to created files list
   - Conditionally add events/ and events/index.json
7. [ ] Update next steps message
   - Add "enable auto-capture" → configure automatic memory capture
8. [ ] Update CHANGELOG.md with new entry for memory-init v2.0.0
9. [ ] Verify: Read modified SKILL.md to ensure formatting is correct
10. [ ] Update manifest.json timestamp if needed

---

## 8. Specific Change Details

### Change 1: Update Frontmatter Version
**Location:** Line 4
**Old:** `version: 1.3.0`
**New:** `version: 2.0.0`

### Change 2: Add Step 7a (Configure Auto-Capture)
**Location:** After line ~256 (after Step 7 ends: "Write to `.supermemory/product.md`.")
**Content:**
```markdown
### Step 7a: Configure Auto-Capture (Optional)

Ask user:
```
Would you like to enable auto-capture?
This automatically saves significant tool actions to memory:
- Code edits (Edit tool)
- New files (Write tool)
- Git commits, test runs (Bash)

A) Yes, enable auto-capture (recommended)
   → Set autoCapture.enabled = true

B) No, I'll capture manually with "remember:"
   → Set autoCapture.enabled = false (default)

C) Let me configure custom settings
   → Guide through tool/command selection
```

Wait for user response.

**IF user chooses A (Enable):**
Set config.autoCapture.enabled = true
Tell user: "Auto-capture enabled. Significant actions will be saved automatically."

**IF user chooses C (Configure):**
1. Ask which tools to capture: Edit? Write? Bash?
2. For Bash, ask which commands: git commit? test? install?
3. Ask significance threshold: low (capture everything) / medium / high (only major changes)
4. Update config accordingly
```

### Change 3: Add Step 8a (Create Events Directory)
**Location:** After Step 7a ends
**Content:**
```markdown
### Step 8a: Create Events Directory (if autoCapture enabled)

IF autoCapture.enabled == true:
  Create `.supermemory/events/` directory
  Create `.supermemory/events/index.json`:
  ```json
  {
    "version": "1.0.0",
    "sessions": [],
    "stats": { "totalSessions": 0, "totalEvents": 0 }
  }
  ```
```

### Change 4: Add Step 8b (Create Preferences File)
**Location:** After Step 8a ends
**Content:**
```markdown
### Step 8b: Create Preferences File

Create `.supermemory/preferences.json`:
```json
{
  "version": "1.0.0",
  "lastUpdated": "[CURRENT_TIMESTAMP]",
  "codingStyle": {},
  "toolPreferences": {},
  "architectureChoices": {},
  "namingConventions": {}
}
```
```

### Change 5: Renumber Old Step 8 → Step 9 (Create Empty Log Files)
Keep content as-is, just update header.

### Change 6: Renumber Old Step 9 → Step 10 (Update .gitignore)
Keep content as-is, just update header.

### Change 7: Update Old Step 10 → Step 11 (Verify and Confirm)
**Location:** Around line 307-317
**Additions to created files list:**
```markdown
Created .supermemory/ directory:
  ✓ config.json (mode: [mode])
  ✓ product.md
  ✓ decisions.md
  ✓ patterns.md
  ✓ sprints/index.json
  ✓ preferences.json
  ✓ events/ (if auto-capture enabled)
  ✓ events/index.json (if auto-capture enabled)
  ✓ Updated .gitignore
```

### Change 8: Update Next Steps Message
**Location:** Around line 325-327
**Addition:**
```markdown
Next steps:
- "remember: [any decision or fact]" → save to memory
- "load product context" → recall project context
- "start sprint 1" → begin sprint tracking
- "enable auto-capture" → configure automatic memory capture (if not done during init)
```

---

## 9. Post-Update Verification Checklist

- [ ] SKILL.md syntax is valid (no broken markdown)
- [ ] All step numbers are sequential and correct
- [ ] Line count: 350 → ~430 lines (estimate, still well under 500 limit)
- [ ] Frontmatter version updated to 2.0.0
- [ ] CHANGELOG.md has entry for memory-init 2.0.0
- [ ] Run regression test: "init memory" with skip auto-capture option
- [ ] Run new feature test: "init memory" with enable auto-capture option
- [ ] Verify all reference files still accessible
- [ ] Check manifest.json timestamp (update if needed)
- [ ] No duplicate step numbers
- [ ] All conditional logic is clear (IF/THEN)

---

## 10. CHANGELOG Entry to Add

```markdown
## [2.0.0] - 2026-03-09

### Added - memory-init v2.0.0
- **Auto-capture configuration**: New Step 7a prompts user to configure automatic memory capture during initialization
- **Events directory**: Creates `.supermemory/events/` directory structure when auto-capture is enabled
- **Preferences file**: Creates `.supermemory/preferences.json` to store user coding preferences
- **Enhanced verification**: Step 10 now lists all created files including new preferences.json and events/
- **Updated next steps**: Mentions auto-capture configuration option

### Changed
- memory-init version: 1.3.0 → 2.0.0 (coordinated with memory-capture v2.0.0)
- Step numbering: Previous Step 8-10 renumbered to 9-11 to accommodate new steps
```

---

## 11. APPROVAL REQUEST

This update plan covers:
- [X] Complete audit of current plugin state
- [X] Impact analysis (modified/created/untouched files)
- [X] Backward compatibility assessment
- [X] Regression + new feature test plan
- [X] Version bump justification
- [X] Step-by-step implementation plan
- [X] Specific edit locations and content
- [X] Post-update verification checklist
- [X] CHANGELOG entry

**User approval required to proceed with implementation.**
