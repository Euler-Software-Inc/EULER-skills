# Account gate — partner vs customer

> Load this at Step 1. It checks the connected account's type and degrades
> gracefully when the type doesn't match the skill. **UX gate, not a security
> boundary** — the MCP enforces scope server-side regardless.

## Why

EULER accounts carry roles: a connection can be a **customer** (the program owner)
and/or a **partner** (a partner of some customer). Tools are scoped
`customer | partner | both`. `submit-a-referral` is the **partner's own
self-service write**: it files a referral under the partner account of the person asking.
A customer-only account has no such entry. Gate first.

## Step 1 — always call `list_accounts`

```
accounts[].type                    "customer" | "partner"
accounts[].affiliate_company_name  the customer this partner belongs to (partner rows)
accounts[].dashboard_url           role-specific EULER web URL (for deep-links + the gate msg)
consent_summary { ... }
backend_data_issue? { reason, message, action_required, support_email }
```

## Decision

- Has a `type === 'partner'` entry → proceed in partner context.
- Only `type === 'customer'` entries → **friendly message + STOP** (below).
- Both → proceed as partner (use the partner entry).

## Friendly message when the type doesn't match (customer-only)

Do NOT proceed and do NOT surface a raw error:

> "submit-a-referral is the partner's own flow, and you're connected as a customer
> admin. To review or manage partner referrals, open your dashboard: `<dashboard_url>`."

Use the `dashboard_url` from the `type === 'customer'` entry in `list_accounts`.

## Multiple partner accounts

If `list_accounts` returns more than one `type === 'partner'` entry:

- Match the one whose `affiliate_company_name` equals the customer the user named in
  their request (the customer they want to submit the referral to).
- If still ambiguous (user named no customer, or name matches multiple entries), ask
  the user which partner account to submit under — show the list of
  `affiliate_company_name` values.
- One partner + customer pairing per invocation. Do not fan out across accounts, and
  never submit the same referral under more than one account.

## `partner_id` source rule

`partner_id` comes **only** from the chosen `type: 'partner'` entry returned by
`list_accounts` (matched by `affiliate_company_name`). IDs sourced from
`partner_directory_search` are `profile_id`s scoped to the directory — they will be
rejected by flow tools with `partner_not_in_consent`. Never use a directory ID here,
and never use `partner_directory_search` in this skill at all.

## Defense-in-depth: `forbidden_scope`

If a flow tool (`referrals` / `submit_referral`) still returns `forbidden_scope`
mid-run, it carries `required_scope` + `token_roles`. Translate into the same friendly
gate message above — never show the user the code `forbidden_scope` or any `euler_*`
string. On any such error, do **not** render a "submitted" confirmation card.

## Portal access block

Even with a partner account, EULER can hold back a partner's data. The response then carries `error` + `gate` +
`cause_of_block` (with `status: "success"`). Treat it as "blocked", never as "no data":

| `gate` | Tell the user |
|---|---|
| `FLOW LOCK` | "{Customer} asks you to finish **{flow name}** before you can see this. Want to see what's left in it?" — the flow name is in `cause_of_block`; offer `/euler-for-partners:my-onboarding`. |
| `CONTACT` | "Your user isn't set up as a contact of this partner account yet. Ask {Customer} to add you." |
| any other | "Your access to this is limited by {Customer}. Ask your partner manager there to review it." |

Never go on to `submit_referral` after a block. Never show `gate`, its value or `cause_of_block` as they come.

## `backend_data_issue`

If `list_accounts` returns it: surface `support_email`, note reconnecting won't help.
For a write skill, do not attempt the submit if the gate could not resolve the
`partner_id` — surface the friendly reason instead.
