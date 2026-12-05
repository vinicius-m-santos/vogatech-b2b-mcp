# Recipe 3 — US Dental & Medical Clinic Owner Outreach

**Tools:** `us-medical-dental-npi-leads` (+ optional `b2b-domain-contact-enricher`)

**Outcome:** clinics with the authorized official's direct name and phone — not the front desk — filtered by state and specialty, for marketing agencies, equipment vendors, and staffing firms.

Copy-paste into your AI agent:

```text
Use the Vogatech MCP tools to build a list of US dental clinics for outreach.

Step 1: Run `vogatech--us-medical-dental-npi-leads` with:
  - states: ["FL", "TX", "CA"]
  - taxonomyFilter: dental clinics only
  - maxTotalResults: 300

Step 2: Keep only rows with a non-null authorized official name AND phone number.

Step 3: Rank by ZIP code clustering so I can buy geographically contiguous territories, and flag clinics that share the same official (multi-location owners = bigger deals).

Step 4: Return a CSV-ready table: clinic name, owner/official name, phone, city, ZIP, and a "multi-location" flag. Add a short summary with counts per state.
```

---

**Expected cost:** 300 clinics × $0.002 ≈ $0.60
