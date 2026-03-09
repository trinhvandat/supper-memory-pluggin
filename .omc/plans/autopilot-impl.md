# Implementation Plan: super-memory-pluggin v1.2.0

> Created: 2026-03-09
> Source: .omc/autopilot/spec.md

---

## Overview

Implement a Claude Code plugin with 5 skills for persistent product memory across sessions.

---

## Task Breakdown

### Phase 1: Core Structure (4 files)

| Task | File | Complexity | Dependencies |
|------|------|------------|--------------|
| T1.1 | `.claude-plugin/plugin.json` | Low | None |
| T1.2 | `manifest.json` | Low | None |
| T1.3 | `README.md` | Low | None |
| T1.4 | `LICENSE` | Low | None |
| T1.5 | `CHANGELOG.md` | Low | None |

### Phase 2: memory-init Skill (6 files)

| Task | File | Complexity | Dependencies |
|------|------|------------|--------------|
| T2.1 | `skills/memory-init/SKILL.md` | High | T1.x |
| T2.2 | `skills/memory-init/references/local-mode-guide.md` | Medium | None |
| T2.3 | `skills/memory-init/references/supermemory-guide.md` | Medium | None |
| T2.4 | `skills/memory-init/assets/product.md.template` | Low | None |
| T2.5 | `skills/memory-init/assets/config.json.template` | Low | None |
| T2.6 | `skills/memory-init/evals/evals.json` | Low | T2.1 |

### Phase 3: memory-capture Skill (3 files)

| Task | File | Complexity | Dependencies |
|------|------|------------|--------------|
| T3.1 | `skills/memory-capture/SKILL.md` | High | T1.x |
| T3.2 | `skills/memory-capture/references/capture-patterns.md` | Medium | None |
| T3.3 | `skills/memory-capture/evals/evals.json` | Low | T3.1 |

### Phase 4: memory-load Skill (3 files)

| Task | File | Complexity | Dependencies |
|------|------|------------|--------------|
| T4.1 | `skills/memory-load/SKILL.md` | High | T1.x |
| T4.2 | `skills/memory-load/references/context-injection.md` | Medium | None |
| T4.3 | `skills/memory-load/evals/evals.json` | Low | T4.1 |

### Phase 5: memory-query Skill (3 files)

| Task | File | Complexity | Dependencies |
|------|------|------------|--------------|
| T5.1 | `skills/memory-query/SKILL.md` | High | T1.x |
| T5.2 | `skills/memory-query/references/search-strategies.md` | Medium | None |
| T5.3 | `skills/memory-query/evals/evals.json` | Low | T5.1 |

### Phase 6: memory-sprint Skill (3 files)

| Task | File | Complexity | Dependencies |
|------|------|------------|--------------|
| T6.1 | `skills/memory-sprint/SKILL.md` | High | T1.x |
| T6.2 | `skills/memory-sprint/references/sprint-templates.md` | Medium | None |
| T6.3 | `skills/memory-sprint/evals/evals.json` | Low | T6.1 |

---

## Execution Strategy

### Parallel Group 1 (Core + References)
Execute in parallel - no dependencies:
- T1.1, T1.2, T1.3, T1.4, T1.5 (core files)
- T2.2, T2.3, T2.4, T2.5 (memory-init references/assets)
- T3.2 (memory-capture reference)
- T4.2 (memory-load reference)
- T5.2 (memory-query reference)
- T6.2 (memory-sprint reference)

### Parallel Group 2 (SKILL.md files)
After Group 1, execute in parallel:
- T2.1 (memory-init SKILL.md)
- T3.1 (memory-capture SKILL.md)
- T4.1 (memory-load SKILL.md)
- T5.1 (memory-query SKILL.md)
- T6.1 (memory-sprint SKILL.md)

### Parallel Group 3 (Evals)
After Group 2:
- T2.6, T3.3, T4.3, T5.3, T6.3 (all evals)

---

## File Contents Summary

### plugin.json
```json
{
  "name": "super-memory-pluggin",
  "version": "1.2.0",
  "description": "Persistent product memory for Claude Code. Solve context window amnesia across sprints.",
  "author": { "name": "...", "email": "..." },
  "skills": ["skills/memory-init", "skills/memory-capture", "skills/memory-load", "skills/memory-query", "skills/memory-sprint"]
}
```

### manifest.json
Registry of 5 skills with descriptions and trigger phrases.

### Each SKILL.md
- Frontmatter (name, description, version)
- Purpose section
- Prerequisites
- Workflow with numbered steps
- Decision trees
- Checkpoints
- Error handling
- References section

### Each reference file
- Detailed guidance for specific aspects
- < 300 lines each
- Loaded on-demand by SKILL.md

### Each evals.json
- 5 test prompts per skill
- Expected outputs
- Edge case coverage

---

## Quality Gates

Before Phase 3 (QA):
- [ ] All 22 files created
- [ ] All SKILL.md < 500 lines
- [ ] All references < 300 lines
- [ ] manifest.json lists all 5 skills
- [ ] plugin.json has correct structure

---

## Estimated Effort

| Phase | Files | Estimated Time |
|-------|-------|----------------|
| Phase 1 | 5 | 5 min |
| Phase 2 | 6 | 15 min |
| Phase 3 | 3 | 10 min |
| Phase 4 | 3 | 10 min |
| Phase 5 | 3 | 10 min |
| Phase 6 | 3 | 10 min |
| **Total** | **23** | **~60 min** |
