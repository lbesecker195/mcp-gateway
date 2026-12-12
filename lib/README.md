# `lib`

The application code.

- `mcp_gateway/`: The gateway itself: the catalogue, the metered path each tool
  call takes, prepaid credit, and the generated documentation.
- `mcp_gateway_web/`: The web layer: the MCP endpoint, the registry API, the
  documentation pages and the trial.
- `mix/`: Mix tasks this app adds.
- `mcp_gateway.ex`: Documents the namespace the gateway lives in.
- `mcp_gateway_web.ex`: Shared set-up for controllers and the router.

## See it live

- [metered Model Context Protocol gateway](https://gateway.mcpharbor.dev/): public-data tools at $0.0001 a call
- [add an MCP gateway to VS Code](https://gateway.mcpharbor.dev/try): set-up for each client
