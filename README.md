# US FDA & CPSC Product Recall Monitor MCP Server (v1.2.2 — Food, Drug, Device & Amazon Compliance)

[![Apify Store](https://img.shields.io/badge/Apify%20Store-Live%20MCP%20Server-00C853?style=flat-square)](https://apify.com/recallradar-hq/recall-radar-us-gov-monitor)
[![MCP Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP%202025--03--26-1D4ED8?style=flat-square)](https://mcp.apify.com/?actors=recallradar-hq/recall-radar-us-gov-monitor)
[![Data Sources](https://img.shields.io/badge/Official%20.gov%20APIs-FDA%20(Food%2FDrug%2FDevice)%20%2B%20CPSC-0F172A?style=flat-square)](https://apify.com/recallradar-hq/recall-radar-us-gov-monitor)

> **Give Claude, Cursor, LangGraph, n8n, or your e-commerce ERP instant access to all 4 official U.S. FDA & CPSC federal product recall databases — with GS1-verified UPC/EAN matching, Amazon/Walmart/Target channel tagging, and Class I / undeclared allergen / lithium / button cell hazard alerts.**

🔗 **Hosted Cloud Endpoint (Recommended — 1-Click Apify OAuth):**
`https://mcp.apify.com/?actors=recallradar-hq/recall-radar-us-gov-monitor`

🔗 **Apify Store Page (Includes `$5/month` Free Credits — ~500 Scans):**
https://apify.com/recallradar-hq/recall-radar-us-gov-monitor

---

## Why Use This MCP Server?

U.S. federal recall notices are split across **4 incompatible public-domain government APIs** with barcodes buried inside free-text descriptions and zero retail channel tagging:

1. **FDA Food & Dietary Supplements** (`api.fda.gov/food/enforcement.json`) — Class I undeclared Big-9 allergens, Listeria, Salmonella & contamination alerts
2. **FDA Drugs & OTC** (`api.fda.gov/drug/enforcement.json`) — Class I adulterated supplements & OTC recalls
3. **FDA Medical Devices** (`api.fda.gov/device/enforcement.json`) — Medical device & home-health safety enforcement
4. **CPSC Consumer Products** (`saferproducts.gov`) — Lithium batteries, Reese's Law button cells, toys, electronics, home goods

**RecallRadar v1.2.2** unifies all 4 official `.gov` feeds into one deterministic, zero-scraping cloud MCP server & API:
- **GS1 Mod-10 Verified UPC/EAN/GTIN-14 Extraction & Matching** (handles zero-padded EAN-13 ↔ UPC-A automatically)
- **21 Auto-Detected Retail Channels** (`Amazon`, `Walmart`, `Target`, `eBay`, `Shein`, `Temu`, `Costco`, `TikTok Shop`, `Home Depot`, `Best Buy`, etc.)
- **10 High-Liability Risk Tags** (`Class I`, `Lithium Battery`, `Button Cell`, `Fire/Burn`, `Infant/Child`, `Undeclared Allergen`, `Choking/Ingestion`, `Lead/Heavy Metal`, `Pathogen/Contamination`, `Electrical Shock`)
- **Batch 100-SKU Screening** (`check_sku_recall_exposure`) & **Incremental Daily Deduplication**
- **Strict 4-Layer Legal Guardrails** (every row includes a direct `.gov` permalink, UTC sync timestamp, and explicit legal disclaimer)

---

## Quick Connect (60 Seconds)

### Claude Desktop / Cursor / Windsurf / VS Code (`mcp.json`)

```json
{
  "mcpServers": {
    "us-recall-radar": {
      "url": "https://mcp.apify.com/?actors=recallradar-hq/recall-radar-us-gov-monitor",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

> **Tip:** Apify's free tier includes **`$5/month` in free credits**, and `mcp.apify.com` also supports 1-click OAuth in Claude.ai and VS Code.

---

## Exposed MCP Tools

| Tool Name | Purpose | Example Prompt |
| :--- | :--- | :--- |
| **`search_us_recalls`** | Filter live CPSC + FDA recalls by brand, UPC/EAN, retailer, origin country, high-risk tags & date window | *"Find all CPSC & FDA recalls linked to Amazon or Walmart with Lithium Battery or Button Cell hazards in the last 60 days."* |
| **`check_sku_recall_exposure`** | Batch-screen up to **100 seller SKUs** (`sku`, `brand`, `upc`, `title`) in a single call | *"Screen these 25 Amazon FBA SKUs and UPCs against recent CPSC and FDA recalls and list official .gov links for any hits."* |
| **`get_high_risk_retail_recalls`** | Pull recent high-liability recalls (`Class I`, `Lithium Battery`, `Button Cell`, `Infant/Child`, `Undeclared Allergen`) tied to major retail channels | *"Give me today's highest-severity retail recalls across CPSC and FDA."* |

---

## Real Live Output Sample (`.gov` Verified)

| Date | Severity | Agency | Official Recall | Channels | High-Risk Tags | UPC / Origin |
| :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| `2026-12-17` | **CRITICAL** | `CPSC` | LiCB Button Cell & Coin Batteries (Reese's Law Packaging Violation) | `Amazon` | `Lithium Battery`, `Button Cell`, `Infant/Child`, `Choking/Ingestion` | Origin: `China` |
| `2026-12-09` | **CRITICAL** | `FDA_FOOD` | Buddy's Kitchen Sausage, Egg & Cheese Biscuit (Class I) | — | `Class I`, `Pathogen/Contamination` | UPC: `10722652970070` |
| `2026-12-09` | **CRITICAL** | `FDA_DRUG` | Game Changer Products 10 Day Forecast Dietary Supplement | — | `Class I` | UPC: `191645852717` |

---

## Free Ready-to-Import n8n Automation Templates

Import any of these 4 free templates into your n8n instance (`Workflows → Import from File`) and add your Apify API token:

1. **[Enterprise 25-Node Daily US FDA & CPSC SKU/UPC Recall Sentinel (PagerDuty, Jira, Slack, Digest & Heartbeat)](./n8n-templates/03-daily-fda-cpsc-sku-recall-sentinel.json)** — Daily 07:30 ET schedule, Google Sheets catalog dedupe, `SplitInBatches` (100 SKUs/batch) with batch-scoped KV cursor, `.gov` URL allowlist & 4-layer legal guardrails, 3-way severity Switch (`CRITICAL/Class I` → PagerDuty + Slack + Jira + Quarantine Sheet; `MEDIUM/LOW` → HTML Digest Email; `0 hits` → Heartbeat Audit Log) & `Error Trigger` alerting.
2. **[Daily US CPSC & FDA Recall Watchdog (Slack & Email)](./n8n-templates/daily-us-recall-watchdog-amazon-3pl.json)** — Runs daily at 08:00 with incremental deduplication so you only get alerted for brand-new recalls.
3. **[Google Sheets Amazon FBA SKU & UPC Recall Screener](./n8n-templates/google-sheets-amazon-sku-recall-checker.json)** — Reads your inventory spreadsheet (`SKU, Brand, UPC, Title`), screens all 4 `.gov` APIs, writes hits to `Recall_Alerts`, and pings Slack.
4. **[AI Compliance Chat Agent via Live MCP](./n8n-templates/ai-compliance-agent-us-recall-mcp-chat.json)** — Ready-to-chat n8n AI Agent connected straight to the live RecallRadar MCP Server.

---

## Pricing (Transparent Pay-Per-Event on Apify Store)

- **`$0.01` / MCP or API query** (`mcp-tool-query`) — screens up to 100 SKUs in 1 call
- **`$0.01` / scheduled scan** (`apify-actor-start`) + **`$0.01` / brand-new matched record** (`recall-record-emitted`)
- Platform compute usage: **Included Free** (Volume discounts up to 30% off for Starter / Scale / Business plans)

---

## Legal Disclaimer

**INFORMATIONAL SCREENING ONLY — NOT LEGAL OR REGULATORY ADVICE.**
All records are aggregated from public-domain U.S. government APIs (CPSC / openFDA). Absence of a match in any queried window does **NOT** guarantee that a product is compliant, un-recalled, or permissible to sell on Amazon, Walmart, or any sales channel. Always verify official `.gov` notices and consult qualified compliance counsel.

---

## Free Live Browser Tools & Related MCP Servers by RecallRadar HQ

- **Free Browser Tools Hub (Zero Login, HTTPS)**: https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/
  - [OutboundArmor Email Gateway Checker](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/) · [Polymarket vs. Kalshi Arbitrage Calculator](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/polymarket-kalshi-arbitrage/) · [GEO/AEO & `llms.txt` Auditor](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/geo-aeo-llms-auditor/) · [2026–2027 LLM API & GPU Cost Calculator](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/llm-gpu-cost-calculator/) · [Local Dev Tools Hub](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/dev-tools-hub/)
- **All Live Apify MCP Actors (`recallradar-hq`)**: [Apify Storefront](https://apify.com/recallradar-hq) · [OutboundArmor KYB](https://apify.com/recallradar-hq/outbound-armor-domain-kyb-probe) · [EDI Supply-Chain Bridge](https://apify.com/recallradar-hq/edi-supply-chain-bridge) · [Label & DocuForge ZPL/PDF](https://apify.com/recallradar-hq/label-docuforge-zpl-pdf)
