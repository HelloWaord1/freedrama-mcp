# FreeDrama MCP — short drama catalogue for AI agents

[![FreeDrama MCP connector](https://glama.ai/mcp/connectors/now.freedrama/catalogue/badges/score.svg)](https://glama.ai/mcp/connectors/now.freedrama/catalogue)

Remote [Model Context Protocol](https://modelcontextprotocol.io) server that gives AI assistants structured, read-only data about **vertical short dramas** (1–2 minute episodes) from ReelShort, DramaBox, ShortMax, GoodShort, NetShort and 25+ other apps — powered by [FreeDrama](https://freedrama.now), a free short-drama guide.

- **Endpoint:** `https://freedrama.now/api/mcp` (Streamable HTTP)
- **Auth:** none · **Access:** read-only · **Rate limit:** 120 requests/min per IP
- **Catalogue editions:** English, Spanish, French, Indonesian
- **MCP Registry name:** `now.freedrama/catalogue`

## Tools

| Tool | What it returns |
|---|---|
| `search_dramas` | Find dramas by title words (relevance + popularity ranking) |
| `get_drama` | Synopsis, story overview, main characters, tropes, genres, tags, episode count, total runtime, app, page URL |
| `list_dramas` | Most viewed or newest dramas; filter by genre, app or trope tag; paginated |
| `similar_dramas` | Recommendations similar to a given drama |
| `list_facets` | Valid genre ids, app ids and popular trope tags with counts |

Every result includes the canonical `freedrama.now` page URL so the assistant can cite it.

### Example prompts

- "Find werewolf short dramas with a fated-mates plot and tell me how long each takes to binge."
- "What is *The Alpha King and His Virgin Bride* about and who are the main characters?"
- "Recommend something like *God of Wrath* that I can finish in one evening."
- "What are the newest ReelShort dramas?"

## Connect

**Claude Desktop / claude.ai custom connector, Cursor, Windsurf and other clients with remote MCP support:**

```json
{
  "mcpServers": {
    "freedrama": { "url": "https://freedrama.now/api/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{ "servers": { "freedrama": { "type": "http", "url": "https://freedrama.now/api/mcp" } } }
```

**Claude Code:**

```bash
claude mcp add --transport http freedrama https://freedrama.now/api/mcp
```

**stdio-only clients** (via [mcp-remote](https://www.npmjs.com/package/mcp-remote)):

```json
{
  "mcpServers": {
    "freedrama": { "command": "npx", "args": ["-y", "mcp-remote", "https://freedrama.now/api/mcp"] }
  }
}
```

## Try it on Glama

The server is listed as a [Glama connector](https://glama.ai/mcp/connectors/now.freedrama/catalogue): browse its tools, check the quality score and test it online with the [MCP Inspector](https://glama.ai/mcp/inspector) before adding it to your client.

## Quick test

```bash
curl -s https://freedrama.now/api/mcp \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_dramas","arguments":{"query":"alpha king","limit":3}}}'
```

## Notes

- Information only: the server does not stream or host video. Titles and artwork belong to their respective owners.
- For crawlers: [`/llms.txt`](https://freedrama.now/llms.txt) and the [sitemap](https://freedrama.now/sitemap.xml).

## License

MIT for the contents of this repository. Catalogue data is provided as-is for informational use.
