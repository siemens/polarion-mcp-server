<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# Installation guides

Choose the guide for your AI client. All of them connect to the same endpoint:

- **URL:** `https://<your-polarion-server>/polarion/mcp/`
- **Transport:** Streamable HTTP
- **Header:** `Authorization: Bearer <your personal access token>`

| Client | Guide | Token handling |
| --- | --- | --- |
| VS Code (GitHub Copilot) | [install-vscode.md](install-vscode.md) | Prompted once, stored securely by VS Code |
| GitHub Copilot CLI | [install-copilot-cli.md](install-copilot-cli.md) | Environment variable |
| Claude Code and Claude Desktop | [install-claude.md](install-claude.md) | Environment variable |
| Cursor | [install-cursor.md](install-cursor.md) | Environment variable |
| OpenAI Codex | [install-codex.md](install-codex.md) | Environment variable |
| Gemini CLI | [install-gemini-cli.md](install-gemini-cli.md) | Environment variable |
| OpenCode | [install-opencode.md](install-opencode.md) | Environment variable |
| Windsurf | [install-windsurf.md](install-windsurf.md) | In the config file (no variables) |
| Other MCP clients | [install-other-clients.md](install-other-clients.md) | Depends on the client |

Client configuration formats change. If a guide no longer matches your client's documentation, please open an issue or a pull request.
