# Faste Plugins Marketplace for Claude

[![M8ven Score](https://m8ven.ai/badge/mcp/mangerik-faste-plugins-evpeuz?v=e9bf99e259a8938126c724f57a2247ef)](https://m8ven.ai/mcp/mangerik-faste-plugins-evpeuz?s=readme)

Official public plugin marketplace & Remote MCP directory package for **[Faste Media BaaS](https://faste.dev)** (`https://api.faste.dev/mcp`), compatible with **Claude Desktop**, **Cowork**, **Claude Code**, **Cursor**, **OpenAI Codex**, and **Hermes Agent**.

Faste provides a single white-label gateway for 16 production AI image and video models with **Creative Projects & Cross-Session DAG Flow Graph** (`prj_*`), permanent media storage for active projects, unified prepaid integer credits (**Global USD** via Card/Apple Pay/Google Pay/PayPal at `$1.00 = 150 Credits` and **Indonesia QRIS** at `1 Credit = Rp 100`), Pay-Only-For-Success 100% auto-refunds, interactive **MCP Apps** media preview/playback/download widgets, automatic visual image inspection for Claude, scoped API key guardrails, and native **OAuth 2.1 + PKCE (`S256`)** sign-in.

---

## Option 1: Claude.ai & Claude Desktop — 1-Click Custom Connector

1. Open **Settings → Connectors → Add custom connector** in Claude.ai or Claude Desktop.
2. Enter the Remote MCP URL:
   ```text
   https://api.faste.dev/mcp
   ```
3. Click **Add / Connect** — your browser opens `https://faste.dev/oauth/authorize` for 1-click sign-in with your Faste account (no manual API key copy-paste needed; scoped `sk_live_...` key binding remains available as an optional mode).

## Option 2: Install Plugin in Claude Desktop / Cowork

1. Open **Plugins → Add marketplace → Add from a repository**.
2. Enter:
   ```text
   mangerik/faste-plugins
   ```
3. Install **`faste-media`** and click **Connect**.
4. Your browser opens `https://faste.dev/oauth/authorize` — approve in 1 click with your Faste account (or bind a scoped API key).

## Option 3: Install in Claude Code CLI

```bash
claude plugin marketplace add mangerik/faste-plugins
claude plugin install faste-media@faste-plugins
```

Then run `/mcp` to authenticate in 1 click via OAuth 2.1, or verify with `/check-balance`.

---

## Included Plugins

| Plugin | Version | Description |
| :--- | :---: | :--- |
| **[`faste-media`](./plugins/faste-media)** | `1.5.1` | Remote Streamable HTTP MCP (`https://api.faste.dev/mcp` via OAuth 2.1) with Creative Projects & DAG Flow Graph (`create_project`, `list_projects`, `get_project_graph`, `add_project_node`, `connect_project_nodes`), interactive MCP Apps Media Viewer & Multi-Currency Top-Up Card, `faste-media-gen` Agent Skill, and 5 slash commands (`/generate-image`, `/generate-video`, `/character-sheets`, `/check-balance`, `/topup-credits`). |

---

## Security, Privacy & Developer Resources

- **OAuth 2.1 + Live Policy Inheritance:** OAuth access tokens (`faste_at_*`) inherit your source API key's exact `scopes`, `allowed_models`, `max_credits_per_job`, `daily_spend_limit_credits`, and `expires_at`. Revoking the API key immediately disconnects all active sessions.
- **Media Retention:** Standalone outputs on `https://obj.faste.dev` are automatically deleted after 30 days and standalone uploads expire after 24 hours; assets linked to an active **Creative Project** are retained permanently while the project remains active.
- **MCP Overview & Harness Setup:** https://faste.dev/mcp
- **16 Active Models Catalog:** https://faste.dev/models
- **Pricing & Credit Calculator (USD & IDR):** https://faste.dev/pricing
- **Creative Workflow Templates:** https://faste.dev/templates
- **Documentation:** https://faste.dev/docs/mcp-server
- **OpenAPI 3.1 Spec:** https://faste.dev/openapi.json · **LLMs Index:** https://faste.dev/llms.txt
- **Starter Kit Examples (TS / Python / Go):** https://github.com/mangerik/faste-starter-kit
- **Changelog:** https://faste.dev/changelog
- **Privacy Policy:** https://faste.dev/privacy · **Terms of Service:** https://faste.dev/terms
