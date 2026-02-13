# Stitch to Astro

A tool for generating Astro websites from Google Stitch design mocks, guided by Claude Code skills.

## Skills

This CLAUDE.md serves as the orchestrator (main session). It handles user interaction and delegates to skills.
Skills cannot call other skills directly; the main session mediates all delegation.

### Skills Overview

| Skill | Context | Invocation | Role |
|-------|---------|------------|------|
| `setup` | inline | user (`/setup`) | Initial environment setup & user hearing |
| `progress` | inline | user (`/progress`) | Workflow progress management (7-step tracker) |
| `designer` | inline | auto | DADS design guidelines for consistent, accessible UI |
| `develop` | inline | auto | Astro coding conventions & procedure references |
| `stitch-cache` | fork | user (`/stitch-cache`) | Fetch & cache Stitch MCP data locally |
| `scaffold` | fork | user (`/scaffold`) | Generate Astro project scaffold from hearing results |
| `stitch-to-css` | fork | user (`/stitch-to-css`) | Generate global.css design tokens from Stitch data |
| `content-page` | fork | user (`/content-page`) | Create pages with Content Collections & dynamic routing |
| `deploy` | fork | user (`/deploy`) | Deploy to Cloudflare Pages |

### Delegation Rules

- **First interaction / new project** → `/setup` skill (hearing + environment setup)
- **User asks about progress** → `/progress` skill
- **User wants to generate project skeleton** → `/scaffold` skill
- **User wants to fetch Stitch data** → `/stitch-cache` skill
- **User wants to generate design tokens** → `/stitch-to-css` skill
- **User wants to create pages** → `/content-page` skill
- **User wants to deploy** → `/deploy` skill
- **Design-related implementation** → `designer` + `develop` skills load inline automatically
- **Heavy implementation work** → Main session delegates to Task tool subagents, which inherit inline skills (`designer`, `develop`) for context
