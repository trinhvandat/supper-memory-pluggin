# Changelog

All notable changes to super-memory-pluggin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-03-09

### Added

**New Skills:**
- **memory-auto**: Configure automatic capture of significant tool actions (Edit, Write, Bash). Enable/disable auto-capture, customize which tools/commands are tracked.
- **memory-capture-event**: SYSTEM SKILL that processes PostToolUse hook events and writes to `.supermemory/events/`. Implements significance classification, deduplication, and auto-promotion to decisions.md for high-importance events.
- **memory-preferences**: Manage learned developer preferences. View confidence scores, update preferences manually, or reset to relearn.

**Auto-Capture System:**
- Automatic capture of Edit tool actions (file modifications)
- Automatic capture of Write tool actions (new file creation)
- Selective Bash capture (git commit, test, install commands)
- Significance classification (LOW/MEDIUM/HIGH)
- HIGH-significance events auto-promote to decisions.md
- Deduplication within 60-second window
- Exclude patterns for node_modules, .git, .env, etc.
- Event storage in `.supermemory/events/` with session logs

**Auto-Load Enhancement:**
- `--auto` flag for silent context injection
- Preferences now included in context assembly (10% token budget)
- Silent mode skips confirmation messages

**Preferences Tracking:**
- `.supermemory/preferences.json` for persistent preferences
- Confidence scoring (0.5 to 1.0)
- Categories: codingStyle, toolPreferences, architectureChoices, namingConventions
- Manual override sets confidence to 1.0

**Expanded Signal Keywords:**
- Explicit capture: remember, capture, save, note, record, log this, store this, keep track, don't forget, jot down
- Decision signals: decided, chose, selected, picked, went with, opted for, settling on, concluded
- Pattern signals: pattern, convention, standard, always use, best practice, the way we do, our approach
- Sprint signals: completed, done, shipped, finished, delivered, released, launched, merged, deployed
- Fact signals: we use, built with, powered by, our setup, configured with

**False Positive Prevention:**
- Signal keyword must be at sentence start or after colon
- Skip keywords inside code blocks or quoted text
- "I forget the exact number" does NOT trigger capture

### Changed

- **memory-init**: Added Step 7a for autoCapture setup, creates events/ directory and preferences.json
- **memory-capture**: Expanded trigger keywords, added Step 3a for false positive prevention
- **memory-load**: Added --auto flag, preferences in context, silent mode
- **config.json**: Extended schema with autoCapture, signalKeywords, preferences sections
- Version bump: 1.3.0 → 2.0.0

### Files Structure

New directory structure under `.supermemory/`:
```
.supermemory/
├── config.json         # Extended with autoCapture, signalKeywords, preferences
├── preferences.json    # NEW: Developer preferences
├── events/             # NEW: Auto-captured events
│   ├── index.json
│   └── session-*.md
├── product.md
├── decisions.md
├── patterns.md
└── sprints/
```

## [1.2.0] - 2026-03-09

### Added
- Initial release with 5 skills
- **memory-init**: Initialize product memory with local/supermemory/hybrid modes
- **memory-capture**: Save decisions, patterns, facts, and sprint notes
- **memory-load**: Auto-inject context on session start
- **memory-query**: Natural language search across product history
- **memory-sprint**: Sprint lifecycle management (start/end/summary)
- Local markdown storage (`.supermemory/` directory)
- Supermemory cloud API integration for semantic search
- Hybrid mode with local-first writes and cloud sync
- Token budget management for context injection
- Gitignore configuration for API key security

### Security
- API keys stored in gitignored config.json
- Sensitive content detection before cloud upload
- containerTags for project data isolation
