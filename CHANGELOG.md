# Changelog

All notable changes to super-memory-pluggin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
