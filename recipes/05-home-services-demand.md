# Recipe 5 — Solar, Roofing & Home Services Demand Feed

**Tools:** `us-building-solar-roofing-permits` → `us-contractor-licenses-bonds` → `b2b-domain-contact-enricher`

**Outcome:** a service-area demand map: homeowners pulling permits for solar/roofing/HVAC work + the licensed contractors active nearby — for installers, suppliers, and home-services marketplaces.

Copy-paste into your AI agent:

```text
Use the Vogatech MCP tools to build a home-services demand report for my territory.

Step 1: Run `vogatech--us-building-solar-roofing-permits` with:
  - metros: ["austin_tx", "chicago_il"]
  - tradeFilter: "solar_and_battery"
  - minValuationUsd: 20000
  - maxPerMetro: 100
  - maxTotalResults: 200

Step 2: Extract the contractorCompany and contractorPhone from each permit; count permits per contractor to find the busiest installers in the metro.

Step 3: Run `vogatech--us-contractor-licenses-bonds` for the same states with tradeCategory "hvac_air_conditioning" and expiringWithinDays: 90. These are contractors whose licenses expire soon - they need insurance, tools, and software renewals now.

Step 4: For the top 20 contractor companies from both steps, run `vogatech--b2b-domain-contact-enricher` on their domains to get contact patterns.

Step 5: Output three tables: (1) permit demand by ZIP with contractor names and phones, (2) busiest contractors ranked, (3) expiring-license leads with daysUntilExpiration. Add a 5-line executive summary.
```

---

**Expected cost:** 200 permits × $0.0025 + 100 contractors × $0.0025 + 20 enricher ≈ $0.80
