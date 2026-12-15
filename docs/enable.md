<!--
SPDX-FileCopyrightText: 2026 Siemens
SPDX-License-Identifier: MIT
-->

# Enable the Polarion MCP server

## Requirements

- Polarion 2612 or later
- The Polarion REST API enabled

## Steps

1. Add both properties to `polarion.properties`:

   ```properties
   com.siemens.polarion.rest.enabled=true
   com.siemens.polarion.mcp.enabled=true
   ```

2. Restart Polarion. These are not runtime properties.

3. Check that the endpoint answers. Without a token you should get `401 Unauthorized`, which shows the server is running:

   ```bash
   curl -i https://<your-polarion-server>/polarion/mcp/
   ```

   With a personal access token, an MCP client can now connect to `https://<your-polarion-server>/polarion/mcp/`.

## Notes

- Polarion Applications use a different, application-scoped token. MCP tools need a **personal access token** sent as `Authorization: Bearer <token>`.
- Every tool call runs through the Polarion REST API as the connected user, so roles, permissions and workflow rules apply as usual.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `404` on `/polarion/mcp/` | Polarion older than 2612, or Polarion not restarted after the change |
| A page saying the server is disabled | `com.siemens.polarion.mcp.enabled` missing or `false` |
| `401` from your client | Missing or expired personal access token, or header not sent |
| Tools return permission errors | The user lacks the Polarion permission for that action; this is expected |
