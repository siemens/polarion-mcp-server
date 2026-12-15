<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# Claude Code and Claude Desktop

## Claude Code

## Prerequisites

- Polarion 2612 or later with the MCP server enabled ([Enable the server](../enable.md))
- A Polarion personal access token, stored in the `POLARION_TOKEN` environment variable:

  ```bash
  export POLARION_TOKEN="<your personal access token>"
  ```

### Configuration

Run in your terminal (not inside a Claude Code session):

```bash
claude mcp add --transport http polarion https://<your-polarion-server>/polarion/mcp/ \
  --header "Authorization: Bearer ${POLARION_TOKEN}"
```

Add `--scope user` to use the server in all your projects. To share the setup with your team, use `--scope project`: it writes `.mcp.json` to the project, so keep the token as a variable there and never commit a real token.

### Verification

```bash
claude mcp list
claude mcp get polarion
```

## Claude Desktop

Custom connectors in Claude Desktop can't send a custom `Authorization` header, so connect through the local proxy [`mcp-remote`](https://www.npmjs.com/package/mcp-remote). It needs [Node.js](https://nodejs.org) 18 or later.

Open **Settings → Developer → Edit Config** and add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "polarion": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://<your-polarion-server>/polarion/mcp/",
        "--header",
        "Authorization:${POLARION_AUTH}"
      ],
      "env": {
        "POLARION_AUTH": "Bearer <your personal access token>"
      }
    }
  }
}
```

Restart Claude Desktop. The Polarion tools appear in the tools menu of a new chat.

> Write `Authorization:${POLARION_AUTH}` without a space after the colon; some systems split arguments at spaces.
