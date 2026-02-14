---
name: setup
description: Initial setup and user hearing for a new Stitch-to-Astro project
user_invocable: true
---

# Setup Skill

Guide the user through initial project setup and requirements hearing.
This skill is inline so the main session can conduct an interactive hearing with the user.

## Overview

This skill covers two phases:
1. **Environment Setup** — Credentials and tool configuration
2. **Project Hearing** — Gather requirements for downstream skills

> **Important:** If the Stitch MCP server is newly configured in Phase 1, a session restart is required before Phase 2 can use the MCP tools. Complete Phase 1, restart the session (`/exit` → `claude -c`), then proceed with Phase 2.

All results are recorded in `progress.md` notes for use by subsequent skills.

---

## Phase 1: Environment Setup

### 1-1. Stitch MCP Server Setup

First, check if the Stitch MCP server is already configured:

1. **Check existing config**: Look for `stitch` in `~/.claude.json` under `mcpServers`
   - If it exists → MCP is configured. Skip to **1-2**.
2. **Get API Key** (if not already obtained):
   - Go to [Stitch Settings](https://stitch.withgoogle.com/settings)
   - Scroll to the **API Keys** section
   - Click **"Create API Key"** to generate a new key
   - Copy the key and save it in a secure location
   - Reference: https://stitch.withgoogle.com/docs/mcp/setup
3. **Configure MCP Server**:

> **Security:** Do NOT ask the user to paste their API key into the chat. API keys must never be passed through the AI session. The user must run the configuration command themselves in a separate terminal.

Display the following message to the user (do NOT execute these commands yourself):

<!-- MESSAGE TO DISPLAY TO USER (not for AI execution) -->
> **Please run the following command in a separate terminal** (replace `<YOUR_STITCH_API_KEY>` with the key you just created):
>
>     claude mcp add stitch --transport http https://stitch.googleapis.com/mcp --header "X-Goog-Api-Key: <YOUR_STITCH_API_KEY>" -s user
>
> Then restart this Claude Code session:
> 1. Type `/exit` to end the current session
> 2. Run `claude -c` to resume
>
> The `-s user` flag stores the config in `~/.claude.json` (not in the project), so your API key will not be committed to the repository.
<!-- END MESSAGE -->

4. **Wait** for the user to confirm the setup and restart are complete.
5. **Verify**: Check `~/.claude.json` for `stitch` in `mcpServers`, then call a Stitch MCP tool (e.g., `list_projects`) to confirm it works.

### 1-2. Cloudflare Credentials (Optional)

Only needed if the user wants to deploy to Cloudflare Pages.

Obtain an API token:
1. Go to https://dash.cloudflare.com/profile/api-tokens
2. "Create Token" → "Edit Cloudflare Workers" template
3. Add permission: **Account > Cloudflare Pages > Edit**

Set credentials as shell environment variables (do **not** create a `.env` file):

```bash
export CLOUDFLARE_API_TOKEN=<token>
export CLOUDFLARE_ACCOUNT_ID=<account-id>
```

Account ID can be found via `npx wrangler whoami` after setting the token.

> **Safety:** Using `export` keeps credentials in the shell session only. They are not written to any file in the project, so there is no risk of git commits or AI context leakage. The `.claudeignore` in this repository also blocks `.env` files as an additional safeguard.

### 1-3. Credential Verification Checklist

Before proceeding, confirm:

- [ ] Stitch MCP is configured and `claude mcp list` shows it (scope: `user`)
- [ ] (If deploying) Cloudflare credentials are set via `export` in the current shell

---

## Phase 2: Project Hearing

Ask the user the following questions. Record all answers in `progress.md` under `## Notes`.

### 2-1. Project Overview

| Question | Purpose | Example Answers |
|----------|---------|-----------------|
| What kind of site are you building? | Determines page structure & content model | Portfolio, blog, business site, event page |
| What is the primary language? | Sets `<html lang>` and content direction | `ja`, `en`, `ja` + `en` (multilingual) |
| Who is the target audience? | Influences design/tone decisions | General public, business clients, community |

### 2-2. Stitch Design

| Question | Purpose | Example Answers |
|----------|---------|-----------------|
| What is your Stitch Project ID? | Required for `/stitch-cache` | The numeric ID from your project URL: `https://stitch.withgoogle.com/projects/12345...` → `12345...` |

#### Identifying Target Screens

Stitch generates many screen variants (different layouts, color schemes, etc.) for each design, all with the same screen name. This makes it difficult to identify the specific screens to use. Follow this procedure:

1. **User selects screens in Stitch UI** — Ask the user to open their Stitch project at https://stitch.withgoogle.com/ and select (star/favorite) the screens they want to use for each page
2. **Get Screen IDs from Stitch** — Use the Stitch MCP to list screens, then ask the user to match them by comparing the screenshots or thumbnails in Stitch UI with the list
3. **Record Screen ID mapping** — Record the mapping in `progress.md` notes:

```markdown
### Stitch
- [YYYY-MM-DD] Project ID: projects/abc123
- [YYYY-MM-DD] Target screens:
  - Main page: <screen-id-1>
  - Detail page: <screen-id-2>
```

> **Note:** Screen screenshots cannot be displayed directly in the CLI. Ask the user to open the Stitch project at https://stitch.withgoogle.com/ and visually compare screens with the listed Screen IDs and titles.

### 2-3. Content

| Question | Purpose | Example Answers |
|----------|---------|-----------------|
| What type of content will the site have? | Determines Content Collections schema | Blog posts, project showcases, event listings |
| Do you have images ready? | Affects asset pipeline setup | Yes (local files), no (will add later), use placeholders |
| How many pages approximately? | Estimates project scope | 1 landing page, 5-10 content pages, etc. |

### 2-4. Deployment (Optional)

| Question | Purpose | Example Answers |
|----------|---------|-----------------|
| Do you want to deploy to Cloudflare Pages? | Determines if `/deploy` skill is needed | Yes / No / Decide later |
| Do you have a custom domain? | Affects DNS setup guidance | Yes (example.com) / No |

---

## Output: Recording Results

Record all hearing results in `progress.md` in the following format:

```markdown
## Notes

### Environment
- [YYYY-MM-DD] Stitch MCP: configured (user-level)
- [YYYY-MM-DD] Cloudflare: configured / not needed

### Project
- [YYYY-MM-DD] Site type: <answer>
- [YYYY-MM-DD] Language: <answer>
- [YYYY-MM-DD] Target audience: <answer>

### Stitch
- [YYYY-MM-DD] Project ID: <answer>
- [YYYY-MM-DD] Target screens:
  - <page-name>: <screen-id>
  - <page-name>: <screen-id>
### Content
- [YYYY-MM-DD] Content type: <answer>
- [YYYY-MM-DD] Images: <answer>
- [YYYY-MM-DD] Estimated pages: <answer>

### Deployment
- [YYYY-MM-DD] Cloudflare Pages: <answer>
- [YYYY-MM-DD] Custom domain: <answer>
```

## After Setup

Once all hearing results are recorded:
1. Mark progress Step 1 as complete in `progress.md`
2. Guide the user to run `/scaffold` to generate the Astro project skeleton
3. Then run `/stitch-cache` to fetch design data

> **Note:** `/scaffold` does not depend on Stitch data and should be run before `/stitch-cache`.
