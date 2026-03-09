---
name: memory-init
description: "Initialize product memory for any project. Creates local markdown storage and/or connects to Supermemory cloud API. Use when starting to track a project's context, decisions, and sprint history. Triggers on: init memory, setup memory, start tracking, configure memory storage, start fresh memory."
version: 2.0.0
---

# Memory Init

## Purpose
Initialize the `.supermemory/` directory structure and configuration for persistent product memory. Takes 2-5 minutes. Eliminates the "context amnesia" problem where Claude forgets older decisions after many sprints.

## Prerequisites
- A project directory to track
- For cloud modes: Supermemory API key from supermemory.ai

## Workflow — Follow these steps IN ORDER

### Step 1: Check Existing Setup (DO NOT SKIP)

Check if `.supermemory/` directory already exists in the project root.

```
IF .supermemory/config.json exists:
  → STOP. Tell user: "Product memory already initialized for this project.
    To reconfigure, delete .supermemory/config.json and run again.
    To add context, say 'remember this' or 'capture this decision'.
    To load context, say 'load product context'."
  → Do NOT proceed further.
```

### Step 2: Detect Project Info

Gather project information:

1. **Project name:**
   - Read `package.json` → use `name` field if present
   - Otherwise, use the directory name
   - Sanitize to lowercase-with-dashes (e.g., "My App" → "my-app")
   - Ask user: "Project name detected: [name]. Is this correct?"

2. **Tech stack (auto-detect):**
   - Check `package.json` dependencies for: next, react, vue, express, etc.
   - Check for `tsconfig.json` → TypeScript
   - Check for `drizzle.config.ts` or `prisma/schema.prisma` → ORM
   - Note findings for product.md

### Step 3: Check Supermemory Integration Status

Ask user about their Supermemory AI setup:

```
Do you have Supermemory AI set up?

A) Yes, I have it configured (MCP server or API key ready)
   → Proceed to cloud/hybrid mode options

B) No, but I want to set it up now
   → Guide through installation

C) No, I'll use local mode for now (recommended to start)
   → Skip cloud setup, use local-only mode
   → Can upgrade later with "migrate memory to cloud"
```

Wait for user response.

#### If user chooses A (Already have Supermemory):
→ Go to Step 4: Choose Storage Mode

#### If user chooses B (Want to set up now):
→ Go to Step 3a: Guide Supermemory Setup

#### If user chooses C (Local only):
→ Set mode = "local"
→ Skip Steps 3a, 4, and 4a
→ Go directly to Step 5

### Step 3a: Guide Supermemory Setup (only if user chose B)

Guide user through Supermemory installation:

```
Great! Let's set up Supermemory AI. You have two options:

OPTION 1: MCP Server (recommended for Claude Desktop/Cursor/VS Code)
─────────────────────────────────────────────────────────────────────
This gives you memory features across ALL your projects automatically.

Install with one command:
  npx @anthropic/mcp-cli install supermemory

Or add manually to your MCP settings:
  {
    "mcpServers": {
      "supermemory": {
        "command": "npx",
        "args": ["-y", "@supermemory/mcp-server"],
        "env": {
          "SUPERMEMORY_API_KEY": "your-api-key"
        }
      }
    }
  }

OPTION 2: API Key Only (for this plugin's cloud features)
─────────────────────────────────────────────────────────────────────
Just need an API key to enable semantic search in this project.

1. Go to https://supermemory.ai
2. Sign up / Log in
3. Navigate to Dashboard → API Keys
4. Create a new key (starts with sm_)
```

Then ask:
```
Which would you like to do?

A) I'll install the MCP server now
   → Wait while I set it up, then continue

B) I already have an API key ready
   → Enter your API key to continue

C) I'll get an API key from the website
   → Open https://supermemory.ai and come back with your key

D) Actually, let me start with local mode for now
   → Skip cloud setup, proceed with local-only
```

**If user chooses A (MCP install):**
```
After running: npx @anthropic/mcp-cli install supermemory

The installer will ask for your API key. Once complete:
- Restart Claude Desktop/Cursor/VS Code
- The MCP server will be available globally

Do you also want to enable cloud features for THIS project specifically?
(This allows semantic search within your project memory)

  Y) Yes, enter API key for project-level cloud features
  N) No, MCP server is enough for me
```

If Y → proceed to Step 4a for API key
If N → Set mode = "local" (MCP handles cloud features separately), go to Step 5

**If user chooses B, C (API key path):**
→ Proceed to Step 4a for API key entry

**If user chooses D (fallback to local):**
→ Set mode = "local", skip to Step 5

### Step 4: Choose Storage Mode (only if user has Supermemory ready)

Ask user:
```
How do you want to store product memory?

A) Supermemory cloud
   → Semantic search, auto-extraction
   → Data stored in Supermemory cloud
   → Best for teams and complex projects

B) Hybrid (recommended)
   → Local markdown files + cloud sync
   → Works offline, syncs when online
   → Best of both worlds

C) Local only
   → Free, offline, private
   → Markdown files in .supermemory/
   → Keyword search only (can upgrade later)
```

Wait for user response.

### Step 4a: Configure API Key (cloud modes only)

```
IF mode is "supermemory" OR "hybrid":
  1. Ask: "Enter your Supermemory API key (starts with sm_):"

     Note: Get one at https://supermemory.ai/dashboard if you don't have it.

  2. Validate format: key must start with "sm_" and be 20+ characters
     IF invalid format → "API key should start with 'sm_' and be at least 20 characters.
                          Please check and try again."
     Allow 2 retry attempts, then offer: "Would you like to continue with local mode instead?"

  3. Test connection:
     Tell user: "Testing connection to Supermemory..."

     IF connection successful → "✓ Connected to Supermemory successfully!"
     IF connection fails →
       "Could not connect to Supermemory. This could mean:
        - API key is invalid or expired
        - Network issues

        Options:
        A) Try a different API key
        B) Continue with local mode (can add cloud later)
        C) Cancel setup"
```

### Step 5: Create Directory Structure

Create the following directories and files:

```
.supermemory/
├── config.json          # Will create from template
├── product.md           # Will create from template
├── decisions.md         # Empty with header
├── patterns.md          # Empty with header
├── sprints/
│   └── index.json       # Empty sprints array
└── cache/               # Only for hybrid mode
    └── (empty)
```

**CHECKPOINT:** Tell user: "I'll create the .supermemory/ directory with initial files. Proceed?"

Wait for confirmation before creating files.

### Step 6: Create config.json

Read `assets/config.json.template` and fill in:
- `version`: "1.2.0"
- `mode`: user's choice from Step 3
- `project`: sanitized project name from Step 2
- `createdAt`: current ISO 8601 datetime
- `supermemory.apiKey`: API key if provided, else null
- `supermemory.containerTag`: same as project name
- `settings`: use defaults (autoLoad: true, maxContextTokens: 4000, sprintRetention: 5)

Write to `.supermemory/config.json`.

### Step 7: Create product.md

Ask user 4 quick questions to populate product.md:

1. "What type of product is this? (SaaS / API / Mobile App / CLI / Library / Other)"
2. "Brief one-sentence description of what it does?"
3. "Current development stage? (MVP / Beta / Production / Maintenance)"
4. "Any specific architecture notes to remember? (or 'skip' for now)"

Read `assets/product.md.template` and fill in:
- Project name and type
- Auto-detected tech stack from Step 2
- User's answers
- Current sprint: 0 (not started)

Write to `.supermemory/product.md`.

### Step 7a: Configure Auto-Capture (Optional)

Ask user:
```
Would you like to enable auto-capture?
This automatically saves significant tool actions to memory:
- Code edits (Edit tool)
- New files (Write tool)
- Git commits, test runs (Bash)

A) Yes, enable auto-capture (recommended)
   → Set autoCapture.enabled = true

B) No, I'll capture manually with "remember:"
   → Set autoCapture.enabled = false (default)

C) Let me configure custom settings
   → Guide through tool/command selection
```

Wait for user response.

**IF user chooses A (Enable):**
- Set config.autoCapture.enabled = true
- Tell user: "Auto-capture enabled. Significant actions will be saved automatically."

**IF user chooses B (Manual):**
- Keep config.autoCapture.enabled = false (default)
- Tell user: "Manual mode. Use 'remember:' to save context."

**IF user chooses C (Configure):**
1. Ask which tools to capture: "Which tools should auto-capture track? (Edit/Write/Bash - default all)"
2. For Bash, ask: "Which Bash commands? (git commit, test, install - default all)"
3. Ask significance threshold: "Capture sensitivity? (low=everything, medium=recommended, high=major only)"
4. Update config.autoCapture with selections

### Step 8: Create Empty Log Files

Create `.supermemory/decisions.md`:
```markdown
# Architectural Decisions Log

> Decisions are captured with "remember this decision" or "capture: [decision]"
> Newest entries appear first.

---
```

Create `.supermemory/patterns.md`:
```markdown
# Established Code Patterns

> Patterns are captured with "remember this pattern" or "capture pattern: [pattern]"

---
```

Create `.supermemory/sprints/index.json`:
```json
{
  "activeSprint": null,
  "sprints": []
}
```

### Step 8a: Create Events Directory (if autoCapture enabled)

```
IF config.autoCapture.enabled == true:
  Create `.supermemory/events/` directory
  Create `.supermemory/events/index.json`:
```
```json
{
  "version": "1.0.0",
  "sessions": [],
  "stats": { "totalSessions": 0, "totalEvents": 0 }
}
```

### Step 8b: Create Preferences File

Create `.supermemory/preferences.json`:
```json
{
  "version": "1.0.0",
  "lastUpdated": "[CURRENT_TIMESTAMP]",
  "codingStyle": {},
  "toolPreferences": {},
  "architectureChoices": {},
  "namingConventions": {}
}
```

### Step 9: Update .gitignore

Read existing `.gitignore` file (create if doesn't exist).

Add these entries if not already present:
```
# Super Memory Plugin
.supermemory/config.json
.supermemory/cache/
```

Do NOT ignore:
- `.supermemory/product.md` (sharable)
- `.supermemory/decisions.md` (sharable)
- `.supermemory/patterns.md` (sharable)
- `.supermemory/sprints/` (sharable)

Tell user: "Added .supermemory/config.json to .gitignore to protect your API key."

### Step 10: Verify and Confirm

List all created files:
```
Created .supermemory/ directory:
  ✓ config.json (mode: [mode], autoCapture: [enabled/disabled])
  ✓ product.md
  ✓ decisions.md
  ✓ patterns.md
  ✓ preferences.json
  ✓ sprints/index.json
  ✓ events/ (if autoCapture enabled)
  ✓ events/index.json (if autoCapture enabled)
  ✓ Updated .gitignore
```

Tell user:
```
Product memory initialized for [project-name].

Next steps:
- "remember: [any decision or fact]" → save to memory
- "load product context" → recall project context
- "start sprint 1" → begin sprint tracking
- "enable auto-capture" → configure automatic memory capture
- "show my preferences" → view learned preferences

Your product context will persist across all future sessions.
```

## Common Gotchas

- **Monorepo:** If `package.json` has `workspaces`, ask which package to track or track the root
- **Existing auth/memory systems:** If `.claude/` CLAUDE.md exists with memory-related content, warn about potential overlap
- **API key in wrong format:** Must start with `sm_` — reject keys that don't match
- **Directory permissions:** If cannot create files, ask user to check permissions

## Error Handling

| Error | Level | Action |
|-------|-------|--------|
| `.supermemory/` exists | INFO | Inform user, do not overwrite |
| API key validation fails | WARNING | Offer local mode fallback |
| No `package.json` | INFO | Ask for project name manually |
| Cannot write files | BLOCKING | "Cannot create files. Check directory permissions." |

## References
- Read `references/local-mode-guide.md` for local storage details
- Read `references/supermemory-guide.md` for cloud API integration
