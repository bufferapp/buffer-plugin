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

You need a Buffer account ([sign up](https://buffer.com)). Requests count toward Buffer's API [rate limits](https://developers.buffer.com/guides/api-limits.html).

## Notes

- **Publishing is live to real social accounts.** The agent can publish, schedule, and delete for you. Confirm the channel, text, and time before it publishes or schedules a post, confirm what it's about to delete and treat deletion as permanent, and keep your app's tool-approval prompts on for write tools.
- The hosted runtime is the source of truth for tool names and schemas.

## Docs

- MCP integration guide: https://developers.buffer.com/guides/integrations/mcp.html
- MCP overview: https://buffer.com/mcp
- API reference: https://developers.buffer.com/
- Server URL: https://mcp.buffer.com/mcp

## License

MIT. The Buffer name and logo are trademarks of Buffer and are not licensed under it.
