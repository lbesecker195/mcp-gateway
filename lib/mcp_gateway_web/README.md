# `lib/mcp_gateway_web`

The web layer: the MCP endpoint, the registry API, the documentation pages and
the trial.

- `controllers/`: Controllers for the MCP endpoint, the registry API, the docs
  and the trial.
- `plugs/`: The check on who is calling.
- `endpoint.ex`: The HTTP endpoint: every request passes through its plugs
  before it reaches the router.
- `router.ex`: Maps URLs to the code that answers them.
- `telemetry.ex`: Declares the metrics the app measures.

## See it live

- [pay-per-call MCP tools](https://gateway.mcpharbor.dev/): public-data tools at $0.0001 a call
- [index for AI agents](https://gateway.mcpharbor.dev/llms.txt): every server on one page
- [server list as JSON](https://gateway.mcpharbor.dev/v0.1/servers): the catalogue other registries can read
