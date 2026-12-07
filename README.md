# Vogatech B2B Revenue & Market Intelligence MCP Suite

[![Vogatech B2B MCP server](https://glama.ai/mcp/servers/vinicius-m-santos/vogatech-b2b-mcp/badges/score.svg)](https://glama.ai/mcp/servers/vinicius-m-santos/vogatech-b2b-mcp)

**10 live US data APIs for AI agents.** One-click MCP setup for Claude Desktop, Cursor, VS Code Copilot, and Windsurf. No scraping, no proxies, no API keys beyond a free Apify token.

Every tool pulls from an official public source (SEC, USAspending, Socrata municipal portals, CMS NPPES, Google Ads Transparency, and more), charges pay-per-event at **$0.001–$0.003 per row**, and runs on pure HTTP with zero proxy cost.

---

## Try it on Glama

Browse the tools, check the quality score, and test the server online before installing it:

- **[Vogatech B2B suite on Glama](https://glama.ai/mcp/servers/vinicius-m-santos/vogatech-b2b-mcp)** — see every tool's input schema and run it live with [MCP Inspector](https://glama.ai/mcp/inspector).

---

## One-click setup

1. Create a free [Apify account](https://console.apify.com/sign-up) and grab your token at **Settings → Integrations → API token**.
2. Copy the config file for your client below and replace `YOUR_APIFY_TOKEN`.

### Claude Desktop
Copy [`claude_desktop_config.json`](./claude_desktop_config.json) into `claude_desktop_config.json` (Claude → Settings → Developer → Edit Config) and restart Claude.

### Cursor
Copy [`.cursor/mcp.json`](./.cursor/mcp.json) into your project's `.cursor/` folder (or use `cursor://settings/mcp` to add a remote server), replace the token, and reload Cursor.

### VS Code Copilot
Create `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "vogatech-b2b": {
      "type": "http",
      "url": "https://mcp.apify.com?tools=vogatech/app-store-google-play-reviews,vogatech/google-ads-transparency-api,vogatech/b2b-domain-contact-enricher,vogatech/ats-jobs-hiring-signals-api,vogatech/shopify-store-tech-enricher,vogatech/us-medical-dental-npi-leads,vogatech/sec-form-d-funded-startups,vogatech/us-building-solar-roofing-permits,vogatech/us-contractor-licenses-bonds,vogatech/us-gov-contract-winners-leads",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Windsurf
Copy [`configs/windsurf.json`](./configs/windsurf.json) into `~/.codeium/windsurf/mcp_config.json`, replace the token, and restart Windsurf.

### Prefer OAuth? No token at all
Connect your client to `https://mcp.apify.com` and approve the Apify login in the browser on first use. The full suite preloads with:

```text
https://mcp.apify.com?tools=vogatech/app-store-google-play-reviews,vogatech/google-ads-transparency-api,vogatech/b2b-domain-contact-enricher,vogatech/ats-jobs-hiring-signals-api,vogatech/shopify-store-tech-enricher,vogatech/us-medical-dental-npi-leads,vogatech/sec-form-d-funded-startups,vogatech/us-building-solar-roofing-permits,vogatech/us-contractor-licenses-bonds,vogatech/us-gov-contract-winners-leads
```

---

## The 10 tools

| # | MCP tool | What it returns | Source | Price / row |
|---|---|---|---|---|
| 1 | `vogatech--app-store-google-play-reviews` | App Store + Google Play reviews, ratings, dates, versions | iTunes RSS + Google Play | $0.001 |
| 2 | `vogatech--google-ads-transparency-api` | Who is running Google Ads, ad copy, advertiser IDs | Google Ads Transparency RPC | $0.0015 |
| 3 | `vogatech--b2b-domain-contact-enricher` | Verified MX domains, contact patterns, company signals from a domain | HTTP + DNS MX | $0.0025 |
| 4 | `vogatech--ats-jobs-hiring-signals-api` | Open roles, hiring momentum, remote flags | Greenhouse, Lever, Ashby, SmartRecruiters | $0.0015 |
| 5 | `vogatech--shopify-store-tech-enricher` | Shopify store app stack, product counts, SKU coverage | Shopify Storefront JSON | $0.002 |
| 6 | `vogatech--us-medical-dental-npi-leads` | US clinics, providers, authorized official names and phones | CMS NPPES (official) | $0.002 |
| 7 | `vogatech--sec-form-d-funded-startups` | Newly funded startups, founders/executives, deal terms | US SEC EDGAR Form D | $0.003 |
| 8 | `vogatech--us-building-solar-roofing-permits` | Building/solar/roofing/HVAC permits across 6 metros, contractor + owner names and phones | Socrata (Austin, Chicago, SF, NYC, Seattle, LA) | $0.0025 |
| 9 | `vogatech--us-contractor-licenses-bonds` | Licensed contractors in TX/WA, owners, phones, expiring licenses | Texas TDLR + WA L&I | $0.0025 |
| 10 | `vogatech--us-gov-contract-winners-leads` | Companies that just won federal contracts ($50k–$25M), agencies, NAICS, deal tiers | USAspending.gov (official) | $0.0025 |

Full listings: [apify.com/vogatech](https://apify.com/vogatech)

---

## 5 killer agent recipes

Each recipe combines 3+ tools into one end-to-end B2B workflow. Full copy-paste prompts in [`recipes/`](./recipes/):

1. **[Newly Funded Startup Outbound Pipeline](./recipes/01-funded-startup-outbound.md)** — SEC Form D → ATS hiring signals → contact enricher → ranked list with emails.
2. **[Shopify Agency Lead Qualifier](./recipes/02-shopify-agency-qualifier.md)** — Shopify tech stack → Google Ads activity → verified contacts.
3. **[US Dental & Medical Clinic Owner Outreach](./recipes/03-clinic-owner-outreach.md)** — NPI registry → owner names/phones → geo-filtered CSV.
4. **[Government Contract Winner Account Play](./recipes/04-gov-contract-account-play.md)** — USAspending → ATS → enricher → prioritized account list.
5. **[Solar, Roofing & Home Services Demand Feed](./recipes/05-home-services-demand.md)** — Permits → licensed contractors → contact enrichment for service-area targeting.

---

## n8n templates

Import-ready n8n workflows in [`n8n-templates/`](./n8n-templates/) — each one needs only your Apify token and a Google Sheet:

1. **[Newly Funded Startup Outbound Pipeline](./n8n-templates/vogatech-funded-startup-outbound.json)** — SEC Form D → rank by amount sold → B2B contact enricher → Google Sheets.
2. **[Shopify Agency Lead Qualifier](./n8n-templates/vogatech-shopify-agency-qualifier.json)** — Shopify tech stack → physical-product filter → Google Ads activity → Google Sheets.
3. **[US Dental & Medical Clinic Owner Outreach](./n8n-templates/vogatech-clinic-owner-outreach.json)** — NPI registry → owner name + direct phone → Google Sheets.

---

## How pricing works

- **Pay per event**: your Apify account is charged only for rows the Actor returns (e.g. $0.003 per funded startup). No flat subscription for the MCP suite itself.
- **Zero proxy cost**: all 10 tools hit official public endpoints over pure HTTP.
- **Compute is cheap**: each tool runs in 256 MB and finishes quickly; the Apify free tier covers experimentation.

## Security notes

- Your Apify token stays in your own client config — never commit it.
- All data comes from public US government or official platform endpoints.

## License

MIT — see [LICENSE](./LICENSE).
