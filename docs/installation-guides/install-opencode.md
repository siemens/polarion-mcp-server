<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# OpenCode

[OpenCode](https://opencode.ai) is a terminal-based AI coding agent that reads MCP servers from the `mcp` key in `opencode.json`.

## Prerequisites

- OpenCode installed (see the [OpenCode docs](https://opencode.ai/docs/))
- Polarion 2612 or later with the MCP server enabled ([Enable the server](../enable.md))
- A Polarion personal access token, stored in the `POLARION_TOKEN` environment variable:

  ```bash
  export POLARION_TOKEN="<your personal access token>"
  ```

## Configuration

Add to `~/.config/opencode/opencode.json` (all projects) or `opencode.json` in your project root:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "polarion": {
      "type": "remote",
      "url": "https://<your-polarion-server>/polarion/mcp/",
      "enabled": true,
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:POLARION_TOKEN}"
      }
    }
  }
}
```

`"oauth": false` tells OpenCode to use the token in the `Authorization` header instead of trying OAuth discovery first.

## Verification

```bash
opencode mcp list
```

`polarion` should show as connected. In a session, ask: *"List the Polarion projects I can access."*
