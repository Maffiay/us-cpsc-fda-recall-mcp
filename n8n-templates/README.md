# Free n8n Templates for RecallRadar v1.2.2 (US FDA & CPSC Recall Monitor)

Import any JSON workflow below into n8n (`Workflows -> Import from File`) and connect your Apify API token (Apify includes $5/mo free credits at https://apify.com/recallradar-hq/recall-radar-us-gov-monitor):

1. `03-daily-fda-cpsc-sku-recall-sentinel.json` — Enterprise 25-node daily FDA & CPSC SKU/UPC recall sentinel with batch KV dedupe, `.gov` URL allowlist, PagerDuty + Jira + Slack Class I quarantine, HTML digest & zero-hit heartbeat log.
2. `daily-us-recall-watchdog-amazon-3pl.json` — Daily 08:00 Slack & HTML Email watchdog with incremental deduplication.
3. `google-sheets-amazon-sku-recall-checker.json` — Batch-screen up to 100 Amazon FBA SKUs/UPCs from Google Sheets.
4. `ai-compliance-agent-us-recall-mcp-chat.json` — Interactive n8n AI Agent connected straight to the live RecallRadar MCP Server.
