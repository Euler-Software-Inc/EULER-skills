# EULER MCP — response field paths for `pending-approvals-triage`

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

See [`account-gate.md`](account-gate.md) for gating.

## `partners(action: 'pending')` — partner applications, all in one response

```
response.result: total_items, Result[]
Result[].partner_name    free text from the form: may be "", an e-mail or a file name → "Unnamed application" when ""
Result[].status          "pending"
Result[].submitted_on    ISO timestamp → waiting age
Result[].deep_link       opens this application
```

## `referrals(action: 'search', os_referral_type, filter_status: 'pending', direction: 'inbound', limit: 25)`

Two calls: `os_referral_type: 'Referral'`, then `'Deal Registration'`. The rows do not say which kind they are,
so tag each row from the call it came from. `direction: 'inbound'` is required: without it the `'Referral'` call
also returns referrals your company SENT to partners, which wait on the partner and not on you.

```
response: total_count, page, limit, has_more, result_for_this_page[]
result_for_this_page[].referred_company_name   may be "" → "Unnamed company"
result_for_this_page[].partner                 who sent it; may be ""
result_for_this_page[].submitted_on            ISO timestamp → waiting age
result_for_this_page[].deep_link               opens this referral
```

**Rows come newest first, so the oldest are on the LAST page.** When `has_more` is true, fetch page
`ceil(total_count / 25)`, then the page before it, until you have the 25 oldest. Keep `limit: 25`: a row is long,
and 100 of them can be too much for one response. Building the worklist from page 1
alone shows the newest items and hides the overdue ones.

`filter_status` is an exact match: `pending`, lowercase.

## Deriving the worklist

Merge the three queues, tag by type, sort oldest first, color by age (>14d / 7–14d / <7d). Queue totals come
from `total_items` / `total_count`, never from the rows you fetched. Rows with no date sort last, age "—".
