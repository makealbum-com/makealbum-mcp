# MakeAlbum MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-makealbum-com-makealbum-mcp-9213c642/badge.svg)](https://www.tensorblock.co/mcp/servers/github-makealbum-com-makealbum-mcp-9213c642)

[MakeAlbum](https://makealbum.com) turns 30 to 500 of your photos into a finished photo album, printed as a layflat hardcover book. This is its public MCP server. With it, an AI assistant can look up current formats, prices, delivery dates and countries instead of guessing.

| | |
|---|---|
| Endpoint | `https://makealbum.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | None |
| Access | Read-only, public information only |

The server is hosted by MakeAlbum, so there is nothing to install. This repository holds its documentation.

## Connect

**Claude Code**

```bash
claude mcp add --transport http makealbum https://makealbum.com/mcp
```

**Claude on the web and desktop**

Open Settings → Connectors → Add custom connector and paste `https://makealbum.com/mcp`.

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "makealbum": {
      "url": "https://makealbum.com/mcp"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "makealbum": {
      "type": "http",
      "url": "https://makealbum.com/mcp"
    }
  }
}
```

## Tools

| Tool | What it returns | Input |
|---|---|---|
| `get_product` | The three books, their formats, materials, page range and what is included | none |
| `quote_price` | The price of a book for a page count and a country | `pages`, `country`, `book` |
| `estimate_delivery` | Production and transit time, and the dates a book ordered today would land between | `country`, `express` |
| `check_delivery_country` | Whether a country can be delivered to today | `country` |
| `list_delivery_countries` | Every country served | none |
| `list_pages` | The public pages of makealbum.com that have a markdown version | none |
| `get_page` | One public page as markdown | `path` |

## Questions to try

- What does a 60-page Essential photo book cost in Germany?
- If I order a MakeAlbum book today, when will it arrive in Spain?
- Does MakeAlbum deliver to the US?
- What is the difference between the Mini, the Essential and the Premium?

## Links

- Website: https://makealbum.com
- Server card: https://makealbum.com/.well-known/mcp.json
- Notes for AI agents: https://makealbum.com/llms.txt
