# my-deals — illustrative sample output

> **Illustrative — refresh against a real run.** The data below represents a plausible
> partner pipeline used to validate skill behavior. Always regenerate from live MCP data
> before sharing with a partner.

---

## Scenario

**Partner:** Severtance Analytics
**Customer:** Lumon Industries / Martus
**Request:** "Show me my pipeline." (asked on 2026-06-24)

---

## MCP calls (illustrative)

### 1. list_accounts

```json
{
  "accounts": [
    {
      "type": "partner",
      "partner_id": "p_sev001",
      "affiliate_company_name": "Martus",
      "dashboard_url": "https://app.eulerapp.com/partner/sev001"
    }
  ]
}
```

Gate passes — `type: 'partner'` found. `partner_id = "p_sev001"`, customer = "Martus".

### 2. partner_artifacts(action:'deals', partner_id='p_sev001')

```json
[
  { "deal_name": "Severtance – Core Module", "crm_status": "Qualified", "amount": "8500", "last_stage_change_date": "2025-02-16T12:00:00.000Z" },
  { "deal_name": "Severtance – Reporting Add-on", "crm_status": "Qualified", "amount": "4200", "last_stage_change_date": "" },
  { "deal_name": "Severtance – API Integration", "crm_status": "Demo", "amount": "14000", "last_stage_change_date": "2026-05-24T12:00:00.000Z" },
  { "deal_name": "Severtance – Enterprise Pkg", "crm_status": "Demo", "amount": "22000", "last_stage_change_date": "" },
  { "deal_name": "Severtance – Compliance Tier", "crm_status": "Negotiating", "amount": "11800", "last_stage_change_date": "2026-06-06T12:00:00.000Z" },
  { "deal_name": "Severtance – Pilot Renewal", "crm_status": "Contracting", "amount": "9900", "last_stage_change_date": "2026-06-17T12:00:00.000Z" },
  { "deal_name": "Severtance – Year 1 Rollout", "crm_status": "Closed Won", "amount": "31000", "last_stage_change_date": "" },
  { "deal_name": "Severtance – Proof of Value", "crm_status": "Closed Won", "amount": "7200", "last_stage_change_date": "" }
]
```

---

## Computed values

| Metric | Value |
|--------|-------|
| Open deals | 6 |
| Open value | $70,400 |
| Stages with open deals | 4 (Qualified, Demo, Negotiating, Contracting) |
| Avg open deal size | $11,733 |
| Closed-won count | 2 |
| Closed-won value | $38,200 |

---

## Aging applied correctly

| Deal | last_stage_change_date | Render aging? |
|------|------------------------|---------------|
| Severtance – Core Module | 2025-02-16 | Yes — "493 days in stage" |
| Severtance – Reporting Add-on | (empty) | No — no date, omit .cell-note |
| Severtance – API Integration | 2026-05-24 | Yes — "31 days in stage" |
| Severtance – Enterprise Pkg | (empty) | No — no date, omit .cell-note |
| Severtance – Compliance Tier | 2026-06-06 | Yes — "18 days in stage" |
| Severtance – Pilot Renewal | 2026-06-17 | Yes — "7 days in stage" |

---

## Expected HTML output (abbreviated)

### Hero quick-facts

- **Open deals:** 6 · across 4 stages
- **Open value:** $70,400 · total pipeline
- **Closed-won:** 2 · $38,200 lifetime
- **Avg deal size:** $11,733 · open deals average

### 01 · Open pipeline table

| Stage | Deal | Amount |
|-------|------|--------|
| Qualified | **Severtance – Core Module** _(493 days in stage)_ | $8,500 |
| Qualified | **Severtance – Reporting Add-on** | $4,200 |
| Demo | **Severtance – Enterprise Pkg** | $22,000 |
| Demo | **Severtance – API Integration** _(31 days in stage)_ | $14,000 |
| Negotiating | **Severtance – Compliance Tier** _(18 days in stage)_ | $11,800 |
| Contracting | **Severtance – Pilot Renewal** _(7 days in stage)_ | $9,900 |

Note: "Reporting Add-on" and "Enterprise Pkg" have no `last_stage_change_date` → no aging shown.
Rollup note: "Total open: $70,400 across 6 deals in 4 stages."

### 02 · By stage distribution

- 🔵 Qualified — 2
- 🟡 Demo — 2
- 🟣 Negotiating — 1
- 🟢 Contracting — 1

---

## Validation checklist

- [ ] real `last_stage_change_date` → aging rendered
- [ ] empty `last_stage_change_date`, or before 2000 → no `.cell-note`
- [ ] no row has an `amount` (the customer hides deal amounts) → no Amount column, no totals, one note says why
- [ ] Closed-won appears only in hero quick-facts, not in pipeline table
- [ ] Closed-lost: $0 total → omitted entirely
- [ ] No `partner_id` or internal IDs in rendered output
- [ ] All `amount` values parsed before display
- [ ] Stage order: Qualified → Demo → Negotiating → Contracting (funnel order)
- [ ] Within each stage: largest amount first
- [ ] No `<img>` tags; text wordmark only
- [ ] CSS inlined (no `<link>` to styles.css)
