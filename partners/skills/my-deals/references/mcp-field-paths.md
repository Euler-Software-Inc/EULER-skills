# EULER MCP — response field paths for `my-deals`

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

## Portal access block — `gate`

Any partner tool can answer `status: "success"` and still refuse:

```
response: { error, gate: "FLOW LOCK" | "CONTACT" | …, cause_of_block }
```

Check for `gate` + `error` before reading data. It is **not** empty data. See
[`account-gate.md`](account-gate.md) § Portal access block.

## `partner_artifacts(action: 'deals', partner_id, page, limit)` — lifetime

```
response.result: total_items, page, limit, Result[]
Result[].deal_name
Result[].crm_status              the stage ("Closed Won", "Closed Lost", "Stage2", …)
Result[].amount                  no currency symbol; MAY BE ABSENT
Result[].last_stage_change_date  ISO date the deal entered its current stage (not a duration)
Result[].bound_type              "Inbound" (from the partner) | "Outbound" (sent to the partner)
Result[].close_date              ISO date or ""
```

Open = `crm_status` is neither closed-won nor closed-lost. Days in stage = today − `last_stage_change_date`.
Rows have no currency: use the symbol `performance` returns or the `currency` in `commissions`.
`limit` is at most 50: page until you have `total_items` rows.

**`amount` absent on every row = the customer does not share deal amounts with partners.** Drop every amount,
total and average and say so once; keep counts and stages.

### Stage grouping

Group open deals by stage in funnel order (earliest → latest), using the stage names as they come. Within a
stage, largest `amount` first; with no amounts, oldest `last_stage_change_date` first.

Closed-won: count (+ value, when shared) in the hero only. Closed-lost: leave out when its value is zero.

## `get_search_deals(deal_name, partner_id)` — one deal by name

Only when the user names a deal. `response.result[]` with the same fields as above plus `partner_name` and
`pipeline`. Never sort by amount here: it is refused when the customer hides amounts.
