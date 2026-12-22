# Central Bank of Bosnia and Herzegovina Exchange Rates API — cbbh-exchange-rate

[![npm version](https://img.shields.io/npm/v/cbbh-exchange-rate.svg)](https://www.npmjs.com/package/cbbh-exchange-rate)
[![license](https://img.shields.io/npm/l/cbbh-exchange-rate.svg)](https://github.com/AllRates-Today/cbbh-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/cbbh-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![EUR/BAM today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fcbbh%3Fsource%3DEUR%26target%3DBAM&query=%24.rate&label=EUR%2FBAM%20official%2C%20Central%20Bank%20of%20Bosnia%20and%20Herzegovina&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/cbbh/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fcbbh%3Fsource%3DEUR%26target%3DBAM&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/cbbh/)

**Official Central Bank of Bosnia and Herzegovina (Bosnia and Herzegovina) daily exchange rates for Node.js and TypeScript. The published central bank rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers Central Bank of Bosnia and Herzegovina itself prints, every business day.**

## 🚀 Why this client?

- 🏛️ **Official rates** — Central Bank of Bosnia and Herzegovina's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2016** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number Central Bank of Bosnia and Herzegovina itself published, fixed once printed and carrying the central bank's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest Central Bank of Bosnia and Herzegovina table](https://allratestoday.com/api/open/central-bank/cbbh/table.svg)](https://allratestoday.com/central-bank-rates-api/cbbh/)

The image is rendered live from the keyless endpoint, so it follows the central bank's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the central bank publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-12-22 by Central Bank of Bosnia and Herzegovina — 49 rates. Updated 2026-12-22.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AUD | BAM | buy | 1.181172 |
| AUD | BAM | middle | 1.184132 |
| AUD | BAM | sell | 1.187092 |
| CAD | BAM | buy | 1.264299 |
| CAD | BAM | middle | 1.267468 |
| CAD | BAM | sell | 1.270637 |
| CHF | BAM | buy | 2.102986 |
| CHF | BAM | middle | 2.108257 |
| CHF | BAM | sell | 2.113528 |
| CNY | BAM | buy | 0.271787 |
| CNY | BAM | middle | 0.272468 |
| CNY | BAM | sell | 0.273149 |
| CZK | BAM | buy | 0.079659 |
| CZK | BAM | middle | 0.079859 |
| CZK | BAM | sell | 0.080059 |
| DKK | BAM | buy | 0.260971 |
| DKK | BAM | middle | 0.261625 |
| DKK | BAM | sell | 0.262279 |
| EUR | BAM | buy | 1.95583 |
| EUR | BAM | middle | 1.95583 |
| EUR | BAM | sell | 1.95583 |
| GBP | BAM | buy | 2.329676 |
| GBP | BAM | middle | 2.335515 |
| GBP | BAM | sell | 2.341354 |
| HUF | BAM | buy | 0.00533919 |
| HUF | BAM | middle | 0.00535257 |
| HUF | BAM | sell | 0.00536595 |
| JPY | BAM | buy | 0.01127385 |
| JPY | BAM | middle | 0.01130211 |
| JPY | BAM | sell | 0.01133037 |
| NOK | BAM | buy | 0.183127 |
| NOK | BAM | middle | 0.183586 |
| NOK | BAM | sell | 0.184045 |
| RSD | BAM | buy | 0.01656322 |
| RSD | BAM | middle | 0.01660473 |
| RSD | BAM | sell | 0.01664624 |
| RUB | BAM | buy | 0.021936 |
| RUB | BAM | middle | 0.021991 |
| RUB | BAM | sell | 0.022046 |
| SEK | BAM | buy | 0.173471 |
| SEK | BAM | middle | 0.173906 |
| SEK | BAM | sell | 0.174341 |
| TRY | BAM | buy | 0.035423 |
| TRY | BAM | middle | 0.035512 |
| TRY | BAM | sell | 0.035601 |
| USD | BAM | buy | 1.822116 |
| USD | BAM | middle | 1.826683 |
| USD | BAM | sell | 1.83125 |
| XDR | BAM | middle | 2.428691 |

</details>

Source: [Official rates published by CBBH, served by AllRatesToday](https://allratestoday.com/central-bank-rates-api/cbbh/). Rates are as printed by the central bank; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install cbbh-exchange-rate
```

```bash
yarn add cbbh-exchange-rate
```

```bash
pnpm add cbbh-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/cbbh-exchange-rate`](https://www.npmjs.com/package/@allratestoday/cbbh-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'cbbh-exchange-rate';

const pair = await getRate('EUR', 'BAM', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official Central Bank of Bosnia and Herzegovina rate, on the central bank's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the central bank printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the central bank does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('EUR', 'BAM', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'cbbh',
  name: 'Central Bank of Bosnia and Herzegovina',
  rate_date: '2026-11-11',   // Central Bank of Bosnia and Herzegovina's own publication date
  source: 'EUR',
  target: 'BAM',
  rate: 1.95583,
  rate_type: 'middle',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'cbbh-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'cbbh',
  name: 'Central Bank of Bosnia and Herzegovina',
  rate_date: '2026-11-11',
  rates: [
    { "base": "EUR", "quote": "BAM", "type": "middle", "value": 1.95583 },
    { "base": "EUR", "quote": "BAM", "type": "sell", "value": 1.95583 },
    { "base": "EUR", "quote": "BAM", "type": "buy", "value": 1.95583 },
    // … the rest of the official table (17 currencies vs BAM)
  ],
  disclaimer: '…'
}
```

### Table for a date

Paid plans. The official table for any date since 2016 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'cbbh-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'EUR', target: 'BAM' });
```

**Response:**

```javascript
{
  bank: 'cbbh',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Paid plans. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'cbbh-exchange-rate';

const series = await getHistory(
  { source: 'EUR', target: 'BAM', from: '2026-01-01', to: '2026-11-11' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'cbbh',
  source: 'EUR',
  target: 'BAM',
  from: '2026-01-01',
  to: '2026-11-11',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-11', rate: 1.95583, rate_type: 'middle', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'EUR' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

Central Bank of Bosnia and Herzegovina currently publishes rates covering **17 currencies** against the BAM (as of the latest table):

🇦🇺 `AUD` · 🇨🇦 `CAD` · 🇨🇭 `CHF` · 🇨🇳 `CNY` · 🇨🇿 `CZK` · 🇩🇰 `DKK` · 🇪🇺 `EUR` · 🇬🇧 `GBP` · 🇭🇺 `HUF` · 🇯🇵 `JPY` · 🇳🇴 `NOK` · 🇷🇸 `RSD` · 🇷🇺 `RUB` · 🇸🇪 `SEK` · 🇹🇷 `TRY` · 🇺🇸 `USD` · `XDR`

## 🏛️ Source

The Central Bank of Bosnia and Herzegovina operates a currency board: the convertible mark is fixed at 1.95583 BAM per euro. It publishes an official daily exchange rate list with buy, middle, and sell rates for major currencies.

- Publisher's own page: [Currency exchange rate list](https://www.cbbh.ba/CurrencyExchange/) · [www.cbbh.ba](https://www.cbbh.ba)
- Publication: every business day; the exact schedule, freshness status and any current delay are on the [Central Bank of Bosnia and Herzegovina rates page](https://allratestoday.com/central-bank-rates-api/cbbh/)
- In the API: usually by **23:15 UTC** (measured over the last 11 publications). Schedule a sync at or after that time and retry hourly until `rate_date` moves; every response carries the same figure as `available_by_utc` — see [when to poll](https://allratestoday.com/docs/#when-to-poll)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- Central Bank of Bosnia and Herzegovina quotes **BAM per 1 unit of foreign currency** (e.g. `base: "USD", quote: "BAM"` means BAM per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- `rate_type` tells you which of the central bank's series a row belongs to (`middle` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official Central Bank of Bosnia and Herzegovina rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/cbbh/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('cbbh')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate cbbh ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need a [paid plan](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If Central Bank of Bosnia and Herzegovina does not print a pair directly, the API resolves it from the central bank's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The central bank printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via BAM from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('EUR', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs a [paid plan](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by Central Bank of Bosnia and Herzegovina |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'cbbh-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('cbbh-exchange-rate');

getRate('EUR', 'BAM', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once per business day — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The central bank's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Paid | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Paid | Daily series since 2016 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/cbbh.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/cbbh/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [Central Bank of Bosnia and Herzegovina rates page](https://allratestoday.com/central-bank-rates-api/cbbh/) — live table, publication cadence, FAQ
- [All central bank sources](https://allratestoday.com/central-bank-rates-api/) · [Full list of 141 central banks and 68 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/cbbh-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/cbbh-exchange-rate)

## 📜 License

MIT
