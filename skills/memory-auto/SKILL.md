---
name: memory-auto
description: "Configure automatic capture of significant tool actions like Edit, Write, and Bash commands. Enable or disable auto-capture, customize which tools and commands are tracked. Use when saying 'enable auto-capture', 'disable auto-capture', 'show auto-capture settings', 'configure auto memory', 'what's being captured automatically', or 'auto memory settings'."
version: 1.0.0
---

# Memory Auto-Capture Configuration

## Purpose
Configure which tool actions are automatically captured to product memory. Eliminates manual "remember this" for repetitive actions like file edits, installs, and git commits. Takes < 2 minutes to configure.

## Prerequisites
- `.supermemory/` directory initialized (run `memory-init` first)
- Understanding of which actions you want tracked

## Workflow — Follow these steps IN ORDER

### Step 1: Validate Setup (DO NOT SKIP)

Check if `.supermemory/config.json` exists.

```
IF .supermemory/config.json does NOT exist:
  → STOP. Tell user: "Product memory not initialized.
    Say 'init product memory' to set it up first."
  → Do NOT proceed.
```

Read config.json to get current autoCapture settings.

### Step 2: Parse User Intent

Determine what the user wants to do:

```
Parse user message for intent:

IF contains "enable" OR "turn on" OR "activate" OR "start auto":
  → Intent: ENABLE auto-capture
  → Go to Step 3a

ELSE IF contains "disable" OR "turn off" OR "deactivate" OR "stop auto":
  → Intent: DISABLE auto-capture
  → Go to Step 3b

ELSE IF contains "show" OR "display" OR "what's" OR "settings" OR "status":
  → Intent: SHOW current settings
  → Go to Step 3c

ELSE IF contains "configure" OR "customize" OR "change" OR "modify" OR "setup":
  → Intent: CONFIGURE tools/commands
  → Go to Step 3d

ELSE:
  → Ask: "What would you like to do with auto-capture?
    A) Enable it
    B) Disable it
    C) Show current settings
    D) Configure which tools to track"
  → Wait for response, then route to appropriate step.
```

### Step 3a: Enable Auto-Capture

```
Read current config.json.

Set autoCapture.enabled = true.

IF this is the first time enabling:
  → Tell user:
    "Auto-capture enabled. I'll now automatically track:

    📝 File edits (Edit tool)
    📄 New files (Write tool)
    🔧 Key commands (git, npm/yarn/pnpm install, test)

    You can customize which tools are tracked with 'configure auto-capture'.
    Tracked actions appear in sprint notes and memory context."

ELSE (was previously enabled):
  → Tell user: "Auto-capture re-enabled with existing settings."

Write updated config.json.
```

Go to Step 4 (Confirm Changes).

### Step 3b: Disable Auto-Capture

```
Read current config.json.

Set autoCapture.enabled = false.

Tell user:
  "Auto-capture disabled. I'll no longer automatically track tool actions.
  You can still manually capture with 'remember this' or 'capture: [content]'.

  To re-enable: say 'enable auto-capture'."

Write updated config.json.
```

Go to Step 4 (Confirm Changes).

### Step 3c: Show Current Settings

Read config.json autoCapture section and present in human-readable format:

```markdown
## Auto-Capture Settings

**Status:** [Enabled / Disabled]

### Tracked Tools

**Edit (file modifications):** [✓ Enabled / ✗ Disabled]
- Captures significant code changes to existing files

**Write (new files):** [✓ Enabled / ✗ Disabled]
- Captures creation of new files (excluding temp/log/lock files)

**Bash (commands):** [✓ Enabled / ✗ Disabled]
  - git commit: [✓ / ✗]
  - git push: [✓ / ✗]
  - npm/yarn/pnpm install: [✓ / ✗]
  - test commands: [✓ / ✗]
  - build commands: [✓ / ✗]
  - start commands: [✓ / ✗]

### Exclusion Patterns
[List excludePatterns, one per line]
- node_modules/**
- .git/**
- *.lock
- ...

### Thresholds
- Significance: [low / medium / high]
- Session retention: [N] sprints
- Digest retention: [N] days

---
To modify these settings: "configure auto-capture"
To enable/disable: "enable auto-capture" or "disable auto-capture"
```

STOP here. Do not proceed to Step 4.

### Step 3d: Configure Tools/Commands

Interactive configuration flow:

```
Ask user: "What would you like to configure?"

A) Which tools to track (Edit / Write / Bash)
B) Which Bash commands to track
C) Exclusion patterns
D) Significance threshold

Wait for response.
```

#### Option A: Configure Tools

```
Current settings:
- Edit tool: [Enabled/Disabled]
- Write tool: [Enabled/Disabled]
- Bash tool: [Enabled/Disabled]

Which tools should auto-capture track? (respond with letters or names)
A) Edit only
B) Write only
C) Bash only
D) Edit + Write
E) Edit + Bash
F) All three
G) None (disable all)

Wait for response.

Update config.json tools section based on choice.
Tell user: "Updated tool tracking settings."
```

#### Option B: Configure Bash Commands

```
IF Bash tool is disabled:
  → "Bash tool is currently disabled. Enable it first? (yes/no)"
  → IF yes: enable Bash, then proceed
  → IF no: STOP

Current Bash command tracking:
- git commit: [✓/✗]
- git push: [✓/✗]
- npm/yarn/pnpm install: [✓/✗]
- test commands: [✓/✗]
- build commands: [✓/✗]
- start commands: [✓/✗]

Which commands should be tracked?
(You can say "enable git", "disable build", "track only git and test", etc.)

Wait for response.

Parse response for command names and enable/disable actions.
Update config.json autoCapture.tools.Bash.commands section.
Tell user: "Updated Bash command tracking."
```

#### Option C: Configure Exclusion Patterns

```
Current exclusion patterns:
[List current excludePatterns]

These patterns prevent certain files from being auto-captured.

Options:
A) Add a pattern (e.g., "add *.test.ts")
B) Remove a pattern
C) Reset to defaults
D) Keep as is

Wait for response.

IF A: Ask "Pattern to add? (use glob syntax like *.log or test/**)"
      → Add to excludePatterns array

IF B: Show list with numbers, ask which to remove
      → Remove selected pattern

IF C: Replace with default patterns
      → Confirm: "Reset to default exclusions? (yes/no)"

Update config.json.
```

#### Option D: Configure Significance Threshold

```
Significance threshold determines how important an action must be to auto-capture.

Current: [low / medium / high]

A) Low - capture most actions (noisy, comprehensive)
B) Medium - balance between noise and coverage (recommended)
C) High - only capture clearly significant actions (quiet, minimal)

What level would you like? (A/B/C or low/medium/high)

Wait for response.

Update config.json autoCapture.significanceThreshold.
Tell user: "Threshold updated to [level]."
```

Go to Step 4 (Confirm Changes).

### Step 4: Confirm Changes and Write

```
Read full config.json.
Validate the autoCapture section structure.

IF validation fails:
  → Tell user: "Configuration structure is invalid. Please re-run 'init product memory'."
  → STOP.

Write updated config.json with proper formatting (2-space indent).

Tell user:
  "✓ Auto-capture settings saved.

  Changes will take effect immediately. Test with:
  - Edit a file → I'll note the change
  - Run 'git commit' → I'll capture the commit
  - Install a package → I'll remember the addition"
```

### Step 5: Offer Guidance (if enabled)

```
IF auto-capture was just enabled AND user is new to this feature:

  Tell user:
    "💡 Auto-capture tips:

    1. Edits to significant files (src/, components/, lib/) are captured
    2. Temporary files (logs, lock files) are ignored
    3. Captured actions appear in sprint notes for context
    4. Adjust sensitivity with 'configure auto-capture threshold'

    You can view captured actions with 'show sprint notes' or 'load context'."
```

## Common Gotchas

- **Noisy captures:** If too many actions are captured, increase significance threshold to "high"
- **Missing captures:** If expected actions aren't captured, check excludePatterns aren't too broad
- **Config corruption:** Always validate JSON structure before writing
- **Bash commands not matching:** Commands are matched by substring (e.g., "npm install" matches "npm install react")

## Error Handling

| Error | Level | Action |
|-------|-------|--------|
| No `.supermemory/` | BLOCKING | "Run 'init product memory' first." |
| Invalid config.json | BLOCKING | "Config file corrupted. Re-run 'init product memory'." |
| Malformed JSON after edit | BLOCKING | "Invalid JSON structure. Reverting changes." |
| Unknown tool name | WARNING | "Tool '[name]' not recognized. Valid: Edit, Write, Bash." |
| Invalid threshold | WARNING | "Threshold must be low/medium/high. Using 'medium'." |

## Auto-Capture Logic (Implementation Notes)

When auto-capture is enabled, other skills check this config:

```
Before tool action (Edit/Write/Bash):
1. Read config.json → check autoCapture.enabled
2. IF enabled:
   - Check if tool is in autoCapture.tools and enabled
   - For Bash: check if command substring matches enabled commands
   - Check if file path matches excludePatterns (Write/Edit only)
   - Check significance against threshold
3. IF all checks pass:
   - Queue action for capture after tool completes
   - On success: auto-capture to sprint notes or decisions
   - On failure: skip capture (failed actions not significant)
```

This skill ONLY configures the settings. Actual capture logic is in other skills.

## References
- Read `references/auto-capture-rules.md` for detailed significance scoring rules
- Read `references/tool-integration.md` for how auto-capture integrates with Edit/Write/Bash

## Version History

**v1.0.0 (2026-03-09)**
- Initial release
- Support for Edit, Write, Bash tool configuration
- Exclusion patterns and significance thresholds
- Interactive configuration flows
