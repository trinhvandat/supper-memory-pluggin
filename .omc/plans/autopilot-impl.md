# Super Memory Plugin v2.0 — Implementation Plan

> Generated: 2026-03-09
> Source: `.omc/autopilot/spec.md`
> Current Version: 1.3.0 → Target: 2.0.0

---

## Executive Summary

This plan implements four major v2.0 enhancements:
1. **Auto-Capture** - Automatic capture of significant tool actions
2. **Auto-Load** - Silent context injection via hooks
3. **Expanded Signal Keywords** - More trigger phrases for manual saves
4. **User Preferences** - Track developer patterns/preferences

**Total Tasks:** 17
**Estimated Effort:** Medium-High
**Breaking Changes:** None (backward compatible)

---

## Current State Audit

### Existing Skills (v1.3.0)
| Skill | Version | Lines | Status |
|-------|---------|-------|--------|
| memory-init | 1.3.0 | 350 | Healthy |
| memory-capture | 1.2.0 | 224 | Healthy |
| memory-load | 1.2.0 | 211 | Healthy |
| memory-query | 1.2.0 | 226 | Healthy |
| memory-sprint | 1.2.0 | 339 | Healthy |

### Files to Create
| File | Purpose |
|------|---------|
| `skills/memory-auto/SKILL.md` | Auto-capture configuration skill |
| `skills/memory-auto/references/auto-capture-guide.md` | Reference guide |
| `skills/memory-auto/evals/evals.json` | Test prompts |
| `skills/memory-preferences/SKILL.md` | Preferences management skill |
| `skills/memory-preferences/references/preference-patterns.md` | Reference guide |
| `skills/memory-preferences/evals/evals.json` | Test prompts |

### Files to Modify
| File | Changes |
|------|---------|
| `skills/memory-init/assets/config.json.template` | Add autoCapture, signalKeywords, preferences sections |
| `skills/memory-init/SKILL.md` | Add autoCapture setup flow, bump version to 2.0.0 |
| `skills/memory-capture/SKILL.md` | Expand trigger keywords, bump version to 2.0.0 |
| `skills/memory-capture/references/capture-patterns.md` | Add new keyword categories |
| `skills/memory-load/SKILL.md` | Add --auto flag handling, preferences in context, bump version to 2.0.0 |
| `manifest.json` | Add memory-auto and memory-preferences skills |
| `.claude-plugin/plugin.json` | Update version to 2.0.0 |

### Files NOT Touched
| File | Reason |
|------|--------|
| `skills/memory-query/SKILL.md` | No changes required per spec |
| `skills/memory-sprint/SKILL.md` | No changes required per spec |
| `skills/memory-init/references/*.md` | Existing guides still valid |
| `skills/memory-load/references/context-injection.md` | Existing guide still valid |

---

## Task Breakdown

### Phase 1: Foundation (Config Schema)

#### T1: Extend config.json.template
**Description:** Update the config template with new v2.0 schema fields for autoCapture, signalKeywords, and preferences. This is the foundation all other tasks depend on.

**Files:**
- MODIFY: `skills/memory-init/assets/config.json.template`

**Dependencies:** None (first task)

**Complexity:** Low

**Changes:**
```json
{
  "version": "2.0.0",
  "mode": "{{MODE}}",
  "project": "{{PROJECT_SLUG}}",
  "createdAt": "{{CREATED_AT}}",
  "supermemory": {
    "apiKey": "{{API_KEY}}",
    "containerTag": "{{PROJECT_SLUG}}"
  },
  "settings": {
    "autoLoad": true,
    "maxContextTokens": 4000,
    "sprintRetention": 5
  },
  "autoCapture": {
    "enabled": false,
    "tools": {
      "Edit": true,
      "Write": true,
      "Bash": {
        "enabled": true,
        "commands": {
          "git commit": true,
          "npm install": true,
          "test": true
        }
      }
    },
    "excludePatterns": ["node_modules/**", ".git/**", "*.lock"],
    "significanceThreshold": "medium"
  },
  "signalKeywords": {
    "capture": ["remember", "capture", "save", "note", "don't forget"],
    "decision": ["decided", "chose", "selected", "picked"],
    "pattern": ["pattern", "convention", "always use"],
    "sprint": ["completed", "done", "shipped", "finished"]
  },
  "preferences": {
    "enabled": true,
    "trackPatterns": ["codingStyle", "toolPreferences", "architectureChoices"]
  }
}
```

**Test Criteria:**
- [ ] Template is valid JSON
- [ ] All new fields have sensible defaults
- [ ] Backward compatible (existing fields unchanged)

---

#### T2: Create preferences.json schema
**Description:** Define the schema for preferences.json that will store learned user preferences.

**Files:**
- CREATE: `skills/memory-preferences/assets/preferences.json.template`

**Dependencies:** None

**Complexity:** Low

**Schema:**
```json
{
  "version": "1.0.0",
  "lastUpdated": "{{TIMESTAMP}}",
  "categories": {
    "codingStyle": {},
    "toolPreferences": {},
    "architectureChoices": {},
    "namingConventions": {}
  }
}
```

**Test Criteria:**
- [ ] Template is valid JSON
- [ ] All category keys match spec

---

### Phase 2: New Skills

#### T3: Create memory-auto SKILL.md
**Description:** Create the auto-capture configuration skill. This skill allows users to enable/disable auto-capture and configure which tools and commands are tracked.

**Files:**
- CREATE: `skills/memory-auto/SKILL.md`

**Dependencies:** T1 (needs config schema)

**Complexity:** Medium

**Skill Design:**
- **Target User:** Engineer wanting automatic context capture
- **Triggers:** "enable auto-capture", "disable auto-capture", "show auto-capture settings", "configure auto memory"
- **Input:** User commands to toggle/configure auto-capture
- **Output:** Updated config.json, confirmation messages
- **Workflow:**
  1. Validate .supermemory/ exists
  2. Parse user intent (enable/disable/show/configure)
  3. Read current config.json
  4. Update autoCapture section
  5. Write back config.json
  6. Confirm changes

**Test Criteria:**
- [ ] SKILL.md < 300 lines
- [ ] All trigger phrases documented
- [ ] Error handling for missing .supermemory/
- [ ] Backward compatible (works with v1.x configs)

---

#### T4: Create memory-auto reference guide
**Description:** Create the reference guide explaining auto-capture behavior, significance levels, and filtering.

**Files:**
- CREATE: `skills/memory-auto/references/auto-capture-guide.md`

**Dependencies:** T3

**Complexity:** Low

**Content:**
- Tool capture rules (Edit, Write, Bash)
- Significance levels (HIGH, MEDIUM, LOW)
- Exclude patterns
- Deduplication logic
- Event storage format

**Test Criteria:**
- [ ] Reference < 200 lines
- [ ] All significance levels documented
- [ ] Examples for each tool type

---

#### T5: Create memory-auto evals
**Description:** Create test prompts for the memory-auto skill.

**Files:**
- CREATE: `skills/memory-auto/evals/evals.json`

**Dependencies:** T3

**Complexity:** Low

**Test Prompts:**
1. "enable auto-capture"
2. "disable auto-capture"
3. "show auto-capture settings"
4. "configure auto memory"
5. "what's being captured automatically"

**Test Criteria:**
- [ ] 5+ test prompts
- [ ] Covers enable/disable/show/configure

---

#### T5a: Create memory-capture-event SKILL.md
**Description:** Create the auto-capture event handler skill. This is invoked by PostToolUse hooks to process tool events and write to events/.

**Files:**
- CREATE: `skills/memory-capture-event/SKILL.md`

**Dependencies:** T1, T3

**Complexity:** Medium

**Skill Design:**
- **Target User:** System (called by hook, not user)
- **Triggers:** Called automatically by PostToolUse hook
- **Input:** Tool execution context (tool name, args, result)
- **Output:** Event entry in events/session-{id}.md
- **Workflow:**
  1. Check if autoCapture.enabled in config
  2. Filter by tool type and exclude patterns
  3. Classify significance (LOW/MEDIUM/HIGH)
  4. Write to events/session-{id}.md
  5. If HIGH significance, auto-promote to decisions.md

**Test Criteria:**
- [ ] Handles Edit tool events
- [ ] Handles Write tool events
- [ ] Handles Bash tool events (selective commands)
- [ ] Respects exclude patterns
- [ ] Creates events/ directory if missing

---

#### T5b: Create memory-session-end SKILL.md
**Description:** Create the session-end handler skill. Called by PostSession hook to finalize session log and create daily digest.

**Files:**
- CREATE: `skills/memory-session-end/SKILL.md`

**Dependencies:** T5a

**Complexity:** Low

**Skill Design:**
- **Target User:** System (called by hook, not user)
- **Triggers:** Called automatically by PostSession hook
- **Input:** Session context
- **Output:** Finalized session log, optional digest
- **Workflow:**
  1. Read events/index.json for current session
  2. Mark session as completed
  3. If end of day, create digest-{date}.md
  4. Update stats in index.json

**Test Criteria:**
- [ ] Finalizes session log
- [ ] Creates daily digest when appropriate
- [ ] Updates session stats

---

#### T5c: Document hook configuration
**Description:** Create documentation for users to enable Claude Code hooks for auto-capture.

**Files:**
- CREATE: `skills/memory-auto/references/hook-setup-guide.md`

**Dependencies:** T3

**Complexity:** Low

**Content:**
- How to add hooks to .claude/settings.local.json
- PreSession hook for auto-load
- PostToolUse hook for auto-capture
- PostSession hook for session-end
- Troubleshooting common issues

**Test Criteria:**
- [ ] Clear step-by-step instructions
- [ ] Example hook configuration JSON
- [ ] Verification steps

---

#### T6: Create memory-preferences SKILL.md
**Description:** Create the preferences management skill. This skill shows learned preferences, allows manual overrides, and resets preferences.

**Files:**
- CREATE: `skills/memory-preferences/SKILL.md`

**Dependencies:** T1, T2 (needs config and preferences schema)

**Complexity:** Medium

**Skill Design:**
- **Target User:** Engineer wanting personalized assistance
- **Triggers:** "show my preferences", "what patterns have you learned", "update preference", "reset preferences", "my coding style"
- **Input:** User commands to view/update/reset preferences
- **Output:** Preference display, updated preferences.json
- **Workflow:**
  1. Validate .supermemory/ exists
  2. Parse user intent (show/update/reset)
  3. Read preferences.json (create if missing)
  4. Execute action
  5. Write back if modified
  6. Display results

**Test Criteria:**
- [ ] SKILL.md < 300 lines
- [ ] All trigger phrases documented
- [ ] Handles missing preferences.json gracefully
- [ ] Confidence scoring documented

---

#### T7: Create memory-preferences reference guide
**Description:** Create the reference guide explaining preference learning, confidence scoring, and category definitions.

**Files:**
- CREATE: `skills/memory-preferences/references/preference-patterns.md`

**Dependencies:** T6

**Complexity:** Low

**Content:**
- Preference categories (codingStyle, toolPreferences, etc.)
- Learning sources (Bash commands, code style, imports)
- Confidence scoring algorithm
- Manual override behavior

**Test Criteria:**
- [ ] Reference < 200 lines
- [ ] All categories documented with examples
- [ ] Confidence scoring formula included

---

#### T8: Create memory-preferences evals
**Description:** Create test prompts for the memory-preferences skill.

**Files:**
- CREATE: `skills/memory-preferences/evals/evals.json`

**Dependencies:** T6

**Complexity:** Low

**Test Prompts:**
1. "show my preferences"
2. "what patterns have you learned"
3. "update preference"
4. "reset preferences"
5. "my coding style"

**Test Criteria:**
- [ ] 5+ test prompts
- [ ] Covers show/update/reset

---

### Phase 3: Existing Skill Modifications

#### T9: Update memory-init for autoCapture setup
**Description:** Extend memory-init to include autoCapture configuration during initialization. Add a new step asking if user wants to enable auto-capture.

**Files:**
- MODIFY: `skills/memory-init/SKILL.md`

**Dependencies:** T1 (needs config schema)

**Complexity:** Medium

**Changes:**
- Add Step 7a (after Step 7): Ask about auto-capture
- Add autoCapture to config.json creation in Step 6
- Update version references to 2.0.0
- Add preferences.json creation (empty file)
- Create events/ directory structure when autoCapture.enabled
- Create events/index.json with initial structure
- Bump skill version to 2.0.0

**New Step 7a:**
```markdown
### Step 7a: Configure Auto-Capture (Optional)

Ask user:
"Would you like to enable auto-capture?
This automatically saves significant tool actions (code edits, git commits) to memory.

A) Yes, enable auto-capture (recommended)
B) No, I'll capture manually
C) Configure custom settings"

IF A: Set autoCapture.enabled = true
IF B: Set autoCapture.enabled = false (default)
IF C: Guide through tool selection
```

**Test Criteria:**
- [ ] New step integrates smoothly into workflow
- [ ] Config.json includes autoCapture section
- [ ] preferences.json created (empty)
- [ ] Backward compatible (works without new fields)

---

#### T10: Update memory-capture with expanded keywords
**Description:** Expand the trigger keyword detection in memory-capture to include new signal categories from the spec.

**Files:**
- MODIFY: `skills/memory-capture/SKILL.md`
- MODIFY: `skills/memory-capture/references/capture-patterns.md`

**Dependencies:** None (can run in parallel with T9)

**Complexity:** Medium

**Changes to SKILL.md:**
- Expand Step 2 keyword detection
- Add false positive prevention rules
- Add new category signals
- Bump skill version to 2.0.0

**New Keywords (Step 2):**
```
Explicit Capture: remember, capture, save, note, record, log this,
                  store this, keep track, don't forget, jot down

Decision Signals: decide, chose, selected, picked, went with,
                  opted for, settling on, concluded

Pattern Signals: pattern, convention, standard, always use,
                 best practice, the way we do, our approach

Sprint Signals: completed, done, shipped, finished, delivered,
                released, launched, merged, deployed

Fact Signals: we use, built with, powered by, our setup, configured with
```

**False Positive Prevention:**
```
- Require signal keyword at sentence start OR with colon separator
- Skip keywords inside code blocks or quoted text
- "I forget the exact number" should NOT trigger capture
```

**Changes to capture-patterns.md:**
- Add all new keywords to each category section
- Add false positive prevention rules
- Add examples of valid vs invalid triggers

**Test Criteria:**
- [ ] "don't forget: X" triggers capture
- [ ] "keep in mind that X" triggers capture
- [ ] Incidental "forget" does NOT trigger
- [ ] Code block keywords ignored

---

#### T11: Update memory-load with --auto flag
**Description:** Add --auto flag support for silent context injection. When called with --auto, skip user prompts and inject context silently.

**Files:**
- MODIFY: `skills/memory-load/SKILL.md`

**Dependencies:** T6 (should include preferences in context)

**Complexity:** Medium

**Changes:**
- Add --auto flag handling at Step 1
- Add preferences to context assembly (Step 6.5)
- Update context presentation format (Step 8)
- Bump skill version to 2.0.0

**New --auto Behavior:**
```
IF called with --auto flag:
  - Skip "Product Context Loaded" header
  - Inject context silently (no confirmation)
  - Only show context if explicitly verbose
  - Respect settings.autoLoad = false (skip entirely)
```

**New Step 6.5 (Preferences):**
```markdown
### Step 6.5: Load Preferences (if budget allows)

IF preferences.json exists AND settings.preferences.enabled:
  -> Read preferences.json
  -> Extract high-confidence preferences (confidence > 0.7)
  -> Format as: "Preferences: pnpm, vitest, tailwind"
  -> Budget: 10% (~400 tokens)

IF no preferences:
  -> Skip silently
```

**Updated Context Format (Step 8):**
```markdown
## Product Context (Auto-Loaded)
**Project:** my-app — SaaS for remote teams
**Stack:** Next.js 15 / TypeScript / PostgreSQL / Drizzle
**Sprint:** 5 — User Dashboard
**Preferences:** pnpm, vitest, tailwind

### Recent Decisions
1. Use refresh token rotation (2026-03-08)
2. Drizzle over Prisma (2026-03-05)
```

**Test Criteria:**
- [ ] --auto flag works silently
- [ ] Preferences included in context
- [ ] Respects autoLoad setting
- [ ] Backward compatible (no flag = normal behavior)

---

### Phase 4: Manifest and Version Updates

#### T12: Update manifest.json
**Description:** Add the two new skills to the manifest.

**Files:**
- MODIFY: `manifest.json`

**Dependencies:** T3, T6 (skills must exist)

**Complexity:** Low

**Changes:**
Add to skills array:
```json
{
  "skillId": "memory-auto",
  "name": "memory-auto",
  "description": "Configure automatic capture of significant tool actions (code edits, git commits). Enable/disable auto-capture and customize which tools are tracked. Triggers on: enable auto-capture, disable auto-capture, show auto-capture settings.",
  "creatorType": "community",
  "updatedAt": "2026-03-09T00:00:00Z",
  "enabled": true
},
{
  "skillId": "memory-preferences",
  "name": "memory-preferences",
  "description": "Manage learned developer preferences and coding patterns. View, update, or reset preferences for personalized assistance. Triggers on: show my preferences, update preference, reset preferences, my coding style.",
  "creatorType": "community",
  "updatedAt": "2026-03-09T00:00:00Z",
  "enabled": true
}
```

**Test Criteria:**
- [ ] Valid JSON
- [ ] Both skills added
- [ ] Description < 200 chars

---

#### T13: Update plugin.json
**Description:** Bump plugin version to 2.0.0.

**Files:**
- MODIFY: `.claude-plugin/plugin.json`

**Dependencies:** All other tasks (final step)

**Complexity:** Low

**Changes:**
```json
{
  "version": "2.0.0"
}
```

**Test Criteria:**
- [ ] Version is "2.0.0"
- [ ] Valid JSON

---

#### T14: Update CHANGELOG.md
**Description:** Document all v2.0.0 changes.

**Files:**
- MODIFY: `CHANGELOG.md`

**Dependencies:** All other tasks (final step)

**Complexity:** Low

**Content:**
```markdown
## [2.0.0] - 2026-03-09

### Added
- **memory-auto** skill: Configure automatic capture of tool actions
- **memory-preferences** skill: Manage learned developer preferences
- Auto-capture support for Edit, Write, and Bash tools
- Expanded signal keywords for manual capture (50+ new triggers)
- Preferences tracking with confidence scoring
- --auto flag for silent context injection in memory-load
- preferences.json for persistent preference storage
- events/ directory structure for auto-captured events

### Changed
- memory-init: Added autoCapture setup flow
- memory-capture: Expanded trigger keyword detection
- memory-load: Added preferences to context, --auto flag support
- config.json schema: Extended with autoCapture, signalKeywords, preferences

### Fixed
- False positive prevention for capture keywords in code blocks
```

**Test Criteria:**
- [ ] All changes documented
- [ ] Follows Keep a Changelog format

---

## Execution Order

### Sequential Dependencies
```
T1 (config schema) --> T3 (memory-auto) --> T4, T5 (auto references/evals)
                   --> T9 (memory-init update)

T2 (preferences schema) --> T6 (memory-preferences) --> T7, T8 (prefs references/evals)
                        --> T11 (memory-load update)

T3, T6 (skills exist) --> T12 (manifest)

ALL --> T13 (plugin.json) --> T14 (CHANGELOG)
```

### Parallel Execution Groups

**Group A (Foundation):** T1, T2
- No dependencies, can run in parallel

**Group B (New Skills - Auto):** T3, T4, T5
- Depends on T1
- T4, T5 can run in parallel after T3

**Group C (New Skills - Preferences):** T6, T7, T8
- Depends on T2
- T7, T8 can run in parallel after T6

**Group D (Existing Skill Updates):** T9, T10, T11
- T9 depends on T1
- T10 has no dependencies (can start early)
- T11 depends on T6

**Group E (Finalization):** T12, T13, T14
- Sequential: T12 --> T13 --> T14
- Depends on all previous groups

### Optimal Execution Timeline

```
Time   | Task
-------|----------------------------------------------
  1    | T1 (config schema), T2 (preferences schema)
  2    | T3 (memory-auto SKILL), T10 (capture keywords)
  3    | T4, T5 (auto refs/evals), T6 (memory-preferences SKILL)
  4    | T7, T8 (prefs refs/evals), T9 (init update)
  5    | T11 (load update)
  6    | T12 (manifest)
  7    | T13 (plugin.json), T14 (CHANGELOG)
```

---

## Task Summary Table

| ID | Task | Files | Deps | Complexity | Parallel Group |
|----|------|-------|------|------------|----------------|
| T1 | Extend config.json.template | 1 mod | - | Low | A |
| T2 | Create preferences.json schema | 1 new | - | Low | A |
| T3 | Create memory-auto SKILL.md | 1 new | T1 | Medium | B |
| T4 | Create memory-auto reference | 1 new | T3 | Low | B |
| T5 | Create memory-auto evals | 1 new | T3 | Low | B |
| T5a | Create memory-capture-event SKILL.md | 1 new | T1,T3 | Medium | B |
| T5b | Create memory-session-end SKILL.md | 1 new | T5a | Low | B |
| T5c | Create hook-setup-guide.md | 1 new | T3 | Low | B |
| T6 | Create memory-preferences SKILL.md | 1 new | T2 | Medium | C |
| T7 | Create memory-preferences reference | 1 new | T6 | Low | C |
| T8 | Create memory-preferences evals | 1 new | T6 | Low | C |
| T9 | Update memory-init | 1 mod | T1 | Medium | D |
| T10 | Update memory-capture | 2 mod | - | Medium | D |
| T11 | Update memory-load | 1 mod | T6 | Medium | D |
| T12 | Update manifest.json | 1 mod | T3,T6,T5a,T5b | Low | E |
| T13 | Update plugin.json | 1 mod | All | Low | E |
| T14 | Update CHANGELOG.md | 1 mod | All | Low | E |

---

## Verification Checklist

### Before Implementation
- [x] Read all existing SKILL.md files (done in this plan)
- [x] Understand current config schema
- [x] Identify all file dependencies

### After Each Task
- [ ] File is valid (JSON/Markdown parses)
- [ ] SKILL.md < 500 lines (ideal < 300)
- [ ] References < 300 lines
- [ ] No breaking changes to existing functionality
- [ ] Test with 2+ prompts

### After All Tasks
- [ ] All 5 existing skills still work unchanged
- [ ] Both new skills respond to trigger phrases
- [ ] Config migration (v1.x --> v2.0) works
- [ ] manifest.json has all 7 skills
- [ ] plugin.json shows v2.0.0
- [ ] CHANGELOG documents all changes

---

## Acceptance Criteria (from Spec)

| AC | Requirement | Verified By |
|----|-------------|-------------|
| AC1 | Edit tool creates log entry | T5a implementation |
| AC2 | Read/Glob/Grep do NOT trigger captures | T5a implementation |
| AC3 | Duplicate actions within 60s deduplicated | T5a implementation |
| AC4 | HIGH significance auto-promotes to decisions.md | T5a implementation |
| AC5 | Context injected within first 2 exchanges | T11 --auto flag |
| AC6 | Respects maxContextTokens setting | T11 implementation |
| AC7 | No error if .supermemory/ doesn't exist | T11 silent skip |
| AC8 | Falls back to local if cloud unreachable | T11 implementation |
| AC9 | "don't forget: X" triggers capture | T10 keyword expansion |
| AC10 | "keep in mind that X" triggers capture | T10 keyword expansion |
| AC11 | Incidental "forget" does NOT trigger | T10 false positive rules |
| AC12 | "I prefer tabs" creates preference entry | T6 implementation |
| AC13 | Preferences persist across sessions | T6 preferences.json |
| AC14 | Latest preference value wins on conflict | T7 reference doc |

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| Config migration breaks existing setups | v1.x configs auto-migrate, all new fields optional |
| Too many false positive captures | Strict keyword position rules, code block exclusion |
| Preference learning too aggressive | Confidence threshold (0.7) before surfacing |
| Auto-load too verbose | --auto flag for silent mode |
| Large skill files | Line budgets enforced per file |

---

## Notes for Implementers

1. **Read before write:** Always read existing files before modifying
2. **Incremental changes:** Modify specific sections, not whole files
3. **Test after each change:** Verify skill triggers correctly
4. **Preserve formatting:** Match existing code style and structure
5. **Backward compatibility:** v1.x configs must continue working
