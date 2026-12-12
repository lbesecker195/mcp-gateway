# `test/mcp_gateway/upstream`

Tests for the HTTP and stdio clients.

- `http_test.exs`: Tests `lib/mcp_gateway/upstream/http.ex`: modern era; SSE
  responses; the call deadline.
- `stdio_test.exs`: Tests `lib/mcp_gateway/upstream/stdio.ex`: modern upstream
  (server/discover); legacy upstream (initialize handshake); errors.

## See it live

- [metered Model Context Protocol gateway](https://gateway.mcpharbor.dev/): public-data tools at $0.0001 a call
- [full tool reference](https://gateway.mcpharbor.dev/llms-full.txt): every tool, written out
