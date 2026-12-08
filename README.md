# Humanic plugin

Connect an AI agent to [Humanic](https://humanic.ai), an AI email marketing platform for campaigns, cohorts, and analytics. This plugin bundles two things:

- A hosted MCP server connection: `https://mcp.humanic.ai/mcp` (streamable HTTP, sign in with your Humanic account via OAuth).
- A skill (`skills/humanic/SKILL.md`) that teaches the agent a safe workflow: inspect your organization, choose a cohort, draft a campaign, review it with you, and activate it only after you explicitly confirm.

## What is Humanic?

Humanic is an AI email marketing platform for ecommerce and Shopify brands. It helps you group customers into cohorts (segments), write email campaigns made of one or more steps, and measure how those campaigns perform (sends, opens, clicks, and conversions). This plugin brings that work into your AI client. You can ask the agent to look at your organization, pick or build a cohort, draft a campaign, revise the email content, and pull campaign analytics, all through Humanic's hosted MCP server.

The plugin itself contains no executable code. It only contains the skill instructions and a pointer to the hosted MCP server.

## What's in this repository

| Path | Purpose |
| --- | --- |
| `.claude-plugin/plugin.json` | Claude / Claude Code plugin manifest |
| `.cursor-plugin/plugin.json` | Cursor plugin manifest (skills from `./skills/`, MCP server from `./.mcp.json`) |
| `.codex-plugin/plugin.json` | Codex plugin manifest (skills from `./skills/`, MCP server from `./.mcp.json`) |
| `.mcp.json` | Remote MCP server: `https://mcp.humanic.ai/mcp` over streamable HTTP |
| `skills/humanic/SKILL.md` | Guided, confirm-before-send workflow for the agent |
| `PRIVACY.md` | How data flows when you use the plugin |
| `SUPPORT.md` | Support contact and troubleshooting |
| `LICENSE` | MIT license |

## Requirements

- A Humanic account.
- An AI client that supports remote MCP servers over streamable HTTP with OAuth: Claude (claude.ai, Desktop, Cowork), Claude Code, Cursor, or Codex.

## Sign in with OAuth

The server uses OAuth 2.0 (authorization code with PKCE and dynamic client registration). You don't need to create or paste an API key.

1. Add the plugin or the Humanic MCP server in your client (see Install below).
2. When the client connects to `https://mcp.humanic.ai/mcp`, it opens Humanic's sign-in page.
3. Sign in with your Humanic account, review the consent screen, and click **Allow**.
4. The agent can now use the Humanic tools for the organization tied to that account.

If sign-in loops or tools start returning authorization errors, remove the Humanic connection and add it again to restart OAuth. See [SUPPORT.md](SUPPORT.md).

## Install

### Claude (claude.ai, Desktop, Cowork)

- Once Humanic is listed in the Claude directory, add the Humanic plugin or connector from the directory.
- Until then, add it as a custom connector: go to **Customize > Connectors**, click **+ Add** then **Add custom connector**, enter `https://mcp.humanic.ai/mcp`, and connect. On Team and Enterprise plans, an Owner adds the connector for the organization.
- Then sign in with your Humanic account.

### Claude Code

Load the plugin from a local clone:

```bash
git clone https://github.com/Humanic-ai/humanic-plugin.git
claude --plugin-dir ./humanic-plugin
```

Or add only the MCP server:

```bash
claude mcp add --transport http humanic https://mcp.humanic.ai/mcp
```

Open `/mcp` in a session and complete the Humanic sign-in.

### Cursor

Add the remote server to `.cursor/mcp.json` in your project, or to your user-level `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "humanic": {
      "url": "https://mcp.humanic.ai/mcp"
    }
  }
}
```

Cursor prompts you to sign in with Humanic. This repository also ships `.cursor-plugin/plugin.json`, which points at the skill in `skills/` and the server in `.mcp.json`, so the bundle can be loaded as a Cursor plugin.

### Codex

Add the remote server and sign in:

```bash
codex mcp add humanic --url https://mcp.humanic.ai/mcp
codex mcp login humanic
```

This repository also ships `.codex-plugin/plugin.json`, which points at the skill in `skills/` and the server in `.mcp.json`.

## Tools

All tools work on the Humanic organization of the account you signed in with. The server exposes 15 tools: 7 read-only and 8 that write.

### Read-only tools

| Tool | What it does |
| --- | --- |
| `list_campaigns` | List campaigns for the organization (paginated). |
| `get_campaign` | Get a single campaign by ID, including its steps. |
| `get_campaign_analytics` | Get send and engagement analytics for a campaign (recipients, rates, conversion, and a breakdown by mailbox provider). |
| `list_cohorts` | List all segments (cohorts) for the organization. |
| `get_cohort` | Get a single segment by ID. |
| `get_current_organization` | Get the current organization profile. |
| `list_event_types` | List available event types in the organization. |

### Write tools

| Tool | What it does |
| --- | --- |
| `create_campaign` | Create a new draft campaign, optionally with steps. Nothing is sent. |
| `update_campaign` | Update campaign fields such as name, description, purpose, sender, and email provider. Status can't be changed here. |
| `update_step_content` | Replace a campaign step's email content using MJML. HTML is generated from the MJML. |
| `activate_campaign` | Activate (start) a campaign. **This sends real email to the campaign's recipients.** |
| `pause_campaign` | Pause an active campaign. Queued emails stop; `activate_campaign` resumes it. |
| `complete_campaign` | Mark a campaign as complete. This is final: the campaign stops sending and can't be resumed. |
| `create_cohort` | Create a segment. |
| `update_cohort` | Update a segment. |

Campaign status only changes through `activate_campaign`, `pause_campaign`, and `complete_campaign`.

## Safety

- **Campaigns send only after you explicitly confirm.** `create_campaign` creates a draft and sends nothing. `activate_campaign` starts sending real email, so the skill tells the agent to show you the campaign and wait for your explicit yes before calling it.
- The agent also confirms with you before other writes: editing a campaign or its step content, creating or changing a cohort, and pausing or completing a campaign.
- The plugin only reaches Humanic's MCP server at `mcp.humanic.ai`. It runs nothing on your machine.

## Privacy

The plugin stores nothing itself. Your AI client sends tool requests to Humanic's hosted MCP server over OAuth. See [PRIVACY.md](PRIVACY.md) and the Humanic privacy policy at https://humanic.ai/privacy.

## Support

- Email: support@humanic.ai
- Docs: https://humanic.gitbook.io/humanic/getting-started-with-humanic/humanic-mcp-server
- Troubleshooting: [SUPPORT.md](SUPPORT.md)

## License

MIT. See [LICENSE](LICENSE).
