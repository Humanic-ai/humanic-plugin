# Humanic plugin

Connect your AI assistant to Humanic, an AI email marketing platform for campaigns, cohorts, and analytics. This plugin bundles two things:

- A hosted MCP server connection over a streamable remote transport. Sign in with your Humanic account via OAuth when your client connects.
- A skill that teaches a safe workflow: inspect your organization, choose a cohort, draft a campaign, review it with you, and activate it only after you explicitly confirm.

## What is Humanic?

Humanic is an AI email marketing platform for ecommerce and Shopify brands. It helps you group customers into cohorts (segments), write email campaigns made of one or more steps, and measure how those campaigns perform (sends, opens, clicks, and conversions). This plugin brings that work into your AI client. You can ask your assistant to look at your organization, pick or build a cohort, draft a campaign, revise the email content, and pull campaign analytics, all through Humanic's hosted MCP server.

The plugin itself contains no executable code. It only contains the skill instructions and a pointer to the hosted MCP server.

## What's in this repository

| Area | Purpose |
| --- | --- |
| Claude plugin manifest | Metadata for Claude and Claude Code |
| Cursor and Codex plugin manifests | Optional manifests for other supported clients |
| MCP server configuration | Remote Humanic MCP endpoint |
| Humanic skill | Guided, confirm-before-send workflow |
| Privacy and support docs | How data flows and how to get help |
| License | MIT license |

## Requirements

- A Humanic account.
- An AI client that supports remote MCP servers with OAuth (for example Claude, Claude Code, Cursor, or Codex).

## Sign in with OAuth

The server uses OAuth 2.0 (authorization code with PKCE and dynamic client registration). You do not need to create or paste a manual token.

1. Add the Humanic plugin from the Claude plugin directory (or enable the plugin bundle in a supported client).
2. When the client connects to Humanic's hosted MCP server, it opens Humanic's sign-in page.
3. Sign in with your Humanic account, review the consent screen, and click **Allow**.
4. Your assistant can now use the Humanic tools for the organization tied to that account.

If sign-in loops or tools start returning authorization errors, remove the Humanic connection and add it again to restart OAuth. See the Support section in this repository.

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

- **Campaigns send only after you explicitly confirm.** `create_campaign` creates a draft and sends nothing. `activate_campaign` starts sending real email, so the skill tells your assistant to show you the campaign and wait for your explicit yes before calling it.
- Your assistant also confirms with you before other writes: editing a campaign or its step content, creating or changing a cohort, and pausing or completing a campaign.
- The plugin only reaches Humanic's hosted MCP server. It runs nothing on your machine.

## Privacy

The plugin stores nothing itself. Your AI client sends tool requests to Humanic's hosted MCP server over OAuth. See the Privacy section in this repository.

## Support

See the Support section in this repository.

## License

MIT. See the LICENSE file in this repository.