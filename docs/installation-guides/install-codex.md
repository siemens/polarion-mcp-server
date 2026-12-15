<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# OpenAI Codex

## Prerequisites

- Polarion 2612 or later with the MCP server enabled ([Enable the server](../enable.md))
- A Polarion personal access token, stored in the `POLARION_TOKEN` environment variable:

  ```bash
  export POLARION_TOKEN="<your personal access token>"
  ```

## Configuration

```bash
codex mcp add polarion --url https://<your-polarion-server>/polarion/mcp/ --bearer-token-env-var POLARION_TOKEN
```

Or edit `~/.codex/config.toml` (shared by the CLI and the IDE extension):

```toml
[mcp_servers.polarion]
url = "https://<your-polarion-server>/polarion/mcp/"
bearer_token_env_var = "POLARION_TOKEN"
```

## Verification

```bash
codex mcp list
```
