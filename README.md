# MCP Server Example

A simple MCP server built with [FastMCP](https://github.com/jlowin/fastmcp).

## Installation

Add the following configuration to your MCP client settings (e.g. Claude Desktop `claude_desktop_config.json` or VS Code `mcp.json`):

```json
{
  "mcpServers": {
    "udemy_github_mcp": {
      "command": "/Users/pdanchenko/.local/bin/uvx",
      "args": [
        "--from",
        "git+https://github.com/pdanchenko/mcpserverexample.git",
        "mcp-server"
      ]
    }
  }
}
```

> **Note:** Make sure `uvx` is installed. If it's located elsewhere on your system, update the `command` path accordingly (`which uvx` to find it).

No additional setup is required — `uvx` will fetch and run the server directly from GitHub.
