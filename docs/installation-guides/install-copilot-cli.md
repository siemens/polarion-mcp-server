<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# GitHub Copilot CLI

## Prerequisites

- Polarion 2612 or later with the MCP server enabled ([Enable the server](../enable.md))
- A Polarion personal access token, stored in the `POLARION_TOKEN` environment variable:

  ```bash
  export POLARION_TOKEN="<your personal access token>"
  ```

## Configuration

In a Copilot CLI session, run `/mcp add`, choose **HTTP**, and enter:

- **Name:** `polarion`
- **URL:** `https://<your-polarion-server>/polarion/mcp/`
- **Header:** `Authorization: Bearer <your personal access token>`

Or edit `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "polarion": {
      "type": "http",
      "url": "https://<your-polarion-server>/polarion/mcp/",
      "headers": {
        "Authorization": "Bearer ${POLARION_TOKEN}"
      },
      "tools": ["*"]
    }
  }
}
```

## Verification

Run `/mcp show polarion` in a session.
