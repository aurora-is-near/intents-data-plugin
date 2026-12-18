# Worked examples

Each example shows a real-looking growth-team question, the tool calls that answer it and what
the answer should say. Dates assume "now" is **2026-12-02 14:00 UTC**. Substitute the real
current time. Org ids and referrals below are placeholders: always take them from
`integrations`.

Every answer states the UTC window, the scope (orgs, products, statuses), the definitions used
and the data freshness from the result.

---

## 1. Small swaps on Tron across two integrations

> What was the volume of <$5 transactions on Tron across Coca and Solflare in the last 10 hours?

1. `integrations { search: "Coca" }` → Coca's org id (e.g. `12`).
   `integrations { search: "Solflare" }` → Solflare's org id (e.g. `31`).
2. "On Tron" is ambiguous. Take the origin side (the user paid on Tron) as the main reading:
   ```json
   swaps {
     "from": "2026-12-02T04:00:00Z", "to": "2026-12-02T14:00:00Z",
     "orgIds": [12, 31],
     "originChains": ["tron"],
     "maxAmountUsd": 5,
     "groupBy": ["org"]
   }
   ```
3. Optionally repeat with `destinationChains: ["tron"]` and offer that figure too.

Answer: total `volumeUsd` and `count` (from totals), split per integration from the groups, the
window "04:00 → 14:00 UTC on 2 Dec 2026", "SUCCESS swaps only, under $5 by input USD value,
originating on Tron", and the freshness. If either integration has no rows, say that rather than
leaving it out.

---

## 2. Weekly report for one integration

> Give me last week's report for MyTonWallet.

1. `integrations { search: "MyTonWallet" }`. If nothing is found, try `MTW`. → org id `44`.
2. Headline numbers by day, for last week and the week before:
   ```json
   summary { "from": "2026-11-23", "to": "2026-11-29", "orgId": 44 }
   summary { "from": "2026-11-16", "to": "2026-11-22", "orgId": 44 }
   ```
3. Breakdowns for last week (Mon 23 Nov 00:00 → Mon 30 Nov 00:00 UTC):
   ```json
   swaps { "from": "2026-11-23T00:00:00Z", "to": "2026-11-30T00:00:00Z", "orgIds": [44],
           "groupBy": ["product"] }
   swaps { ..., "groupBy": ["route"], "limit": 10 }
   swaps { ..., "groupBy": ["originChain"] }
   ```

Answer: volume, swaps, Aurora fee, integrator fee and wallets, with the week-over-week change; a
daily volume bar chart; the product split (api / pda / ic); the top 5 routes; and the chain mix.
Check that the summary dates are both inclusive and match the `swaps` window. State the freshness.

---

## 3. Weekly report for every integration

> Weekly volume per integration for November, as a chart.

1. November is 30 days, so one `swaps` call fits under the 31-day cap. The server buckets weeks
   (each labelled with the Monday it starts on):
   ```json
   swaps { "from": "2026-11-01T00:00:00Z", "to": "2026-12-01T00:00:00Z",
           "groupBy": ["org", "week"] }
   ```
2. Say that the first and last weeks are partial: November starts on a Sunday, so its first
   "week" (labelled 2026-10-26) holds one day, and the last runs Mon 30 Nov only.

Answer: a table of integrations by week, sorted by total November volume, plus a stacked bar or
small-multiples chart of the top 8. Put the rest in "Other". Say that the scope is "all
integrations you can see".

---

## 4. Top routes

> What were the top 10 routes by volume in the last 30 days?

```json
swaps { "from": "2026-11-02T14:00:00Z", "to": "2026-12-02T14:00:00Z",
        "groupBy": ["route"], "limit": 1000 }
```

Sort by `volumeUsd` and take the top 10. Show each route as `USDT (tron) → USDC (sol)`, with
count, volume, share of total volume, and Aurora fee. Say "ranked by volume". If the user
names an integration, resolve it first and add `orgIds`.

---

## 5. Chain mix over time

> How has Solana's share of origin volume moved week by week since September?

September 1 → December 1 is more than 31 days. Split it into calendar months:

```json
swaps { "from": "2026-09-01T00:00:00Z", "to": "2026-10-01T00:00:00Z", "groupBy": ["week", "originChain"] }
swaps { "from": "2026-10-01T00:00:00Z", "to": "2026-11-01T00:00:00Z", ... }
swaps { "from": "2026-11-01T00:00:00Z", "to": "2026-12-01T00:00:00Z", ... }
```

Combine the chunks. A week that straddles two chunks appears in both under the same Monday label:
add those together. Then compute `sol` volume ÷ total volume per week. Answer with a line chart of
the share and a short note on the biggest moves. If a result says `truncated`, raise `limit`.

---

## 6. New vs returning recipients

> How many of Coca's recipients last week were new, and how many had swapped before?

1. `integrations { search: "Coca" }` → org id `12`.
2. Last week's wallets, with their volume:
   ```json
   swaps { "from": "2026-11-23T00:00:00Z", "to": "2026-11-30T00:00:00Z", "orgIds": [12],
           "groupBy": ["recipient"] }
   ```
3. Earlier wallets: the same `groupBy: ["recipient"]` call for 31-day chunks before that, going
   back as far as the user wants (e.g. 90 days). Collect the distinct `recipient` values.
4. New = last week's recipients not seen in the lookback. Returning = the rest. Sum their
   `volumeUsd` from step 2 for each side.

Answer: new and returning counts and their volume. State the lookback ("new = not seen in the 90
days before"); it isn't all-time unless you went back to the start of the data. Warn up front if
the lookback means paging through many rows.

---

## 7. Refund and failure rates

> What's the refund rate per integration this month, and is anyone unusually high?

```json
swaps { "from": "2026-12-01T00:00:00Z", "to": "2026-12-02T14:00:00Z",
        "statuses": ["SUCCESS", "REFUNDED", "FAILED"],
        "groupBy": ["org", "status"] }
```

Per org: refund rate = REFUNDED ÷ (SUCCESS + REFUNDED + FAILED) by count, and the same for FAILED.
Flag orgs well above the overall rate, but only ones with enough swaps to matter (say
which threshold you used). Optionally drill into a flagged org with
`groupBy: ["route"]` or `["originChain"]` to see where refunds concentrate. Volume in this answer
still means SUCCESS volume only.

---

## 8. CRM extract of top wallets

> Export the top 100 wallets by volume in Q4 so far for the CRM.

1. Q4 so far (1 Oct → now) is more than 31 days. Use chunks: October, November, then 1 Dec → now.
2. For each chunk:
   ```json
   swaps { "from": "...", "to": "...", "groupBy": ["recipient"], "limit": 5000 }
   ```
   Fetch every wallet, not a top 100 per chunk: a wallet just outside one chunk's top 100 can make
   the overall top 100. Check `truncated` is false.
   Each group has `recipient`, `count`, `volumeUsd`, `auroraFeeUsd` and `integratorFeeUsd`.
   For the integrations each wallet used, also run `groupBy: ["recipient", "org"]`.
3. Add the chunks together per recipient (counts, volume and fees add up). Sort by volume and keep
   the top 100. For first and last swap time, call `swaps { "recipient": "<wallet>", "limit": 1 }`
   for the wallets you kept: rows come back newest first.
4. Write `top-wallets-2026-10-01_2026-12-02.csv`.

Answer: the file path, the row count, the column definitions, and the caveat that a "wallet" here
is the destination address. One person may use several, and an address is not a person. Wallet
addresses are customer data, so mention that the file should be handled accordingly.

---

## 9. Amount distribution

> What does the swap-size distribution look like for xPortal this month?

Resolve `xPortal` → org id. Then make one `swaps` call per band, with the same window and org:

| Band | Filters |
|---|---|
| < $10 | `maxAmountUsd: 10` |
| $10–100 | `minAmountUsd: 10, maxAmountUsd: 100` |
| $100–1k | `minAmountUsd: 100, maxAmountUsd: 1000` |
| $1k–10k | `minAmountUsd: 1000, maxAmountUsd: 10000` |
| ≥ $10k | `minAmountUsd: 10000` |

Use the totals of each call (no `groupBy` needed, or `groupBy: ["org"]` for one row). Check
that the counts add up to the unbanded total. If they don't, a boundary is inclusive on both
sides, so say so. Answer with a bar chart of count and volume per band.

---

## 10. Product split

> How much of last month's volume came through persistent deposit addresses vs the API vs
> Intents Connect?

```json
summary { "from": "2026-11-01", "to": "2026-11-30" }
```

Then split by product, either by calling `summary` with `product: "api"`, `"pda"` and `"ic"`, or
with one call:

```json
swaps { "from": "2026-11-01T00:00:00Z", "to": "2026-12-01T00:00:00Z", "groupBy": ["product"] }
```

Answer: volume, swaps and Aurora fee per product, with shares. Add a per-org breakdown
(`groupBy: ["org", "product"]`) if the user wants to know who uses PDAs.

---

## 11. Hourly pattern

> When during the day do Near Mobile users swap?

Resolve `Near Mobile` (or `Peersyst`) → org id.

Use whole weeks (here four, Mon 2 Nov → Mon 30 Nov), so every hour of the day is counted equally:

```json
swaps { "from": "2026-11-02T00:00:00Z", "to": "2026-11-30T00:00:00Z",
        "orgIds": [<id>], "groupBy": ["hourOfDay"] }
```

Groups come back in hour order, 0–23 UTC. Answer with a bar chart by UTC hour, and mention the
user's local-time equivalent if known. For "which day of the week", use `groupBy: ["weekday"]`.

---

## 12. Support ticket lookup

> A user says their swap never arrived. Deposit address `TQx…9f`. What happened?

```json
lookup { "query": "TQx…9f" }
```

Report: whether a swap was found and what it matched on, the status, integration and product,
the route and amounts (in and out, USD), the createdAt time (UTC), the tx hashes, and the
refund address. For `REFUNDED`, say that funds went back to `refundTo`. For `PROCESSING` or
`INCOMPLETE_DEPOSIT`, say that it is still in flight or underfunded. If nothing is found, say
so and ask for another identifier (an origin tx hash or the recipient address).

---

## 13. Incidents behind a refund spike (staff only)

> Refunds on Tron jumped yesterday afternoon. Was there an incident?

1. Incidents pending at any point yesterday:
   ```json
   incidents { "from": "2026-12-01T00:00:00Z", "to": "2026-12-02T00:00:00Z", "perPage": 200 }
   ```
   Follow `nextPage` until it is null. Keep the ones whose scope covers Tron: `chain_all`;
   `chain` with `scopeValue` `tron` or `*`; or a `token` whose asset id `tokens` places on Tron
   (note its symbol for step 2). If one was reopened (`openedAt` later than `firstSeenAt`),
   it may not have been active yesterday at all: say so.
2. For each one, the swaps over its hours, by status. A `withdraw` pause hits swaps going to
   Tron, so filter on the destination side; for `deposit`, the origin side; for `*`, check both.
   For a token incident, add its symbol (`destinationSymbols` here):
   ```json
   swaps { "from": "2026-12-01T12:00:00Z", "to": "2026-12-01T18:00:00Z",
           "destinationChains": ["tron"],
           "statuses": ["SUCCESS", "REFUNDED", "FAILED"],
           "groupBy": ["hour", "status"] }
   ```
3. The same call a week earlier (24 Nov, same hours) as a baseline.

Answer: each matching incident with its scope, direction, start and end (UTC, saying whether
these are 1Click's times or our sync's), and `publicDescription`; `lastSyncAt` as the incident
data's freshness; then the refund rate during the
incident against the baseline. Call it a match in time, not proof of cause. If no incident
covers Tron, say so, and note that incidents shorter than 15 minutes may not have been recorded.
If the tool says a staff role is required, say that incident history is for Aurora staff.

---

## Bonus: headline numbers

> What was total volume and Aurora revenue yesterday?

```json
summary { "from": "2026-12-01", "to": "2026-12-01" }
```

Answer: volume (SUCCESS, amountInUsd), swaps, Aurora fee, and integrator fee shown separately,
for 1 Dec 2026 UTC across all integrations you can see, plus freshness. If the result shows the
ingest hasn't caught up to the end of that day, say the day may be incomplete.
