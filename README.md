# Buffer

Plugin that connects agents to [Buffer](https://buffer.com) through Buffer's official remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

Read your connected social channels, browse the queue and drafts, draft, schedule, edit, and publish posts, capture ideas, reuse post templates, manage tags, and pull post analytics, all from chat.

## Install

Install **Buffer** from your app's plugin marketplace, then sign in with your Buffer account when prompted. See the [MCP integration guide](https://developers.buffer.com/guides/integrations/mcp.html) for steps for your app.

## MCP

```json
{
  "mcpServers": {
    "buffer": {
      "type": "http",
      "url": "https://mcp.buffer.com/mcp",
      "placement": "server"
    }
  }
}
```

Keep `"placement": "server"`: without it, Grok Bot shows the plugin as installed but never shows the Buffer sign-in card.

Auth is OAuth. Your app prompts for Buffer sign-in when the plugin connects, and there is no client ID or API key to configure. Each user signs in with their own Buffer account.

## Before you connect

You need a Buffer account ([sign up](https://buffer.com)) with at least one connected social channel. Requests count against the same [rate limits](https://developers.buffer.com/guides/api-limits.html) as any other API client, with quotas that depend on your plan; tool responses report the remaining quota. The connection covers your whole account, every organization and channel in it, so if you belong to more than one organization, the agent will ask which one you mean.

## What agents can do

| Category | Capabilities |
| --- | --- |
| Account | `get_account` returns the signed-in account, its organizations with plan limits and member counts, and the account timezone with its current local time, which the agent uses to turn "tomorrow at 5pm" into a real timestamp |
| Channels | `list_channels` lists the social accounts connected to an organization (service, type, avatar, connection status); `get_channel` adds a channel's posting schedule, posting goals, queue status, timezone, link shortening, and service-specific data such as Pinterest boards |
| Posts | `list_posts` filters by channel, status (`draft`, `needs_approval`, `scheduled`, `sending`, `sent`, `error`), tags, and date ranges, with optional per-post metrics; `get_post` reads one post in full including any publishing error; `create_post` schedules or publishes on one channel with queue, share-now, share-next, or custom-time modes, media, threads, link previews, service metadata, and a save-to-draft option; `edit_post` changes text, media, tags, or scheduling; `delete_post` removes a post from Buffer permanently (a post already published stays on the network) |
| Ideas | `list_ideas` and `list_idea_groups` browse the ideas board; `create_idea` saves a concept with title, text, media, tags, target services, and target date without scheduling anything |
| Post templates | `list_post_templates` and `get_post_template` browse Buffer's public templates and your own; `create_post_template`, `update_post_template`, and `delete_post_template` manage reusable templates with `{{placeholders}}` at private or internal visibility |
| Tags | `list_tags` and `get_tag` read an organization's tags, the shared labels on posts and ideas; `create_tag`, `update_tag`, and `delete_tag` manage them |
| Analytics | `get_aggregated_post_metrics` totals reactions, comments, and, where every channel supports them, reach, impressions, and engagement rate across posts in a date range of up to 365 days (on the Free plan, starting within the last 31 days) |

The server also offers a `review_weekly_posts` prompt that groups the week's scheduled posts by channel.

The hosted runtime is the source of truth for tool names and schemas.

## Notes

- **Publishing is live to real social accounts.** `create_post` or `edit_post` with `shareNow` publishes immediately, and `automatic` scheduling publishes without a further check; `delete_post` and `delete_tag` cannot be undone. Confirm the channel, text, and time before letting the agent publish or schedule, and keep your app's tool-approval prompts on for write tools.
- `saveToDraft` on `create_post` or `edit_post` saves the post as a draft that won't publish until it's scheduled, and `schedulingType: notification` sends you a reminder to post manually rather than publishing for you.
- Post metrics refresh once a day, so analytics can lag the social network by up to a day.

## Docs

- MCP integration guide: https://developers.buffer.com/guides/integrations/mcp.html
- MCP overview: https://buffer.com/mcp
- API reference: https://developers.buffer.com/
- Server URL: https://mcp.buffer.com/mcp

## License

MIT. The Buffer name and logo are trademarks of Buffer and are not licensed under it.
