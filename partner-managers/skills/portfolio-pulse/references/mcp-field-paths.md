# EULER MCP — response field paths for `portfolio-pulse`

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

See [`account-gate.md`](account-gate.md) for the gating logic.

## `get_partner_overall_stats` — Path A, lifetime

```
response:
  partners_total, active_partners_total, pending_partners_total   (pending = applications awaiting approval)
  deals_total, won_deals_total
  revenue_total                    number, no currency
  revenue_top_100[]: { partner, amount, number_of_charges, average_revenue, average_commission }
```

- There is **no deal count per partner**: the second column of the leaderboard is **Charges**.
- `partner` may be "" → "Unattributed" (flag it, keep it in the total).
- The same name can appear twice: two partner records. Keep both rows and say so in the note; do not add
  them up.
- `revenue_total` 0 with an empty list is valid empty data: render zeros, do not fall back.

## `performance(action: 'company', start_date, end_date)` — window

```
response.result: company_name, total_deals_count, booking_revenue ("€12000.50"), billings_revenue,
                 win_rate, sales_cycle, avg_contract_value
```

Also the source of the **currency symbol** for both paths: the portfolio totals come without one.

## `performance(action: 'overall')` — window

**⚠️ `limit` counts charges (or deals), not partners.** The tool cuts the list into pages first and groups by
partner inside each page. With `limit: 10` you get the partners of 10 charges, not the top 10, and a partner's
total is split across pages. **Always use `limit: 100`, fetch every page until `has_more` is false, add up each
partner across the pages, then rank.** Stop at 20 pages and, if there is more, say the ranking is partial.

`entity_key: 'revenue'` — window on the charge date (`start_date` / `end_date`):

```
response: total_count (charges), page_count, has_more, applied_filters
response.results[]: { partner, amount, number_of_charges, average_revenue, average_comission }
```

`entity_key: 'deals'` — window on the close date (`closed_from` / `closed_to`). `start_date` / `end_date` would
filter on when the deal was CREATED and miss deals opened earlier:

```
response: total_count (deals), page_count, has_more, applied_filters
response.grouped_results[0].deals_by_partners[]: { Partner, "Partner-ID", Amount, Average, "Number-of-aggregated-deals" }
```

`revenue` is billed revenue, not only closed-won, and carries no commissions. A partner can rank with 0 won
deals. Report the filters in `applied_filters`, not the ones you sent.

## `partners(action: 'list', page, limit)` — roster, small portfolios only

```
response.result[]: partner_id, partner_name (may be ""), status (may be ""), crm_id, partner_hidden?
```

The source for the status distribution: count rows by `status`; "" = "No status set". There is no total in the
response: page until a page has fewer rows than `limit`. Statuses are the company's own words ("Prospective
Partner", "Closed", …): show them as they are.

## `partners(action: 'summary')`

```
response.result[0].partners_summary: total_partners_count, partners_with_portal_access, partners_with_no_portal_access
response.grouped_by_status[]   ← does not add up to the total; never use it for the distribution
response.hidden_partners_count
```

## `company_invoices(action: 'summary', page, limit: 100)` — company-wide collections

```
response: total_items, page, has_more, total_on_this_page
response.summary[]: { status, count, total_to_be_paid, total_fee, average_paid_including_fees }
```

**⚠️ The totals cover only the page.** Fetch every page until `has_more` is false and add up `count` and
`total_to_be_paid` per `status`. Page 1 alone understates them. Statuses: `Paid`, `Processing`, `Approved`,
`Pending`, `Error Paying Invoice`. Collected = `Paid`; outstanding = `Processing` + `Approved` + `Pending`;
name `Error Paying Invoice` separately when it is not zero. Company-level: never attribute it to one partner.
