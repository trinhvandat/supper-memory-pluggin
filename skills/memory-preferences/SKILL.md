---
name: memory-preferences
description: "Manage learned developer preferences and coding patterns. View, update, or reset preferences for personalized assistance. Use when asking 'show my preferences', 'what patterns have you learned', 'update preference', 'reset preferences', 'my coding style', 'what do you know about my style'."
version: 1.0.0
---

# Memory Preferences

## Purpose
View and manage Claude's learned preferences about your coding style, tool choices, and architecture patterns. Enables personalized assistance based on observed behavior. Takes < 2 minutes per action.

## Prerequisites
- `.supermemory/` directory initialized (run `memory-init` first)
- Optional: preferences.json exists (created automatically on first use)

## Workflow — Follow these steps IN ORDER

### Step 1: Validate Setup (DO NOT SKIP)

Check if `.supermemory/config.json` exists.

```
IF .supermemory/config.json does NOT exist:
  → STOP. Tell user: "Product memory not initialized.
    Say 'init product memory' to set it up first."
  → Do NOT proceed.
```

Read config.json to verify the project is initialized.

### Step 2: Detect User Intent

Parse the user's message to determine what action they want:

```
IF message contains "show/view/display/what are" + "preference":
  → Action: SHOW_PREFERENCES
  → Go to Step 3a

ELSE IF message contains "update/change/set/modify" + "preference":
  → Action: UPDATE_PREFERENCE
  → Go to Step 3b

ELSE IF message contains "reset/clear/delete" + "preference":
  → Action: RESET_PREFERENCES
  → Go to Step 3c

ELSE IF message contains "my coding style/patterns":
  → Action: SHOW_PREFERENCES (focus on codingStyle category)
  → Go to Step 3a

ELSE:
  → Ask user: "What would you like to do with preferences?
    A) Show my current preferences
    B) Update a preference
    C) Reset all preferences"
  → Wait for response, then route accordingly
```

### Step 3a: Show Preferences

Check if `.supermemory/preferences.json` exists.

```
IF preferences.json does NOT exist:
  → Tell user: "No preferences captured yet.
    As I observe your coding patterns, I'll learn and save your preferences here.
    You can also manually set preferences with 'update preference'."
  → STOP here.
```

Read preferences.json and parse the structure.

Display preferences grouped by category with confidence scores:

```markdown
## Your Coding Preferences

For each category (Coding Style, Tool Preferences, Architecture, Naming):
- List each preference with value and confidence score
- Show category average confidence
- Include confidence guide: 1.0=Manual, 0.90-0.95=Highly confident, 0.70-0.89=Confident, 0.50-0.69=Tentative
- Show last updated timestamp
```

Tell user:
```
What's next?
- "update preference: [key] = [value]" → change a preference
- "reset preferences" → clear all and start fresh
- "explain [preference]" → why this preference matters
```

### Step 3b: Update Preference

Check if preferences.json exists. If not, create from template:

```json
{
  "version": "2.0.0",
  "lastUpdated": "[current ISO datetime]",
  "preferences": {
    "codingStyle": {},
    "toolPreferences": {},
    "architectureChoices": {},
    "namingConventions": {}
  }
}
```

Ask which preference to update. Accept structured format ("update category.key = value") or natural language ("I prefer single quotes"). Wait for user response.

Parse the preference update:
- Extract category, key, and value from natural language or structured format
- Examples: "I prefer single quotes" → codingStyle.quotes = single
- "update packageManager = pnpm" → toolPreferences.packageManager = pnpm

Validate the value against allowed values (see Preference Categories section).
If invalid, ask: "Did you mean one of these: [list valid values]?"

Read preferences.json, update the specific preference:

```json
{
  "preferences": {
    "[category]": {
      "[key]": {
        "value": "[new value]",
        "confidence": 1.0,
        "source": "manual",
        "updatedAt": "[current ISO datetime]"
      }
    }
  }
}
```

Write back to preferences.json with updated lastUpdated timestamp.

Confirm to user:

```
✓ Updated [category].[key] = [value] (confidence: 1.0)

I'll now apply this preference in all future code generation.
Your manual preferences always take priority over observed patterns.
```

### Step 3c: Reset Preferences

Ask for confirmation:

```
⚠️  This will delete ALL saved preferences.

Are you sure you want to reset? (yes/no)

If you want to remove just one preference, say:
"remove preference [category].[key]"
```

Wait for user response.

```
IF user confirms (yes/y):
  → Delete .supermemory/preferences.json
  → Tell user: "✓ All preferences cleared. I'll start learning fresh."

IF user declines (no/n):
  → Tell user: "Preferences kept unchanged."
  → STOP

IF user says "remove preference [category].[key]":
  → Remove just that one preference from the JSON
  → Write back to preferences.json
  → Tell user: "✓ Removed [category].[key]. Other preferences kept."
```

### Step 4: Handle Edge Cases

**If preferences.json is corrupted:** Offer to reset, show file, or cancel.

**If preferences.json is very old (> 6 months):** Warn user and offer to keep, review, or reset.

## Preference Categories

### codingStyle
- **indentation**: tabs / spaces-2 / spaces-4
- **quotes**: single / double
- **semicolons**: always / never
- **lineLength**: 80 / 100 / 120 / unlimited

### toolPreferences
- **packageManager**: npm / yarn / pnpm / bun
- **testRunner**: jest / vitest / mocha / ava / none
- **linter**: eslint / biome / none

### architectureChoices
- **stateManagement**: zustand / redux / jotai / context / none
- **orm**: drizzle / prisma / kysely / none
- **styling**: tailwind / css-modules / styled-components / vanilla-css

### namingConventions
- **components**: PascalCase / kebab-case
- **functions**: camelCase / snake_case
- **files**: kebab-case / camelCase / snake_case

## Confidence Scoring

Confidence scores indicate how certain Claude is about each preference:

```
Manual override (user explicitly sets): 1.0 (locked)
Observed 10+ times: 0.90-0.95
Observed 5-9 times: 0.70-0.89
Observed 2-4 times: 0.50-0.69
Observed once: Start at 0.5

Each new observation: +0.05 (capped at 0.95)
Manual override: Set to 1.0 and lock
```

When generating code, Claude prioritizes preferences by confidence score (higher = stronger preference).

## Common Gotchas

- **Empty preferences:** First-time users won't have preferences.json — this is normal
- **Conflicting preferences:** If project uses spaces but user prefers tabs, ask which to follow
- **Team projects:** Preferences are project-specific in `.supermemory/` — can differ per project
- **Git tracking:** preferences.json is NOT in .gitignore by default — team can share preferences

## Error Handling

| Error | Level | Action |
|-------|-------|--------|
| No `.supermemory/` | BLOCKING | "Run 'init product memory' first." |
| preferences.json corrupted | WARNING | Offer to reset or repair |
| Invalid preference value | BLOCKING | "Valid values are: [list]" |
| preferences.json > 500 lines | INFO | "Large preferences file. Consider cleanup." |

## References
- Preferences are stored in `.supermemory/preferences.json`
- Schema follows config v2.0 structure with nested objects
- Confidence scores auto-increment as patterns are observed
- Manual overrides (confidence: 1.0) always take priority
