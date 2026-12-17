# EULER MCP — response field paths for `generate-qbr`

> Load this only when extracting fields. SKILL.md says which tool to call; this says what comes back.
> Verified against staging on 2026-12-17. If a field is missing here, do not invent it.

## Read this first (applies to every tool)

- **Keys are snake_case** (`partner_name`, `submitted_on`). A few tools still use other spellings;
  those are written below exactly as they arrive.
- **Numbers may arrive as strings or as numbers** — coerce before any math or sort.
- **Dates arrive as ISO timestamps** (`2026-04-01T18:34:22.394Z`); render `YYYY-MM-DD`. An empty string
  means no date. Ignore a date before 2000: it is a "no value" placeholder, not a real date.
- **Currency is whatever the company uses.** Use the symbol on the value (`€1234.50`) or the row's
  `currency`. Never assume `$`. A bare symbol (`"€"`) or `""` means zero.
- **`deep_link`** on a row opens that record in EULER: use it as the link target. Never print it, or the
  ids inside it, as visible text.
- **Pages:** when a response has `has_more: true` there is more data. `total_count` / `total_items` count
  everything, not just the page.
- **Too many calls at once** can fail with `429 Too Many Requests`. Make at most 3–4 calls at a time, and
  retry a failed READ once.

## `list_accounts`

```
accounts[].type                    "customer" | "partner"
accounts[].name                    customer row: the customer's name · partner row: the partner's name
accounts[].partner_id              partner rows only (null on customer rows)
accounts[].affiliate_company_name  partner rows only: the customer hosting the partnership
accounts[].dashboard_url           EULER web URL for that role
consent_summary.hidden_count       accounts the user has but did not approve for this connection
backend_data_issue?                { reason, message, action_required, support_email }
```

## `partners(action: 'list', filter_name)`

```
response.result[]: partner_id, partner_name (may be ""), status (may be ""), crm_id, partner_hidden? (true = hidden)
response.hidden_partners_count    company-wide, whatever the filter
```

## `performance(action: 'partner', partner_id, start_date, end_date)` — window

```
response.result:
  start_date, end_date     echoed as text ("Jul 1, 2026 4:00 pm")
  total_deals_count        "0"
  booking_revenue          "€12000.50" — closed-won value; MAY BE ABSENT (see below)
  billings_revenue         "€34000.00" — billed value
  win_rate                 "40.00%"
  sales_cycle              "60 Days"
  avg_contract_value       "€4000.10"; MAY BE ABSENT
  partner_status           may be ""
```

## `partner_artifacts(action: 'deals', partner_id, page, limit)` — lifetime

```
response.result: total_items, page, limit, Result[]
Result[].deal_name
Result[].crm_status              the stage ("Closed Won", "Closed Lost", "Stage2", …)
Result[].amount                  no currency symbol
Result[].last_stage_change_date  ISO date the deal entered its current stage (not a duration)
Result[].bound_type              "Inbound" (from the partner) | "Outbound" (sent to the partner)
Result[].close_date              ISO date or ""
```

Open = `crm_status` is neither closed-won nor closed-lost. Days in stage = today − `last_stage_change_date`.
Rows have no currency: use the symbol `performance` returns or the `currency` in `commissions`.
`limit` is at most 50: page until you have `total_items` rows.

## `commissions(action: 'partner', partner_id, start_date, end_date)` — window, by charge date

```
response.result[0]:
  commission_Sum                  whole window, BOTH directions
  commission_sum_outbound         the part the PARTNER owes the company (null = none)
  total_charges                   "0" charges is a valid, empty answer
  open_commission_window          { owed_to_partners, owed_by_partners, open_charges, currency, mixed_currencies }
  has_more                        "yes" | "no" — about list_of_charges only; the sums cover the whole window
  list_of_charges[]               { deal_name, commission_to_be_paid, amount, currency, charge_type,
                                    commission_paid, commission_paid_on, charge_date, customer_payment_status }
```

- Commission for the partner in the window = `commission_Sum` − `commission_sum_outbound`.
- **Still unpaid** = `open_commission_window.owed_to_partners`. Paid = the difference. Say "earned" for the
  total and "paid" only for the paid part.
- `customer_payment_status` is the end customer's bill. It never says whether the commission was paid.
- Never recompute the sums from `list_of_charges`. When currencies are mixed the sums are null: report per
  currency.

## `referrals(action: 'for_partner', partner_id, direction: 'inbound')` — lifetime, newest first

`direction: 'inbound'` is required here: without it the response also carries the referrals the company SENT to
the partner.

```
response: total_count, page, limit, has_more, result_per_page[]
result_per_page[].referred_company_name   may be "" → "Unnamed company"
result_per_page[].status                  "pending" | "approved" | "rejected" | "creating" | …
result_per_page[].submitted_on            ISO timestamp
result_per_page[].approval_type           the DIRECTION ("referral from partner"), not the kind of submission
```

There is **no field** that tells a referral from a deal registration here. Do not guess it.

## `partner_artifacts(action: 'agreements', partner_id)`

```
response.result: total_items, Result[]
Result[].agreement_name
Result[].status       "Complete" | "Pending" | …
Result[].signed_on    ISO timestamp, "" when unsigned
```

No expiry / renewal date exists here: never write "expires …".

Status → pill (case-insensitive): `Complete`, `Signed`, `Active`, `Executed` → 🟢 · `Pending`, `Draft`,
`In Review`, `Out for Signature` → 🟡 · `Expired`, `Terminated`, `Revoked`, `Cancelled` → 🔴 · anything
else → 🟡 with the raw status next to it.

## `influenced_sourced_deals(partner_id, start_date, end_date)` — window

```
response: total_deals, has_more,
  sourced_deals[], influenced_deals[], sourced_and_influenced[]   each { deal, amount, stage }
```

## `partner_artifacts(action: 'invoices', partner_id)` — lifetime

`response.result: total_items, Result[]`. An empty `Result` = no invoices → omit the section. No populated
response was seen during validation: read the keys from the payload and use only what is there.

## `partners(action: 'summary')`

```
response.result[0].partners_summary: total_partners_count, partners_with_portal_access, partners_with_no_portal_access
response.grouped_by_status[]: { status, count }   ← does not add up to the total; do not use it
```

## `partner_not_in_consent` on a partner of your own company

Deals, agreements, invoices and `referrals(for_partner)` return this when the signed-in customer admin
**also** has partner accounts of their own. Reconnecting does NOT fix it: the partner is not one of their
accounts. `performance`, `commissions` and `influenced_sourced_deals` still work, and
`referrals(action: 'search', partner_id, direction: 'inbound')` replaces `for_partner` (rows under
`result_for_this_page[]`, same fields, `approval_id` instead of `id`). Render what you have and say, in
plain words, that the deal list and agreements need a login that is only a customer admin.
