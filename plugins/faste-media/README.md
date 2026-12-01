# Faste Media Plugin for Claude

Official **Faste Media BaaS** plugin & Remote MCP connector for **Claude.ai, Claude Desktop, Cowork, and Claude Code**, enabling safe AI image and video generation, editing, upscaling, Creative Projects (cross-session DAG Flow Graph), credit inspection, and QRIS balance top-ups through Faste's remote Model Context Protocol (MCP) server (`https://api.faste.dev/mcp`).

## Data Handling & Privacy

When you connect Faste via **OAuth 2.1 + PKCE (`S256`)**, Claude authenticates with `https://api.faste.dev/mcp` using short-lived, revocable OAuth access tokens (`faste_at_*`) bound to a dedicated scoped agent key (automatically provisioned on 1-click sign-in at `https://faste.dev/oauth/authorize`, or bound to your own custom scoped API key with budget caps & model allowlists). Tool calls send only the generation prompts, model parameters, Creative Project metadata, optional public media URLs, idempotency keys, or confirmed top-up amounts you request. Faste returns structured job metadata, integer credit balances (`1 Credit = Rp 100`), QRIS payment links (only when `billing:write` is granted and you confirm an amount), and generated image or video URLs hosted on `https://obj.faste.dev` (30-day retention for standalone jobs; permanent storage while a Creative Project remains active). Revoking the associated API key in [Faste Console](https://faste.dev/keys) immediately disconnects all OAuth sessions.

Read our full [Privacy Policy](https://faste.dev/privacy) for retention, subprocessor, and data deletion details.

## Included Capabilities

- **Remote MCP Server** (`.mcp.json`): Zero-install Streamable HTTP connection to `https://api.faste.dev/mcp` with automatic **OAuth 2.1 + PKCE (`S256`)** 1-click sign-in (**15 core tools**: `list_models`, `get_model_schema`, `estimate_cost`, `get_account_balance`, `create_topup`, `get_topup_status`, `generate_media`, `get_job_status`, `list_jobs`, `list_project_templates`, `create_project`, `list_projects`, `get_project_graph`, `add_project_node`, `connect_project_nodes`).
- **Interactive MCP Apps UI**: Self-contained Media Viewer (image/video/audio playback, live polling, download) and QRIS Top-Up Card widgets, plus automatic inline visual image previews.
- **Agent Skill** (`skills/faste-media-gen/SKILL.md`): Guides Claude through schema-first parameter validation, pre-flight credit estimation, cost confirmation for expensive jobs, Creative Project lineage tracking, deterministic idempotency keys, async video polling, QRIS top-up safety, and CDN retention reminders.
- **Slash Commands**:
  - `/generate-image` — Generate or edit an AI image safely with schema and cost checks
  - `/generate-video` — Generate or animate an AI video with mandatory pre-flight cost confirmation
  - `/character-sheets` — Generate a standardized 3-panel single-face character reference sheet (headless front full-body, back full-body, and large 0° frontal ID portrait)
  - `/check-balance` — Inspect credits, concurrency limits, and active API key budget guardrails
  - `/topup-credits` — Generate a QRIS top-up link (requires `billing:write`) and verify settlement

---

## Installation & Sign-In

### Option 1: Claude.ai & Claude Desktop — 1-Click Custom Connector (Fastest)

1. Open **Settings → Connectors → Add custom connector** in Claude.ai or Claude Desktop.
2. Enter the Remote MCP URL:
   ```text
   https://api.faste.dev/mcp
   ```
3. Click **Add / Connect**. Your browser opens `https://faste.dev/oauth/authorize`.
4. Sign in with your Faste account and click **Authorize & Connect** in 1 click (optional: expand **Use an API key instead** if you want to bind a custom scoped `sk_live_...` key with per-job/daily caps).

### Option 2: Claude Desktop & Cowork — Public Marketplace Repository

1. Open **Plugins → Add marketplace → Add from a repository** and enter **`mangerik/faste-plugins`**.
2. Install **`faste-media`** and click **Connect**.
3. Complete 1-click OAuth 2.1 sign-in at `https://faste.dev/oauth/authorize`.

### Option 3: Claude Code CLI

```bash
claude plugin marketplace add mangerik/faste-plugins
claude plugin install faste-media@faste-plugins
```

Run `/mcp` inside Claude Code to complete 1-click OAuth 2.1 sign-in, then run `/check-balance` to verify your connection and credit balance.

---

## Documentation & Optional Local CLI

This plugin uses Faste's hosted Remote MCP server (`https://api.faste.dev/mcp`) and requires no local binary installation. For full API reference, scoped agent API key setup, or optional local workspace upload/download tools (`faste-mcp`), see the official [Faste Agent Harness Documentation](https://faste.dev/docs#agent-harnesses).
