# EULER MCP — response field paths for `submit-a-referral`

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

## Step A — `referrals(action: 'get_form_for_partner', partner_id, submission_type)`

Referrals and deal registrations have **separate forms**. Pass `submission_type: 'deal_registration'` for a deal;
omit it for a referral.

The form arrives in one of two shapes. Read whichever is there:

| Meaning | Shape 1 | Shape 2 (under `response.results`) |
|---|---|---|
| form id | `form_id` | `referral_form_id` |
| customer | `company_name` | `"company Name"` |
| questions | `questions[]` | `Questions[]` |
| question id | `question_id` | `"question id"` |
| question text | `label` | `Question` |
| type | `input_type` | `"Input type"` |
| required | `required` true/false | `required` "yes"/"no" |
| options | `dropdown_options`, `multi_select_options` | `"dropdown options (when available"` (sic), `"multi select options (when available)"` |
| where the answer goes | `answer_field` | not given → rule below |

**Where the answer goes:** follow `answer_field` when present. Otherwise `answer_text` for every type, dropdowns
included, and `multiselect_options` only for a true multi-select / multiple choice. A dropdown also lists its
options under the multi-select key: that does not make it a multi-select.

**No form:** an empty form id or no questions means this partner can't submit this kind. `no_access_reason` says
why: tell the user in plain words and offer the other kind. Never send a deal through the referral form.

**Asking:** one question per line, marked Required or Optional, options as a sub-list; group a form of 10 or more
questions into short sections. Follow `presentation_guidance` when it is there. A file-upload question can't be
answered in chat: say so; if it is required, send the user to the portal.

## Step B — `submit_referral(partner_id, form_id, answers, submission_type)` — the write, once

```
form_id          exactly what Step A returned
submission_type  the SAME value Step A used; omit it if Step A omitted it
answers          [{ question_id, answer_text, multiselect_options: [] }, …]   multiselect_options is always required
```

Dates `YYYY-MM-DD`, websites as full URLs, Yes/No as text, a dropdown value exactly as listed.

- Success → see SKILL.md § Output.
- Any error → the friendly reason and what to fix, no card, no raw code. A response can say
  `status: "success"` and still carry an `error`: that is an error.
- A failure that leaves the result unknown (timeout, 429) → do NOT resend. Read `referrals(action:
  'for_partner', direction: 'inbound')` first to see whether it was created.

## `form_id_mismatch` — fetch again, retry ONCE

The form changed between the two steps. Fetch it again, map the answers to the new questions, submit once more.
Still failing → give the reason and stop. Never loop.
