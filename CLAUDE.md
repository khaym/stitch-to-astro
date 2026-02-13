# Stitch to Astro

A tool for generating Astro websites from Google Stitch design mocks, guided by Claude Code skills and a custom developer subagent.

## Architecture

```
Main Session (orchestrator)
├── Skills (user-facing)
│   ├── setup, progress                 ← Interactive (inline)
│   └── stitch-cache, scaffold, deploy  ← Standalone tasks (fork)
│
└── Subagent
    └── developer ← Implementation specialist
        skills: [design-guideline, develop-guideline, css-procedure, page-procedure]
        (guidelines + procedures preloaded; spawned by main session)
```

## Skills

This CLAUDE.md serves as the orchestrator (main session). It handles user interaction and delegates implementation to the developer subagent.

### Skills Overview

| Skill | Context | Invocation | Role |
|-------|---------|------------|------|
| `setup` | inline | user (`/setup`) | Initial environment setup & user hearing |
| `progress` | inline | user (`/progress`) | Workflow progress management (8-step tracker) |
| `stitch-cache` | fork | user (`/stitch-cache`) | Fetch & cache Stitch MCP data locally |
| `scaffold` | fork | user (`/scaffold`) | Generate Astro project scaffold from hearing results |
| `deploy` | fork | user (`/deploy`) | Deploy to Cloudflare Pages |

The following skills are preloaded by the developer subagent and not directly invoked:

| Skill | Role |
|-------|------|
| `design-guideline` | DADS design rules |
| `develop-guideline` | Coding conventions & CSS rules |
| `css-procedure` | Procedure: generate global.css design tokens |
| `page-procedure` | Procedure: create pages with Content Collections |

### Developer Subagent

The `developer` subagent (`.claude/agents/developer.md`) is a custom implementation agent:

- **Skills**: `design-guideline`, `develop-guideline`, `css-procedure`, `page-procedure` — all preloaded via `skills` field
- **Role**: Implements components, pages, layouts, and CSS. Knows both the rules (guidelines) and the steps (procedures)
- **Parallel**: Multiple instances can run simultaneously for independent components
- **Context**: Reads `progress.md`, `docs/stitch/reference.md`, `src/styles/global.css` for project context

### Delegation Rules

- **First interaction / new project** → `/setup` skill (hearing + environment setup)
- **User asks about progress** → `/progress` skill
- **User wants to generate project skeleton** → `/scaffold` skill
- **User wants to fetch Stitch data** → `/stitch-cache` skill
- **User wants to generate design tokens** → Spawn developer subagent (css-procedure procedure is preloaded)
- **User wants to create pages** → Plan component breakdown, then spawn developer subagent(s) (page-procedure procedure is preloaded)
- **User wants to deploy** → `/deploy` skill
- **Any implementation work** → Spawn developer subagent

### Delegation Prompt Template

When spawning a developer subagent, include:

1. **Task**: What to implement (e.g., "Generate design tokens for global.css", "Implement HeroSection component")
2. **Context**: Key decisions or constraints from `progress.md` that affect the task
3. **Scope**: Which files to create or modify

For page implementation with multiple components, the main session should:
1. Plan the component breakdown based on `docs/stitch/reference.md` section structure
2. Spawn developer subagent(s) — independent components can be built in parallel
3. Review results and verify `npm run build`

### Parallel Execution Rules

When spawning multiple developer subagents in parallel:

1. **Prepare shared resources first**: Shared layout components (Header, Footer, BaseLayout) and Content Collection schema (`src/content.config.ts`) + sample data must be created by a single agent before parallel page agents start
2. **Build verification**: Parallel agents should skip `npm run build`. The main session runs a single build after all agents complete

### Sample Components

`docs/sample_component/` contains reusable implementation patterns for common Astro components. When delegating to the developer subagent, mention relevant sample files if they exist.
