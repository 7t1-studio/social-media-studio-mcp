# Installing the Social media studio MCP server (for AI agents)

The server is hosted. Do not clone, build or run anything: only add a remote server entry to
the MCP settings.

1. Ask the user for a Social media studio API key. They create one at
   https://app.so-me.studio/settings?tab=api (it starts with `sk_live_`). The account needs a
   plan with MCP access (Lite or higher). Never guess or invent a key.
2. Add this entry to the MCP settings file (for Cline: `cline_mcp_settings.json`), keeping any
   servers that are already there:

   ```json
   {
     "mcpServers": {
       "social-media-studio": {
         "type": "streamableHttp",
         "url": "https://api.so-me.studio/mcp/assistant",
         "headers": { "X-API-Key": "<the user's key>" },
         "disabled": false
       }
     }
   }
   ```

3. Check the connection by calling the `list_accounts` tool. It returns the social accounts
   connected in the user's workspace. An empty list means the user has not connected accounts
   yet: they do that at https://app.so-me.studio/accounts.
4. Before any tool that publishes, schedules or deletes, show the user what will happen and ask
   for confirmation.

Troubleshooting:

- `401`: the key is wrong or revoked; ask for a new one.
- `402` or a plan error: the workspace plan has no MCP access or no MCP credits left.
- `GET` on the URL answers `405`; the transport is POST only, which is expected.

Docs: https://docs.so-me.studio/mcp/overview
