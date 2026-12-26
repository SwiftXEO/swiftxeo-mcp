# SwiftXEO MCP Server

[![SwiftXEO MCP connector](https://glama.ai/mcp/connectors/io.github.SwiftXEO/swiftxeo/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.SwiftXEO/swiftxeo)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.SwiftXEO%2Fswiftxeo-0B0B0B?style=flat&labelColor=E1FF2D)](https://registry.modelcontextprotocol.io/v0/servers?search=swiftxeo)
[![MCPServers.org](https://img.shields.io/badge/Listed%20on-MCPServers.org-151515?style=flat)](https://mcpservers.org/servers/www-swiftxeo-com-integrations-mcp)

Official documentation, quick-start configurations, and starter templates for the hosted **SwiftXEO Model Context Protocol (MCP) server** — a social media MCP server with a protocol-enforced human approval gate.

Connect Claude, Claude Code, ChatGPT, Codex CLI, Gemini, Google Antigravity, Cursor, or VS Code to your SwiftXEO workspace so your AI assistant can draft platform-native social posts, blog articles, and email newsletters, generate pictures, short video clips, and Kling 4.0 Talking Avatars in Studio for image and video generation, run SEO & AEO site audits, and place every post in your Queue waiting for your tap on Approve.

- **Hosted MCP endpoint:** `https://www.swiftxeo.com/api/mcp` (**38 tools**, **6 workflow skills**, **4 interactive MCP App UI cards**)
- **Transport:** Streamable HTTP (no local server or package install required)
- **Authentication:** OAuth 2.1 with dynamic client registration (or static `sxk_live_` bearer key for CLI/editor clients)
- **Human-approval boundary:** There is no approve, publish, or send tool in MCP (`0` publish tools). Only a signed-in person (workspace Owner or Approver) can tap **Approve**, **Publish**, or **Send** in the web app, bound to the exact text, media, channels, and publish time on screen.
- **Supported channels (7 live networks):** Instagram, Facebook, LinkedIn (personal profiles and company pages), X, Pinterest, YouTube, and TikTok.

---

## Quick Start by Client

### Claude (`claude.ai` & Claude Desktop)
**Option A: All-in-one Plugin Zip (recommended for Claude Desktop & `claude.ai`)**
1. Download [`swiftxeo-plugin.zip`](https://www.swiftxeo.com/skills/swiftxeo-plugin.zip) (also available under [GitHub Releases](https://github.com/SwiftXEO/swiftxeo-mcp/releases/latest)).
2. Open **Plugins → Add → Upload plugin** in Claude Desktop or `claude.ai` and select `swiftxeo-plugin.zip`.
3. Open the plugin's **Connectors** tab and sign in with your SwiftXEO account over OAuth.

The plugin bundles `.mcp.json` (`https://www.swiftxeo.com/api/mcp`) together with all six workflow skills (`brand-voice`, `content-week`, `repurpose`, `seo-aeo-plan`, `content-pulse`, and `product-carousel`).

**Option B: Custom Connector only**
1. Open **Settings → Connectors → Add custom connector** on `claude.ai` or Claude Desktop.
2. Paste `https://www.swiftxeo.com/api/mcp` and leave Client ID / Client Secret blank.
3. Complete the SwiftXEO OAuth prompt.
4. Built-in workflow prompts (`set_up_brand_voice`, `repurpose_video`, `plan_content_week`, `plan_seo_aeo`, `content_pulse`, and `build_product_carousel`) appear under **+ → Connectors → SwiftXEO**.

Full guide: [swiftxeo.com/integrations/claude-mcp](https://www.swiftxeo.com/integrations/claude-mcp)

### Claude Code CLI
```bash
claude mcp add --transport http swiftxeo https://www.swiftxeo.com/api/mcp
```

### ChatGPT & OpenAI Codex CLI
- **ChatGPT Desktop (all-in-one plugin):** Download [`swiftxeo-openai-plugin.zip`](https://www.swiftxeo.com/skills/swiftxeo-openai-plugin.zip) to load all six skills and connect to `https://www.swiftxeo.com/api/mcp`.
- **ChatGPT Web:** Add `https://www.swiftxeo.com/api/mcp` as a Streamable HTTP OAuth connector, then complete the SwiftXEO consent screen.
- **Codex CLI:**
```bash
codex mcp add swiftxeo --url https://www.swiftxeo.com/api/mcp
```

Full guide: [swiftxeo.com/integrations/chatgpt-mcp](https://www.swiftxeo.com/integrations/chatgpt-mcp)

### Gemini & Google Antigravity
- **Gemini (`gemini.google.com`):** Open **Customize → Connectors → + Custom**, paste `https://www.swiftxeo.com/api/mcp`, and sign in with OAuth.
- **Google Antigravity:** Download [`swiftxeo-antigravity-plugin.zip`](https://www.swiftxeo.com/skills/swiftxeo-antigravity-plugin.zip) (or install from the [Antigravity plugin repo](https://github.com/SwiftXEO-Inc/swiftxeo-antigravity-plugin)) and unzip it into `~/.gemini/config/plugins/`.

Full guide: [swiftxeo.com/integrations/gemini-mcp](https://www.swiftxeo.com/integrations/gemini-mcp)

### Cursor, VS Code & Generic `mcp.json` Clients
See [`examples/mcp.json`](./examples/mcp.json):

```json
{
  "mcpServers": {
    "swiftxeo": {
      "url": "https://www.swiftxeo.com/api/mcp"
    }
  }
}
```

If your client requires a static bearer token instead of OAuth, create a key (`sxk_live_...`) in your SwiftXEO workspace and pass it as an `Authorization: Bearer <token>` header.

---

## Plugin & Skill Downloads

| Bundle | Client | Download | Install Path |
| --- | --- | --- | --- |
| **All-in-one Claude Plugin** (MCP + 6 skills) | Claude Desktop / `claude.ai` | [`swiftxeo-plugin.zip`](https://www.swiftxeo.com/skills/swiftxeo-plugin.zip) | **Plugins → Add → Upload plugin** |
| **ChatGPT Desktop Plugin** (MCP + 6 skills) | ChatGPT Desktop | [`swiftxeo-openai-plugin.zip`](https://www.swiftxeo.com/skills/swiftxeo-openai-plugin.zip) | Import ZIP in ChatGPT Plugins |
| **Google Antigravity Plugin** (MCP + 6 skills) | Google Antigravity | [`swiftxeo-antigravity-plugin.zip`](https://www.swiftxeo.com/skills/swiftxeo-antigravity-plugin.zip) | `unzip swiftxeo-antigravity-plugin.zip -d ~/.gemini/config/plugins/` |
| **Claude Skills (individual)** | Claude Code (`~/.claude/skills/`) | [`brand-voice`](https://www.swiftxeo.com/skills/swiftxeo-brand-voice.zip) · [`content-week`](https://www.swiftxeo.com/skills/swiftxeo-content-week.zip) · [`repurpose`](https://www.swiftxeo.com/skills/swiftxeo-repurpose.zip) · [`seo-aeo-plan`](https://www.swiftxeo.com/skills/swiftxeo-seo-aeo-plan.zip) · [`content-pulse`](https://www.swiftxeo.com/skills/swiftxeo-content-pulse.zip) · [`product-carousel`](https://www.swiftxeo.com/skills/swiftxeo-product-carousel.zip) | Unzip into `~/.claude/skills/` |
| **Gemini Skills (individual)** | Gemini | [`brand-voice`](https://www.swiftxeo.com/skills/swiftxeo-brand-voice-gemini.zip) · [`content-week`](https://www.swiftxeo.com/skills/swiftxeo-content-week-gemini.zip) · [`repurpose`](https://www.swiftxeo.com/skills/swiftxeo-repurpose-gemini.zip) · [`seo-aeo-plan`](https://www.swiftxeo.com/skills/swiftxeo-seo-aeo-plan-gemini.zip) · [`content-pulse`](https://www.swiftxeo.com/skills/swiftxeo-content-pulse-gemini.zip) · [`product-carousel`](https://www.swiftxeo.com/skills/swiftxeo-product-carousel-gemini.zip) | Upload under **Customize → Skills → Create → Upload** |
| **ChatGPT Instruction Packs** | ChatGPT | [`brand-voice`](https://www.swiftxeo.com/skills/swiftxeo-brand-voice-chatgpt.txt) · [`content-week`](https://www.swiftxeo.com/skills/swiftxeo-content-week-chatgpt.txt) · [`repurpose`](https://www.swiftxeo.com/skills/swiftxeo-repurpose-chatgpt.txt) · [`seo-aeo-plan`](https://www.swiftxeo.com/skills/swiftxeo-seo-aeo-plan-chatgpt.txt) · [`content-pulse`](https://www.swiftxeo.com/skills/swiftxeo-content-pulse-chatgpt.txt) · [`product-carousel`](https://www.swiftxeo.com/skills/swiftxeo-product-carousel-chatgpt.txt) | Paste into Custom GPT / Project instructions |

---

## Available MCP Tools (38 Tools)

| Capability Group | Tools | What Your Assistant Can Do |
| --- | --- | --- |
| **Workspaces, Drafting, Queue & Dashboard (10)** | `list_workspaces`, `list_channels`, `create_post`, `update_post`, `cancel_post`, `list_posts`, `get_post_status`, `show_posts`, `show_queue`, `show_dashboard` | Inspect accessible workspaces, draft channel-native copy, attach media, set schedule times, render interactive post, queue, and dashboard MCP App cards, and queue items for human review |
| **Studio Pictures, Clips & Talking Avatars (7)** | `generate_image`, `generate_video`, `list_voices`, `generate_avatar`, `get_media_status`, `list_studio_models`, `list_studio_jobs` | Create pictures (Seedream 5.0/5.5, GPT Image 2.5/2.6, Nano Banana 2.1 & 3, Kling Image 4.0), short clips (Seedance 2.5 & 2.6, Gemini Omni 1.2 Flash with sound, Kling 4.0), and lip-synced Kling 4.0 Talking Avatars in your saved Personal Voice |
| **Brand Voice & Visual Seeds (5)** | `get_brand_profile`, `propose_brand_profile`, `list_seeds`, `create_seed`, `update_seed` | Read your saved Brand voice rules and create, update, or reuse consistent visual Seeds (`@handles`) across every picture, clip, carousel, or avatar |
| **Library, Uploads & Repurposing (6)** | `list_media`, `start_upload`, `add_media_from_url`, `transcribe_media`, `list_channel_posts`, `import_channel_posts` | Upload local media, inspect your Library, transcribe videos, and import recent Instagram or Facebook Page posts |
| **Web Research & SEO/AEO Site Audit (4)** | `read_webpage`, `look_up_link`, `get_platform_guidelines`, `audit_site` | Read public webpages, check live platform limits, and run read-only SEO and AEO site audits with an interactive scorecard card |
| **Blog Editor Drafts (3)** | `list_articles`, `create_article_draft`, `update_article_draft` | Draft and update long-form articles in the SwiftXEO Blog Editor using your Brand voice; publishing to hosted blogs, WordPress, Ghost, or Webhooks stays human-only |
| **Email Newsletter Drafts (3)** | `list_newsletters`, `create_newsletter_draft`, `update_newsletter_draft` | Draft and edit email newsletters in your Brand voice; sending broadcasts through your Resend account stays human-only |

**Intentionally omitted (`0` MCP tools):** `approve_post`, `publish_post`, and newsletter/blog send or publish actions do not exist in the MCP tool table. Every draft waits until a signed-in person confirms it in the SwiftXEO web app.

---

## Pricing & Free Tier

- **Free posting ($0/month):** Unlimited posting and scheduling on up to 2 channels, 38-tool hosted OAuth MCP access, 1 visual Seed, mandatory Queue approval, plus a 7-day trial with 100 Studio credits.
- **Solo ($19/month):** Up to 5 channels, 1,000 monthly Studio credits, 3 visual Seeds, 2 saved Personal Voices, hosted blog.
- **Creator ($39/month):** Up to 15 channels, 2,500 monthly Studio credits, unlimited visual Seeds, 5 saved Personal Voices, WordPress/Ghost/Webhook CMS connectors, BYO Resend email broadcasts, SEO & AEO site audits.
- **Team ($79/month):** Up to 30 channels per workspace, 5,000 shared monthly Studio credits, up to 5 team seats and 5 isolated client workspaces, Owner / Approver / Editor roles, 10 saved Personal Voices.
- **Top-ups:** 500 credits for $10 (never expire while you have an active plan).

Full pricing & exact per-model credit table: [swiftxeo.com/pricing](https://www.swiftxeo.com/pricing) ([Markdown mirror](https://www.swiftxeo.com/pricing.md))

---

## Links & Discovery

- **Website:** https://www.swiftxeo.com
- **MCP Overview & Docs:** https://www.swiftxeo.com/integrations/mcp
- **Human-Approved Publishing Architecture:** https://www.swiftxeo.com/use-cases/human-approved-ai-social-publishing
- **Feature Tutorials (Web Studio & AI Chat):** https://www.swiftxeo.com/docs/tutorials
- **LLM Reference:** https://www.swiftxeo.com/llms.txt
- **Official MCP Registry:** `io.github.SwiftXEO/swiftxeo`
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.SwiftXEO/swiftxeo
- **Product Hunt:** https://www.producthunt.com/products/swiftxeo
- **G2:** https://www.g2.com/products/swiftxeo/reviews
- **Support:** https://www.swiftxeo.com/support (`info@swiftxeo.com`)

---

## License

Documentation and starter configuration examples in this repository are licensed under the [MIT License](./LICENSE).
