# `lib/mcp_gateway`

The gateway itself: the catalogue, the metered path each tool call takes,
prepaid credit, and the generated documentation.

- `billing/`: Records for accounts, API keys and the ledger.
- `catalog/`: Records for servers and tools, and the code that loads them and
  refuses any without a compliance record.
- `mcp/`: The parts of the MCP wire protocol that the gateway and its upstream
  clients share.
- `upstream/`: Clients for the upstream MCP servers, over HTTP and over stdio.
- `application.ex`: Starts the app and the processes it keeps running.
- `billing.ex`: Prepaid credits.
- `catalog.ex`: Read side of the catalog.
- `docs.ex`: Writes the documentation agents read, from the live catalogue.
- `gateway.ex`: The metered path: one tool call, from catalog lookup to upstream
  result.
- `landing.ex`: The public landing page and sitemap, generated from the live
  catalog.
- `rate_limiter.ex`: Fixed-window counters in ETS.
- `registry_json.ex`: Renders catalog entries as `server.json` documents, in the
  shape the MCP Registry API serves.
- `registry_publish.ex`: Renders catalog entries as `server.json` documents for
  publishing to the **official** MCP Registry at
  `registry.modelcontextprotocol.io`.
- `release.ex`: Tasks a release can run without Mix, such as migrations.
- `repo.ex`: The Ecto repository, the way into Postgres.
- `settings.ex`: Typed access to gateway configuration, so call sites don't
  repeat `Application.fetch_env!`.
- `try_page.ex`: The `/try` page: how to add this gateway to an AI agent, and
  what you say to it afterwards.
- `upstream.ex`: Talks to the upstream MCP servers that sit behind the catalog.

## See it live

- [MCP Gateway](https://gateway.mcpharbor.dev/): public-data tools at $0.0001 a call
- [full tool reference](https://gateway.mcpharbor.dev/llms-full.txt): every tool, written out
