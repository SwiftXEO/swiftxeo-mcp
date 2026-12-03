# SwiftXEO MCP Server

[![SwiftXEO MCP connector](https://glama.ai/mcp/connectors/io.github.SwiftXEO/swiftxeo/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.SwiftXEO/swiftxeo)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.SwiftXEO%2Fswiftxeo-0B0B0B?style=flat&labelColor=E1FF2D)](https://registry.modelcontextprotocol.io/v0/servers?search=swiftxeo)
[![MCPServers.org](https://img.shields.io/badge/Listed%20on-MCPServers.org-151515?style=flat)](https://mcpservers.org/servers/www-swiftxeo-com-integrations-mcp)

Official documentation, quick-start configurations, and starter templates for the hosted **SwiftXEO Model Context Protocol (MCP) server**.

Connect Claude, Claude Code, ChatGPT, Codex CLI, Gemini, Google Antigravity, Cursor, or VS Code to your SwiftXEO workspace so your AI assistant can draft platform-native posts, generate pictures and short video clips in Studio for image and video generation, and place every post in your Queue waiting for your tap on Approve.

- **Hosted MCP endpoint:** `https://www.swiftxeo.com/api/mcp`
- **Transport:** Streamable HTTP (no local server or package install required)
- **Authentication:** OAuth 2.1 with dynamic client registration (or static `sxk_live_` bearer key for CLI/editor clients)
- **Human-approval boundary:** There is no approve or publish tool in MCP. Only a signed-in person can tap **Approve** in the Queue, bound to the exact text, media, channels, and publish time on screen.
- **Supported channels (live):** Instagram, Facebook, LinkedIn (personal profiles and company pages), X, Pinterest, and YouTube *(TikTok pending review)*.

---

## Quick Start by Client

### Claude (`claude.ai` & Claude Desktop)
**Option A: All-in-one Plugin Zip (recommended for Claude Desktop & `claude.ai`)**
1. Download [`swiftxeo-plugin.zip`](https://www.swiftxeo.com/skills/swiftxeo-plugin.zip) (also available under [GitHub Releases](https://github.com/SwiftXEO/swiftxeo-mcp/releases/latest)).
2. Open **Plugins → Add → Upload plugin** in Claude Desktop or `claude.ai` and select `swiftxeo-plugin.zip`.
3. Open the plugin's **Connectors** tab and sign in with your SwiftXEO account over OAuth.

The plugin bundles `.mcp.json` (`https://www.swiftxeo.com/api/mcp`) together with all three workflow skills (`brand-voice`, `content-week`, and `repurpose`).

**Option B: Custom Connector only**
1. Open **Settings → Connectors → Add custom connector** on `claude.ai` or Claude Desktop.
2. Paste `https://www.swiftxeo.com/api/mcp` and leave Client ID / Client Secret blank.
3. Complete the SwiftXEO OAuth prompt.
4. Built-in workflow prompts (`set_up_brand_voice`, `repurpose_video`, `plan_content_week`) appear under **+ → Connectors → SwiftXEO**.

Full guide: [swiftxeo.com/integrations/claude-mcp](https://www.swiftxeo.com/integrations/claude-mcp)

### Claude Code CLI
```bash
claude mcp add --transport http swiftxeo https://www.swiftxeo.com/api/mcp
```

### ChatGPT & OpenAI Codex CLI
- **ChatGPT:** Add `https://www.swiftxeo.com/api/mcp` as a Streamable HTTP OAuth connector, then complete the SwiftXEO consent screen.
- **Codex CLI:**
```bash
codex mcp add swiftxeo --url https://www.swiftxeo.com/api/mcp
```

Full guide: [swiftxeo.com/integrations/chatgpt-mcp](https://www.swiftxeo.com/integrations/chatgpt-mcp)

### Gemini & Google Antigravity
- **Gemini (`gemini.google.com`):** Open **More → Customize → Connectors → + Custom**, paste `https://www.swiftxeo.com/api/mcp`, and sign in with OAuth.
- **Google Antigravity:** Download [`swiftxeo-antigravity-plugin.zip`](https://www.swiftxeo.com/skills/swiftxeo-antigravity-plugin.zip) (or from [GitHub Releases](https://github.com/SwiftXEO/swiftxeo-mcp/releases/latest)) and unzip it into `~/.gemini/config/plugins/`.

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
| **All-in-one Claude Plugin** (MCP + 3 skills) | Claude Desktop / `claude.ai` | [`swiftxeo-plugin.zip`](https://www.swiftxeo.com/skills/swiftxeo-plugin.zip) | **Plugins → Add → Upload plugin** |
| **Google Antigravity Plugin** (MCP + 3 skills) | Google Antigravity | [`swiftxeo-antigravity-plugin.zip`](https://www.swiftxeo.com/skills/swiftxeo-antigravity-plugin.zip) | `unzip swiftxeo-antigravity-plugin.zip -d ~/.gemini/config/plugins/` |
| **Claude Skills (individual)** | Claude Code (`~/.claude/skills/`) | [`brand-voice`](https://www.swiftxeo.com/skills/swiftxeo-brand-voice.zip) · [`content-week`](https://www.swiftxeo.com/skills/swiftxeo-content-week.zip) · [`repurpose`](https://www.swiftxeo.com/skills/swiftxeo-repurpose.zip) | Unzip into `~/.claude/skills/` |
| **Gemini Skills (individual)** | Gemini | [`brand-voice`](https://www.swiftxeo.com/skills/swiftxeo-brand-voice-gemini.zip) · [`content-week`](https://www.swiftxeo.com/skills/swiftxeo-content-week-gemini.zip) · [`repurpose`](https://www.swiftxeo.com/skills/swiftxeo-repurpose-gemini.zip) | Import into Gemini Gems / skills |
| **ChatGPT Instruction Packs** | ChatGPT | [`brand-voice`](https://www.swiftxeo.com/skills/swiftxeo-brand-voice-chatgpt.txt) · [`content-week`](https://www.swiftxeo.com/skills/swiftxeo-content-week-chatgpt.txt) · [`repurpose`](https://www.swiftxeo.com/skills/swiftxeo-repurpose-chatgpt.txt) | Paste into Custom GPT / Project instructions |

---

## Available MCP Tools

| Capability Group | Tools | What Your Assistant Can Do |
| --- | --- | --- |
| **Drafting & Queue** | `create_post`, `update_post`, `cancel_post`, `list_posts`, `get_post_status`, `show_queue`, `show_posts` | Draft channel-native copy, attach media, set schedule times, and queue posts for human approval |
| **Studio Media Generation** | `generate_image`, `generate_video`, `get_media_status`, `list_studio_models`, `list_studio_jobs` | Generate pictures (Seedream 5.0/5.5, GPT Image 2.5/2.6, Nano Banana 2.1) and short clips (Seedance 2.5, Gemini Omni 1.2 Flash with sound) |
| **Brand Voice & Visual Seeds** | `get_brand_profile`, `propose_brand_profile`, `list_seeds`, `list_media` | Read your saved Brand voice rules and reuse visual Seeds (`@handles`) for consistent characters and products |
| **Research & Repurposing** | `read_webpage`, `look_up_link`, `transcribe_media`, `list_channel_posts`, `import_channel_posts`, `get_platform_guidelines`, `start_upload`, `add_media_from_url` | Read articles, transcribe videos, check live network limits, and upload media to your Library |

**Intentionally omitted:** `approve_post` and `publish_post` do not exist in the MCP tool table. Every draft waits in your Queue until a signed-in person taps **Approve**.

---

## Pricing & Free Tier

- **Free posting ($0/month):** Unlimited posting and scheduling on up to 2 channels, hosted OAuth MCP access, 1 visual Seed, mandatory Queue approval, plus a 7-day trial with 100 Studio credits.
- **Solo ($19/month):** Up to 5 channels, 1,000 monthly Studio credits, 3 visual Seeds.
- **Creator ($39/month):** Up to 15 channels, 2,500 monthly Studio credits, unlimited visual Seeds.
- **Top-ups:** 500 credits for $10 (never expire while you have an active plan).

Full pricing & exact per-model credit table: [swiftxeo.com/pricing](https://www.swiftxeo.com/pricing) ([Markdown mirror](https://www.swiftxeo.com/pricing.md))

---

## Links & Discovery

- **Website:** https://www.swiftxeo.com
- **MCP Overview & Docs:** https://www.swiftxeo.com/integrations/mcp
- **Human-Approved Publishing Architecture:** https://www.swiftxeo.com/use-cases/human-approved-ai-social-publishing
- **LLM Reference:** https://www.swiftxeo.com/llms.txt
- **Official MCP Registry:** `io.github.SwiftXEO/swiftxeo`
- **Glama Connector:** https://glama.ai/mcp/connectors/io.github.SwiftXEO/swiftxeo
- **Product Hunt:** https://www.producthunt.com/products/swiftxeo
- **G2:** https://www.g2.com/products/swiftxeo/reviews
- **Support:** https://www.swiftxeo.com/support (`info@swiftxeo.com`)

---

## License

Documentation and starter configuration examples in this repository are licensed under the [MIT License](./LICENSE).
