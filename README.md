# Amendment MCP server

<img src="assets/logo.png" alt="Amendment" width="96" align="right">

Current, cited U.S. law your agent can call, with the money behind it attached.

[Amendment](https://amendment.app/data) gives AI assistants current U.S. law and legislation, cited to the official source. Look up bills from Congress, all 50 state legislatures and D.C. (status, sponsors, history and text); quote the current U.S. Code, C.F.R. and Constitution; search state statutes and regulations; and look up politicians, offices and elections. It also covers federal lobbying filings joined to SEC companies: who lobbies on a bill, spend by company, and the top spenders. Every answer links the Amendment page and the official source, and clients that render MCP Apps show interactive cards for bills, laws, politicians and companies. Every plan has the same data; paid plans raise the usage limit.

This repository holds the connection config and plugin manifests for the hosted server. The server itself is a hosted service; there is nothing to install or run locally.

| | |
|---|---|
| Server URL | `https://mcp.amendment.app/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1. You sign in with an Amendment account when you connect; there is no API key. |
| Account | Free plan, no card: [amendment.app/pricing](https://amendment.app/pricing) |
| MCP Registry | `app.amendment/amendment` |

## Add from a directory

- [**Add to Claude**](https://claude.ai/directory/amendment): Amendment’s listing in Claude’s directory.
- [**Add to ChatGPT**](https://chatgpt.com/plugins/plugin_asdk_app_6af2256f36f08191aeb8583233cb6343): Amendment’s listing in ChatGPT’s plugin directory.

Open the listing, connect, then sign in with your Amendment account. To set it up by hand, or in another client, use the steps below.

## Connect manually

### Claude (claude.ai and Claude Desktop)

Open **Settings → Connectors → Add custom connector**, paste `https://mcp.amendment.app/mcp`, then sign in and approve the access.

### Claude Code

```bash
claude mcp add --transport http --scope user amendment https://mcp.amendment.app/mcp
```

Then run `/mcp`, pick `amendment`, and sign in. Or install it as a plugin:

```
/plugin marketplace add withgovernance/amendment-mcp
/plugin install amendment@amendment
```

### ChatGPT

On chatgpt.com, open **Plugins**, select **+**, then **Add custom MCP server**. Name it Amendment, paste `https://mcp.amendment.app/mcp`, choose OAuth, then sign in. Adding a custom server by hand needs a Business, Enterprise or Edu plan.

### Cursor

[Add to Cursor](https://cursor.com/en/install-mcp?name=amendment&config=eyJ1cmwiOiJodHRwczovL21jcC5hbWVuZG1lbnQuYXBwL21jcCJ9), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "amendment": { "url": "https://mcp.amendment.app/mcp" }
  }
}
```

### VS Code

[Install in VS Code](https://vscode.dev/redirect/mcp/install?name=Amendment&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.amendment.app%2Fmcp%22%2C%22type%22%3A%22http%22%7D), or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "amendment": { "type": "http", "url": "https://mcp.amendment.app/mcp" }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/withgovernance/amendment-mcp
```

Then run `/mcp auth amendment` to sign in.

### Antigravity

```bash
agy plugin install https://github.com/withgovernance/amendment-mcp
```

Then run `/mcp`, pick `amendment`, and choose **Authenticate** to sign in.

### Other clients (Cline, Kiro, Windsurf and the rest)

Add a remote server with this config, then complete the OAuth sign-in your client opens:

```json
{
  "mcpServers": {
    "amendment": { "type": "streamableHttp", "url": "https://mcp.amendment.app/mcp" }
  }
}
```

Use the transport name your client expects (`streamableHttp`, `http` or `streamable-http`). A client without remote OAuth support can connect through [`mcp-remote`](https://www.npmjs.com/package/mcp-remote): `npx -y mcp-remote https://mcp.amendment.app/mcp`.

## Check it works

Ask something only Amendment can answer:

- “Quote 26 U.S.C. 45Y.”
- “What does California SB 53 do and where is it in the process?”
- “Which federal bills on data-center energy use moved this session?”
- “Who lobbies on H.R. 1, and how much did they spend?”
- “Follow H.R. 1 and show me what I follow.”

A working connection calls a search tool and comes back with real bills or law text, each linked to its Amendment page and the official source.

## Tools

`find`, `search`, `list_items`, `list_collections`, `resolve_citation`, `neighbors`, `get_item`, `get_text`, `get_history`, `get_coverage`, `rank_lobbying_spend`, `get_lobbying_spend`, `follow`, `unfollow`, `list_follows`, `get_inbox`, `mark_read`, `get_quota`, `submit_feedback`, and the cards `show_bill`, `show_law`, `show_politician`, `show_companies`, `show_lobbying_rank`, `show_follows`, `show_sources`.

The connector is read-only apart from your own follows, inbox and feedback.

## Coverage

Coverage is not uniform across states, and the server says when it is thin rather than guessing. State constitutions, statutes and regulations reach fewer states than bills do and are found by meaning, not by section number. Full setup notes and troubleshooting: [amendment.app/connect](https://amendment.app/connect).

## Support and terms

- Support: hello@amendment.app
- Privacy: [amendment.app/privacy](https://amendment.app/privacy) (requests: privacy@amendment.app)
- Terms: [amendment.app/terms](https://amendment.app/terms)

## License

The files in this repository are MIT licensed. The hosted Amendment service is governed by the [Amendment terms of service](https://amendment.app/terms).

Amendment is built by The Governance Company.
