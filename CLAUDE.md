# CLAUDE.md — Plugin Development Instructions

> Claude Code reads this file automatically when entering the project directory.
> All configuration is in the CONFIG block below — edit ONLY that block.

---

## CONFIG — Edit these values once, everything below uses them automatically

```yaml
blueprint_path: /Users/dat.trinhvan/Workspaces/Projects/shipwithai-plugin
plugin_name: super-memory-pluggin
plugin_version: 1.0.0
domain: memory
target_user: Engineer
framework: Next.js 14+ App Router
orm: Drizzle
auth: Better Auth
language: TypeScript (strict mode)
styling: Tailwind CSS + shadcn/ui
```

> After copying this template, edit ONLY the yaml block above.
> Claude Code will read these values and apply them everywhere.

---

## Blueprints — Read Before Any Work

The blueprint documents are located at the `blueprint_path` defined in CONFIG above.

Before writing ANY code, creating ANY file, or making ANY changes:

### For NEW plugin/skill:
1. Read `plugin-blueprint-standard.md` from the blueprint path — structure, specs, file formats
2. Read `plugin-blueprint-advanced.md` from the blueprint path — prompt engineering, testing, errors

### For UPDATING existing plugin/skill:
1. Read `UPDATE-WORKFLOW.md` from the blueprint path — audit, impact analysis, safety rules
2. Read `plugin-blueprint-advanced.md` — Section IV (Error Handling), Section IX (Conflicts)
3. Read ALL existing SKILL.md files in this project to understand current state

### For PLANNING product strategy:
1. Read `shipwithai-product-strategy.md` from the blueprint path
2. Read `shipwithai-vision-strategy.md` from the blueprint path

All blueprint files are in the `en/` subdirectory of the blueprint path.
Example: if blueprint_path is `~/shipwithai-blueprints`, then read
`~/shipwithai-blueprints/en/plugin-blueprint-standard.md`.

---

## Plan Before Execute — Mandatory

After reading the blueprints, you MUST create a plan BEFORE writing any code.

### Step 1: Analyze the Request
Categorize what is being asked:
- [ ] New plugin from scratch
- [ ] New skill added to existing plugin
- [ ] Update/fix existing skill
- [ ] Restructure/refactor

### Step 2: Create PLAN.md
Create `PLAN.md` in the project root. Use the `PLAN.md.template` from the
blueprint templates directory as the base structure. Fill in all sections.

Key sections the plan must include:
- Objective (what and why)
- Blueprint compliance check
- Scope (files to create, modify, NOT touch)
- Skill design (target user, triggers, input/output, errors)
- Testing plan (5+ test prompts)
- Checklist before implementation

### Step 3: Wait for Approval
Present the plan to the user. Do NOT proceed until the user confirms.

### Step 4: Execute
Follow the plan step by step. Update PLAN.md with completion status after each step.

---

## Project Context

### Plugin Identity
Read from CONFIG block above: plugin_name, plugin_version, domain, target_user.

### Shared Conventions
Read from CONFIG block above: framework, orm, auth, language, styling.
Package manager: auto-detect from lockfile (npm/yarn/pnpm/bun).

### File Locations
- Database schema: `src/db/schema.ts`
- Database client: `src/db/index.ts`
- Auth config: `src/lib/auth.ts`
- Payment config: `src/lib/payment.ts`
- Email config: `src/lib/email.ts`
- Environment: `.env` and `.env.example`

### Naming Rules
- Skill directories: lowercase with dashes (e.g., `auth-setup`)
- SKILL.md: always uppercase
- Reference files: lowercase with dashes (e.g., `better-auth-guide.md`)
- Database tables: plural, camelCase (e.g., `users`, `userSessions`)
- Env vars: UPPER_SNAKE_CASE (e.g., `DATABASE_URL`)

### Quality Standards
- SKILL.md: < 500 lines (ideal < 300)
- Description: < 200 characters, include trigger phrases
- References: < 300 lines each, lazy-loaded only when needed
- Every skill: must have evals/evals.json with 5+ test prompts
- Every skill: must be tested on 2+ real projects before shipping
- Code examples in SKILL.md: < 20 lines. Full templates go in assets/

---

## Workflow Enforcement

### NEVER do without a plan:
- Create a new skill
- Modify an existing SKILL.md
- Add a new reference file
- Change the plugin structure
- Add new dependencies

### OK without a plan:
- Fix typos (< 3 characters)
- Update version numbers
- Add comments
- Read/analyze files

### After Implementation:
1. Run quality checklist (blueprint-standard Section XI)
2. Verify all references link correctly
3. Test the skill with at least 2 different prompts
4. Update CHANGELOG.md
5. Update manifest.json if skills were added/removed

---

## Update Protocol — For Existing Plugins

When asked to UPDATE, FIX, IMPROVE, or MODIFY anything in this plugin,
follow this protocol INSTEAD of the new-creation workflow.

Read `UPDATE-WORKFLOW.md` from the blueprint path for detailed guidance.

### Step 1: AUDIT (mandatory, every time)
Before proposing ANY changes, read ALL of these:
- Every SKILL.md in skills/
- manifest.json
- CHANGELOG.md
- plugin.json
- CLAUDE.md (this file)

Produce an audit summary:
```
Skills inventory: [name] v[version] — [lines] lines — [status]
Dependency map: [skill A] → depends on → [skill B]
Issues detected: [any problems found]
```

### Step 2: IMPACT ANALYSIS (mandatory)
For every proposed change, answer:
- Which files will be MODIFIED? (list each + what changes)
- Which files will be CREATED? (list each + purpose)
- Which files will NOT be touched? (list each + why)
- Which OTHER skills are AFFECTED?
- Is this BACKWARD COMPATIBLE?

### Step 3: CREATE UPDATE PLAN
Create or update `PLAN.md` with:
- Current state summary (from audit)
- Impact analysis
- Regression test prompts (existing functionality still works)
- New feature test prompts (the change works)
- Version bump: patch (fix) / minor (feature) / major (breaking)

### Step 4: WAIT for user approval

### Step 5: EXECUTE with safety rules
```
RULE 1: Read before write — ALWAYS read a file before modifying it
RULE 2: Edit, don't rewrite — Change specific sections, not whole files
RULE 3: One file at a time — Modify → verify → next file
RULE 4: Test after each change — Don't batch all changes
RULE 5: Stay in scope — Don't fix unrelated things
```

### Step 6: POST-UPDATE VERIFICATION
1. Run regression tests
2. Run new feature tests
3. Check all reference links still valid
4. Update CHANGELOG.md
5. Bump version in plugin.json
6. Update manifest.json if skills added/removed
7. Show diff summary of all changes to user
