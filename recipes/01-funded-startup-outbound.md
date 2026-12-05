# Recipe 1 — Newly Funded Startup Outbound Pipeline

**Tools:** `sec-form-d-funded-startups` → `ats-jobs-hiring-signals-api` → `b2b-domain-contact-enricher`

**Outcome:** a ranked list of US startups that just raised money, with founder names, open roles, verified domains, and contact patterns — ready for outbound.

Copy-paste into your AI agent (Claude, Cursor, Copilot):

```text
Use the Vogatech MCP tools to build a B2B outbound lead list for companies that raised funding in the last 30 days.

Step 1: Run `vogatech--sec-form-d-funded-startups` with:
  - filedWithinDays: 30
  - minAmountSoldUsd: 1000000
  - industryFilter: "tech_and_software"
  - excludeInvestmentFunds: true
  - maxTotalResults: 100

Step 2: For each company, extract the CEO/founder names and totalAmountSoldUsd, and sort by amount sold descending.

Step 3: For the top 25 companies, run `vogatech--ats-jobs-hiring-signals-api` to find open roles and count hiring momentum signals (engineering, sales, GTM roles are most relevant).

Step 4: For the same top 25, derive the likely domain from cleanCompanyName and run `vogatech--b2b-domain-contact-enricher` to get verified MX/domain contact patterns.

Step 5: Merge everything into a single table: company, funding amount, founder name, open roles count, domain, contact pattern, and a 1-line outreach angle (e.g. "raised $4M, hiring 6 engineers - pitch dev tooling").

Return the table sorted by funding amount descending, plus a short JSON summary I can paste into a CSV.
```

---

**Expected cost (Apify pay-per-event):** 100 startups × $0.003 + 25 ATS + 25 enricher ≈ $0.43
