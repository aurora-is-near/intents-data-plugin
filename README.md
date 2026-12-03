# Aurora Intents Data for Claude

Ask Claude about swaps made through Aurora's NEAR Intents integrations, in plain English:
volume, fees, routes, wallets, refund rates, weekly reports, charts and CSV extracts.

This repo holds two things:

- **The connector config.** It points Claude at the Aurora Intents Data MCP server,
  `https://intents-api.aurora.dev/mcp`. The server uses Streamable HTTP and OAuth, and you sign in
  with your Aurora portal account.
- **The `intents-data` skill.** It teaches Claude the data: what volume and fees mean, the
  api / pda / ic products, integration names, and how to answer common growth questions.

All access is read-only.

## Install in Claude Code

You need GitHub access to `aurora-is-near/intents-data-plugin`, as the repo is private.

1. Add the marketplace and install the plugin:

   ```
   /plugin marketplace add aurora-is-near/intents-data-plugin
   /plugin install intents-data@aurora-intents-data
   ```

2. Load it: run `/reload-plugins` on its own, or restart Claude Code. It should report
   `1 plugin MCP server`.
3. Sign in: run `/mcp` on its own, with nothing after it. The server is listed as

   ```
   ⚠ plugin:intents-data:intents-data   needs sign-in
   ```

   The warning only means you haven't signed in yet. Select that line and press Enter. A
   browser window opens on the Aurora portal: sign in and click **Allow**. `/mcp` then says
   `Signed in and connected to plugin:intents-data:intents-data`.

   You can also skip `/mcp` and just ask a question. Claude replies with the sign-in link.

You only sign in once. Claude Code refreshes the connection on its own after that.

If you have the older `anthropic-skills:intents-data` skill (the local Explorer proxy), turn it
off, so Claude doesn't answer through it instead.

To try a local checkout instead: `/plugin marketplace add ./path/to/intents-data-plugin`.

Staging: to point at staging, change the URL in `.mcp.json` to
`https://staging-intents-api.aurora.dev/mcp`.

## Install in claude.ai (and the Claude desktop app)

1. **Add the connector.** Go to Settings → Connectors → **Add custom connector**.
   - Name: `Aurora Intents Data`
   - URL: `https://intents-api.aurora.dev/mcp`

   Click **Connect** and sign in through the Aurora portal. On Team and Enterprise plans, an org
   owner can add the connector once for everyone. Each person still signs in as themselves.
2. **Add the skill.** Zip the `skills/intents-data` folder, so that `intents-data/` is at the top
   of the zip, and upload it under Settings → Capabilities → Skills. An org admin can upload it
   once for the whole organisation.

## What you can ask

- "What was the volume of <$5 transactions on Tron across Coca and Solflare in the last 10 hours?"
- "Give me last week's report for MyTonWallet, with a daily chart."
- "Weekly volume per integration for November, as a chart."
- "Top 10 routes by volume in the last 30 days."
- "How much came through persistent deposit addresses vs the API vs Intents Connect last month?"
- "Refund rate per integration this month. Is anyone unusually high?"
- "How many of Coca's recipients last week were new?"
- "Export the top 100 wallets by volume in Q4 as a CSV for the CRM."
- "What happened to the swap with deposit address `…`?"
- "Aurora's fee revenue yesterday, by integration."

Claude states the time window (in UTC), the scope and the data freshness with every answer.
Volume counts successful swaps only. Aurora's fee and the integrator's fee are reported
separately. More worked examples are in
[`skills/intents-data/references/examples.md`](skills/intents-data/references/examples.md).

## Access

You see exactly what the Aurora portal lets you see. Nothing more:

- **Aurora staff** (portal staff role `support` or `admin`) see every organisation and key,
  confidential swaps included. Connected through Claude, an `admin` gets the same read-only
  access as `support`.
- **Organisation members** see only their own organisations' keys and swaps.
- **Sign-in** goes through the Aurora portal with Privy, the same login as the portal. If you
  don't have a portal account, ask an Aurora admin for one.
- **Changes apply immediately.** If you're removed from an org, or lose a staff role, it takes
  effect on your next question.
- **Revoking access**: in the Aurora portal, open **Connected apps** and revoke Claude. You can
  also remove the connector in Claude.

## Repo layout

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   lets this repo be added as a Claude Code marketplace
.mcp.json                         the Aurora Intents Data MCP server (HTTP)
skills/intents-data/SKILL.md      the skill
skills/intents-data/references/   worked examples
```
