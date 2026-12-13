# `lib/mcp_gateway/upstream`

Clients for the upstream MCP servers, over HTTP and over stdio.

- `era_cache.ex`: Remembers which MCP era an HTTP upstream speaks (and any
  legacy session id), so we probe once per upstream and not once per call.
- `http.ex`: Streamable HTTP upstream client: the remote counterpart to
  `McpGateway.Upstream.Stdio`.
- `stdio.ex`: One process per stdio upstream: it owns the subprocess and
  multiplexes requests over its stdin/stdout (newline-delimited JSON-RPC).

## See it live

- [National Weather Service tools](https://gateway.mcpharbor.dev/docs/servers/nws): one catalogue entry, as it is published
- [economic data tools](https://gateway.mcpharbor.dev/docs/servers/worldbank): one catalogue entry, as it is published
