# Stitch to Astro

A tool for generating Astro websites from Google Stitch design mocks, guided by Claude Code skills and a custom developer subagent.

## Architecture

```
Main Session (orchestrator)
├── Skills (guidelines & procedures)
│   ├── design-guideline  ← DADS design rules
│   ├── develop-guideline ← Coding conventions
│   ├── setup, progress   ← Interactive (inline)
│   ├── stitch-cache, scaffold, deploy ← Standalone tasks (fork)
│   └── stitch-to-css, content-page    ← Procedures (inline, read by main session)
│
└── Subagent
    └── developer ← Implementation specialist
        skills: [design-guideline, develop-guideline]
        (spawned by main session for heavy implementation work)
```

## Skills

This CLAUDE.md serves as the orchestrator (main session). It handles user interaction and delegates to skills.
Skills cannot call other skills directly; the main session mediates all delegation.

### Skills Overview

| Skill | Context | Invocation | Role |
|-------|---------|------------|------|
| `setup` | inline | user (`/setup`) | Initial environment setup & user hearing |
| `progress` | inline | user (`/progress`) | Workflow progress management (8-step tracker) |
| `design-guideline` | — | subagent | DADS design rules (loaded by developer subagent) |
| `develop-guideline` | — | subagent | Coding conventions & CSS rules (loaded by developer subagent) |
| `stitch-cache` | fork | user (`/stitch-cache`) | Fetch & cache Stitch MCP data locally |
| `scaffold` | fork | user (`/scaffold`) | Generate Astro project scaffold from hearing results |
| `stitch-to-css` | inline | user (`/stitch-to-css`) | Procedure: generate global.css design tokens |
| `content-page` | inline | user (`/content-page`) | Procedure: create pages with Content Collections |
| `deploy` | fork | user (`/deploy`) | Deploy to Cloudflare Pages |

### Developer Subagent

The `developer` subagent (`.claude/agents/developer.md`) is a custom implementation agent:

- **Skills**: `design-guideline` + `develop-guideline` preloaded via `skills` field
- **Role**: Implements components, pages, layouts, and CSS
- **Parallel**: Multiple instances can run simultaneously for independent components
- **Rules**: Enforces design tokens, DADS compliance, no hardcoded values

### Delegation Rules

- **First interaction / new project** → `/setup` skill (hearing + environment setup)
- **User asks about progress** → `/progress` skill
- **User wants to generate project skeleton** → `/scaffold` skill
- **User wants to fetch Stitch data** → `/stitch-cache` skill
- **User wants to generate design tokens** → Main session reads `/stitch-to-css` procedure, delegates to developer subagent
- **User wants to create pages** → Main session reads `/content-page` procedure, delegates to developer subagent(s)
- **User wants to deploy** → `/deploy` skill
- **Any implementation work** → Spawn developer subagent (inherits guidelines automatically)
