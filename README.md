# North America Product Recall Monitor — Apify, Shopify, n8n, Make & MCP

Screen public **Shopify** storefronts and direct **SKU / UPC / brand** catalogs against official **US CPSC**, **openFDA** (food, drug, and medical device enforcement), and **Health Canada** recall feeds — ready for **n8n**, **Make**, **REST API**, and **MCP (Claude, Cursor, ChatGPT)**.

- **[Run the Actor on Apify Store](https://apify.com/alx_yzy/north-america-product-recall-monitor)**
- **[Interactive Portfolio & Live Demo](https://little-dust-e89c.alxyzy.workers.dev/?lang=en)**
- **[n8n Workflow Template (JSON)](n8n-template-recall-monitor.json)** · **[MCP Config Example](mcp.example.json)**

---

## Official Recall Feeds Covered

| Agency / Feed | Scope | Endpoint |
| --- | --- | --- |
| **US CPSC** | Consumer products, electronics, toys, furniture, home goods | `saferproducts.gov` REST Recall feed |
| **US FDA (openFDA)** | Food, drugs, supplements, and medical device enforcement recalls | `api.fda.gov` (`food`, `drug`, `device`) |
| **Health Canada** | Official Canadian consumer, food, and health product recalls | `recalls-rappels.canada.ca` Open Data JSON |

No headless browser, proxies, or government API keys required. If an upstream agency feed is unavailable, the Actor fails loudly instead of silently returning `CLEAR`.

---

## Input Modes

### 1. Shopify Storefront (`shopifyStoreUrl`)
Pass any public HTTPS Shopify storefront origin exposing `/products.json` (public IPv4 origin, no login required). The Actor paginates up to 1,000 products/variants per run and extracts `title`, `vendor` (brand), `sku`, and `barcode` (UPC).

```json
{
  "shopifyStoreUrl": "https://example-store.com",
  "products": []
}
```

> If your Shopify store disables `/products.json`, uses a custom proxy, or exceeds 1,000 variants, export your catalog and submit batches via the direct `products` array below.

### 2. Direct Product List (`products`)
Works for **Shopify**, **Amazon**, **Walmart**, **WooCommerce**, distributors, or ERP CSV/JSON exports (1–1,000 items per run):

```json
{
  "products": [
    {
      "title": "Anker PowerCore 10000",
      "brand": "Anker",
      "sku": "A1263",
      "upc": ""
    },
    {
      "title": "Stanley Switchback Travel Mug",
      "brand": "Stanley",
      "sku": "20-01437",
      "upc": ""
    },
    {
      "title": "Generic Ceramic Coffee Cup",
      "brand": "Generic",
      "sku": "",
      "upc": ""
    }
  ]
}
```

---

## Output Schema & Sample Record

Each checked item produces one or more structured dataset rows with `status` (`RECALL_MATCH` or `CLEAR`), `confidenceScore` (`0.99` exact normalized UPC, `0.97` SKU/model + brand, `0.85` brand + >=80% title token coverage), `matchReason`, `agency`, `recallId`, `hazard`, `officialUrl`, `sourceStatus`, and `scopeNote`.

```json
{
  "title": "Anker PowerCore 10000",
  "brand": "Anker",
  "sku": "A1263",
  "upc": "",
  "status": "RECALL_MATCH",
  "confidenceScore": 0.97,
  "matchReason": "Model/SKU and brand match",
  "agency": "US CPSC",
  "recallId": "25329",
  "hazard": "Lithium-ion battery fire and burn hazard",
  "officialUrl": "https://www.cpsc.gov/Recalls/...",
  "sourceStatus": {
    "CPSC": 200,
    "Health Canada": 200,
    "openFDA food": 200,
    "openFDA drug": 200,
    "openFDA device": 200
  },
  "scopeNote": "Potential match only. Verify affected serial/model/lot and official notice."
}
```

---

## Pricing (Pay-Per-Event)

- **`product-batch-100`**: **USD 0.05** per started batch of 100 checked products on the Apify Free tier (**$0.045** Bronze, **$0.04** Silver, **$0.035** Gold/Platinum/Diamond).
- **`apify-actor-start`**: **USD 0.00005** per Actor start (at default 512 MB memory).
- Always pass `?maxTotalChargeUsd=` on API/automation calls to enforce a strict per-run spend ceiling. Check live Store pricing at [apify.com/alx_yzy/north-america-product-recall-monitor](https://apify.com/alx_yzy/north-america-product-recall-monitor).

---

## Quick Start via REST API (`curl`)

Set `APIFY_TOKEN` in your private environment (never commit or publish tokens):

```bash
curl --fail-with-body -X POST \
  "https://api.apify.com/v2/acts/alx_yzy~north-america-product-recall-monitor/run-sync-get-dataset-items?maxTotalChargeUsd=0.10&timeout=120" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "products": [
      {"title": "Anker PowerCore 10000", "brand": "Anker", "sku": "A1263", "upc": ""},
      {"title": "Stanley Switchback Travel Mug", "brand": "Stanley", "sku": "20-01437", "upc": ""}
    ]
  }'
```

---

## Automation Integrations

### n8n (Ready-to-Import Weekly Monitor)
1. Import [`n8n-template-recall-monitor.json`](n8n-template-recall-monitor.json) into n8n (imports **inactive** with zero embedded credentials).
2. Open **Run Apify Recall Monitor** and select a **Header Auth** credential (`Name: Authorization`, `Value: Bearer YOUR_APIFY_TOKEN`).
3. Edit **Configure catalog input** with your `shopifyStoreUrl` and/or `products` JSON array.
4. Set your **Slack Incoming Webhook** URL and/or **SMTP** credentials (or disable whichever branch you do not need).
5. Execute once manually to review matches (`status === "RECALL_MATCH"`), then activate the weekly schedule.

### Make (Integromat)
1. Add a **Schedule** trigger (weekly or daily).
2. Add an **HTTP → Make a request** module (or the official **Apify → Run an Actor** module) calling:
   `POST https://api.apify.com/v2/acts/alx_yzy~north-america-product-recall-monitor/run-sync-get-dataset-items?maxTotalChargeUsd=0.10&timeout=120`
   with Header `Authorization: Bearer {{your_apify_token}}` and JSON body `{ "shopifyStoreUrl": "https://yourstore.com" }` (or `{ "products": [...] }`).
3. Add an **Iterator** over the returned JSON array, followed by a **Filter**: `status` **Equal to** `RECALL_MATCH`.
4. Connect **Slack → Create a Message**, **Email**, or **Google Sheets → Add a Row** to log flagged SKUs and official recall URLs.

### MCP (Claude, Cursor, ChatGPT)
Connect the official [Apify MCP Server](https://docs.apify.com/mcp) using [`mcp.example.json`](mcp.example.json):

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?tools=search-actors,fetch-actor-details,call-actor"
    }
  }
}
```

Authenticate via Apify OAuth or private token settings in your MCP client, then ask your assistant:
> *"Inspect `alx_yzy/north-america-product-recall-monitor`, show its input schema and pricing, and run a recall check on these SKUs with a $0.10 max charge cap."*

*(This Actor is invoked through the official Apify MCP server and is not a standalone MCP server.)*

---

## Scope & Compliance Notice

`CLEAR` indicates no reliable match was found across the queried CPSC, openFDA, and Health Canada records for the provided identifiers — it is **not** a safety certification or regulatory guarantee. Model, serial, date code, and lot ranges must always be verified directly on the linked official government notice. Independent tool; not affiliated with Shopify, CPSC, FDA, or Health Canada.

## Related Automations & Portfolio

- **Interactive Showcase & Demos (EN):** [ALX Studio Showcase](https://little-dust-e89c.alxyzy.workers.dev/?lang=en)
- **Brazilian Public Tenders Actor (PNCP + Apify + n8n + MCP):** [ALXYZY/pncp-licitacoes-br-apify-mcp](https://github.com/ALXYZY/pncp-licitacoes-br-apify-mcp)
- **CSV Reconciliation n8n Workflow:** [ALXYZY/n8n-csv-reconciliation](https://github.com/ALXYZY/n8n-csv-reconciliation)
