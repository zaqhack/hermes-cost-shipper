# 📡 Hermes Cost Shipper (InfluxDB v2)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Hermes Agent Plugin](https://img.shields.io/badge/Hermes-Agent%20Plugin-4ade80)](https://hermes-agent.nousresearch.com)
[![Pure Python Stdlib](https://img.shields.io/badge/Python-Pure%20Stdlib-blue)](#reconciled-3-tier-pricing)
[![Hermes Market Ready](https://img.shields.io/badge/hermes%20plugins%20validate-0%20warnings-brightgreen)](#install)

**Real-time LLM spend, token, cache, latency, and tool-duration telemetry — shipped straight from Hermes Agent to InfluxDB v2.**

No log-scraping crons. No third-party Python dependencies. Hooks every Hermes surface (Desktop, Mobile, CLI, Webapp, cron, subagents) via native lifecycle hooks — capturing **both** main conversation turns and auxiliary calls (vision, compaction, title generation, cache warming).

Use it standalone to power your own Grafana/InfluxDB/Chronograf charts, or pair it with **[`hermes-cost-visibility`](https://github.com/zaqhack/hermes-cost-visibility)** + **[`hermes-cost-links`](https://github.com/zaqhack/hermes-cost-links)** for clickable cost pills right inside Hermes Desktop.

---

## Reconciled 3-Tier Pricing

Naive log shippers price every call against a single static catalog — which quietly drifts by 3–4× when providers (like Nous Portal vs. OpenRouter) bill the same model slug at different rates. **Hermes Cost Shipper** resolves each call in order:

1. **Provider-reported cost** (`usage.cost_usd` / `provider_cost`) when returned by the API.
2. **Live endpoint `/models` rate card** (`{base_url}/models` — e.g. Nous Portal `https://inference-api.nousresearch.com/v1/models` or any OpenAI-compatible gateway exposing per-token `pricing`), cached locally for 24h.
3. **OpenRouter catalog fallback** (`~/.hermes/model_pricing_cache.json`) with routing-tag normalization (`:tag`, `~`, `-latest`).

Points are batched and flushed off the turn thread so telemetry **never** slows down chat latency.

---

## Install

```bash
hermes plugins install zaqhack/hermes-cost-shipper
hermes plugins enable hermes-cost-shipper
```

## Configure

Add your InfluxDB v2 details to `~/.hermes/.env`:

```env
INFLUXDB_URL=http://your-influxdb-host:8086
INFLUXDB_TOKEN=your-influxdb-write-token
INFLUXDB_ORG=your-org
INFLUXDB_BUCKET=system_metrics
INFLUXDB_AGENT_NAME=my-agent
```

*(Alternatively, place a JSON file at `~/.hermes/plugin-data/influxdb-cost-collector/config.json` with keys `url`, `token`, `org`, `bucket`, `agent_name`, `sidecar_db`.)*

Optional environment variables:
- `OPENROUTER_API_KEY` — refreshes the Tier-3 OpenRouter fallback pricing cache every 24h.
- `INFLUXDB_SIDECAR_DB=false` — disables incremental updates to `~/.hermes/session_costs.db` (enabled by default).

---

## InfluxDB v2 Schema

### Measurement: `llm_api_call`

| Kind | Name | Description |
|---|---|---|
| Tag | `agent` | Agent name (`INFLUXDB_AGENT_NAME` or hostname) |
| Tag | `session` | Hermes session ID |
| Tag | `model` | Model slug (e.g. `deepseek/deepseek-v4.1-flash-1214`) |
| Tag | `provider` | Provider name (e.g. `nous`, `openrouter`, `anthropic`) |
| Field | `cost_usd` | Reconciled call cost in USD (float) |
| Field | `input_tokens` | Total prompt tokens (int) |
| Field | `output_tokens` | Completion tokens (int) |
| Field | `cache_read_tokens` | Prompt-cache read tokens (int) |
| Field | `cache_write_tokens` | Prompt-cache write tokens (int) |
| Field | `cache_pct` | Cache hit percentage 0–100 (int) |
| Field | `latency_s` | API call latency in seconds (float) |
| Field | `cost_source` | Pricing tier used (`provider_reported`, `provider_models_api`, `openrouter_catalog`, `unknown`) |
| Field | `task` | `main` or auxiliary task name (`vision`, `compression`, `title_generation`, …) |

### Measurement: `tool_call`

| Kind | Name | Description |
|---|---|---|
| Tag | `agent`, `session`, `tool` | Agent, session ID, and tool name |
| Field | `duration_s` | Wall-clock tool execution time in seconds (float) |
| Field | `output_chars` | Tool output length in characters (int) |

### Starter Flux Query (24h spend by agent)

```flux
from(bucket: "system_metrics")
  |> range(start: -24h)
  |> filter(fn: (r) => r._measurement == "llm_api_call" and r._field == "cost_usd")
  |> group(columns: ["agent"])
  |> sum(column: "_value")
```

---

## The 3-Plugin Cost Stack

| # | Repo | What it does | Requires |
|---|---|---|---|
| **1** | **[`zaqhack/hermes-cost-visibility`](https://github.com/zaqhack/hermes-cost-visibility)** | Sidebar cost pills + local reconciliation (UI only) | Nothing |
| **2** | **[`zaqhack/hermes-cost-shipper`](https://github.com/zaqhack/hermes-cost-shipper)** *(this repo)* | Real-time agent hook plugin shipping reconciled costs & tool metrics to InfluxDB v2 | InfluxDB v2 |
| **3** | **[`zaqhack/hermes-cost-links`](https://github.com/zaqhack/hermes-cost-links)** | Upgrades #1's pills with settled InfluxDB totals + clickable Grafana Preview Pane links + ready-to-import dashboards | #1 + #2 + Grafana |

---

## License

[MIT](LICENSE)
