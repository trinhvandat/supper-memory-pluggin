# Super Memory Plugin

> Persistent product memory for Claude Code — never re-explain your architecture again.

After sprint 10, Claude forgets everything from sprint 1. This plugin solves that by maintaining a persistent memory of your product's decisions, patterns, and sprint history.

---

## Table of Contents

- [Installation](#installation)
- [Quick Start (5 minutes)](#quick-start-5-minutes)
- [What's Inside](#whats-inside)
- [Storage Modes](#storage-modes)
- [Supermemory AI Integration](#supermemory-ai-integration)
- [Detailed Usage Guide](#detailed-usage-guide)
- [Workflow Examples](#workflow-examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)

---

## Installation

### Method 1: Manual Copy (Recommended)

```bash
# Clone or download this plugin
git clone https://github.com/trinhvandat/supper-memory-pluggin.git

# Copy to Claude Code plugins directory
cp -r super-memory-pluggin ~/.claude/plugins/super-memory-pluggin
```

### Method 2: Direct Clone to Plugins

```bash
# Clone directly into plugins directory
cd ~/.claude/plugins
git clone https://github.com/trinhvandat/supper-memory-pluggin.git
```

### Method 3: Download ZIP

1. Download the ZIP from [GitHub Releases](https://github.com/trinhvandat/supper-memory-pluggin/releases)
2. Extract to `~/.claude/plugins/super-memory-pluggin`
3. Verify the structure:
   ```
   ~/.claude/plugins/super-memory-pluggin/
   ├── .claude-plugin/
   │   └── plugin.json
   ├── manifest.json
   ├── skills/
   │   ├── memory-init/
   │   ├── memory-capture/
   │   ├── memory-load/
   │   ├── memory-query/
   │   └── memory-sprint/
   └── README.md
   ```

### Verify Installation

Open Claude Code in any project and say:
> "What plugins do you have for memory?"

Claude should recognize the super-memory-pluggin skills.

---

## Quick Start (5 minutes)

### Step 1: Initialize Memory

Navigate to your project directory and tell Claude:

```
You: "Init product memory for this project"
```

Claude will:
1. Ask for your project name (auto-detected from package.json)
2. Ask for storage mode (Local / Supermemory / Hybrid)
3. Create `.supermemory/` directory with initial files

### Step 2: Capture Your First Decision

```
You: "Remember: we chose Next.js 15 with App Router because we need
     server components and the team has React experience"
```

Claude saves this to `.supermemory/decisions.md` with date and context.

### Step 3: Start Your First Sprint

```
You: "Start sprint 1: Project Setup"
```

Claude creates `sprints/sprint-1.md` and tracks your progress.

### Step 4: Verify It Works

Close Claude Code, reopen it, and say:

```
You: "What do you know about this project?"
```

Claude should recall your project context, the decision you captured, and the active sprint.

**That's it!** Your product memory is now persistent across sessions.

---

## What's Inside

| Skill | What it does | Example Triggers |
|-------|-------------|------------------|
| **memory-init** | Initialize memory storage | "setup memory", "init memory", "configure memory" |
| **memory-capture** | Save decisions, patterns, facts | "remember this", "capture decision", "save to memory" |
| **memory-load** | Load context into session | "load context", "what do you know", "recall project" |
| **memory-query** | Search product history | "why did we...", "when did we...", "show decisions" |
| **memory-sprint** | Manage sprint lifecycle | "start sprint N", "end sprint", "sprint summary" |

---

## Storage Modes

| Mode | Features | Best For | Cost |
|------|----------|----------|------|
| **Local** | Markdown files, offline, private | Solo developers, privacy-first | Free |
| **Supermemory** | Semantic search, cloud sync | Teams, complex projects | API pricing |
| **Hybrid** | Local-first + cloud sync | Best of both worlds | API pricing |

### Choosing a Mode

```
Start with Local if:
- You're a solo developer
- Privacy is critical
- You work offline frequently
- You want zero setup

Upgrade to Supermemory if:
- You need semantic search ("find related decisions")
- Your team shares context
- You work on complex, long-running projects

Use Hybrid if:
- You want cloud features but need offline fallback
- You want fast local access with cloud backup
```

---

## Supermemory AI Integration

This plugin integrates with [Supermemory AI](https://supermemory.ai) — an open-source AI-powered memory layer that enables semantic search and intelligent context retrieval.

### What is Supermemory AI?

Supermemory is a memory service that:
- **Semantic Search**: Find related content even with different wording
- **Auto Fact Extraction**: Automatically extracts key facts from your content
- **Cross-Project Memory**: Share context across multiple projects
- **MCP Server**: Direct integration with Claude Desktop, Cursor, VS Code, and Windsurf

### MCP Server (Alternative Integration)

Supermemory provides an MCP (Model Context Protocol) server for direct integration with AI tools:

```bash
# One-command installation for Claude Desktop
npx @anthropic/mcp-cli install supermemory

# Or configure manually in your MCP settings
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
```

**Supported Tools:**
- Claude Desktop
- Cursor
- VS Code (with Claude extension)
- Windsurf

### This Plugin vs MCP Server

| Feature | This Plugin | MCP Server |
|---------|-------------|------------|
| Sprint tracking | ✓ | ✗ |
| Decision logging | ✓ (structured) | ✓ (raw) |
| Local-first storage | ✓ | ✗ |
| Offline support | ✓ | ✗ |
| Semantic search | ✓ (cloud mode) | ✓ |
| Auto-loading context | ✓ | Manual |
| Git-friendly | ✓ | ✗ |

**Recommendation:**
- Use **this plugin** for project-specific memory with sprint tracking and git-friendly storage
- Use **MCP Server** for quick personal memory across all projects
- Use **both** for comprehensive memory coverage

### SDK Integration (Used by This Plugin)

When you choose Supermemory or Hybrid mode, this plugin uses the Supermemory SDK:

```typescript
// How this plugin stores memories
await supermemory.add({
  content: "Decision: Use PostgreSQL for ACID compliance",
  containerTags: ["my-project"]  // Project isolation
});

// How this plugin searches
const results = await supermemory.search.documents({
  q: "why PostgreSQL?",
  containerTags: ["my-project"]
});
```

### Getting a Supermemory API Key

1. Visit [supermemory.ai](https://supermemory.ai)
2. Sign up for an account
3. Navigate to Dashboard → API Keys
4. Create a new key (starts with `sm_`)
5. Use this key when initializing memory in Supermemory or Hybrid mode

---

## Detailed Usage Guide

### 1. memory-init — Initialize Memory

**When to use:** First time setting up memory for a project.

**Trigger phrases:**
- "init product memory"
- "setup memory for this project"
- "configure memory storage"

**What it does:**
1. Creates `.supermemory/` directory structure
2. Generates `config.json` with your settings
3. Creates `product.md` with project facts
4. Sets up empty `decisions.md`, `patterns.md`
5. Initializes `sprints/index.json`
6. Updates `.gitignore` to protect your API key

**Example session:**
```
You: "Setup memory for my project"

Claude: "Project name detected: my-saas-app. Is this correct?"
You: "Yes"

Claude: "How do you want to store product memory?
         A) Local only (free, offline, private)
         B) Supermemory cloud (semantic search)
         C) Hybrid (local + cloud sync)"
You: "A"

Claude: "What type of product is this?"
You: "SaaS"

Claude: "Brief description?"
You: "Project management for remote teams"

Claude: "✓ Memory initialized for my-saas-app
         - config.json (mode: local)
         - product.md
         - decisions.md
         - patterns.md
         - sprints/index.json"
```

---

### 2. memory-capture — Save Context

**When to use:** After making a decision, establishing a pattern, or completing work.

**Trigger phrases:**
- "remember: [content]"
- "capture: [content]"
- "save this decision"
- "remember this pattern"
- "add to sprint notes"

**Content types:**
| Type | Example | Saved To |
|------|---------|----------|
| Decision | "remember: chose PostgreSQL for ACID" | decisions.md |
| Pattern | "remember pattern: we use try-catch in API routes" | patterns.md |
| Sprint note | "add to sprint: completed auth system" | sprint-N.md |
| Product fact | "remember: our API uses REST, not GraphQL" | product.md |

**Example session:**
```
You: "Remember: we decided to use Better Auth instead of NextAuth
     because it has native App Router support and simpler session handling"

Claude: "✓ Saved DECISION to decisions.md:
         'Better Auth over NextAuth — native App Router support'
         Tags: auth, decision, sprint-2"
```

---

### 3. memory-load — Recall Context

**When to use:** At the start of a session or when you need Claude to remember project context.

**Trigger phrases:**
- "what do you know about this project?"
- "load product context"
- "recall project"
- "show me what you remember"

**What it loads:**
1. `product.md` — Always loaded (project facts, tech stack)
2. Recent sprints — Last N sprint summaries
3. Relevant decisions — Based on current task or recent entries
4. Patterns — If token budget allows

**Example session:**
```
You: "What do you know about this project?"

Claude: "## Product Context Loaded

         **Project:** my-saas-app — Project management for remote teams
         **Stack:** Next.js 15 / TypeScript / PostgreSQL / Drizzle
         **Stage:** MVP

         ### Current Sprint 3: Payment Integration
         Goals: 2/3 completed
         - ✓ Stripe checkout
         - ✓ Webhook handling
         - ○ Subscription management

         ### Recent Decisions (3)
         1. Better Auth over NextAuth (2026-03-05)
         2. PostgreSQL for ACID compliance (2026-03-01)
         3. Drizzle ORM for type safety (2026-02-28)

         Context loaded. Ask me anything about this project."
```

---

### 4. memory-query — Search History

**When to use:** When you need to find specific past decisions or understand why something was done.

**Trigger phrases:**
- "why did we choose [X]?"
- "when did we decide [X]?"
- "what patterns do we use for [X]?"
- "show me decisions from sprint [N]"

**Query types:**
| Query | Example | Searches |
|-------|---------|----------|
| Decision | "why PostgreSQL?" | decisions.md |
| Temporal | "when did we add auth?" | dates in all files |
| Pattern | "how do we handle errors?" | patterns.md |
| Sprint | "sprint 2 decisions" | sprint-2.md |

**Example session:**
```
You: "Why did we choose PostgreSQL over MongoDB?"

Claude: "### Results for 'PostgreSQL over MongoDB'

         **1. Database Selection** — decisions.md (2026-03-01)
         > **Decision:** Use PostgreSQL with Drizzle ORM
         > **Context:** Need ACID transactions for payment processing
         > **Alternatives:** MongoDB rejected — no native transactions
         > **Sprint:** 1

         Found 1 result. Want more details?"
```

---

### 5. memory-sprint — Sprint Management

**When to use:** Starting a new sprint, ending a sprint, or reviewing sprint progress.

**Trigger phrases:**
- "start sprint [N]: [title]"
- "end sprint" / "close sprint"
- "sprint summary"
- "what did we accomplish in sprint [N]?"

**Actions:**
| Action | What Happens |
|--------|--------------|
| Start | Creates sprint file, asks for goals, updates index |
| End | Generates summary, marks complete, archives |
| Summary | Shows goals, completions, decisions made |

**Example session:**
```
You: "Start sprint 4: User Dashboard"

Claude: "Starting Sprint 4: User Dashboard

         What are the goals for this sprint? (3 recommended)"

You: "1. Dashboard layout, 2. Activity feed, 3. Notifications"

Claude: "✓ Sprint 4 started: User Dashboard

         Goals:
         - [ ] Dashboard layout
         - [ ] Activity feed
         - [ ] Notifications

         Track progress with 'remember: completed [task]'
         End sprint with 'end sprint'"
```

```
You: "End sprint"

Claude: "Sprint 4 Summary Preview:

         Goals: 2/3 completed
         Duration: 2026-03-01 to 2026-03-14

         Completed:
         - ✓ Dashboard layout
         - ✓ Activity feed

         Incomplete:
         - ○ Notifications (carry over)

         Decisions made: 2

         Does this look right? (yes/edit)"

You: "Yes"

Claude: "✓ Sprint 4 completed and archived.

         Start next sprint with 'start sprint 5'"
```

---

## Workflow Examples

### Daily Workflow

```
Morning:
You: "Load product context"
Claude: [Shows project state, active sprint, recent decisions]

During work:
You: "Remember: implemented Redis caching for session storage"
Claude: [Saves to sprint notes]

You: "Remember decision: chose Redis over in-memory because we need
     shared state across serverless functions"
Claude: [Saves to decisions.md]

End of day:
You: "Sprint summary"
Claude: [Shows today's progress]
```

### Weekly Sprint Cycle

```
Monday (Sprint Start):
You: "Start sprint 5: API Optimization"
Claude: [Creates sprint, asks for goals]

Friday (Sprint End):
You: "End sprint"
Claude: [Generates summary, asks for confirmation]

You: "Start sprint 6: Mobile Responsiveness"
Claude: [Creates new sprint]
```

### Onboarding a New Team Member

```
New developer joins, opens project:

You: "What do you know about this project?"
Claude: [Full context dump - tech stack, architecture, decisions]

You: "Why did we choose this authentication approach?"
Claude: [Shows decision with rationale]

You: "Show me decisions from sprint 1-3"
Claude: [Shows foundational decisions]
```

---

## Best Practices

### Capturing Decisions

```
✓ DO: "Remember: chose PostgreSQL for ACID compliance because we
      process payments and need transaction guarantees"

✗ DON'T: "Remember: use postgres"
```

**Why:** Include the rationale. Future you (or teammates) need to understand WHY.

### Sprint Hygiene

```
✓ DO: Clear, specific goals
   - "Implement Stripe checkout flow"
   - "Add webhook signature verification"

✗ DON'T: Vague goals
   - "Work on payments"
   - "Fix stuff"
```

### Memory Organization

```
✓ DO: Capture decisions when you make them
✗ DON'T: Wait until end of sprint to dump everything
```

### Team Collaboration

```
# .gitignore (already configured by memory-init)
.supermemory/config.json    # Contains API key — NEVER commit
.supermemory/cache/         # Sync state

# Safe to commit (share with team)
.supermemory/product.md
.supermemory/decisions.md
.supermemory/patterns.md
.supermemory/sprints/
```

---

## Troubleshooting

### "Product memory not initialized"

**Problem:** Claude doesn't recognize your project's memory.

**Solution:**
```
You: "Init product memory"
```

### "No active sprint"

**Problem:** Trying to add sprint notes but no sprint is active.

**Solution:**
```
You: "Start sprint 1: [your focus]"
```

### "API key invalid" (Supermemory mode)

**Problem:** Cloud features not working.

**Solutions:**
1. Check key format starts with `sm_`
2. Verify key at supermemory.ai/dashboard
3. Switch to local mode: Delete `.supermemory/config.json` and reinit

### Context not loading

**Problem:** Claude doesn't seem to know project history.

**Solutions:**
1. Check `.supermemory/` folder exists
2. Verify `product.md` has content
3. Explicitly say: "Load product context"

### Files getting large

**Problem:** `decisions.md` has 100+ entries.

**Solution:** Archive old decisions:
1. Create `.supermemory/archive/decisions-2025.md`
2. Move older entries
3. Keep recent entries in main file

---

## How It Works

```
Sprint 1-3:  Claude remembers everything ✓
Sprint 4-7:  Without plugin: Claude forgets ✗
             With plugin: Claude still knows ✓
Sprint 10+:  Without plugin: "What project?" ✗
             With plugin: Full context ✓
```

The plugin creates a `.supermemory/` folder in your project:

```
.supermemory/
├── config.json      # Mode, API key, settings
├── product.md       # Core product facts (always loaded)
├── decisions.md     # Architectural decisions log
├── patterns.md      # Code patterns and conventions
└── sprints/         # Sprint history
    ├── index.json   # Sprint metadata
    └── sprint-N.md  # Individual sprint files
```

---

## Requirements

- Claude Code Pro or Max subscription
- Node.js 18+ (for projects using local mode)
- Supermemory API key (optional, for cloud/hybrid modes) — [supermemory.ai](https://supermemory.ai)

---

## FAQ

**Q: Do I need a Supermemory account?**
A: No. Local mode works without any account and is completely free. Supermemory adds semantic search and cloud sync for advanced use cases.

**Q: Is my data private?**
A: In local mode, all data stays on your machine in `.supermemory/`. In cloud mode, data is stored in Supermemory's infrastructure (see their privacy policy).

**Q: What if Supermemory is down?**
A: Hybrid mode automatically falls back to local storage. Your data is always cached locally.

**Q: Can my team share memories?**
A: Yes! Commit the markdown files to git:
- `product.md`, `decisions.md`, `patterns.md`, `sprints/` — Safe to commit
- `config.json` — NEVER commit (contains API key, already gitignored)

**Q: How much context can Claude load?**
A: Default is 4000 tokens (~1600 words). Configurable in `config.json` via `maxContextTokens`.

**Q: Can I use this with multiple projects?**
A: Yes. Each project has its own `.supermemory/` folder. In cloud mode, projects are isolated via containerTags.

---

## Support

- **Issues:** [GitHub Issues](https://github.com/shipwithai/super-memory-pluggin/issues)
- **Email:** hello@shipwithai.io

---

## License

Source Available. See [LICENSE](./LICENSE) for details.

---

*Built with love for engineers who are tired of re-explaining their architecture every session.*
