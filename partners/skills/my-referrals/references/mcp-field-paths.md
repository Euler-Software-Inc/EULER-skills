# EULER MCP — response field paths for `my-referrals`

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

**Status pill:** `pending` → amber 🟡 Pending · `approved` → green 🟢 Approved · `rejected` → red 🔴 Rejected ·
`creating` → amber 🟡 Accepted, being set up · other → gray, raw value.

**Pages:** `limit: 100`; fetch until `has_more` is false. Render at most 50 rows and note the rest. Totals come
from `total_count`.

**Test data:** names like `asdf`, `test`, `foo`, only digits, or the partner's own company → append `(test?)`,
mention the count in a note, keep them in the totals.

**Empty:** `total_count` 0 → skip the table and render "No referrals yet — submit your first with
`/euler-for-partners:submit-a-referral`."
