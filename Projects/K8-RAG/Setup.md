---
status: completed
tags:
  - projects/k8-rag
---
#### MCP Server + Claude

1. Ensure `npx` is installed
2. Install [claude](https://claude.ai/download)
3. Add the following snippet to claude config either using
	- `Claude -> Settings -> Developer -> Edit Config`
	- `~/Library/Application Support/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "kubernetes": {
      "command": "npx",
      "args": ["mcp-server-kubernetes"]
    }
  }
}
```

4. Restart claude and check if the server was added in the `Claude -> Settings -> Developer`

> [!References]
> 1. [MCP-K8](https://github.com/Flux159/mcp-server-kubernetes)

