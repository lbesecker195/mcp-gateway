# `lib/mcp_gateway/catalog`

Records for servers and tools, and the code that loads them and refuses any
without a compliance record.

- `compliance.ex`: The catalog's default-deny gate.
- `cursor.ex`: Opaque pagination cursors.
- `server.ex`: One upstream MCP server we route to, with its compliance record.
- `sync.ex`: Write side of the catalog: reviewed files in
  `catalog/servers/*.json` become database rows.
- `tool.ex`: A tool as the gateway exposes it.

## See it live

- [MCP Registry API](https://gateway.mcpharbor.dev/v0.1/servers): the catalogue other registries can read
- [search arXiv from an agent](https://gateway.mcpharbor.dev/docs/servers/arxiv): one catalogue entry, as it is published
