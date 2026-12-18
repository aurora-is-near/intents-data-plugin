# Aurora Intents Data

Ask your AI assistant about swaps made through Aurora's NEAR Intents integrations, in plain
English: volume, fees, routes, wallets, refund rates, weekly reports, charts and CSV extracts.
It works in Claude Code, claude.ai and ChatGPT.

This repo holds two things:

- **The connector config.** It points the assistant at the Aurora Intents Data MCP server,
  `https://intents-api.aurora.dev/mcp`. The server uses Streamable HTTP and OAuth, and you sign in
  with your Aurora portal account.
- **The `intents-data` skill.** It teaches the assistant the data: what volume and fees mean, the
  api / pda / ic products, integration names, and how to answer common growth questions.

All access is read-only.

The Aurora portal's **AI assistants** page walks you through the same setup, with an
**Add to Claude** button that fills in the connector for you:
[portal.intents.aurora.dev/assistants](https://portal.intents.aurora.dev/assistants).

## Install in Claude Code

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

## Install in claude.ai

1. **Add the connector.** Go to Settings → Connectors → **Add custom connector**.
   - Name: `Aurora Intents Data`
   - URL: `https://intents-api.aurora.dev/mcp`

   Click **Connect** and sign in through the Aurora portal. On Team and Enterprise plans, an org
   owner can add the connector once for everyone. Each person still signs in as themselves.
   You can skip the typing: [this link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Aurora%20Intents%20Data&connectorUrl=https%3A%2F%2Fintents-api.aurora.dev%2Fmcp)
   opens the same dialog with both filled in.
2. **Add the skill.** Download [`intents-data.zip`](https://github.com/aurora-is-near/intents-data-plugin/releases/download/skill/intents-data.zip) and upload it under
   Settings → Capabilities → Skills. An org admin can upload it once for the whole organisation.
   The zip is rebuilt from `skills/intents-data` on every change.

## Install in ChatGPT

ChatGPT connects to the same MCP server. It works on personal Plus and Pro accounts, and on
Business, Enterprise and Edu workspaces. Use ChatGPT on the web (chatgpt.com) for setup.

1. **Add the server.** Open **Plugins** (some accounts call it **Apps**), click **+**, and
   choose **Create custom MCP server** (on older menus, **Create MCP App**).
   - Name: `Aurora Intents Data`
   - URL: `https://intents-api.aurora.dev/mcp`
   - Authentication: **OAuth**. Leave the client ID and secret empty: ChatGPT registers itself.

   If you don't see the option, turn on **Developer mode** at
   [chatgpt.com/settings/security](https://chatgpt.com/settings/security), then go back to
   Plugins.
2. **Sign in.** ChatGPT opens the Aurora portal, which asks you to connect ChatGPT to Aurora
   Intents. Sign in and click **Allow**.
3. **Use it.** In a new chat, pick **Aurora Intents Data** from the **+** menu, then ask a
   question, for example "Using Aurora Intents Data, what was swap volume yesterday by
   integration?"

On a Business, Enterprise or Edu workspace, an admin or owner adds the server once and
publishes it to the workspace. They may need to turn on developer mode in the workspace settings
first. Each person still signs in as themselves.

**The skill.** ChatGPT Skills are available on Business, Enterprise, Healthcare and Edu, not on
personal accounts. Where you have them, download [`intents-data.zip`](https://github.com/aurora-is-near/intents-data-plugin/releases/download/skill/intents-data.zip) and upload
it under **Plugins → Skills → Upload from your computer**. Without the skill, ChatGPT still
follows the server's own rules (successful swaps only, UTC windows, freshness), but knows less
about integration names and how to build reports.

## What you can ask

- "What was the volume of <$5 transactions on Tron in the last 10 hours?"
- "Give me last week's report with a daily chart."
- "Weekly volume per API key for November as a chart."
- "Top 10 routes by volume over the last 30 days."
- "How much came through persistent deposit addresses, the API, and Intents Connect last month?"
- "Refund rate per integration this month. Is anyone unusually high?"
- "How many recipients were new last week?"
- "Export the top 100 wallets by volume in Q4 as a CSV for the CRM."
- "What happened to the swap involving deposit address `…`?"
- "Were there any 1Click incidents on Tron last week?" (staff only)
- "Show my revenue from yesterday, split by API key."

Every answer states the time window (in UTC), the scope and the data freshness.
Volume counts successful swaps only. Aurora's fee and the integrator's fee are reported
separately. More worked examples are in
[`skills/intents-data/references/examples.md`](skills/intents-data/references/examples.md).

## Access

You see exactly what the Aurora portal lets you see. Nothing more:

- **Aurora staff** (portal staff role `support` or `admin`) see every organisation and key,
  confidential swaps included, and the history of 1Click incidents. Connected through Claude
  or ChatGPT, an `admin` gets the same read-only access as `support`.
- **Organisation members** see only their own organisations' keys and swaps.
- **Key names**: staff, and anyone signed in with an `@aurora.dev` email, see Aurora's
  internal name for each key (for example "Solflare - PRODUCTION"). Everyone else sees the
  names their organisation gave its keys.
- **Sign-in** goes through the Aurora portal with Privy, the same login as the portal. If you
  don't have a portal account, ask an Aurora admin for one.
- **Changes apply immediately.** If you're removed from an org, or lose a staff role, it takes
  effect on your next question.
- **Revoking access**: in the Aurora portal, open **Connected apps** and revoke Claude or
  ChatGPT. You can also remove the connector in Claude, or the app in ChatGPT.

## Repo layout

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   lets this repo be added as a Claude Code marketplace
.mcp.json                         the Aurora Intents Data MCP server (HTTP)
skills/intents-data/SKILL.md      the skill
skills/intents-data/references/   worked examples
```
