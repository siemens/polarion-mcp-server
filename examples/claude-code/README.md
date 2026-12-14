<!--
SPDX-FileCopyrightText: 2026 Siemens AG
SPDX-License-Identifier: MIT
-->

# Claude Code

Set your token in an environment variable, then add the server:

```bash
export POLARION_TOKEN="<your personal access token>"
claude mcp add --transport http polarion \
  https://<your-polarion-server>/polarion/mcp/ \
  --header "Authorization: Bearer ${POLARION_TOKEN}"
```

Check the connection with `claude mcp list`.
