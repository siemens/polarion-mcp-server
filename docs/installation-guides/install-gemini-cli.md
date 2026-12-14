<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# Gemini CLI

## Prerequisites

- Polarion 2612 or later with the MCP server enabled ([Enable the server](../enable.md))
- A Polarion personal access token, stored in the `POLARION_TOKEN` environment variable:

  ```bash
  export POLARION_TOKEN="<your personal access token>"
  ```

## Configuration

Add to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "polarion": {
      "httpUrl": "https://<your-polarion-server>/polarion/mcp/",
      "headers": {
        "Authorization": "Bearer $POLARION_TOKEN"
      }
    }
  }
}
```

## Verification

Start Gemini CLI and run `/mcp`. `polarion` should be connected and list its tools.
