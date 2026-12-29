<p align="center"><img src="assets/logo-400.png" width="96" alt="Social media studio"></p>

# Social media studio MCP server

[Social media studio](https://so-me.studio) is a social media scheduler with a hosted
[Model Context Protocol](https://modelcontextprotocol.io) server. Connect it to Cline, Claude,
Cursor, VS Code, Windsurf, Codex or any other MCP client, and your assistant can draft,
schedule and publish posts, check media, read your inbox and look at analytics in your
Social media studio workspace.

This repository holds the setup instructions. The server itself is hosted: there is nothing to
install or run locally.

| | |
|---|---|
| Endpoint | `https://api.so-me.studio/mcp/assistant` |
| Tools | 79, the same as in our Claude and ChatGPT listings |
| Transport | Streamable HTTP (POST, stateless) |
| Auth | OAuth 2.1 with PKCE, or an API key in the `X-API-Key` header |
| Docs | https://docs.so-me.studio/mcp/overview |
| Tool reference | https://docs.so-me.studio/mcp/tools |

## What it can do

- Publish or schedule posts to X, LinkedIn (profiles and Pages), Instagram, Facebook, TikTok,
  YouTube, Threads, Pinterest, Bluesky, Mastodon, Google Business Profile, WordPress, Dev.to,
  Dribbble, Discord and Slack.
- Build threads for X, Threads, Bluesky and Mastodon, add a first comment, save drafts.
- Upload media and check it against each platform's limits before posting.
- List what is on the calendar, retry failed posts.
- Read the unified inbox and comments and reply, hide, assign or close them.
- Look at analytics for the workspace, each account and each post.
- Approve or reject posts, write notes on them for the team, and manage Platform Sync and
  Auto-share rules.

Your own agent needs more, such as link-in-bio pages, AI captions or webhooks? The full catalog of
over 200 tools is at `https://api.so-me.studio/mcp`. Some clients cannot take that many: VS Code
allows 128 tools in one request.

## Requirements

- A Social media studio account on a plan with MCP access (Lite or higher; see
  [pricing](https://so-me.studio/pricing)). Tool calls use the plan's MCP credits.
- Social accounts already connected in the app at https://app.so-me.studio/accounts.

## Set up in Cline

Create an API key in the app under **Settings → API**
(https://app.so-me.studio/settings?tab=api), then open Cline → **MCP Servers** → **Configure**
and add:

```json
{
  "mcpServers": {
    "social-media-studio": {
      "type": "streamableHttp",
      "url": "https://api.so-me.studio/mcp/assistant",
      "headers": { "X-API-Key": "sk_live_your_key" }
    }
  }
}
```

Save, and the server's tools appear in Cline. Ask: "List my connected social accounts."

Step-by-step instructions for an AI agent installing this server are in
[llms-install.md](llms-install.md).

## Other clients

Any client that supports remote MCP servers works with the same URL. Clients that support MCP
OAuth (Claude, Cursor, VS Code and others) can connect without an API key: add the URL and sign
in on the page that opens. Guides:

- [Claude Code](https://docs.so-me.studio/mcp/claude-code) and
  [Claude Desktop](https://docs.so-me.studio/mcp/claude-desktop)
- [Cursor](https://docs.so-me.studio/mcp/cursor)
- [VS Code](https://docs.so-me.studio/mcp/vscode)
- [Windsurf](https://docs.so-me.studio/mcp/windsurf)
- [Codex](https://docs.so-me.studio/mcp/codex)
- [Gemini CLI](https://docs.so-me.studio/mcp/gemini-cli)

## Example prompts

1. "List my connected social accounts."
2. "Schedule this for my LinkedIn Page on Monday at 9:00: …"
3. "Turn this blog post into a five-part X thread and schedule it for tomorrow at 15:00 UTC."
4. "Check whether this video works as a TikTok and an Instagram Reel before I post it."
5. "Save it as a draft for my X account instead of posting."
6. "What is waiting in my inbox? Draft replies to the questions."
7. "How did my Instagram account do over the last 30 days?"

## Safety

Tools that publish or change data are marked as such, so the client asks before running them.
Keep your API key out of files you commit. Revoke a key at any time in **Settings → API**.

## Support

support@so-me.studio · https://so-me.studio/contact-us ·
[Privacy](https://so-me.studio/privacy-policy) · [Terms](https://so-me.studio/terms-and-conditions)
