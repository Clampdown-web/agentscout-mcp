# AgentScout MCP Server

[![GitHub stars](https://img.shields.io/github/stars/Clampdown-web/agentscout-mcp?style=social)](https://github.com/Clampdown-web/agentscout-mcp/stargazers)
[![Website](https://img.shields.io/badge/website-agentscouthq.com-blue)](https://agentscouthq.com)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A free, public, read-only **remote MCP server** for [AgentScout](https://agentscouthq.com), a curated directory of **6,538 AI agent tools and 3,288 MCP servers** across 40 categories, updated daily with live link checks. Point Claude, Cursor, VS Code or any MCP client at it and ask your assistant to find, compare and look up agent tools.

- **Endpoint (Streamable HTTP):** `https://mcp.agentscouthq.com/mcp`
- **Auth:** none, no sign-up
- **Docs:** https://agentscouthq.com/mcp/
- **Connect guide:** https://agentscouthq.com/mcp/connect.html
- **Directory:** [agentscouthq.com](https://agentscouthq.com) · [website source repo](https://github.com/Clampdown-web/agentscout)
- **Official MCP Registry:** `com.agentscouthq/directory` ([registry entry](https://registry.modelcontextprotocol.io/v0/servers?search=com.agentscouthq/directory))
- **Glama:** [![AgentScout MCP connector](https://glama.ai/mcp/connectors/com.agentscouthq/directory/badges/score.svg)](https://glama.ai/mcp/connectors/com.agentscouthq/directory)

This repo holds docs and the registry manifest (`server.json`) only. The server is hosted; there is nothing to install.

## Quick connect

### Claude Code
```bash
claude mcp add --transport http agentscout https://mcp.agentscouthq.com/mcp
```

### Claude Desktop / claude.ai
Settings → Connectors → Add custom connector → URL `https://mcp.agentscouthq.com/mcp`

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "agentscout": { "url": "https://mcp.agentscouthq.com/mcp" }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "agentscout": { "type": "http", "url": "https://mcp.agentscouthq.com/mcp" }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `search_tools` | Search the directory of AI agent tools and MCP servers by keyword, with optional filters |
| `best_for_task` | Suggest tools for a task described in plain words (e.g. "scrape websites") |
| `get_tool` | Full listing for one tool by slug: description, pricing, links |
| `list_categories` | Every category with its tool count and page URL |
| `list_packages` | AgentScout's maker listing and launch packages |

## Example prompts
- "Use AgentScout to find the best MCP servers for browser automation."
- "Compare pricing of AI coding agents on AgentScout."

## Star this repo

If the AgentScout MCP server is useful to you, please **star this repository on GitHub**. It helps other developers and AI agent builders find it. Feedback: [support@agentscouthq.com](mailto:support@agentscouthq.com).

## License
MIT. Directory data © AgentScout.
