# Recipe 2 — Shopify Agency Lead Qualifier

**Tools:** `shopify-store-tech-enricher` → `google-ads-transparency-api` → `b2b-domain-contact-enricher`

**Outcome:** a list of Shopify stores that (a) run real physical products, (b) are actively advertising on Google, and (c) have verified contact points — the exact profile a Shopify agency or app vendor wants to pitch.

Copy-paste into your AI agent:

```text
Use the Vogatech MCP tools to find Shopify DTC brands worth pitching a growth agency service.

Step 1: Run `vogatech--shopify-store-tech-enricher` on a list of 50 Shopify store domains in my niche (or use its discovery mode). Keep stores with:
  - hasPhysicalProducts: true
  - productCount between 10 and 5000

Step 2: Run `vogatech--google-ads-transparency-api` for each surviving store domain. Keep only stores running active Google Ads in the last 30 days, and capture the top 3 ad copies.

Step 3: Run `vogatech--b2b-domain-contact-enricher` on the surviving stores to get verified MX and contact patterns.

Step 4: Output a table: store domain, product count, active ads (yes/no), top ad copy, contact pattern, and a pitch angle ("they sell 200 SKUs but their ads mention discounts only - pitch CRO").

Sort by number of active ads descending. Return as markdown table + JSON.
```

---

**Expected cost:** ~50 stores × $0.002 + 50 ads × $0.0015 + 30 enricher × $0.0025 ≈ $0.25
