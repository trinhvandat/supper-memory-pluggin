---
name: memory-capture-event
description: "SYSTEM SKILL: Automatically processes PostToolUse hook events for Edit, Write, and Bash tools. Evaluates significance, filters excluded patterns, and writes captured events to session logs. Not directly invoked by users. Triggered automatically after tool executions when autoCapture is enabled."
version: 1.0.0
---

# Memory Capture Event (System Skill)

## Purpose
**SYSTEM SKILL — Not user-invoked.** Processes PostToolUse hook events to automatically capture significant tool actions (Edit, Write, Bash) to product memory. Eliminates need for manual "remember this" for important changes. Runs in < 100ms after each tool execution.

## When This Activates
- **Trigger:** PostToolUse hook after Edit, Write, or Bash tool execution
- **Frequency:** After every tool use (filtered by configuration)
- **Mode:** Automatic background processing

**IMPORTANT:** Users do not invoke this skill directly. It is called by the Claude Code hook system.

## Prerequisites
- `.supermemory/config.json` exists with autoCapture section
- `autoCapture.enabled` is true
- At least one tool (Edit/Write/Bash) is enabled in config

## Workflow — Follow these steps IN ORDER

### Step 1: Validate Hook Context (DO NOT SKIP)

```
Extract from hook context:
- tool_name: string ("Edit" | "Write" | "Bash")
- tool_args: object (file_path for Edit/Write, command for Bash)
- tool_result: object (success: boolean, output: string, error?: string)

IF tool_result.success === false:
  → SKIP. Failed actions are not captured.
  → Exit immediately.

IF tool_name NOT IN ["Edit", "Write", "Bash"]:
  → SKIP. Only these 3 tools are supported.
  → Exit immediately.
```

### Step 2: Check Auto-Capture Configuration

```
Read `.supermemory/config.json`.

IF file does NOT exist:
  → SKIP. Memory not initialized.
  → Exit immediately.

Parse autoCapture section.

IF autoCapture.enabled === false:
  → SKIP. Auto-capture is disabled.
  → Exit immediately.

Check if specific tool is enabled:
- FOR Edit: IF autoCapture.tools.Edit !== true → SKIP
- FOR Write: IF autoCapture.tools.Write !== true → SKIP
- FOR Bash: IF autoCapture.tools.Bash.enabled !== true → SKIP

IF tool is disabled:
  → SKIP. This tool is not being tracked.
  → Exit immediately.
```

### Step 3: Apply Exclusion Filters

```
Extract file path or command:
- IF Edit/Write: file_path from tool_args.file_path
- IF Bash: command from tool_args.command

FOR Edit/Write:
  Check file_path against autoCapture.excludePatterns:
  - node_modules/** → SKIP
  - .git/** → SKIP
  - **/*.lock → SKIP
  - **/*.log → SKIP
  - .supermemory/** → SKIP (CRITICAL: prevent infinite loop)
  - Any pattern from config excludePatterns → SKIP

  IF file path matches ANY exclude pattern:
    → SKIP. File is excluded.
    → Exit immediately.

FOR Bash:
  Check command against tracked commands list:
  - autoCapture.tools.Bash.commands.gitCommit: true/false
  - autoCapture.tools.Bash.commands.gitPush: true/false
  - autoCapture.tools.Bash.commands.install: true/false
  - autoCapture.tools.Bash.commands.test: true/false
  - autoCapture.tools.Bash.commands.build: true/false
  - autoCapture.tools.Bash.commands.start: true/false

  Match command by substring:
  - "git commit" → matches gitCommit
  - "git push" → matches gitPush
  - "npm install" OR "yarn add" OR "pnpm add" → matches install
  - "npm test" OR "yarn test" OR "jest" OR "vitest" → matches test
  - "npm run build" OR "yarn build" OR "vite build" → matches build
  - "npm start" OR "npm run dev" → matches start

  IF command does NOT match any enabled command:
    → SKIP. Command not tracked.
    → Exit immediately.
```

### Step 4: Calculate Significance Score

Calculate a score from 0-100 based on action type and content.

#### For Edit Actions:
```
Base score: 30

Add points for:
- File in src/ directory: +20
- File in lib/ or utils/ directory: +15
- File in components/ directory: +15
- File is .ts or .tsx: +10
- File is config (tsconfig, next.config, etc.): +15
- Lines changed > 50: +10
- Lines changed > 100: +15
- Contains keywords ("auth", "schema", "api", "database"): +10 per keyword (max +20)

Final score: sum of all points (max 100)
```

#### For Write Actions:
```
Base score: 40 (new files are significant)

Add points for:
- File in src/ directory: +20
- File in lib/ or utils/ directory: +15
- File in components/ directory: +15
- File is .ts or .tsx: +10
- File is config: +15
- File size > 20 lines: +10
- Contains keywords ("auth", "schema", "api", "database"): +10 per keyword (max +20)

Final score: sum of all points (max 100)
```

#### For Bash Actions:
```
Base score by command type:
- git commit: 70
- git push: 60
- install package: 50
- test: 40
- build: 40
- start: 20

Add points for:
- Output contains "success" or "✓": +10
- Output shows significant changes (e.g., "5 files changed"): +10
- Command includes important keywords (e.g., "production", "deploy"): +10

Final score: sum of all points (max 100)
```

### Step 5: Compare to Threshold

```
Read autoCapture.significanceThreshold from config:
- "low": threshold = 30
- "medium": threshold = 50 (default)
- "high": threshold = 70

IF calculated_score < threshold:
  → SKIP. Action not significant enough.
  → Exit immediately.

IF calculated_score >= threshold:
  → PROCEED to Step 6.
```

### Step 6: Check for Duplicates

```
Read recent events from `.supermemory/events/session-{session_id}.md`.

IF file does not exist:
  → No duplicates possible. Proceed to Step 7.

Read last 10 captured events (or all if < 10).

FOR each recent event:
  Check if:
  - Same file/command
  - Captured within last 60 seconds
  - Similar action (both Edit, or both Write, or same Bash command)

  IF all conditions match:
    → SKIP. Duplicate action within 60 seconds.
    → Exit immediately.

IF no duplicates found:
  → Proceed to Step 7.
```

### Step 7: Format Event Entry

Create formatted markdown entry:

```markdown
### HH:MM:SS — [Tool: Edit/Write/Bash]
**File:** path/to/file.ts (for Edit/Write)
**Command:** git commit -m "message" (for Bash)
**Action:** Created | Modified | Executed
**Summary:** Brief description (1 line, max 80 chars)
**Significance:** [LOW (30-49) / MEDIUM (50-69) / HIGH (70-100)] (score: XX)
**Sprint:** N (current sprint number, if available)
---
```

Example for Edit:
```markdown
### 14:23:15 — Tool: Edit
**File:** src/components/auth/LoginForm.tsx
**Action:** Modified
**Summary:** Added password validation and error messages
**Significance:** MEDIUM (score: 65)
**Sprint:** 3
---
```

Example for Write:
```markdown
### 14:25:42 — Tool: Write
**File:** src/lib/database.ts
**Action:** Created
**Summary:** New database connection and query helpers
**Significance:** HIGH (score: 75)
**Sprint:** 3
---
```

Example for Bash:
```markdown
### 14:30:18 — Tool: Bash
**Command:** git commit -m "Add user authentication flow"
**Action:** Executed
**Summary:** Committed authentication implementation (5 files changed)
**Significance:** HIGH (score: 80)
**Sprint:** 3
---
```

### Step 8: Write to Session Events File

```
Determine session ID:
- Use environment variable or context session ID
- If not available, use date-based session: YYYYMMDD

Target file: `.supermemory/events/session-{session_id}.md`

IF .supermemory/events/ directory does NOT exist:
  → Create directory: .supermemory/events/

IF session file does NOT exist:
  → Create new file with header:
    ```markdown
    # Session Events — {session_id}

    Auto-captured tool actions for this session.

    ---
    ```

Append formatted entry to session file.

Ensure entry ends with newline.
```

### Step 9: Update Events Index

```
Target file: `.supermemory/events/index.json`

IF index.json does NOT exist:
  → Create with structure:
    ```json
    {
      "lastUpdated": <timestamp>,
      "sessions": []
    }
    ```

Read index.json.

Find or create session entry:
```json
{
  "sessionId": "session-20260309",
  "startTime": <timestamp>,
  "eventCount": 0,
  "lastEvent": <timestamp>,
  "events": []
}
```

Add event summary to session:
```json
{
  "timestamp": <timestamp>,
  "tool": "Edit",
  "target": "src/components/LoginForm.tsx",
  "significance": "MEDIUM",
  "score": 65
}
```

Increment session.eventCount.
Update session.lastEvent timestamp.
Update root lastUpdated timestamp.

Write updated index.json with 2-space indent.
```

### Step 10: Auto-Promote High Significance Events (OPTIONAL)

```
IF calculated_score >= 75 (HIGH significance):

  Determine if event qualifies for promotion:
  - Edit/Write to auth files → DECISION
  - Edit/Write to schema files → DECISION
  - Edit/Write to config files → DECISION
  - git commit with "feat:" or "major:" → DECISION
  - New major component/lib files → PATTERN

  IF qualifies for promotion:
    → Invoke memory-capture skill to save to decisions.md or patterns.md
    → Format as proper decision/pattern entry
    → Include reference to session event for traceability

  IF does not qualify:
    → Event stays in session log only.
```

**Why this matters:** High-significance events (score >= 75) often represent important architectural decisions or new patterns. Auto-promoting them ensures they're captured in long-term memory (decisions.md/patterns.md), not just session logs.

**Examples of auto-promotion:**
- Edit to `src/db/schema.ts` with score 85 → Promote to `decisions.md`
- Write new `src/lib/auth.ts` with score 90 → Promote to `decisions.md`
- `git commit -m "feat: Add payment integration"` with score 80 → Promote to `decisions.md`

**Note:** Auto-promotion is conservative. When in doubt, keep event in session log only. User can manually promote later with `memory-capture`.

## Common Gotchas

- **Infinite loop prevention:** NEVER capture writes to `.supermemory/` directory. This is CRITICAL. Always check file path starts with `.supermemory/` and SKIP immediately.
- **Session ID consistency:** Use same session ID throughout session for event grouping.
- **Timestamp precision:** Use ISO format with seconds precision (HH:MM:SS) for readability.
- **Deduplication window:** 60 seconds is optimal. Shorter = more duplicates, longer = miss legitimate rapid changes.
- **Significance scoring:** Tune thresholds based on noise level. Start with "medium" (50), adjust as needed.
- **File path normalization:** Always use relative paths from project root, not absolute paths.

## Error Handling

| Error | Level | Action |
|-------|-------|--------|
| No `.supermemory/config.json` | INFO | Silent skip, log to debug |
| Malformed config.json | WARNING | Skip capture, log error |
| Cannot create events/ directory | WARNING | Log error, skip capture |
| Cannot write to session file | WARNING | Log error, continue (non-blocking) |
| Cannot update index.json | WARNING | Log warning, events still captured |
| Infinite loop detected | BLOCKING | Immediate exit, log critical error |

**IMPORTANT:** All errors should be logged but NEVER block tool execution. Auto-capture is background process. Tool actions must complete regardless of capture success/failure.

## Performance Characteristics

- **Config read:** ~5ms (cached in memory after first read)
- **Significance calculation:** ~10-20ms
- **Exclusion pattern matching:** ~5ms
- **Deduplication check:** ~15ms (last 10 events)
- **File write (async):** ~50ms (non-blocking)
- **Total overhead:** ~30-50ms per tool execution

**Target:** < 100ms total overhead (negligible impact on user experience)

## Testing Scenarios

Use these prompts to test the skill (via hook integration):

1. **Basic Edit capture:**
   - Edit a file in `src/` directory
   - Check `.supermemory/events/session-*.md` for entry
   - Verify significance score is reasonable

2. **Exclusion filter:**
   - Edit a file in `node_modules/`
   - Verify NO entry in events file

3. **Bash command capture:**
   - Run `git commit -m "test"`
   - Check events file for commit entry

4. **Duplicate prevention:**
   - Edit same file twice within 30 seconds
   - Verify only ONE entry appears (second is skipped)

5. **Threshold filtering:**
   - Set threshold to "high" (70)
   - Edit a trivial file (e.g., README.md)
   - Verify NO entry (score too low)

6. **Auto-promotion:**
   - Edit `src/db/schema.ts` (high significance)
   - Verify entry in events AND in decisions.md

## Integration with Other Skills

- **memory-auto:** Configures which tools/commands are tracked and threshold levels
- **memory-capture:** Can be invoked for auto-promotion of high-significance events
- **memory-load:** Reads session events to provide recent action context
- **memory-sprint:** Session events are associated with current sprint

## Version History

**v1.0.0 (2026-03-09)**
- Initial release
- Support for Edit, Write, Bash tool processing
- Significance scoring algorithm
- Deduplication within 60-second window
- Auto-promotion for high-significance events (score >= 75)
- Session-based event logs with index
