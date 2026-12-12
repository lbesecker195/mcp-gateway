# `lib/mix/tasks`

The app's own Mix tasks.

- `catalog.sync.ex`: Turns the reviewed catalog files in
  `catalog/servers/*.json` into database rows.
- `registry.export.ex`: Renders every servable catalog entry, plus the gateway
  itself, as a `server.json` for the official MCP Registry, and validates each
  against that registry's limits.

## See it live

- [server list as JSON](https://gateway.mcpharbor.dev/v0.1/servers): the catalogue other registries can read
- [one MCP endpoint for many APIs](https://gateway.mcpharbor.dev/): public-data tools at $0.0001 a call
