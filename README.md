# @pipeworx/fda-import-alerts

US FDA Import Alerts: the standing border instructions under which FDA detains imports without physical examination (DWPE) or flags them for surveillance, with the firms and products listed under each alert.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5749+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `fda_import_alert_search(query?, type?, country?, limit?)` — finds alerts by number ("66-40"), words in the alert name, type (DWPE, Surveillance) or a country named in the alert name. Returns number, type, publish date, name and link. Returns `found: false` when nothing matches.
- `fda_import_alert_firms(alert, firm?, country?, product?, since?, limit?)` — the firms listed under one alert (the Red List): firm, country, address, date added, product codes and descriptions, plus the alert's name, type, reason and charge. `total_matching` and `truncated` say how many matched against how many returned.

## Auth

Keyless.

## Data sources

- US Food and Drug Administration, Import Alerts, https://www.accessdata.fda.gov/cms_ia/ialist.html. Live lookups: one request for the index, one for the chosen alert's page; nothing is stored.

An alert's list covers one alert per call. A firm can sit on several alerts, so search the alerts that match the product first, then read each one with a `firm` filter. Some alerts name a product or country as a whole and list no individual firms; the response says so.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "fda-import-alerts": {
      "url": "https://gateway.pipeworx.io/fda-import-alerts/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/fda-import-alerts/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/fda-import-alerts/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/fda-import-alerts/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5749+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/fda_import_alert_search \
  -H 'Content-Type: application/json' \
  -d '{"query":"66-40"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/fda_import_alert_search`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-fda-import-alerts` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/fda-import-alerts/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "fda-import-alerts": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-fda-import-alerts"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Fda Import Alerts data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
