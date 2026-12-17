# EULER MCP — response field paths for `my-onboarding`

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

Both reads below are **actions of the `flows` tool** and partner-only.

## `flows(action: 'partner_flow_details', partner_id)` — the assigned flows

```
response:
  open_matching_flows_details[], needed_flows[], specific_users_flow[]    three lists, SAME row shape
  row: { flow_id, flow_name, flow_type ("Onboarding" | "Certification" | "Custom To-Do" | ""), flow_description,
         flow_status, flow_due_date (ISO or ""), flow_number_of_steps, completion_rule }
```

- Join the three lists and **keep one row per `flow_id`**: the same flow appears in more than one list, and
  sometimes twice in the same one. On a repeated flow keep the earliest `flow_due_date`.
- **Ignore `flow_number_of_steps`**: it can read 0 for a flow that has steps. Use `total_steps` below.
- `name`, `flow_id` and `flow_step_id` are drill-downs: pass none here, at most one per call elsewhere.

## `flows(action: 'partner_flow_progress', partner_id, flow_id)` — one flow

```
response: total_steps, done_count, failed_count, to_do_count, overdue_count   numbers
  percent_complete          "0.00%"
  done_details[], failed_details[], to_do_details[], overdue_details[]   { title, description, type }
  flow_title, flow_type?     absent when empty
  flow_due_date?            THIS partner's due date, as epoch milliseconds; absent when there is none
  flow_due_in_days?         the flow's configured deadline length, NOT the days left: ignore it
  certification_badge       a URL when earned; "Not earned yet." / "No image attached." otherwise
```

- **An overdue step is ALSO in `to_do_details`.** List each step once: the overdue ones first, then the to-dos
  that are not overdue.
- Never render a `certification_badge` sentinel as an image or link.

## Overall % across flows

`Σ done_count / Σ total_steps`, never the average of per-flow percents. Σ total = 0 → "—".

## Due date and "overdue"

- **Due date of a flow** = `flow_due_date` from the progress call; when absent, `flow_due_date` from the list.
  The two can differ: the progress call is about this partner's own assignment, so it wins.
- **Overdue = `overdue_count` > 0 AND that due date is in the past.** `overdue_count` alone is not enough: it
  also counts every open step of a flow that has no due date at all. With no due date, the steps are "to do".
