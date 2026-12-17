# EULER Skills

> Claude plugins — skills that orchestrate the [EULER MCP](https://mcp.eulerapp.com) tools for partner-relationship
> workflows.

They work in the Claude web app, Cowork (Claude Desktop) and Claude Code: see [Installation](#installation).

This repo is a **plugin marketplace** (`euler-plugins`) containing two
audience-scoped plugins:

- **`euler-for-partner-managers`** — "EULER for Partner managers": customer-admin workflows.
- **`euler-for-partners`** — "EULER for Partners": partner self-service workflows.

## What's included

### `euler-for-partner-managers` — for partner-relationship managers (customer-admin)

| Skill | Status | Description |
|-------|--------|-------------|
| [`generate-qbr`](./partner-managers/skills/generate-qbr/SKILL.md) | ✅ Validated *(staging, 2026-12-17)* | Generate a Quarterly Business Review for a specific partner |
| [`partner-briefing`](./partner-managers/skills/partner-briefing/SKILL.md) | ✅ Validated *(staging, 2026-12-17)* | Pre-meeting briefing for a partner call — 30-second read with what they'll discuss + what you should bring up |
| [`portfolio-pulse`](./partner-managers/skills/portfolio-pulse/SKILL.md) | ✅ Validated *(staging, 2026-12-17)* | One-screen pulse of the whole partner portfolio — totals, top performers, who needs attention, coverage gaps |
| [`pending-approvals-triage`](./partner-managers/skills/pending-approvals-triage/SKILL.md) | ✅ Validated *(staging, 2026-12-17)* | Age-sorted worklist of what's awaiting approval — partner apps, pending referrals, pending deal registrations |
| `partner-health-check` | 🚧 Planned | One-glance health snapshot of a partner (deals + referrals + agreement + commission status) |
| `monthly-commission-report` | 🚧 Planned | Auto-generate commission payout report for a partner or company-wide |
| `flow-onboarding-setup` | 🚧 Planned | Scaffold a new onboarding flow with steps + assignments |

### `euler-for-partners` — for partners (self-service)

| Skill | Status | Description |
|-------|--------|-------------|
| [`my-performance`](./partners/skills/my-performance/SKILL.md) | ✅ Validated *(staging, 2026-12-17)* | A partner views their own performance scorecard with one customer — health score (0–100), headline stats (revenue, deals, commissions, referrals), and the single biggest lever to improve |
| [`my-onboarding`](./partners/skills/my-onboarding/SKILL.md) | ✅ Validated *(staging, 2026-12-17)* | A partner views their own onboarding and certification progress across all assigned flows — what's done, what's left, what's overdue |
| [`my-referrals`](./partners/skills/my-referrals/SKILL.md) | ✅ Validated *(staging, 2026-12-17)* | A partner views everything they submitted to one customer — totals by status and the full list, newest first |
| [`my-deals`](./partners/skills/my-deals/SKILL.md) | ✅ Validated *(staging, 2026-12-17)* | A partner views their deal pipeline with one customer: open deals by stage, time in stage, won and lost counts, and amounts when the customer shares them |
| [`submit-a-referral`](./partners/skills/submit-a-referral/SKILL.md) | ✅ Validated *(staging, 2026-12-17)* — **write action** | A partner submits a new referral to a customer — collects company name, contact, and opportunity details interactively, then calls the EULER MCP to create the referral record |
| `referral-workflow` | 🚧 Planned | End-to-end referral submission flow (list accounts → get form → submit) |

**Good to know**

- **Customer admins who are also partners:** deals, agreements and invoices of your own partners are not
  available from that login. `generate-qbr` and `partner-briefing` render the rest and say what is missing.
  Sign in with an account that is only a customer admin for the full report.
- **Portal locks:** when a customer requires an onboarding flow first, partner data stays locked until it is
  done. The partner skills say so and name the flow; `my-onboarding` puts it at the top.
- **Hidden deal amounts:** a customer can choose not to share deal amounts with partners. `my-deals` and
  `my-performance` then show counts and stages, with no totals.
- **`my-referrals`** lists referrals and deal registrations together: the data doesn't say which is which.

**Shared model:** `generate-qbr`, `portfolio-pulse` (managers) and `my-performance`
(partners) all derive partner-health signals from the same model — canonical at
[`docs/partner-health-model.md`](./docs/partner-health-model.md), copied into each
consuming skill's `references/` and kept in sync by
[`scripts/check-core-sync.mjs`](./scripts/check-core-sync.mjs).

## Installation

Pick the plugin that matches your role. Most people need only one:

| You are | Plugin |
|---|---|
| A customer admin / partner manager (you run the partner program) | `euler-for-partner-managers` |
| A partner (you refer deals to a company that uses EULER) | `euler-for-partners` |

### In the Claude web app or Cowork (Claude Desktop)

The steps are the same for both. A plugin is saved to your Claude account, so adding it once makes it
available in chat, in Cowork and in Claude Code.

1. In the sidebar, open **Customize**, then **Plugins**
   (on the web: [claude.ai/customize](https://claude.ai/customize)).
2. Select **Add** → **Add marketplace**. In the **URL** field enter `Euler-Software-Inc/EULER-skills` and select
   **Sync**. If Claude says your organization already has this marketplace, use that one instead.
3. Open the plugin for your role and select **Add** (Cowork may label it **Install**).
4. On the same page, under **Connectors**, connect **EULER**. Sign in with your EULER
   account and approve access. A customer admin signs in with the admin account; a partner signs in
   with the partner account.
5. Start a new chat and ask in your own words, e.g. *"How's my partner portfolio doing?"* or *"How am I
   doing this quarter?"*. You can also type `/` and pick the skill from the menu.

To get new versions, open the marketplace in **Customize → Plugins** and select **Check for updates**, or
turn on **Sync automatically**.

**If you can't add the marketplace,** your organization may restrict it. Ask an Owner of your Claude
organization to follow the steps below.

### For a whole Claude Team or Enterprise organization (Owners)

According to Claude's documentation, an organization marketplace can't be synced from a **public** GitHub
repository, and this one is public. If syncing it is refused, use one of these:

- **Upload the plugin (simplest).** Download this repository as a ZIP and extract it. Compress **only** the
  `partner-managers` folder (or only `partners`) into its own `.zip`, with your computer's
  own "Compress" option (a ZIP made by PowerShell's `Compress-Archive` can be refused). Then go to **Organization
  settings → Plugins & skills → Add → Upload a plugin** and upload that file. Repeat for each new version.
- **Sync a private copy.** Copy this repository into a private or internal GitHub repository, then use
  **Organization settings → Plugins & skills → Add → Sync from GitHub**. You keep the copy up to date.

Cowork and Skills must both be enabled for the organization. Each member still connects **EULER** with their
own EULER login, so everyone sees only their own data.

Reference: [Use plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) ·
[Manage plugins for your organization](https://support.claude.com/en/articles/13837433-manage-plugins-for-your-organization).

### In Claude Code

```bash
/plugin marketplace add Euler-Software-Inc/EULER-skills

# For partner-relationship managers (customer-admin workflows):
/plugin install euler-for-partner-managers@euler-plugins

# For partners (self-service workflows):
/plugin install euler-for-partners@euler-plugins
```

The first time you invoke an EULER skill, Claude will trigger the OAuth flow
against `https://mcp.eulerapp.com` — one-time consent, the token is cached for
30 days. Skills are invoked under each plugin's namespace, e.g.
`/euler-for-partner-managers:generate-qbr` and `/euler-for-partners:my-performance`.

### Local development install

To iterate on the plugins locally without publishing:

```bash
git clone https://github.com/Euler-Software-Inc/EULER-skills.git
cd EULER-skills
claude --plugin-dir .
```

Use `/reload-plugins` inside Claude Code to pick up changes without restarting.

### Updating

```bash
/plugin marketplace update euler-plugins
/plugin update euler-for-partner-managers
/plugin update euler-for-partners
```

### Validation

To validate before pushing changes:

```bash
node scripts/check-core-sync.mjs   # shared partner-health-model copies in sync
claude plugin validate .           # both plugins resolve and load
```

## How it works

These plugins do NOT ship their own MCP server. They reference the existing remote
EULER MCP via each plugin's `.mcp.json`. When a user invokes a skill, Claude:

1. Reads the skill's playbook (`SKILL.md`)
2. Connects to `https://mcp.eulerapp.com` (OAuth 2.1, one-time consent)
3. Orchestrates the MCP tools per the skill's instructions
4. Formats the output as the skill prescribes

The connector and the plugins work together:

- **Connector** = raw tool access (anyone with Claude.ai can use it)
- **Plugins** = curated workflows on top (skills, slash commands, sub-agents) that
  bundle expertise into one-click invocations

## Repo structure

```
EULER-skills/
├── .claude-plugin/
│   └── marketplace.json              Marketplace catalog (lists both plugins)
├── partner-managers/                 Plugin: EULER for Partner managers
│   ├── .claude-plugin/plugin.json    Plugin manifest (name, version, metadata)
│   ├── .mcp.json                     References the remote EULER MCP server
│   └── skills/                       generate-qbr · partner-briefing · portfolio-pulse · pending-approvals-triage
│                                      (generate-qbr + portfolio-pulse carry a synced partner-health-model.md in references/)
├── partners/                         Plugin: EULER for Partners
│   ├── .claude-plugin/plugin.json
│   ├── .mcp.json                     References the remote EULER MCP server
│   └── skills/                       my-performance · my-onboarding · my-referrals · my-deals · submit-a-referral
│                                      (my-performance carries a synced partner-health-model.md in references/)
├── docs/
│   ├── partner-health-model.md       CANONICAL shared partner-health model
│   ├── plans/                        Implementation plans (superpowers)
│   └── specs/                        Design specs (superpowers)
├── scripts/
│   └── check-core-sync.mjs           Guards the model copies against drift
├── template/                         Starter SKILL.md for new skills (not loaded — outside any plugin)
├── showcase/                         Self-contained HTML showcase
├── site/                             Docs landing page (published via GitHub Pages)
├── CONTRIBUTING.md                   How to add or modify a skill
└── README.md
```

Each skill folder contains `SKILL.md` plus `assets/` (styles.css + template.html),
`references/` (MCP field paths, account-gate notes), and `examples/` (sanitized
worked outputs).

## Adding a new skill

Copy [`template/SKILL.md`](./template/SKILL.md) into a new
`<plugin>/skills/<your-skill-name>/SKILL.md`, where `<plugin>` is `partner-managers`
(customer-admin) or `partners` (self-service). Every new skill must include:

- YAML frontmatter with `name` (matching folder name) and `description`
  (**never use angle brackets in the `description` — they are parsed as HTML and
  the skill silently fails to load**)
- Sections: When to use · Inputs · Orchestration sequence · Output format
  · Anti-hallucination rules · Example user flow · Why this skill exists
- A worked example committed under `examples/`
- Validation against the live MCP before merging

Full guide: [`CONTRIBUTING.md`](./CONTRIBUTING.md).

Reference implementation:
[`partner-managers/skills/generate-qbr/`](./partner-managers/skills/generate-qbr/SKILL.md).

## Versioning

Semantic versioning. The marketplace and both plugins share one version line and
bump together:

- **Patch** (0.18.x) — skill text refinements, anti-hallucination tightening,
  output format tweaks
- **Minor** (0.x.0) — new skills added, new tools referenced from MCP
- **Major** (x.0.0) — breaking changes to existing skill output formats or trigger
  phrases (rare; we mostly add, rarely remove)

## License

MIT — see [LICENSE](./LICENSE).

## Companion repo

These plugins pair with the [EULER MCP server](https://github.com/Euler-Software-Inc/euler-mcp)
that exposes the underlying tools.
