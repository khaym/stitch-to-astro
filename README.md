# Stitch to Astro

[日本語版はこちら](README.ja.md)

## ✨ Features

A Claude Code toolkit that generates easy-to-edit Astro websites from Google Stitch design mocks.
Each step is packaged as a SKILL, producing source code that requires almost no manual fixes.

- **Clean design** — Generates consistent design tokens inspired by [Japan's Digital Agency Design System (DADS)](https://design.digital.go.jp/), including 8px-based spacing, color scales, and Japanese kerning support
- **Easy-to-edit page structure** — Simple to modify text and images from Google Stitch generated mocks

| Stitch design mock | Generated site |
|:---:|:---:|
| ![Stitch design mock](docs/images/stitch-design.png) | ![Generated site](docs/images/generated-site.png) |


## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/<your-username>/stitch-to-astro.git
cd stitch-to-astro

# Launch Claude Code
claude
```

Say `Let's generate a site` and Claude Code will start an interactive session to configure Stitch MCP and gather your project requirements.


## 📖 Usage

### Prerequisites

| Requirement | Description |
|------------|-------------|
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | AI coding agent (CLI) |
| [Google Stitch](https://stitch.withgoogle.com/) account | Create design mocks and obtain an API key |
| Node.js 18+ | Required for Astro builds |
| [Cloudflare](https://pages.cloudflare.com/) account (optional) | Only needed for deployment |

### Generated Project Structure

After site generation, the following structure is created. Knowing the key directories helps when editing content.

```
your-site/
├── src/
│   ├── assets/images/       # 📸 Image files
│   ├── components/          # Components (split by section)
│   ├── content/             # Content Collections (blog posts, etc.)
│   ├── data/                # 📝 Page data (text, labels, URLs)
│   ├── layouts/             # Shared layout (header & footer)
│   ├── pages/               # Page files
│   └── styles/
│       └── global.css       # Design tokens + CSS reset
├── docs/stitch/             # Cached Stitch data (auto-generated)
├── public/                  # Static files served as-is
├── progress.md              # Project progress & hearing results
└── astro.config.mjs
```

### Editing Text

Text, labels, and URLs displayed on pages are consolidated in Markdown files under `src/data/` as YAML frontmatter. You can change content without touching any components.

```yaml
# src/data/index.md
---
hero:
  badge: "Welcome"
  heading: "Alex's Portfolio"
  description: "Full-stack engineer. From UI design to backend."
projects:
  - title: "E-Commerce Renewal"
    description: "EC platform built with Next.js + Stripe"
    tags: ["Next.js", "Stripe", "PostgreSQL"]
    liveUrl: "https://example.com"
    githubUrl: "https://github.com/example/ec-site"
  - title: "Internal Dashboard"
    description: "Real-time data visualization tool"
    tags: ["React", "D3.js", "WebSocket"]
---
```

Blog posts and collection-type content go in `src/content/`. These are also managed as Markdown, so you can edit them directly with any text editor.

### Adding Images

Where to place images depends on their use:

- **Shared images** (logos, profile photos, etc.) go in `src/assets/images/`
- **Content Collection images** (blog post hero images, etc.) are co-located with each entry:

```
src/content/works/
├── EC/
│   ├── index.mdx    # Content
│   ├── hero.jpg     # Image for this entry
│   └── item01.jpg   # Image for this entry
└── Corporate/
    ├── index.mdx
    └── hero.jpg
```

Astro automatically optimizes images (WebP conversion, resizing). Place files that don't need optimization (like favicons) directly in `public/`.

### Preview and Build

```bash
# Start dev server
npm run dev        # → http://localhost:4321/

# Production build
npm run build      # → Static files generated in dist/
```


## 🔧 How It Works

Feel free to customize the SKILLs to fit your needs.

```
Main Session (orchestrator)
├── /setup          ← Initial setup & hearing
├── /scaffold       ← Astro project generation
├── /stitch-cache   ← Stitch data fetch & analysis
├── /progress       ← Progress management
├── /deploy         ← Deployment
│
└── developer subagent ← Implementation specialist
    ├── design-guideline   (DADS design rules)
    ├── develop-guideline  (Coding conventions)
    ├── css-procedure      (Design token generation)
    └── page-procedure     (Page implementation)
```

The main session handles user interaction and task management. Implementation is delegated to the **developer subagent**, which has 4 skills (guidelines + procedures) preloaded, ensuring code generation follows consistent rules.


### Workflow (9 Steps)

Check progress anytime with `/progress`.

| Step | Action | Description |
|:----:|--------|-------------|
| 1 | `/setup` | Environment setup & hearing |
| 2 | `/scaffold` | Generate Astro project skeleton |
| 3 | `/stitch-cache` | Cache Stitch design data locally |
| 4 | developer | Generate design tokens (`global.css`) |
| 5 | developer | Implement shared layout & components |
| 6 | developer | Implement pages |
| 7 | developer | Generate favicon |
| 8 | review | Check in browser & provide feedback |
| 9 | `/deploy` | Deploy to Cloudflare Pages (optional) |

Steps 4–7 are typically delegated to a single developer subagent in one batch.


### Skills

| Skill | Description |
|-------|-------------|
| setup | Stitch MCP configuration & project hearing |
| scaffold | Generate minimal Astro project structure |
| stitch-cache | Fetch Stitch screen HTML & screenshots, create design reference |
| progress | Display & manage 9-step progress |
| deploy | Deploy to Cloudflare Pages |
| design-guideline | DADS-based color, typography, spacing & accessibility rules |
| develop-guideline | Astro coding conventions, CSS rules, Content Collections |
| css-procedure | Generate CSS custom properties from Stitch data |
| page-procedure | Implement pages with Content Collections & dynamic routing |


## ❓ Troubleshooting

### Manual Stitch MCP Setup

Claude Code guides you through initial setup, but to configure manually, run the following in a separate terminal:

```bash
claude mcp add stitch --transport http https://stitch.googleapis.com/mcp \
  --header "X-Goog-Api-Key: <YOUR_API_KEY>" -s user
```

The `-s user` flag saves the config to `~/.claude.json`, keeping it out of the repository. Restart your Claude Code session after setup (`/exit` → `claude -c`).


## 📜 License

MIT
