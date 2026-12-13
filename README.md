# HYPD AI - MCP Registry entry

This repo holds `server.json`, HYPD's entry in the [Official MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.HYPD-AI/ads`. The GitHub MCP Registry (github.com/mcp) lists servers from the official registry.

The server itself is remote: `https://mcp.hypd.ai/mcp/latest` (streamable HTTP, OAuth 2 with PKCE). Nothing here runs locally.

## Publish a new version

1. Bump `version` in `server.json` (the registry rejects a version it already has).
2. Install the publisher CLI (`mcp-publisher`) from the [registry repo](https://github.com/modelcontextprotocol/registry).
3. `mcp-publisher login github` with an account that can publish for the HYPD-AI org.
4. `mcp-publisher publish`

## License

MIT. See [LICENSE](./LICENSE).
