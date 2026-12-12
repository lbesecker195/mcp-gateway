# `test/mcp_gateway`

Tests for billing, the catalogue, the generated docs and the landing page.

- `catalog/`: Tests for loading the catalogue and for its compliance gate.
- `upstream/`: Tests for the HTTP and stdio clients.
- `catalog_ordering_test.exs`: Tests that servers are listed by how much traffic
  their provider can take.
- `docs_test.exs`: Tests `lib/mcp_gateway/docs.ex`: with a realistic catalog;
  billing and retry semantics; upstream text in a markdown page.
- `gateway_test.exs`: Tests what a tool call costs, and when the money goes
  back.
- `landing_test.exs`: Tests the landing page.
- `registry_publish_test.exs`: Tests the files published to the official MCP
  Registry.
- `trial_test.exs`: Tests that the free trial is given once per account.
- `try_page_test.exs`: Tests the set-up snippets on `/try`.

## See it live

- [pay-per-call MCP tools](https://gateway.mcpharbor.dev/): public-data tools at $0.0001 a call
- [all MCP tools in one file](https://gateway.mcpharbor.dev/llms-full.txt): every tool, written out
