# Tool Integration with Auto-Capture

## Overview
This document explains how other skills integrate with auto-capture settings to automatically save significant tool actions.

## Integration Architecture

```
┌─────────────────────────────────────────────────────┐
│                  User Action                         │
│  (Edit file / Write file / Run bash command)        │
└─────────────────────────┬───────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────┐
│           Tool Execution (Edit/Write/Bash)           │
│  - Performs the action                               │
│  - Checks if auto-capture is enabled                 │
└─────────────────────────┬───────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────┐
│            Read config.json (auto-capture)           │
│  - enabled: true/false                               │
│  - tools: which tools are tracked                    │
│  - excludePatterns: what to ignore                   │
│  - significanceThreshold: low/medium/high            │
└─────────────────────────┬───────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────┐
│             Evaluate Significance                    │
│  - Calculate score (see auto-capture-rules.md)      │
│  - Compare to threshold                              │
│  - Check excludePatterns                             │
└─────────────────────────┬───────────────────────────┘
                          │
              ┌───────────┴───────────┐
              │                       │
      score ≥ threshold      score < threshold
              │                       │
              ▼                       ▼
    ┌───────────────────┐   ┌──────────────┐
    │  Queue Capture    │   │  Skip Capture │
    └─────────┬─────────┘   └──────────────┘
              │
              ▼
    ┌───────────────────┐
    │  memory-capture   │
    │  - Format action  │
    │  - Save to memory │
    │  - Tag with sprint│
    └───────────────────┘
```

## Implementation in Each Tool

### Edit Tool Integration

When Claude uses the Edit tool to modify a file:

```typescript
// Pseudo-code for Edit tool wrapper
async function editFileWithAutoCapture(filePath: string, oldContent: string, newContent: string) {
  // 1. Perform the edit
  const result = await Edit(filePath, oldContent, newContent);

  if (!result.success) {
    return result; // Don't capture failed edits
  }

  // 2. Check auto-capture config
  const config = readConfig('.supermemory/config.json');
  if (!config.autoCapture.enabled || !config.autoCapture.tools.Edit) {
    return result; // Auto-capture disabled
  }

  // 3. Check exclusion patterns
  if (matchesExcludePatterns(filePath, config.autoCapture.excludePatterns)) {
    return result; // File excluded
  }

  // 4. Calculate significance
  const score = calculateEditSignificance(filePath, oldContent, newContent);
  const threshold = getThresholdValue(config.autoCapture.significanceThreshold);

  if (score < threshold) {
    return result; // Not significant enough
  }

  // 5. Queue for capture
  const captureContent = formatEditCapture(filePath, newContent, score);
  await autoCaptureToMemory(captureContent, 'PATTERN');

  return result;
}
```

### Write Tool Integration

When Claude uses the Write tool to create a new file:

```typescript
// Pseudo-code for Write tool wrapper
async function writeFileWithAutoCapture(filePath: string, content: string) {
  // 1. Perform the write
  const result = await Write(filePath, content);

  if (!result.success) {
    return result;
  }

  // 2. Check auto-capture config
  const config = readConfig('.supermemory/config.json');
  if (!config.autoCapture.enabled || !config.autoCapture.tools.Write) {
    return result;
  }

  // 3. Check exclusion patterns
  if (matchesExcludePatterns(filePath, config.autoCapture.excludePatterns)) {
    return result;
  }

  // 4. Calculate significance
  const score = calculateWriteSignificance(filePath, content);
  const threshold = getThresholdValue(config.autoCapture.significanceThreshold);

  if (score < threshold) {
    return result;
  }

  // 5. Queue for capture
  const captureContent = formatWriteCapture(filePath, content, score);
  await autoCaptureToMemory(captureContent, 'FACT');

  return result;
}
```

### Bash Tool Integration

When Claude uses Bash to run a command:

```typescript
// Pseudo-code for Bash tool wrapper
async function runBashWithAutoCapture(command: string) {
  // 1. Perform the command
  const result = await Bash(command);

  if (!result.success || result.exitCode !== 0) {
    return result; // Don't capture failed commands
  }

  // 2. Check auto-capture config
  const config = readConfig('.supermemory/config.json');
  if (!config.autoCapture.enabled || !config.autoCapture.tools.Bash.enabled) {
    return result;
  }

  // 3. Check if command is tracked
  const commandTracked = isCommandTracked(command, config.autoCapture.tools.Bash.commands);
  if (!commandTracked) {
    return result;
  }

  // 4. Calculate significance
  const score = calculateBashSignificance(command, result.output);
  const threshold = getThresholdValue(config.autoCapture.significanceThreshold);

  if (score < threshold) {
    return result;
  }

  // 5. Queue for capture
  const captureContent = formatBashCapture(command, result.output, score);
  await autoCaptureToMemory(captureContent, detectCategory(command));

  return result;
}
```

## Auto-Capture Formatting

Each tool formats its captured action differently:

### Edit Action Format
```markdown
## Auto-Captured: File Modified

**File:** `src/components/Button.tsx`
**Date:** 2026-03-09
**Lines Changed:** 12 added, 3 removed
**Significance:** 65 (medium threshold)
**Sprint:** 3

**Key Changes:**
- Added new `variant` prop with 3 options
- Updated button styling logic
- Added TypeScript types for variants

**Context:** Part of design system improvements.
```

### Write Action Format
```markdown
## Auto-Captured: New File Created

**File:** `src/lib/database.ts`
**Date:** 2026-03-09
**Size:** 45 lines
**Significance:** 60 (medium threshold)
**Sprint:** 3

**Purpose:** Database connection and query helpers
**Exports:** `db`, `query`, `transaction`
**Dependencies:** drizzle-orm, postgres

**Context:** Setting up database layer for Sprint 3 user feature.
```

### Bash Action Format
```markdown
## Auto-Captured: Command Executed

**Command:** `git commit -m "Add user authentication flow"`
**Date:** 2026-03-09
**Exit Code:** 0
**Significance:** 80 (high threshold)
**Sprint:** 3

**Output:**
```
[main 3a8f9c2] Add user authentication flow
 5 files changed, 234 insertions(+), 12 deletions(-)
```

**Context:** Completed authentication setup for Sprint 3.
```

## Capture Destination Logic

Auto-captured actions are saved to different memory locations based on category:

| Tool | Default Category | Destination |
|------|-----------------|-------------|
| Edit (source code) | PATTERN | `patterns.md` |
| Edit (config) | DECISION | `decisions.md` |
| Write (new component) | PATTERN | `patterns.md` |
| Write (new config) | FACT | `product.md` |
| Bash (git commit) | SPRINT-NOTE | `sprints/sprint-N.md` |
| Bash (npm install) | FACT | `product.md` (Tech Stack) |
| Bash (deploy) | SPRINT-NOTE | `sprints/sprint-N.md` |

Category is detected using signal keywords from `config.json`:
- Decision: "decided", "chose", "selected"
- Pattern: "pattern", "convention", "always"
- Sprint: "completed", "done", "shipped"
- Fact: "use", "built with", "powered by"

## Deduplication

Auto-capture checks for duplicates before saving:

```typescript
function shouldCapture(newAction: Action, recentActions: Action[]): boolean {
  // Check last 10 auto-captured actions
  for (const existing of recentActions.slice(-10)) {
    // Same file and similar content within 5 minutes
    if (existing.file === newAction.file &&
        existing.timestamp - newAction.timestamp < 5 * 60 * 1000 &&
        similarity(existing.content, newAction.content) > 0.8) {
      return false; // Duplicate
    }
  }
  return true;
}
```

## Performance Considerations

Auto-capture adds minimal overhead:
- Config read: ~5ms (cached in memory)
- Significance calculation: ~10-20ms
- File write (async): ~50ms (non-blocking)

Total: ~15-30ms added to each tool operation (negligible).

## Disabling Per-Session

Users can temporarily disable auto-capture without changing config:

```
Tell Claude: "disable auto-capture for this session"
→ Claude sets a session flag, skips auto-capture checks
→ Resets on new session

Tell Claude: "re-enable auto-capture"
→ Resumes auto-capture
```

This is useful for exploratory work where you don't want noisy captures.

## Testing Auto-Capture

To test if auto-capture is working:

1. Enable auto-capture: `enable auto-capture`
2. Edit a significant file (e.g., `src/components/Header.tsx`)
3. Check sprint notes: `show sprint notes`
4. Verify the edit appears in the captured actions

If it doesn't appear:
- Check threshold (may be too high)
- Check excludePatterns (file may be excluded)
- Check tool is enabled in config
- Check action scored above threshold (ask Claude to explain scoring)

## Future Enhancements

Planned features for auto-capture integration:
- **Smart batching:** Group related actions (e.g., multiple edits in same feature)
- **Context awareness:** Higher scores for actions related to current sprint goals
- **User feedback loop:** "Was this capture useful?" to tune threshold
- **Custom rules:** User-defined significance rules per project
