<h1 align="center">Control Tower</h1>

<p align="center"><b>Multi-tenant warehouse operations analytics across clients, cities and fulfillment centers</b></p>

<p align="center">Designed and built end to end: data pipeline &middot; BigQuery star schema &middot; dashboard &middot; KPI framework</p>

<p align="center">
  <a href="https://bishtdeepak16.github.io/Unified-Operations-Control-Tower-Multi-WMS-Business-Intelligence/"><b>&#9654; Dashboard Demo</b></a> &nbsp;&middot;&nbsp;
  <a href="#architecture"><b>Architecture</b></a> &nbsp;&middot;&nbsp;
  <a href="#data-model-star-schema"><b>Data Model</b></a> &nbsp;&middot;&nbsp;
  <a href="#dashboard"><b>Dashboard Views</b></a>
</p>

> **The live demo uses synthetic, frozen data.** It is not connected to any production system. This repository shows the product and its architecture, not company data.

---

## Why this project exists

Each client runs on a separate WMS tenant, so answering simple operational questions meant logging into tenant after tenant, exporting reports and stitching spreadsheets together. Control Tower replaces that with:

- **One source of truth:** every client and facility modelled in a single star schema.
- **Zero manual reporting:** data is pulled from the WMS API automatically, every night.
- **Consistent KPIs:** one definition per metric, shared across all clients (62 KPIs across Outbound, Inventory, Inbound and Returns).
- **Fast decisions:** forecasting, reorder suggestions, TAT and reconciliation views for ops and leadership.

---

## Highlights

| Area | What it does |
|---|---|
| **Data pipeline** | Unicommerce Export API ingestion into BigQuery with idempotent `MERGE` loads (re-runs never create duplicates) |
| **Star schema** | 4 fact tables, 8 dimension tables, 4 pre-joined flat tables for dashboard speed |
| **Dashboard** | Vanilla HTML/JS + Chart.js + D3, backed by an Apps Script web app returning aggregate-only JSON |
| **Analytics** | Sale-order funnel, GRN and putaway TAT, inventory health, demand projection, India seller map (state to district drill-down) |
| **Resilience** | Per-facility API sync with retries, time-budgeted continuation triggers and a rolling 30-day self-healing window |
| **AI taxonomy** | 3-level product taxonomy (parent / category / sub-category) built from SKU code and name |

---

<a id="architecture"></a>
## Architecture

![Control Tower architecture](architecture_light.png)

### Data flow in one paragraph

Every night the ingestion script authenticates with the Unicommerce Export API, creates an export job per facility and report type, polls until it is ready and downloads the CSV. Each file is transformed to the correct grain and `MERGE`d into BigQuery in chunks. A rolling 30-day window plus retries means a missed day is recovered automatically. A scheduled query rebuilds four pre-joined flat tables at 2 AM IST, and the dashboard reads only those flat tables through a web app that returns aggregated JSON.

---

## Data model (star schema)

![BigQuery star schema](star_schema_light.png)

> The diagram shows key columns only. Fact tables hold raw source values (renamed to snake_case); all normalisation lives in the dimension tables.

### Grain and unique keys

| Table | Grain | Unique key (used by `MERGE`) |
|---|---|---|
| `fact_sale_orders` | One row per order line per shipment | `display_order_code + tracking_number + item_sku_code` |
| `fact_grn` | One row per GRN line | `grn_code + item_sku_code` |
| `fact_putaway` | One row per putaway item | `putaway_item_id` |
| `fact_inventory` | One row per SKU per facility per day | `snapshot_date + facility_code + item_sku_code` |

### Serving layer: flat tables

Views re-ran every join on every click, so they were replaced by **four materialised flat tables** rebuilt nightly:

| Flat table | Partition | Cluster |
|---|---|---|
| `ct_sale_orders_flat` | `DATE(order_date)` | client, facility, order type, marketplace group |
| `ct_grn_flat` | `DATE(grn_date)` | client, facility, vendor |
| `ct_putaway_flat` | `DATE(created)` | client, facility, status |
| `ct_inventory_flat` | `snapshot_date` | client, facility, inventory type |

Each flat table pre-joins every dimension, so a dashboard query is a single partition-pruned scan with `GROUP BY` only (never raw rows).

---

## Dashboard

| View | Contents |
|---|---|
| **Sale Orders: Visualisation** | Orders, units, GMV, shipments, fulfilment and cancellation rates, master trend, COD vs prepaid, courier performance and SLA, TAT distribution, top SKUs, category revenue |
| **Sale Orders: Projection** | Level + trend forecast with backtested confidence bands, day-of-week demand, channel trends, SKU velocity matrix, discount vs volume lift, reorder recommendations |
| **Sale Orders: Seller View** | India map with state to district drill-down, delivery speed, return risk, courier and channel performance, profitability |
| **Stock** | Inventory by client, facility and type, category-wise stock (3-level taxonomy), sales vs inventory quadrant, expiry risk, stockout early warning |
| **Putaway** | Putaway status, daily trend, rejection reasons, by facility and client |
| **GRN** | GRN trend, vendor analysis, rejection reasons, shelf life at receipt, expiry risk |

Cross-view filters: client, facility/city, marketplace, order type and date range.

---

## Engineering decisions worth noting

- **Idempotent loads.** Every fact table is loaded with `MERGE` on a verified natural key, so re-running a day or a backfill never duplicates rows. Keys were validated against real data patterns (multi-unit, multi-box, combo packs).
- **Scale-aware ingestion.** Loads run in 5,000-row chunks. The one-time historical backfill (~500K sale-order rows) uses Python + pandas + BigQuery load jobs rather than Apps Script.
- **Self-healing pipeline.** The API sync pulls each facility separately with retries, a 24-minute execution budget, one-shot continuation triggers and a rolling 30-day window, so a failed or missed day is recovered automatically.
- **Raw values in facts, logic in dimensions.** Fact columns keep source values untouched; normalisation (channels, couriers, facility names) is handled by dimension joins.
- **Aggregate-only API.** The web app runs parameterised `GROUP BY` queries on flat tables, so no raw rows reach the browser.
- **Data-quality bugs found and fixed:** silent date-parsing data loss, wrong merge keys, timestamp vs numeric type errors, and facility-naming mismatches, each reproduced on real data before fixing.
- **Pre-flight checks.** The API sync verifies BigQuery access before calling the source API, so a permission problem fails fast instead of wasting export jobs.

---

## Tech stack

`Google BigQuery` · `Google Apps Script` · `Unicommerce Export API` · `Python (pandas, google-cloud-bigquery)` · `JavaScript` · `Chart.js` · `D3.js` · `GitHub Pages`

---

## Repository structure

```
.
├── index.html                  # Dashboard (frozen demo build, synthetic data)
├── 
│   ├── architecture_light.png  # Architecture diagram
│   ├── star_schema_light.png   # BigQuery star schema
│   └── screenshots/            # Dashboard screenshots
├── ingestion/                  # Apps Script ingestion + API sync (sanitised)
├── backfill/                   # Python historical backfill
├── sql/                        # DDL, dimension seeds, flat-table builds
└── README.md
```

---

## Running the demo

The demo is a single static file with its data embedded.

1. Open `index.html` in any modern browser, or enable GitHub Pages on the repository.
2. All interactions are served from the embedded snapshot, so no network or credentials are needed.

---

## Screenshots

![Sale Orders](sale_orders.png)
![Projection](projection.png)
![Seller View](seller_view.png)
![Stock](stock.png)
![GRN](grn.png)

---

## Author

**Vipin**, Operations Data Analyst. Designed and built the KPI framework, data model, pipelines and dashboard.
