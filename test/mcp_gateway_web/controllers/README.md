# `test/mcp_gateway_web/controllers`

Tests that make requests to the MCP endpoint, the registry API and the docs.

- `docs_controller_test.exs`: Tests
  `lib/mcp_gateway_web/controllers/docs_controller.ex`: plain-text documents;
  server.json; markdown documents.
- `error_json_test.exs`: Tests the JSON bodies for 404 and 500.
- `mcp_controller_test.exs`: Tests the MCP endpoint, in both versions of the
  protocol it speaks.
- `registry_controller_test.exs`: Tests
  `lib/mcp_gateway_web/controllers/registry_controller.ex`: GET /v0.1/servers;
  GET /v0.1/servers/:name/versions; GET /v0.1/servers/:name/versions/:version.

## See it live

- [MCP Registry API](https://gateway.mcpharbor.dev/v0.1/servers): the catalogue other registries can read
- [set up the gateway in Claude or Cursor](https://gateway.mcpharbor.dev/try): set-up for each client
