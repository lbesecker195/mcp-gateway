# `priv/repo/migrations`

Database migrations. `mix ecto.migrate` runs them in filename order. Make a new
one with `mix ecto.gen.migration`, and leave those that have already run in
production as they are.

Tables created here: `servers`, `tools`, `accounts`, `api_keys`,
`ledger_entries`.

## See it live

- [MCP Gateway](https://gateway.mcpharbor.dev/): public-data tools at $0.0001 a call
- [server list as JSON](https://gateway.mcpharbor.dev/v0.1/servers): the catalogue other registries can read
