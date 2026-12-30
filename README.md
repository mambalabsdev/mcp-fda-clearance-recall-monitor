# FDA Clearance and Recall Monitor MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-fda-clearance-recall-monitor/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-fda-clearance-recall-monitor) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-fda-clearance-recall-monitor%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-fda-clearance-recall-monitor&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-fda-clearance-recall-monitor)](https://www.npmjs.com/package/@mambalabsdev/mcp-fda-clearance-recall-monitor) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-fda-clearance-recall-monitor)](https://www.npmjs.com/package/@mambalabsdev/mcp-fda-clearance-recall-monitor) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-fda-clearance-recall-monitor)](https://github.com/mambalabsdev/mcp-fda-clearance-recall-monitor/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-fda-clearance-recall-monitor) <a href="https://serverdex.io/server/com-mambabuilt-mcp-fda-clearance-recall-monitor?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Fda Clearance Recall Monitor: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-fda-clearance-recall-monitor-034c2266/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-fda-clearance-recall-monitor-034c2266)


An MCP server for the Mamba Labs FDA Clearance and Recall Monitor actor on Apify. FDA clearances and recalls as rows.

![FDA Clearance and Recall Monitor output sample](docs/screenshots/fda-clearance-recall-monitor.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes company names, FDA device product codes, or a date range and returns matching 510(k) clearances, PMA approvals, and device, drug, and food recalls from openFDA, newest first.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-fda-clearance-recall-monitor": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-fda-clearance-recall-monitor"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_fda_clearances_recalls` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "List Medtronic's 510(k) clearances decided since 2026-01-01."
- "Find Class I drug recalls reported in October 2026."

## Tool

`search_fda_clearances_recalls`. One tool. Example arguments:

```json
{
  "companies": [
    "Medtronic"
  ],
  "datasets": [
    "510k"
  ],
  "date_from": "2026-01-01",
  "max_records_per_source": 10
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `companies` | array | no | Company names to search as the 510(k) or PMA applicant and as the recalling firm, for example Medtronic or Pfizer. Legal form words such as Inc are dropped, and the rest is matched as a phrase, so Medtronic also finds Medtronic Navigation. In Clay, put the column inside a one item list. |
| `product_codes` | array | no | FDA device product codes (three letters, for example DQY or HAW). Apply to 510(k) clearances and PMA approvals only. |
| `datasets` | array | no | Which openFDA datasets to read: 510k, pma, device_recall, drug_recall, food_recall. Empty reads all five. |
| `date_from` | string | no | Optional date, YYYY-MM-DD. Keeps records on or after it: the decision date for 510(k) and PMA, the enforcement report date for recalls. With no company and no product code, a date range alone reads every record in it. |
| `date_to` | string | no | Optional date, YYYY-MM-DD. Keeps records on or before it. |
| `recall_classes` | array | no | Recall classes to keep on recall datasets: I (most serious), II, III. Empty keeps all three. |
| `max_records_per_source` | number | no | Most record rows for each company, product code, or date range on each dataset, 1 to 25000. Default 100. |
| `dedupe` | boolean | no | true (default) returns each record once per run, even when two inputs find it. Repeats are not charged. |
| `only_new` | string | no | true or false (default). true returns and charges only records this state_key has not returned before, so a scheduled run is a feed of new clearances, recalls, and events. Record keys are kept in a key-value store in your own Apify account. |
| `state_key` | string | no | Optional. Names the watch list for only_new, for example medtech-competitors. Different keys keep separate histories. Default: default. |
| `api_key` | string | no | Optional. Your own free openFDA API key from open.fda.gov. Without a key, openFDA allows 1,000 requests a day per address; with one, 120,000 a day. Never stored or logged. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `record-row`, one FDA record | $0.002 | $0.0019 | $0.0018 | $0.0017 |
| `apify-actor-start`, per run start | $0.004 | $0.004 | $0.004 | $0.004 |

Repeats, inputs with no match, summaries, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/fda-clearance-recall-monitor](https://apify.com/mambalabs/fda-clearance-recall-monitor)

## License

MIT. See [LICENSE](LICENSE).
