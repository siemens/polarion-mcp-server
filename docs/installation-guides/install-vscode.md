<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# VS Code (GitHub Copilot)

## Prerequisites

- VS Code with GitHub Copilot, version 1.101 or later (remote MCP servers)
- Polarion 2612 or later with the MCP server enabled ([Enable the server](../enable.md))
- A Polarion personal access token

## Configuration

Create `.vscode/mcp.json` in your workspace (or run **MCP: Open User Configuration** for all workspaces):

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "polarion-token",
      "description": "Polarion personal access token",
      "password": true
    }
  ],
  "servers": {
    "polarion": {
      "type": "http",
      "url": "https://<your-polarion-server>/polarion/mcp/",
      "headers": {
        "Authorization": "Bearer ${input:polarion-token}"
      }
    }
  }
}
```

Start the server from the MCP view or with the **Start** link above the server entry. VS Code asks for the token once and stores it securely. Then switch Copilot Chat to **Agent** mode and pick the Polarion tools.

## Verification

Run **MCP: List Servers**. `polarion` should be running and show its tools.
