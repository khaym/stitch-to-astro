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
- User requirements have been gathered (site purpose, content type, desired pages)
- Stitch Project ID is known (if using Stitch designs)
- Results are recorded in `progress.md` notes

## Generated Project Structure

```
<project-root>/
├── public/
│   └── favicon.svg
├── src/
│   ├── assets/
│   │   └── images/           # User-provided images
│   ├── components/           # Shared Astro components
│   ├── content/
│   │   └── config.ts         # Content Collections schema
│   ├── layouts/
│   │   └── BaseLayout.astro  # Common HTML shell
│   ├── pages/
│   │   └── index.astro       # Entry point
│   └── styles/
│       └── global.css        # Design tokens (placeholder)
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
- `src/content/`
- `src/layouts/`
- `src/styles/`
- `docs/stitch/`

### 5. Create Base Files

#### `src/styles/global.css`
Create with placeholder structure for design tokens:
- CSS reset
- Custom property sections: `--color-*`, `--font-*`, `--spacing-*`, `--radius-*`
- Actual values will be populated from Stitch data in a later step

#### `src/layouts/BaseLayout.astro`
Create common HTML shell:
- `<!DOCTYPE html>`, lang attribute, meta viewport
- `<slot />` for page content
- Import `global.css`

#### `src/pages/index.astro`
Create minimal entry point using `BaseLayout`

#### `src/content/config.ts`
Create Content Collections config with a basic schema (to be refined based on Stitch data)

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
