# Auto-Capture Significance Rules

## Overview
This document defines how auto-capture determines if a tool action is "significant" enough to capture automatically.

## Significance Scoring

Each tool action gets a score from 0-100. The threshold determines the cutoff:
- **Low threshold:** Capture actions with score ≥ 30
- **Medium threshold:** Capture actions with score ≥ 50 (default)
- **High threshold:** Capture actions with score ≥ 70

## Edit Tool Scoring

File edits are scored based on:

### Base Score by File Type
- Source code (src/, lib/, components/): **+30**
- Configuration (tsconfig, package.json, drizzle.config): **+40**
- Tests (*.test.*, *.spec.*): **+20**
- Documentation (README, docs/): **+15**
- Other: **+10**

### Modification Size
- Large change (>50 lines): **+30**
- Medium change (15-50 lines): **+20**
- Small change (5-15 lines): **+10**
- Tiny change (<5 lines): **+5**

### Content Analysis
- Contains "TODO" → **+5**
- Contains "FIXME" → **+10**
- Adds new function/class → **+25**
- Removes function/class → **+20**
- Changes imports/exports → **+15**
- Formatting only (whitespace, prettier) → **-20**

### Example Scores
```
Edit src/components/Button.tsx (add new prop, 8 lines):
  Base: 30 (source code)
  Size: 10 (small change)
  Content: 15 (changes exports)
  Total: 55 → CAPTURED (medium threshold)

Edit package.json (formatting, 2 lines):
  Base: 40 (config)
  Size: 5 (tiny)
  Content: -20 (formatting)
  Total: 25 → NOT CAPTURED (below medium threshold)
```

## Write Tool Scoring

New file creation is scored based on:

### Base Score by File Type
- New component/module: **+60**
- New config file: **+50**
- New test file: **+40**
- New utility/helper: **+35**
- Migration/schema file: **+70**
- Documentation: **+30**

### File Size
- >100 lines: **+20**
- 50-100 lines: **+15**
- 20-50 lines: **+10**
- <20 lines: **+5**

### Auto-Excluded (score 0)
- Lock files (package-lock.json, yarn.lock)
- Log files (*.log)
- Temporary files (.tmp, .cache)
- Build artifacts (dist/, build/)
- Files matching excludePatterns

### Example Scores
```
Write src/lib/database.ts (new 45 lines):
  Base: 35 (utility)
  Size: 10 (20-50 lines)
  Total: 45 → NOT CAPTURED (medium threshold)

Write src/db/schema.ts (migration, 30 lines):
  Base: 70 (migration)
  Size: 10 (20-50 lines)
  Total: 80 → CAPTURED (even high threshold)

Write package-lock.json:
  Auto-excluded: 0 → NOT CAPTURED
```

## Bash Tool Scoring

Command execution is scored based on command type:

### High-Significance Commands (score 70+)
- `git commit -m "..."`: **80** (captures commit message)
- `git push`: **75** (deployment action)
- `npm publish`, `yarn publish`: **90** (release)
- Production deploy commands: **85**

### Medium-Significance Commands (score 40-60)
- `npm install <package>`: **55** (adds dependency)
- `yarn add <package>`: **55**
- `pnpm add <package>`: **55**
- `npm run test`: **50** (test execution)
- `npm run build`: **45** (build action)
- Database migrations: **60**

### Low-Significance Commands (score 20-35)
- `npm install` (no package): **30** (general install)
- `npm start`, `npm run dev`: **20** (dev server)
- `npm run lint`: **25**
- File operations (cp, mv): **15**

### Auto-Excluded (score 0)
- `ls`, `pwd`, `cd` (navigation)
- `cat`, `less`, `head`, `tail` (reading)
- `echo` (output only)
- Commands in excludePatterns

### Example Scores
```
bash: git commit -m "Add user authentication"
  Base: 80 (commit)
  Total: 80 → CAPTURED (all thresholds)

bash: npm install react
  Base: 55 (add package)
  Total: 55 → CAPTURED (low/medium, not high)

bash: npm start
  Base: 20 (dev server)
  Total: 20 → NOT CAPTURED (below medium threshold)
```

## Context Boosters

Certain contexts increase the score by +10-20:

- During active sprint → **+10**
- File mentioned in recent decisions → **+15**
- Part of pattern being established → **+15**
- Related to current sprint goal → **+20**

## Practical Threshold Guide

### When to Use Low (≥30)
- Early in project (want comprehensive history)
- Learning phase (want to see all changes)
- Small team where noise is manageable

Captures: Most file edits, all package installs, most git actions

### When to Use Medium (≥50) — Default
- Active development (want significant changes)
- Balance between coverage and noise
- Medium-to-large team

Captures: Important edits, new files, git commits, package additions

### When to Use High (≥70)
- Mature project (only major changes)
- Large team (minimize noise)
- Focus on architecture decisions only

Captures: New components, migrations, commits, major refactors

## Adjusting for Your Project

If you find auto-capture is:
- **Too noisy:** Increase threshold or add more excludePatterns
- **Missing important actions:** Decrease threshold or enable more tools
- **Capturing wrong things:** Review excludePatterns and tool settings

Use "show recent captures" to audit what's being saved and tune accordingly.
