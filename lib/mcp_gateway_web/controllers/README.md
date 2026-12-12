# `lib/mcp_gateway_web/controllers`

Controllers for the MCP endpoint, the registry API, the docs and the trial.

- `docs_controller.ex`: Serves the gateway's documentation surface.
- `error_json.ex`: Error bodies for JSON requests.
- `health_controller.ex`: The health check.
- `mcp_controller.ex`: The gateway's own MCP endpoint, over Streamable HTTP.
- `registry_controller.ex`: The read-only MCP Registry API under `/v0.1`, so
  other registries and off-the-shelf clients can consume our catalog with
  standard tooling.
- `trial_controller.ex`: Free trial signup.

## See it live

- [MCP Registry API](https://gateway.mcpharbor.dev/v0.1/servers): the catalogue other registries can read
- [llms.txt](https://gateway.mcpharbor.dev/llms.txt): every server on one page
- [add an MCP gateway to VS Code](https://gateway.mcpharbor.dev/try): set-up for each client
