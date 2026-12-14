<!--
SPDX-FileCopyrightText: 2026 Siemens AG
SPDX-License-Identifier: MIT
-->

# Polarion MCP Server

**Polarion 2612 and later include the official Polarion MCP server. It lets MCP-compatible AI assistants and agents read and work with Polarion requirements, tests, LiveDocs and plans, using the connected user's own Polarion permissions.**

This repository is the public home of the official server: what it is, how to switch it on, and ready-to-use configuration examples for common AI clients.

> The server itself ships inside Polarion. This repository contains documentation and configuration examples only, no product source code.

## What it is

- **Part of Polarion.** The server runs inside your Polarion server at `/polarion/mcp/`. There is nothing extra to install, host or maintain.
- **Your permissions, nothing more.** Each user connects with their own personal access token. The assistant sees and changes only what that user may see and change.
- **Built on the Polarion REST API.** Every action goes through the same rules as the rest of Polarion: workflow conditions, required fields, history and audit trail.
- **Broad coverage.** About 30 tools cover projects, Work Items, links, LiveDocs, comments, attachments, test runs, test steps, plans and collections.
- **Open standard.** It uses the [Model Context Protocol](https://modelcontextprotocol.io) with the Streamable HTTP transport, so it works with MCP-compatible clients that can connect to a remote server and send an authorization header.

## Quick start

1. **Enable the server (administrator).** It needs Polarion 2612 or later with the REST API enabled. Add to `polarion.properties` and restart Polarion:

   ```properties
   com.siemens.polarion.rest.enabled=true
   com.siemens.polarion.mcp.enabled=true
   ```

   See [docs/enable.md](docs/enable.md) for details and how to check it is running.

2. **Create a personal access token.** In Polarion, open your user menu and create a personal access token.

3. **Connect your AI client.** The generic configuration is:

   ```json
   {
     "mcpServers": {
       "polarion": {
         "type": "http",
         "url": "https://<your-polarion-server>/polarion/mcp/",
         "headers": { "Authorization": "Bearer <your personal access token>" }
       }
     }
   }
   ```

   Client-specific examples are in [examples/](examples/).

4. **Ask your first question**, for example: *"Which requirements in project X have no linked test case?"*

## Security and control

- The server is **off by default**. Administrators decide whether to enable it.
- Users authenticate with **their own personal access token**, which they can revoke at any time. Never commit tokens to a repository; the examples read them from environment variables or prompt for them.
- The assistant works with **the user's permissions**. It can't see projects or change fields the user couldn't.
- All changes go through Polarion's normal **workflow, history and audit trail**.
- Data returned by the server goes only to the AI client you connected. Use an assistant your company has approved for engineering data.

To report a security vulnerability, see [SECURITY.md](SECURITY.md).

## Licensing of the server

The Polarion MCP server is part of Polarion and covered by your Polarion license. Running it in production, or any agentic access to Polarion APIs in a production environment, requires a dedicated agentic access license from early 2027. Please consult your Siemens representative.

The MIT license of this repository covers only the documentation and examples here.

## Learn more

- [Polarion MCP server setup instructions](https://docs.sw.siemens.com/en-US/doc/230235217/PL20260609990343258.polarion_help_sc.vhb0395745403420/ect6483442721433)
- [Polarion ALM 2612 – What's New and Noteworthy](https://blogs.sw.siemens.com/polarion/polarion-alm-2612-whats-new-and-noteworthy/)
- [Polarion community](https://community.plm.automation.siemens.com/t5/Polarion/ct-p/Polarion)

## Contributing

Improvements to the documentation and new client examples are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Product issues and feature requests for the server itself go through Siemens Support.

## License and copyright

© Siemens 2026. Documentation and examples are licensed under the [MIT License](LICENSE).
