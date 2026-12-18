---
name: intents-data
description: Answer questions about swaps made through Aurora's NEAR Intents integrations using the Aurora Intents Data MCP tools (whoami, integrations, summary, swaps, lookup, tokens, incidents). Use for swap volume, swap counts, Aurora and integrator fees, wallets/recipients, chains, tokens, routes, amount bands, refund and failure rates, weekly or monthly reports per integration, charts, CRM or CSV extracts of wallets or swaps, and for finding the swap behind a deposit address, tx hash, intent hash, quote id or wallet from a support ticket. Also, for staff, the history of 1Click incidents (chains, tokens or addresses paused for deposits or withdrawals), and whether an incident explains a drop in volume or a refund spike. Covers named integrations such as Coca, Solflare, MyTonWallet/MTW, Wowmax, Payprotocol, xPortal, Widget Studio, Nectarfi, zkSNARKS and Near Mobile/Peersyst, and the api / pda / ic products.
---

<!-- Never put a dollar sign directly before a number in this file: Claude Code replaces it with a word of the user's question. -->

# Aurora Intents Data

Read-only data about swaps made through Aurora's NEAR Intents (1Click) integrations, served by
the **Aurora Intents Data** MCP server. Every call runs as the signed-in user, with that user's
portal permissions:

- Aurora staff (role `support` or `admin`) see every organisation, confidential swaps included.
- Anyone else sees only the organisations they are a member of.

If a result is empty or an integration is missing, the cause may be access rather than activity.
Only then call `whoami`, and say which case applies. Don't call it otherwise: it doesn't change
the numbers.

## Tools: which one to use

| Need | Tool |
|---|---|
| Who am I, staff or not, which orgs I can see | `whoami` |
| Turn a name ("Coca", "MTW") into org ids and referrals | `integrations { search }` |
| Headline numbers: volume, swaps, fees, wallets by day/org/product | `summary` |
| Anything sliced by chain, token, route, hour, status, amount, recipient | `swaps` with `groupBy` |
| Raw swap rows, a CSV extract, per-wallet rankings | `swaps` without `groupBy` (paginate) |
| One swap from a support ticket identifier | `lookup { query }` |
| Asset metadata, chain names, decimals, current price | `tokens` |
| 1Click incidents: what was paused, and when (staff only) | `incidents` |

Rules of thumb:

1. **Resolve names first.** For any named integration, call `integrations { search: "<name>" }`
   before querying. Filter with the `orgIds` it returns (this covers every key and product of the
   org). Use `referrals` only when the user means a single key. Pass the referral as `integrations`
   returns it; it covers every product of that key (api, pda, ic). If several orgs match, or none, say so and ask. Do not guess.
2. **Prefer `summary`** for "how much / how many" by day, org or product. It reads pre-aggregated
   daily totals, so it's fast and cheap, but it works in whole UTC days and cannot filter by chain,
   token, amount or hour.
3. **Use `swaps` with `groupBy`** for every other slice. Let the server aggregate: never pull rows
   to add them up yourself when a `groupBy` gives the answer.
4. **Use raw rows** (no `groupBy`) only for extracts, per-wallet work, or when the user wants to
   see individual swaps. Use `format: "csv"` for extracts, `limit` up to 1000, and follow
   `nextCursor` until it is absent. Tell the user how many rows came back.
5. **Use `lookup`** for any quote id, deposit address, tx hash, intent hash or wallet pasted from a
   ticket. Don't guess a referral or a time window to find a swap.

## Time windows

- All times are **UTC**. Convert relative phrases ("last 10 hours", "this week", "yesterday")
  to explicit UTC bounds before calling, and state those bounds in the answer. Take "now" from
  `freshness.now` in any earlier result (`integrations` is a cheap first call), not from a shell
  or your own sense of the date. For example:
  "2026-11-24 00:00 → 2026-12-01 00:00 UTC". Weeks run Monday to Monday unless the user says
  otherwise.
- `swaps.from` / `swaps.to` are ISO datetimes, and `to` is **exclusive**. A window can be at most
  **31 days**. For longer ranges, split them into consecutive chunks of 31 days or less
  (calendar months work well), run the same query per chunk, and combine the results:
  - Counts, volume and fees add up across chunks.
  - **`uniqueRecipients` does not.** The same wallet can appear in several chunks, and in several
    days or groups. Report distinct-wallet figures per chunk, or compute an exact distinct count
    from raw rows.
- `summary.from` / `summary.to` are `YYYY-MM-DD` UTC dates, **both inclusive**. Echo the window
  the result reports. Today's day is partial.

## Freshness

Every tool result carries `freshness: { now, lastIngestAt, ageSeconds }`: `now` is the server's
clock, and `lastIngestAt` is when the swaps index last
read 1Click's feed. Quote it in every answer (UTC, plus how long ago, e.g. "data as of 14:02 UTC,
3 min ago"). If `lastIngestAt` is null, say the freshness is unknown. Never present partial-day
numbers as a full day.

## Definitions (be explicit in answers)

- **Volume** = sum of `amountInUsd` over **SUCCESS** swaps, i.e. the USD value of what the user
  sent in, priced at swap time. `swaps` defaults to `statuses: ["SUCCESS"]`. Never include
  refunded, failed or in-flight swaps in volume. If you pass other statuses (for refund rates,
  for example), group by `status` so the SUCCESS volume stays separate.
- **Swap count** = number of SUCCESS swaps unless the user asks about other statuses.
- **Statuses**: `SUCCESS`, `REFUNDED`, `FAILED` are final. `PROCESSING` and `INCOMPLETE_DEPOSIT`
  are in flight. The data only contains quotes that received a deposit, so "quotes requested
  but never funded" are not here.
- **Fees** are app fees on the swap, in basis points of the input amount, valued in USD
  (`amountInUsd × bps / 10 000`):
  - **Aurora fee** (`auroraFeeUsd`): the part paid to Aurora's fee collection addresses. This is
    Aurora's revenue.
  - **Integrator fee** (`integratorFeeUsd`): every other app fee, i.e. what the integrator
    charged its users for itself.
  - Neither includes the 1Click / NEAR Intents protocol fee or network gas. Always say which fee
    you are reporting. "Fees" alone is ambiguous, so give both, or ask.
- **Recipients / wallets**: `uniqueRecipients` counts distinct destination addresses. `summary`'s
  wallet figure comes from a separate daily rollup and may not be defined the same way. Don't
  mix the two in one comparison; say which one you used.
- **Confidentiality**: `confidential` swaps settle on the Confidential Intents rails. `public`
  ones don't. Both are included by default for users who may see them. Filter or group by
  `confidentiality` only when asked, or when it explains a difference.

## Incidents (staff only)

`incidents` lists 1Click (Shield) incidents: times when 1Click paused deposits, withdrawals or
both for a chain, a token or an address. Swaps through a paused route are refused or refunded.

- **Staff only.** Anyone without a staff role gets an error saying a staff role is required.
  Only then say that incident history is for Aurora staff; don't retry or try another tool to
  get it. If there is no `incidents` tool at all, the server hasn't been updated yet: say the
  feature isn't available yet, not that the user lacks access.
- **Coverage.** A sync records the feed every 15 minutes, starting from when that sync was
  set up. Incidents resolved before then aren't there, so "all time" means "since recording
  began": say so. An incident shorter than 15 minutes may be missing or look longer than it was.
- **Fields.** `scopeType` is what was paused: `chain`, `chain_all`, `token` or `address`.
  `scopeValue` is which chain, asset id or address; `*` means all of them. `direction` is
  `deposit`, `withdraw`, or `*` (or null) for both. `publicDescription` is what users were
  shown; `description` and `resolveDescription` are internal notes, and `resolvedBy` names who
  resolved it. Quote the internal fields to staff only when they ask about the incident itself.
- **Status and times.** `status` is `pending` while 1Click still lists the incident and
  `resolved` from the first sync that no longer does. `firstSeenAt` is when we first recorded
  it, `openedAt` when its current spell began (later than `firstSeenAt` if it was resolved and
  reopened), `resolvedAt` when we saw it end. `upstreamCreatedAt` / `upstreamResolvedAt` are
  1Click's own times; prefer them when set, and say which you used.
- **Windows.** `from` / `to` (ISO datetimes, `to` exclusive) return every incident that was
  pending at some point in the window, not only those opened in it. There is no 31-day cap.
  Only the latest spell's end is kept, so an incident that was resolved and later reopened
  (`openedAt` later than `firstSeenAt`) also matches windows in the gap between its spells.
  Before tying such an incident to something in the window, say it may not have been active
  then.
- **Paging.** Every call is paged, newest first, 50 per page by default, with or without a
  window. Pass `perPage: 200` and follow `nextPage` until it is null, and check you have
  `total` incidents before saying none matched.
- **Incidents and swaps.** To check whether an incident explains a dip or a refund spike, take
  its scope and times, then run `swaps` over the same window, grouped by `hour` and `status`.
  Filter by the incident's scope:
  - `chain`: `originChains` for a `deposit` pause, `destinationChains` for `withdraw`, and each
    side in turn for `*`. `chain_all` or a `*` value: no chain filter.
  - `token`: `scopeValue` is an asset id, which `swaps` can't filter on. Look it up with
    `tokens` to get its symbol and chain, then filter by symbol and chain on the matching side.
  - `address`: pass it as `recipient` (which also matches refund addresses).

  Compare with the same hours a week earlier. Say it's a match in time, not proof of cause.
- **Freshness.** `freshness` on an `incidents` result is about swaps, not incidents. Quote
  `lastSyncAt` instead: the last time the incident sync ran. It is null while nothing is
  pending, and then the sync time is unknown. If it's well over 15 minutes old, say the
  incident list may be stale.

## Products (referral suffixes)

Each integration key has one referral (e.g. `aurora-abc123xyz0`). The product a swap came
through is stamped on-chain as a suffix:

| Product | Referral | Meaning |
|---|---|---|
| `api` | bare referral | Swaps through the Aurora API / widget, quoted per swap |
| `pda` | `<referral>-pda` | Persistent deposit addresses: a reusable deposit address instead of one per quote |
| `ic` | `<referral>-ic` | Intents Connect, a client product built on the API |

An integration's total is the sum of all three. Filter with `product` / `products` rather than
by matching suffix strings: the server already classifies older PDA swaps that carry the bare
referral. Group by `product` when the user asks "how much came through PDAs / Intents Connect".

`aurora-fee-conversion` is Aurora converting collected fees. It is not integrator traffic.
`swaps` leaves it out by default, so don't run extra queries to exclude it. Pass
`includeFeeConversion: true` (or name it in `referrals`) only when asked about it. `summary` still
counts it, so if totals from the two tools differ slightly, that may be why.

## Integration names

The org and key names in `integrations` are the source of truth. Common aliases the growth team
uses (try each alias as the `search` term if the first one finds nothing):

| Say | Search for |
|---|---|
| Coca | `Coca` (one org, several keys) |
| Solflare | `Solflare` |
| MyTonWallet, MTW, MyWallet | `MyTonWallet`, then `MTW` |
| Wowmax | `Wowmax` |
| Payprotocol, Pay Protocol | `Payprotocol`, then `Pay` |
| xPortal | `xPortal` |
| Widget Studio | `Widget Studio` |
| Nectarfi | `Nectar` |
| zkSNARKS | `zkSNARK` |
| Near Mobile, Near Mobile Wallet, Peersyst | `Near Mobile`, then `Peersyst` |

"Total" or "all integrations" means everything in the user's scope (all orgs for staff). State
that scope in the answer.

## Chains and tokens

Chain and symbol filters use the 1Click identifiers (for example `tron`, `sol`, `eth`, `ton`,
`near`). If you're not sure of a spelling, call `tokens { chain }` / `tokens { symbol }`, or run a
quick `groupBy: ["originChain"]` and read the values back. Symbols are not unique across chains
(USDT on Tron ≠ USDT on Ethereum), so pair a symbol with a chain when it matters.

"On Tron" is ambiguous: it could mean origin, destination or either side. Pick the reading that
fits the question, say which one you used, and offer the other. For "either", run origin and
destination separately and subtract the swaps where both sides are on that chain (filter both
`originChains` and `destinationChains`) so nothing is counted twice.

## Patterns

- **Amount bands**: use `minAmountUsd` / `maxAmountUsd`, one call per band, with adjacent,
  non-overlapping bounds. Bands are based on `amountInUsd`. `minAmountUsd` is inclusive and
  `maxAmountUsd` exclusive, so "under 5 USD" is `maxAmountUsd: 5` and the bands `[0,5)`, `[5,50)`, `[50,∞)`
  meet without gaps or overlaps.
- **Top N** (routes, tokens, chains, integrations, wallets): `groupBy` the dimension with
  `orderBy: "volumeUsd"` (or `"count"`) and `limit: N`. The server sorts and cuts the list; say
  which metric you ranked by. `groupCount` is how many groups exist, and `truncated` is true when
  the list was cut. `route` = origin asset → destination asset.
- **Time series**: `summary` per day for whole-day volume, swaps and fees. With filters, use
  `swaps` with `groupBy` `["month"]`, `["week"]` (Monday start), `["day"]` or `["hour"]`. Let the
  server bucket; don't sum days into weeks yourself.
- **Patterns in time** ("busiest hour", "which weekday"): `groupBy: ["hourOfDay"]` (0–23 UTC) or
  `["weekday"]` ("1 Mon" … "7 Sun"), over a whole number of weeks so every hour or day is counted
  equally.
- **Rates** (refund rate, failure rate): set `statuses: ["SUCCESS","REFUNDED","FAILED"]` and
  `groupBy: ["status"]`. Rate = REFUNDED ÷ (SUCCESS + REFUNDED + FAILED), by count, and by
  volume only if asked. Leave in-flight statuses out of the denominator.
- **Per-wallet work** (top wallets, CRM extracts): `groupBy: ["recipient"]` gives count, volume
  and fees per wallet (lowercased). Combine it with other keys, e.g. `["recipient", "org"]`. For a
  top-N, pass `orderBy` and `limit` rather than fetching every wallet. For a full wallet list,
  raise `limit` (max 5000) and check `truncated`.
  "New vs returning" needs each wallet's first swap ever: compare the window's recipients with the
  same grouping over the earlier chunks, and say how far back you looked.
- **Comparisons** (week over week, month over month): run the same query for both windows with
  identical filters, and report the absolute and percentage change.

## Output

- Lead with the answer (the number), then the window (UTC), scope (integrations, products,
  statuses), definitions used, and freshness. Round USD to whole dollars above 1,000 USD and to
  cents below.
- **Tables** for breakdowns. Include a total row when it's meaningful (not for distinct counts).
- **Charts**: build them only from tool results, never from estimated numbers. Use a line or bar
  chart for daily/weekly series and a horizontal bar chart for top-N. Label the axes with units
  and the UTC window. Use your own chart or artifact feature if you have one; otherwise write a
  small script (e.g. Python + matplotlib) in your code or analysis tool that saves a PNG.
- **CSV files**: for extracts, write the CSV the tool returned (or the combined rows from all pages
  and chunks) to a file with a header row and a name like
  `coca-swaps-2026-11-01_2026-12-01.csv`. Say how many rows it has and which filters produced it.
- Treat wallet addresses as customer data. Include them only when the user asked for them
  (lookups, CRM extracts).
- If a tool errors (a window over 31 days, no access, a timeout), say so plainly and adjust the
  query. Don't fill the gap with estimates.

## Worked examples

See [references/examples.md](references/examples.md) for 13 growth-team questions mapped to
tool calls. Includes the under-5-USD-on-Tron question, weekly reports, top routes, new vs returning
recipients, refund rates, a CRM extract of top wallets and incidents behind a refund spike.

## Glossary

- **Integration / org**: a portal organisation (a partner such as Coca). It owns one or more keys.
- **Key / referral**: an API key and its referral id (`aurora-…`), stamped on every swap it makes.
- **Product**: `api`, `pda` or `ic`, read from the referral suffix (see above).
- **PDA**: persistent deposit address, reused across swaps instead of minted per quote.
- **Intents Connect (IC)**: an Aurora client product that swaps through a key with the `-ic` suffix.
- **1Click**: the NEAR Intents swap API every swap goes through. The quote id is 1Click's.
- **Deposit address**: where the user sent funds for the swap. It identifies the swap.
- **Recipient**: the destination address that received the output.
- **Refund address (`refundTo`)**: where funds go back if the swap is refunded, usually the user's
  origin wallet.
- **Route**: origin asset → destination asset (chain + symbol on each side).
- **Volume**: USD value in, summed over SUCCESS swaps.
- **Aurora fee / integrator fee**: app fees split by who receives them (see Definitions).
- **Confidential swap**: settled on the Confidential Intents rails.
- **Incident**: a pause 1Click put on deposits and/or withdrawals for a chain, token or address.
- **Staff**: Aurora employees with a portal staff role (`support` = read everything, change
  nothing; `admin`).
