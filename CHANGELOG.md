# Changelog

All notable changes to this plugin will be documented here.

## 1.0.4 (current Buffer logo)

- Logo: replaced the 2019 navy mark with Buffer's current green mark, from the logo buffer.com publishes, on a 512×512 white tile. The white tile keeps the dark-green mark readable on dark themes.

## 1.0.3 (README that stays accurate)

- README: removed the tool table and the prompt line. The hosted server lists its tools live, so the README no longer repeats them and new or changed tools can't make it stale.
- README: cut "Before you connect" to the account and rate-limit facts, and Notes to the publishing safety advice and the line that the hosted server is the source of truth. Dropped the connected-channel requirement and details the server controls (plan quotas, quota reporting, organization selection, metrics refresh, draft and reminder behavior).

## 1.0.2 (Buffer-owned repo)

- Moved to Buffer's own repository, with Buffer as author and copyright holder alongside Cursor. Versions 1.0.0 and 1.0.1 were published by Cursor from `cursor/plugins`.
- README: matched today's MCP server (removed the GraphQL tools and `buffer://schema` resource, added the tag tools), showed `"placement": "server"` in the config example, and rewrote install and sign-in steps so they don't name a specific app.
- Rewrote the plugin description to cover planning, publishing, the queue, ideas, and analytics.
- LICENSE: added Buffer's copyright and a note that the Buffer name and logo are not licensed.

## 1.0.1 — hosted placement

- Declares `"placement": "server"` on the MCP server so Grok Bot (desktop and mobile) dials it through the hosted MCP path. Without it the row stays UNDECIDED and never shows a connect / sign-in card in Grok Bot.

## 1.0.0 — initial release

- Added the `buffer` MCP server pointing at Buffer's hosted Streamable HTTP endpoint (`https://mcp.buffer.com/mcp`).
- Auth uses OAuth with Buffer user login (PKCE, dynamic client registration via `auth.buffer.com`) — no API key or client ID to configure. Registration was verified to accept every Cursor redirect set, including Grok Bot mobile.
- Logo: Buffer's official stacked mark, from the icon published on buffer.com, on a 192×192 tile.
