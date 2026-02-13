---
name: stitch-cache
description: Fetch and cache Google Stitch design mock data locally for efficient reference
context: fork
user_invocable: true
---

# Stitch Cache Skill

Fetch Google Stitch design mock data and cache it locally to avoid repeated MCP calls.

## Purpose

Stitch MCP responses are large and token-expensive. This skill downloads design data once and saves it under `docs/stitch/` for subsequent reference by other skills and the main session.

## Cache Directory Structure

```
docs/stitch/
├── reference.md          # Design summary (colors, typography, layout, CSS patterns)
├── <screen-name>.html    # Stitch-generated HTML (with embedded CSS)
└── <screen-name>.png     # Screenshots
```

## Execution Steps

### 1. Identify Target Screens

Read `progress.md` to get the Stitch Project ID and target screen IDs recorded during the hearing phase.

```
mcp__stitch__list_screens(projectId: "<PROJECT_ID>")
```

- The Stitch Project ID and target screen IDs should already be recorded in `progress.md` under `### Stitch`
- **Only download screens listed as targets in `progress.md`** — do not download other screens
- If `progress.md` has no target screens recorded, ask the user which screens to use

### 2. Download HTML

For each target screen, download from `htmlCode.downloadUrl`:

```bash
curl -sL -o docs/stitch/<screen-name>.html '<downloadUrl>'
```

- Use descriptive kebab-case filenames (e.g., `main-feed.html`, `trip-detail.html`)

### 3. Download Screenshots

For each target screen, download from `screenshot.downloadUrl` with `=s1280` suffix:

```bash
curl -sL -o docs/stitch/<screen-name>.png '<screenshot.downloadUrl>=s1280'
```

- `=s1280` resizes the long edge to 1280px (sufficient for design reference)
- Use `=s2560` if higher resolution is needed

### 4. Create/Update reference.md

Analyze downloaded HTML and create `docs/stitch/reference.md` with the following sections:

#### Required Sections

- **Project Info**: Stitch Project ID
- **File Index**: List of saved files with descriptions
- **Per-screen analysis**:
  - Screen ID, theme (dark/light)
  - **Colors**: Color values from Tailwind config and inline styles
  - **Typography**: Font families, weights, size usage per element
  - **Section Structure & Layout**: Section hierarchy, grid settings, spacing
  - **Notable CSS Patterns**: Gradients, animations, effects with concrete code
- **Notes for Astro Implementation**: Differences found between screens (e.g., inconsistent headers/footers, naming discrepancies) and open questions that need user decision. Present these as observations, **not** as decisions — the user or main session will decide.

#### Extraction Tips

- Check `<script id="tailwind-config">` for color and font definitions
- Check `<style type="text/tailwindcss">` for custom class definitions
- Read Tailwind classes to identify actual sizes, colors, and spacing in use

### 5. Record Fetch Date

Add fetch date at the top of `reference.md`:

```markdown
> Last fetched: YYYY-MM-DD
```

## When to Re-run

- Stitch design mocks have been updated
- Target screens have changed
- New screens have been added

## Important Notes

- Stitch image URLs (`lh3.googleusercontent.com`) are temporary and may expire. Always save screenshots locally
- Images in HTML (`aida-public` URLs) are placeholders; replace with project images in Astro implementation
- Stitch HTML uses Tailwind CSS; the actual project re-implements with CSS Custom Properties + scoped CSS
