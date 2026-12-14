<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# Other MCP clients

Any MCP client that supports **Streamable HTTP** and **custom headers** can connect:

| Setting | Value |
| --- | --- |
| URL | `https://<your-polarion-server>/polarion/mcp/` |
| Transport | Streamable HTTP |
| Header | `Authorization: Bearer <your personal access token>` |

Many clients accept the common `mcpServers` format:

```json
{
  "mcpServers": {
    "polarion": {
      "type": "http",
      "url": "https://<your-polarion-server>/polarion/mcp/",
      "headers": {
        "Authorization": "Bearer <your personal access token>"
      }
    }
  }
}
```

## Clients without custom headers

If your client supports only local (stdio) servers, or can't send a custom header, use the local proxy [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) (Node.js 18 or later):

```bash
npx -y mcp-remote https://<your-polarion-server>/polarion/mcp/ --header "Authorization:Bearer ${POLARION_TOKEN}"
```

See the [Claude Desktop example](install-claude.md#claude-desktop) for a complete configuration.

## Building your own agent

Use an MCP SDK, for example the [Python SDK](https://github.com/modelcontextprotocol/python-sdk):

```python
import asyncio
import os

from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

URL = "https://<your-polarion-server>/polarion/mcp/"


async def main() -> None:
    headers = {"Authorization": f"Bearer {os.environ['POLARION_TOKEN']}"}
    async with streamablehttp_client(URL, headers=headers) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()
            tools = await session.list_tools()
            print([tool.name for tool in tools.tools])


asyncio.run(main())
```
