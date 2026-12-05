# Recipe 4 — Government Contract Winner Account Play

**Tools:** `us-gov-contract-winners-leads` → `ats-jobs-hiring-signals-api` → `b2b-domain-contact-enricher`

**Outcome:** companies that just won federal contracts ($50k–$25M) — they have fresh budget and immediate needs — enriched with hiring signals and contacts.

Copy-paste into your AI agent:

```text
Use the Vogatech MCP tools to find US companies that recently won federal contracts and are likely to spend on software and services.

Step 1: Run `vogatech--us-gov-contract-winners-leads` with:
  - awardedWithinDays: 60
  - keywords: ["software", "cybersecurity", "cloud"]
  - minAwardAmountUsd: 100000
  - maxAwardAmountUsd: 25000000
  - deduplicateByRecipient: true
  - maxTotalResults: 200

Step 2: Keep companies in dealSizeTier "smb_under_500k" or "mid_market_500k_to_5m" (skip enterprise primes).

Step 3: For the top 30 companies, run `vogatech--ats-jobs-hiring-signals-api` using cleanCompanyName to find open roles. Flag companies hiring in security/compliance/engineering - they need services now.

Step 4: Run `vogatech--b2b-domain-contact-enricher` on their likely domains for contact patterns.

Step 5: Output: company, award amount, awarding agency, NAICS, open roles count, hiring flag, contact pattern, and usaSpendingUrl. Sort by award amount descending.
```

---

**Expected cost:** 200 awards × $0.0025 + 30 ATS + 30 enricher ≈ $0.65
