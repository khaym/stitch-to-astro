---
name: scaffold
description: Generate an Astro project scaffold based on user hearing results
context: fork
user_invocable: true
---

# Scaffold Skill

Generate an Astro project scaffold based on the user's requirements gathered during the hearing phase.

## Prerequisites

Before running this skill, ensure:
- `/setup` skill has been completed (hearing results recorded in `progress.md`)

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
│       └── global.css        # CSS reset only (tokens added by stitch-to-css)
├── docs/
│   └── stitch/               # Stitch cache directory (populated by stitch-cache skill)
├── progress.md               # Workflow progress tracker
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

## Execution Steps

### 1. Create Astro Project

```bash
npm create astro@latest <project-name> -- --template minimal --no-install --no-git
```

### 2. Install Dependencies

```bash
cd <project-name>
npm install
```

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

Do **not** add design token placeholders. The `/stitch-to-css` skill will generate the `:root` custom properties from actual Stitch design data.

#### `src/layouts/BaseLayout.astro`
Create common HTML shell:
- `<!DOCTYPE html>`, lang attribute, meta viewport
- `<slot />` for page content
- Import `global.css`

#### `src/pages/index.astro`
Create minimal entry point using `BaseLayout`

Do **not** create `src/content/` at this stage. Content Collections schema depends on design analysis and will be created by the content-page skill.

### 6. Create progress.md

Initialize `progress.md` from the progress skill template and mark Step 1 as complete.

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
