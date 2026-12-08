# send.io plugin for Cursor (Grok Build)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Adds the hosted [send.io](https://www.send.io) MCP server
(`https://api.send.io/mcp`) to your editor. Send email, check domain setup,
manage templates, contacts and broadcast drafts, and find out why an email did
not arrive.

## Install

From the marketplace once listed, or open this install link on a machine with
the editor installed:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=sendio&config=eyJ1cmwiOiJodHRwczovL2FwaS5zZW5kLmlvL21jcCJ9
```

Or put this in `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "sendio": {
      "url": "https://api.send.io/mcp"
    }
  }
}
```

The editor sees that the server needs sign-in and offers to connect in its MCP
settings. Approve on send.io in the browser that opens: you choose the team and
the access (Full access, Sending only or Read only). A new connection starts on
Drafts only: its send tools are refused until an admin of the team allows
sending under Connected apps.

You need a send.io account. Setup with an API key and the full tool list:
https://developer.send.io/docs/mcp

## License

MIT. See [LICENSE](LICENSE).
