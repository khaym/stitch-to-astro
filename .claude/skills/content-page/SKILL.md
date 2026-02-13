---
name: content-page
description: Create pages using Astro Content Collections with dynamic routing from Stitch designs
context: fork
user_invocable: true
---

# Content Page Skill

Create content-driven pages using Astro Content Collections (Content Layer API) with dynamic routing. Covers new collection creation and adding entries to existing collections.

## Prerequisites

- `src/content/config.ts` exists (created by `/scaffold` skill, or will be created in Step 1)
- `docs/stitch/reference.md` exists (field information from Stitch screens)
- `designer` skill is available for design rule compliance

## Input → Output

```
[Input]                                   [Output]
docs/stitch/reference.md  ──┐
  (Screen field info)        │
progress.md notes  ──────────┼──→  src/content/config.ts (schema)
  (Section structure,        │     src/content/<collection>/<slug>/index.mdx (data)
   design decisions)         │     src/pages/<collection>/[...slug].astro (routing)
designer skill  ─────────────┘     src/components/*.astro (section components)
```

## Steps

### Step 1: Schema Definition (`src/content/config.ts`)

Astro 5 Content Layer API uses the `glob` loader.

#### 1-1. Define Collection

```ts
import { defineCollection, z } from "astro:content";
import { glob } from "astro/loaders";

const myCollection = defineCollection({
  loader: glob({ pattern: "**/index.mdx", base: "./src/content/my-collection" }),
  schema: ({ image }) =>
    z.object({
      title: z.string(),
      // ... define fields
      heroImage: image(),  // Use image() helper for images
    }),
});

export const collections = { myCollection };
```

#### 1-2. Schema Design Guidelines

- **Start minimal, extend incrementally.** Define only fields needed for current page rendering; add more when implementing components
- Use `image()` helper for image fields to enable build-time path validation and optimization
- Use `.optional()` for fields not required in every entry
- Define section-level data (moments, gallery, etc.) as optional arrays to control section visibility per page

#### 1-3. YAML Frontmatter Pitfalls

- **Month names (March, May, etc.) and Yes/No are auto-converted by YAML.** Quote them if they should be strings: `date: "March"`
- Image paths are relative to the MDX file: `heroImage: ./hero.jpg`

---

### Step 2: Create Content Data

#### 2-1. Directory Structure

```
src/content/<collection>/<slug>/
├── index.mdx      # frontmatter + MDX body
├── hero.jpg        # Images co-located with content
└── ...
```

#### 2-2. MDX File Structure

```mdx
---
title: "Page Title"
heroImage: ./hero.jpg
description: "Description text"
---

## MDX Body

Body content is retrieved via `render()` and rendered as `<Content />`.
```

#### 2-3. Image Management

- Store images inside `src/content/` co-located with their content (not in `public/`)
- Resize images larger than 2560px before committing
- Astro's `<Picture>` component auto-optimizes at build time (WebP/AVIF, responsive srcset)
- When using `image()` helper in schema, frontmatter image paths resolve to `ImageMetadata` type. Use `ImageMetadata` in component Props as well

---

### Step 3: Dynamic Routing Page

Create `src/pages/<collection>/[...slug].astro`:

```astro
---
import type { GetStaticPaths } from "astro";
import { getCollection, render } from "astro:content";

export const getStaticPaths = (async () => {
  const items = await getCollection("myCollection");
  return items.map((item) => ({
    params: { slug: item.id },
    props: { item },
  }));
}) satisfies GetStaticPaths;

const { item } = Astro.props;
const { Content } = await render(item);
---
```

#### Key Points

- `getCollection()` fetches all entries; `getStaticPaths` generates static paths
- `render()` returns MDX body as a `Content` component
- `item.data` provides type-safe access to frontmatter fields
- Conditional rendering for optional fields: `{data.field && <Component ... />}`

---

### Step 4: Section Component Implementation

Create each section (hero, moments, etc.) as an independent component in `src/components/`.

#### Implementation Flow

1. Check Stitch mock for the section's layout and element placement
2. **Cross-reference with designer skill rules** (font size minimums, token mapping, etc.)
3. Add required fields to the schema (return to Step 1)
4. Implement the component
5. Integrate into the page

#### Image Display: `<Picture>` vs `<img>`

Astro's `<Picture>` component (`astro:assets`) generates WebP/AVIF and responsive `srcset` at build time.

| Method | When to use | Example |
|---|---|---|
| `<Picture>` | Static images known at build time | Hero backgrounds, entry images |
| `<img>` | Images dynamically swapped by client JS | Modal gallery slideshows |

`<Picture>` renders at build time, so it cannot be used when `src` is swapped by client JS.

```astro
---
// <Picture> usage (static display)
import { Picture } from "astro:assets";
import type { ImageMetadata } from "astro";
interface Props { image: ImageMetadata; }
const { image } = Astro.props;
---
<Picture src={image} alt="description" widths={[600, 900, 1200]} formats={["webp"]} />
```

```astro
---
// <img> usage (dynamic JS switching)
import type { ImageMetadata } from "astro";
interface Props { images: ImageMetadata[]; }
const { images } = Astro.props;
const urls = images.map((img) => img.src);
---
<div data-images={JSON.stringify(urls)}>
  <img src={urls[0]} alt="" />
</div>
```

#### Client-Side JavaScript

`<script>` tags in Astro components run as client JS. Interactive features can be built without frameworks (React, etc.).

**Data passing pattern:** Use `data-*` attributes to pass frontmatter data to client JS. `<script>` cannot directly reference frontmatter variables.

```astro
---
const items = ["a", "b", "c"];
---
<div id="my-component" data-items={JSON.stringify(items)}>...</div>

<script>
  const el = document.getElementById("my-component")!;
  const items = JSON.parse(el.dataset.items!);
</script>
```

#### Accessibility: Modal / Overlay

Checklist for modal dialog implementation:

| Requirement | Implementation |
|---|---|
| Semantics | `role="dialog"` + `aria-modal="true"` + `aria-label` |
| Open/close | Toggle `hidden` attribute + CSS `opacity` transition |
| Scroll lock | Open: `document.body.style.overflow = "hidden"` / Close: restore to `""` |
| Keyboard | `Escape` to close, arrow keys for navigation |
| Focus trap | Tab/Shift+Tab cycles through buttons within modal |
| Focus restore | `focus()` trigger element on close |
| Backdrop close | Close when click target is not an interactive element |
| z-index | Higher than existing fixed elements (e.g., header 50 → modal 60) |

#### Touch Interaction (Swipe)

Mobile swipe navigation pattern:

```js
let touchStartX = 0;
let touchStartY = 0;

element.addEventListener("touchstart", (e) => {
  touchStartX = e.changedTouches[0].clientX;
  touchStartY = e.changedTouches[0].clientY;
});

element.addEventListener("touchend", (e) => {
  const dx = e.changedTouches[0].clientX - touchStartX;
  const dy = e.changedTouches[0].clientY - touchStartY;
  const threshold = 50;
  if (Math.abs(dx) > threshold && Math.abs(dx) > Math.abs(dy)) {
    if (dx > 0) { /* right swipe: previous */ }
    else { /* left swipe: next */ }
  }
});
```

#### Important

- Never use Stitch mock values (px, color codes) directly. Always cross-reference with global.css tokens and designer skill rules
- Confirm with user if deviating from rules

---

### Step 5: Build Verification

```bash
npm run build
```

Content Collections schema validation errors surface at build time with clear messages.

#### Common Errors

| Error | Cause | Fix |
|---|---|---|
| `Expected type "string", received "object"` | YAML auto-converted a value (month name → Date, etc.) | Quote the value |
| `Could not find image` | Incorrect image path | Verify relative path from MDX file |
| `does not match collection schema` | Missing field or type mismatch in frontmatter | Check against config.ts schema |

---

### Step 6: Dev Server Verification

```bash
npm run dev
```

- Schema changes may require dev server restart (content store clearing)
- If errors persist after restart, delete `.astro/` directory and restart

## Checklist

- [ ] `src/content/config.ts` has schema defined
- [ ] MDX frontmatter conforms to schema
- [ ] Images are inside `src/content/` and resized to ≤2560px
- [ ] `[...slug].astro` returns all entries from `getStaticPaths`
- [ ] Optional field sections use conditional rendering
- [ ] Image component Props use `ImageMetadata` type
- [ ] Static images use `<Picture>`, JS-dynamic images use `<img>`
- [ ] Modal/overlay (if any): keyboard, focus trap, scroll lock implemented
- [ ] `npm run build` succeeds
- [ ] Visual confirmation in browser for all sections (including mobile width)
