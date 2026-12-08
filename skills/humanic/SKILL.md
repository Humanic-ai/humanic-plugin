---
name: humanic
description: Work with a Humanic organization's email marketing through its MCP tools. Use when the user wants to inspect campaigns, cohorts (segments), event types, or analytics, draft or edit an email campaign or its step content, create or update a cohort, or pause, complete, or activate a campaign. Activating a campaign sends real emails, so it always requires explicit user confirmation.
---

# Humanic

Humanic is an AI email marketing platform. Work is organized around an organization, cohorts (segments of that organization's audience), campaigns made of one or more email steps, and campaign analytics.

Use this workflow to plan, draft, review, and analyze campaigns and cohorts. Read-only tools are safe to call at any time. Any write, and especially any send, needs the user's explicit confirmation first.

## Tools

Read-only:
- `get_current_organization`: current organization profile.
- `list_campaigns`, `get_campaign`: campaign list and a single campaign with its steps.
- `list_cohorts`, `get_cohort`: segment list and a single segment.
- `list_event_types`: event type catalog, useful for cohort filters.
- `get_campaign_analytics`: send and engagement analytics for a campaign.

Writes (confirm with the user first):
- `create_campaign`: create a draft campaign with optional steps. Nothing is sent.
- `update_campaign`: update campaign fields (not status).
- `update_step_content`: replace a step's email content (MJML).
- `create_cohort`, `update_cohort`: create or change a segment.
- `pause_campaign`: pause an active campaign (resumable).
- `complete_campaign`: mark a campaign complete. Final, can't be resumed.
- `activate_campaign`: start a campaign. **Sends real email to the campaign's recipients.**

## Workflow

### 1. Plan
- Call `get_current_organization` to confirm which organization you are working in.
- Call `list_cohorts` (and `get_cohort` for details) to see the available audiences. Use `list_event_types` if the audience depends on tracked events.
- Call `list_campaigns` and `get_campaign` to see what already exists, so you don't duplicate a campaign.
- Propose a plan: the goal, the target cohort, the number of steps and their timing, and the message angle. Get the user's agreement on the plan before drafting.

### 2. Draft
- Create the draft with `create_campaign` (after confirmation). Add steps with `name`, a delay (`delay` plus `unit`: minute, hour, day, or week), and `mjml_content`.
- Revise step content with `update_step_content`, and campaign settings (name, sender, and so on) with `update_campaign`, only when the user asks.
- If the user wants a new or changed audience, propose the cohort definition first, then call `create_cohort` or `update_cohort` after they agree.
- Tell the user the campaign is a draft and nothing has been sent.

### 3. Review
- Read the draft back with `get_campaign` and show the user: campaign name, sender name and email, target cohort, each step with its timing, subject line, and a readable summary of the email content.
- Point out anything missing or risky, such as a missing sender or a step with no content.
- Ask whether they want changes or want to activate. A finished-looking draft is not permission to send.

### 4. Activate (only on explicit confirmation)
- Before calling `activate_campaign`, state plainly that activating sends real email to the campaign's recipients, and ask the user to confirm.
- Call `activate_campaign` only after a clear yes for that specific campaign. Do not treat silence, an earlier approval for a different campaign, or a request to "draft" or "prepare" as permission.
- Use `pause_campaign` to stop an active campaign (it can be resumed) and `complete_campaign` to end it for good, each only after confirmation.

### 5. Analyze
- Call `get_campaign_analytics` for a sent or running campaign and summarize recipients, rates, conversions, and the mailbox-provider breakdown when present.
- Suggest improvements, but don't change, pause, or send anything unless the user confirms.
