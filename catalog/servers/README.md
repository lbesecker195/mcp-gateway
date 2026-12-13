# `catalog/servers`

One JSON file per upstream MCP server, with its compliance record. `mix
catalog.sync` reads every `.json` file here into the database, so a new server
starts as a new file.

Servers: arXiv, BLS, Crossref, Europe PMC, Frankfurter (exchange rates), NASA,
NOAA tides, npm, National Weather Service, OpenAlex, PubChem, PubMed, PyPI, SEC
EDGAR, US Treasury, USGS earthquakes and World Bank.

## See it live

- [arXiv MCP server](https://gateway.mcpharbor.dev/docs/servers/arxiv): one catalogue entry, as it is published
- [PubMed MCP server](https://gateway.mcpharbor.dev/docs/servers/pubmed): one catalogue entry, as it is published
- [World Bank data MCP server](https://gateway.mcpharbor.dev/docs/servers/worldbank): one catalogue entry, as it is published
- [weather MCP server](https://gateway.mcpharbor.dev/docs/servers/nws): one catalogue entry, as it is published
