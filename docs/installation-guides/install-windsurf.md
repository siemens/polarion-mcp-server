<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# Windsurf

## Prerequisites

- Polarion 2612 or later with the MCP server enabled ([Enable the server](../enable.md))
- A Polarion personal access token

## Configuration

Open **Cascade → MCP servers → Add custom server** (or edit `~/.codeium/windsurf/mcp_config.json`):

```json
{
  "mcpServers": {
    "polarion": {
      "serverUrl": "https://<your-polarion-server>/polarion/mcp/",
      "headers": {
        "Authorization": "Bearer <your personal access token>"
      }
    }
  }
}
```

Windsurf doesn't expand environment variables in this file, so the token is stored there. Keep the file private and revoke the token in Polarion if it leaks.

## Verification

Refresh the MCP servers in Cascade. `polarion` should show its tools.
