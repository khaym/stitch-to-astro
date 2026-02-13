---
name: develop
description: Astro development guidelines and procedures for implementing pages from Stitch designs
user_invocable: false
---

# Develop Skill

Coding guidelines and procedure references for implementing Astro sites from Stitch design data.
This skill is loaded inline to provide context for the main session and Task tool subagents.

## Tech Stack

- **Framework**: Astro (static site generation)
- **Language**: TypeScript (strict mode)
- **Styling**: Astro scoped CSS + CSS Custom Properties (no utility CSS frameworks)
- **Content**: Astro Content Collections (Zod schema validation)
- **Deployment**: Cloudflare Pages (optional)

## Coding Conventions

### File Naming

- Components: `PascalCase.astro` (e.g., `HeroSection.astro`)
- Pages: `kebab-case.astro` or `[...slug].astro` for dynamic routes
- Styles: `kebab-case.css`
- Content: `kebab-case/index.md`

### Component Structure

```astro
---
// 1. Imports
import BaseLayout from "../layouts/BaseLayout.astro";

// 2. Props interface
interface Props {
  title: string;
}

// 3. Data fetching / processing
const { title } = Astro.props;
---

<!-- 4. Template -->
<section class="hero">
  <h1>{title}</h1>
  <slot />
</section>

<!-- 5. Scoped styles -->
<style>
  .hero {
    padding: var(--spacing-lg);
    color: var(--color-text-primary);
  }
</style>
```

### CSS Guidelines

- Use CSS Custom Properties from `global.css` for all design tokens
- Write scoped styles in each component (Astro auto-scopes `<style>` tags)
- Use `is:global` only when absolutely necessary (e.g., content collection rendered HTML)
- Responsive: mobile-first with `@media (min-width: 768px)` for desktop
- Prefer `rem` units; use `px` only for borders, shadows, and fine-tuned values

### Content Collections

- Define schemas in `src/content/config.ts` using Zod
- Use `getCollection()` and `getEntry()` for data access
- Dynamic routes via `[...slug].astro` with `getStaticPaths()`

### Image Handling

- Store images in `src/assets/images/`
- Use Astro `<Picture>` component for optimization (generates multiple formats like WebP/AVIF and responsive sizes)
- Large images (>2560px): resize before committing

## Related Procedure Skills

Detailed step-by-step procedures are available as separate skills:

| Skill | Invocation | Description |
|-------|------------|-------------|
| `stitch-to-css` | `/stitch-to-css` | Generate global.css design tokens from Stitch data |
| `content-page` | `/content-page` | Create pages using Content Collections with dynamic routing |
| `deploy` | `/deploy` | Deploy the built site to Cloudflare Pages |

## Implementation Pattern

The main session delegates heavy implementation work to Task tool subagents:

1. Main session identifies the work needed (e.g., "implement hero section")
2. Main session invokes Task tool with implementation instructions
3. Task subagent reads this skill (via inline context) for coding conventions
4. Task subagent implements and reports back
5. Main session reviews output and communicates with user

This pattern keeps the main session context lean while leveraging the designer skill's knowledge through inline loading.
