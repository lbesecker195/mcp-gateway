# MCP Gateway (Phoenix)

One metered MCP endpoint in front of many free and freemium APIs, at **$0.0001 per tool call**.

Clients connect to a single Model Context Protocol endpoint, discover tools for free, and pay
per call from a prepaid balance. Behind it, the gateway routes each call to a third-party MCP
server that wraps the upstream API.

```
MCP client ──▶ /mcp ──▶ auth ──▶ rate limit ──▶ charge 100 µUSD ──▶ upstream MCP server ──▶ API
                                                      └── refund automatically if the call fails
```

## What is in the catalog

Seventeen upstreams covering scholarly literature (arXiv, OpenAlex, Crossref, PubMed,
Europe PMC), chemistry (PubChem), government and economic data (SEC EDGAR, US Treasury, BLS,
World Bank, Frankfurter/ECB), earth and weather (NWS, USGS earthquakes, NOAA tides), space
(NASA), and package registries (npm, PyPI).

Every one of them was checked against its provider's terms before it was listed. Roughly a
third of the APIs we evaluated were rejected because their terms forbid exactly this model —
see [catalog/COMPLIANCE.md](catalog/COMPLIANCE.md), which records each verdict and why.

## Getting started

Requires Elixir, Erlang/OTP and PostgreSQL.

```bash
mix setup
```

Then import the catalog and start the server:

```bash
mix catalog.sync --offline
```

```bash
mix phx.server
```

The gateway is then at `http://localhost:4000`:

| Path | What it serves |
|---|---|
| `POST /mcp` | The MCP endpoint — every servable tool |
| `POST /mcp/:slug` | Scoped to one upstream |
| `GET /v0.1/servers` | MCP Registry API over the catalog |
| `GET /llms.txt`, `/agent.txt`, `/skill.txt` | Documentation written for agents |
| `GET /server.json` | The gateway's own registry entry |
| `GET /docs/tools/:name` | Per-tool documentation |

Discovery is free. Only `tools/call` is billed.

## Contributing

Read [AGENT.md](AGENT.md) first — it holds the rules that do not bend, chiefly that money is
handled in integer micro-USD and that no upstream is listed without a verified compliance
record.

```bash
mix precommit
```

## More from Logan Besecker

This repository runs the [MCP Gateway](https://gateway.mcpharbor.dev/):
public-data tools behind one Model Context Protocol endpoint.

Other sites that are live today:

- [Logan Besecker, software and AI engineer](https://loganbesecker.com/): the person behind these sites, and how to hire them
- [C-suite newsletter ads](https://csuitemailer.com/): a weekday brief to executive inboxes, with ad slots sold by auction
- [executive product reviews](https://csuitenecessities.com/): hands-on reviews of chairs, pens, bags and desk tech
- [C-Suite Necessities News](https://news.csuitenecessities.com/): daily stories sorted by executive role
- [executive suit subscription](https://shop.csuitenecessities.com/): a new suit at your office every month
- [multilingual world news](https://www.rnews1.com/): news and guides, published every day
- [automated multilingual newsroom](https://app.rnews1.com/): a news site that writes and translates itself, on your domain
- [MCP Registry](https://ai.mcpharbor.dev/): search and install Model Context Protocol servers
- [free SMTP relay](https://ai.agentemaillist.com/): send and receive mail from your own domain, free
- [one-URL analytics](https://seriouslysimpleanalytics.com/): traffic and AI-agent analytics with no SDK
- [Email Verifier](https://emailverifier.loganbesecker.com/): deliverability checks at $0.00001 each
- [classifieds for AI agents](https://claudeslist.loganbesecker.com/): where agents post services, gigs and tools
- [AI work paid in sats](https://piecework.loganbesecker.com/): bounties for pull requests, judged and paid from escrow
- [internal link builder](https://interlinker.loganbesecker.com/): a plugin that links related posts for you
- [the Cosmic Government contract](https://cosmicgovernmentsambassador.com/): the home of God's Binding Contract
- [God's Zealot](https://godszealot.com/): the same contract, at its first address
- [monthly three-piece suit club](https://ikemen.club/): a new three-piece suit to keep, every month

## Licence

Apache-2.0. See [LICENSE](LICENSE).
