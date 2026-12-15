<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# Cursor

## Prerequisites

- Polarion 2612 or later with the MCP server enabled ([Enable the server](../enable.md))
- A Polarion personal access token, stored in the `POLARION_TOKEN` environment variable:

  ```bash
  export POLARION_TOKEN="<your personal access token>"
  ```

## Configuration

Add to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "polarion": {
      "url": "https://<your-polarion-server>/polarion/mcp/",
      "headers": {
        "Authorization": "Bearer ${env:POLARION_TOKEN}"
      }
    }
  }
}
```

Restart Cursor, or toggle the server in **Settings → MCP**.

## Verification

In **Settings → MCP**, `polarion` shows a green status and its tools.
