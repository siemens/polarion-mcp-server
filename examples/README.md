<!--
SPDX-FileCopyrightText: 2026 Siemens AG
SPDX-License-Identifier: MIT
-->

# Client configuration examples

Every example connects to `https://<your-polarion-server>/polarion/mcp/` with a personal access token in the `Authorization: Bearer` header. Replace `<your-polarion-server>` with your server's host name.

Keep the token out of version control: the examples read it from an environment variable or prompt for it.

| Client | Example |
|---|---|
| Any client using the common `mcpServers` format | [generic/mcp.json](generic/mcp.json) |
| VS Code (GitHub Copilot agent mode) | [vscode/mcp.json](vscode/mcp.json) |
| Claude Code | [claude-code/README.md](claude-code/README.md) |
| Cursor | [cursor/mcp.json](cursor/mcp.json) |

Client configuration formats change over time. If an example no longer matches your client's documentation, please open an issue or a pull request.
