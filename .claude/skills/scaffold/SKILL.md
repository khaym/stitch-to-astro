---
name: scaffold
description: Generate an Astro project scaffold based on user hearing results
context: fork
user_invocable: true
---

# Scaffold Skill

Generate an Astro project scaffold based on the user's requirements gathered during the hearing phase.

## Project Root

The **project root** is the repository root where `CLAUDE.md` exists — i.e. the current working directory when the user launched Claude Code. All paths in this skill are relative to this root.

- `progress.md` → `<project-root>/progress.md` (created by `/setup`, updated by this skill)
- Generated files (`src/`, `public/`, `package.json`, etc.) are placed directly in the project root

## Prerequisites

Before running this skill, ensure:
- `/setup` skill has been completed (hearing results recorded in `<project-root>/progress.md`)

This skill does **not** depend on Stitch design data. It creates a minimal Astro project structure that is design-agnostic. Design-specific files (Content Collections schema, design tokens, components) are created by subsequent skills.

## Generated Project Structure

```
<project-root>/
├── public/
│   └── favicon.svg
├── src/
│   ├── assets/
│   │   └── images/           # User-provided images
│   ├── components/           # Shared Astro components
│   ├── layouts/
│   │   └── BaseLayout.astro  # Common HTML shell
│   ├── pages/
│   │   └── index.astro       # Entry point
│   └── styles/
│       └── global.css        # CSS reset only (tokens added by css-procedure)
├── docs/
│   └── stitch/               # Stitch cache directory (populated by stitch-cache skill)
├── progress.md               # Workflow progress tracker
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

## Execution Steps

### 1. Create Astro Project in a Temporary Directory

Always generate into a temporary directory, then move files to the project root.
This avoids creating an unwanted subdirectory and keeps all skills working from the same root.

```bash
# Create in a temp directory
npm create astro@latest /tmp/astro-scaffold -- --template minimal --no-install --no-git

# Move all generated files to the project root (current working directory)
# Use rsync or cp to merge without overwriting existing files like CLAUDE.md, .claude/, etc.
cp -rn /tmp/astro-scaffold/. ./

# Clean up temp directory
rm -rf /tmp/astro-scaffold

# Install dependencies at project root
npm install
```

> **Important:** Use `cp -rn` (no-clobber) to avoid overwriting existing project files (CLAUDE.md, .claude/, progress.md, etc.).

### 2. Configure Astro Server

Check `progress.md` for the dev environment setting. If the user is running in **WSL, DevContainer, or GitHub Codespaces**, add `host: true` to `astro.config.mjs`:

```js
export default defineConfig({
  server: { host: true }
});
```

This ensures the dev server binds to all network interfaces, allowing port forwarding to work correctly.

### 3. Configure TypeScript

Set `strict` mode in `tsconfig.json`:

```json
{
  "extends": "astro/tsconfigs/strict"
}
```

### 4. Create Directory Structure

Create the directories listed in the project structure above:
- `src/assets/images/`
- `src/components/`
- `src/layouts/`
- `src/styles/`
- `docs/stitch/`

### 5. Create Base Files

#### `src/styles/global.css`
Create with **CSS reset only**:
- Box-sizing, margin/padding reset
- Media element defaults (`img`, `svg`, etc.)
- Form element font inheritance

Do **not** add design token placeholders. The `/css-procedure` skill will generate the `:root` custom properties from actual Stitch design data.

#### `src/layouts/BaseLayout.astro`
Create common HTML shell:
- `<!DOCTYPE html>`, lang attribute, meta viewport
- `<slot />` for page content
- Import `global.css`

#### `src/pages/index.astro`
Create minimal entry point using `BaseLayout`

Do **not** create `src/content/` at this stage. Content Collections schema depends on design analysis and will be created by the page-procedure skill.

### 6. Update progress.md

Read the existing `<project-root>/progress.md` (created by the `/setup` skill) and mark Step 2 as complete.
Do **not** create a new `progress.md` — it already exists at the project root.
If `progress.md` is missing, create it from the progress skill template with Steps 1 and 2 marked complete.

### 7. Verify

```bash
npm run dev
```

Confirm the dev server starts without errors.

## Post-Scaffold

After scaffolding, the main session should:
1. Guide the user to run the `stitch-cache` skill to fetch design data
2. Proceed with design token generation based on the cached Stitch data

## Notes

- This skill runs with `context: fork` to avoid polluting the main session context with setup output
- The scaffold is intentionally minimal; design-specific customization happens in subsequent steps
- If the user already has an Astro project, skip creation and only add missing structure
