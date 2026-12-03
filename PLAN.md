# Intents Data plugin + MCP — plan

## Goal

The growth team (and later, integrators) can ask Claude open-ended questions about swap data in
the fee service's `swaps` table and get answers without coming to engineering. Examples: reports,
charts, CRM extracts, or "volume of <$5 swaps on Tron across Coca and Solflare in the last 10h".

Constraints, from the discussion with Chris:

- No direct database access. All access goes through the intents-fee-service API.
- Users sign in as themselves with Privy, so access is managed where it already is (the portal).
- Permissions are the same as the portal's:
  - **Org members** (any org role, down to `support`) see only their own organisation's keys and data.
  - **Aurora staff** (any staff role, `support` and up) see every org and key.
  - The growth team are already staff with the `support` role. In fee-service, `support` reaches
    everything `admin` does, read-only (`src/utils/staffRole.ts`), so it's already the
    "read everything, change nothing" role. **No new role is needed.**
- Self-serve: a structured, filterable query surface instead of a fixed list of reports.

## Architecture

```
Claude (claude.ai connector / Claude Code plugin)
   │  MCP over Streamable HTTP, OAuth 2.1 bearer token
   ▼
intents-fee-service  ── /mcp                   (MCP endpoint, stateless)
                     ── /.well-known/oauth-*   (authorization server metadata)
                     ── /oauth/register|token  (DCR, code → token, refresh)
                     ── existing /api/* routes (permissions enforced as today)
   ▲
   │  /oauth/authorize redirects to the portal
intents-client-portal ── /connect  (Privy login + consent screen → issues the auth code)
```

**Why the MCP server lives inside fee-service and not in a separate service:**

- The tools can call the same permission-checked code paths (`verifyAuth`,
  `requireMembershipInOrg`, `verifyStaff`) directly. We don't have to re-implement access rules or
  trust a second service's tokens.
- It's one deployment, one database and one place to revoke access.
- The portal already has Privy login (`src/providers/PrivyProvider.tsx`), so we don't need a new
  login UI or a new Privy allowed origin.

**This repo** (`intents-data-plugin`) holds the client side:

- A Claude Code plugin with `.mcp.json` pointing at `https://intents-api.aurora.dev/mcp`.
- A `skills/intents-data/SKILL.md` with domain knowledge: what a referral, bucket, product suffix,
  confidentiality and PDA are; how volume and fees are computed; integration names; worked
  example questions.
- The same skill can be uploaded as an org skill for claude.ai users. They add the MCP as a custom
  connector (ideally once, org-wide, by an org admin).

## Auth flow

Model the new tokens on the existing org API tokens (`src/utils/apiTokens.ts`): opaque, stored
hashed, revocable, with `last_used_at` tracking.

1. Claude discovers `/.well-known/oauth-protected-resource` → `/.well-known/oauth-authorization-server`.
2. Client registration: dynamic client registration (`/oauth/register`). Also accept client ID
   metadata documents if the spec version we target requires them. Verify what claude.ai and Claude
   Code currently send before building.
3. `/oauth/authorize` (PKCE S256 required) validates the client, then redirects to
   `portal/connect?request=<signed request id>`.
4. The portal signs the user in with Privy and shows a consent screen ("Claude wants read-only
   access to the swap data you can see"). It then calls
   `POST /api/oauth/approve` with the Privy token. Fee-service records the auth code against the
   user's Privy DID and returns the redirect URL.
5. `/oauth/token` exchanges the code for an access token (`aurmcp_…`, 1h) and a refresh token
   (rotating, sliding expiry; see open questions). Both are stored hashed in a new `mcp_grants` table: DID, client, scopes,
   created, last used, revoked.
6. `verifyAuth` gets a third branch, alongside the Privy JWT and `aur_` org tokens:
   `aurmcp_` tokens resolve to the user's **real Privy DID** and only on `GET`, with no act-as.
   - Every existing permission check then applies unchanged. Staff `support` passes
     `verifyStaff` (overview, directory, finance report, keys, assets, incidents) and reads every
     org. Admin-only routes (report-by-key, admin audit log) stay closed to support.
     `/api/report-admin` has been lowered to any staff role.
   - Losing an org membership or staff role takes effect on the next call.
7. Portal: a "Connected apps" section listing the user's grants, with revoke.

**Scope:** one scope, `swaps:read`. The token never authorises a write, even on routes the user
could otherwise write to.

## MCP tools

All tools are read-only and scoped by the caller's permissions. Results include the data window
and freshness, i.e. the latest ingest cursor time. Chris's existing *Intents Data* connector
(`integrations`, `lookup`, `summary`, `query`, `tokens`) is a good shape to keep, so the growth
team's habits carry over.

| Tool | Purpose | Backed by |
|---|---|---|
| `whoami` | Who am I, staff or not, which orgs and keys are in scope | user + org membership + staff role |
| `integrations` | Orgs ↔ keys ↔ referrals ↔ product, with names | `/api/admin/directory` (staff) or `/api/orgs/:id/keys` (members) |
| `summary` | Totals and time series: volume, count, fees, wallets, by product/confidentiality | `/api/admin/overview`, `/api/orgs/:id/stats`, `/api/stats` |
| `swaps` | **Row-level query** with structured filters, grouping and pagination (below) | new endpoint |
| `lookup` | Find a swap by deposit address, quote id, tx hash, recipient | `swaps` indexes + `/api/transactions` |
| `tokens` | Asset metadata: symbol, chain, decimals | `/api/tokens` |
| `export` | CSV of filtered rows for heavy slicing in code execution | same as `swaps`, streamed |

### The `swaps` endpoint (the one real backend addition)

`/api/transactions/:apiKey` is per key and doesn't expose routes or fees. `/api/report-admin` is a full ZIP
from 2025-11-01, admin-only. Neither answers "<$5 on Tron across Coca and Solflare in the last 10h"
cheaply.

Built as `GET /api/transactions` (plus `/aggregate` and `/lookup`), restricted to the referrals the caller can
see:

- Any staff role (`verifyStaff(req)`, minimum `support`) gets every referral.
- Anyone else gets the referrals of the org keys they're a member of.
- It must **not** require `admin`, because the growth team are `support`.

- **Filters:**
  - time range (required; capped at, say, 90 days per call)
  - referral / org / key / product
  - status, confidentiality (staff see confidential swaps in full, rows included)
  - origin and destination chain, origin and destination asset
  - USD amount range
  - recipient, refund address
- **Aggregate mode:**
  - `group_by` ∈ {day, hour, referral, org, product, chain_in, chain_out, asset_in, asset_out,
    status, size_bucket}
  - `metrics` ∈ {count, volume_usd, fees_usd, unique_recipients}
- **Implementation:** fields come from `swaps.attributes` / `swaps.details` (jsonb). Start with
  jsonb expressions and add generated columns and indexes for chain, asset and amount_usd if
  query plans need them. The existing `(referral, created_at)` indexes cover the common
  time-and-integration cut.
- **Not SQL passthrough.** This gives the flexibility Chris wants: Claude composes filters and
  group-bys, and `export` covers anything left over. It never exposes the database or other tables.

## Status (2026-12-02)

Built, uncommitted, on branches:

- **intents-fee-service** `feat/intents-data-mcp`: OAuth server (`src/routes/oauth.ts`,
  `src/utils/oauth.ts`, migration `0115_oauth`), `aurmcp_` branch in `verifyAuth` with a route
  allowlist, `/api/transactions` + `/aggregate` + `/lookup` (`src/utils/swapQuery.ts`), MCP server
  (`src/routes/mcp.ts`). Lint, typecheck and 1,765 tests pass. An end-to-end check against a local
  database (OAuth → MCP → every tool, scoping, revocation) passes.
- **intents-client-portal** `feat/mcp-connect`: `/connect` consent page and `/connect/apps`
  (Connected apps, linked from the account menu).
- **intents-data-plugin** (this repo): plugin manifest, marketplace, `.mcp.json`, skill and
  examples. `claude plugin validate` passes.

Decided 2026-12-03: keep a cross-key endpoint (server-side filtering and aggregation) rather than having
the tools page `/api/transactions/:apiKey` per key. Existing endpoints can't filter across integrations by
window, chain, token or amount, and `/api/report-admin`'s full-history ZIP is unusable from claude.ai.

Decided 2026-12-03: it lives at `/api/transactions` (first built as `/api/swaps`), next to the per-key
`/api/transactions/:apiKey`. Its rows have that endpoint's shape plus labels and fees in USD; the MCP
tools trim them to the columns a model needs, so tool output is unchanged.

Still to do:
- Deploy to staging: the fee-service migration and the portal.
- Run `EXPLAIN ANALYZE` on staging for a 31-day all-integration aggregate and for `lookup`. Lookup
  has no index on recipient or hashes; add indexes if either is slow.
- Connect from Claude Code and claude.ai against staging.
- Get Chris's real questions into an eval set.
- Then production.

## Phases

1. **Spike (1–2 days).**
   - Stateless MCP endpoint in fee-service with `whoami`, `integrations` and `summary`.
   - Auth via a pasted Privy token, for local testing only.
   - Run it against ~10 real growth-team questions (ask Chris for them) to find the gaps.
2. **OAuth.**
   - `mcp_grants` table and migration, OAuth endpoints, portal `/connect` and "Connected apps".
   - `verifyAuth` branch, with tests mirroring `apiTokens.routes.spec.ts`.
3. **Swaps query.** `/api/transactions` + aggregate + `export`, plus the `swaps`, `lookup` and `tokens` tools.
4. **Plugin + skill.** This repo: plugin manifest, `.mcp.json`, skill with domain notes and worked
   examples, and an eval set of the growth questions with expected answers.
5. **Rollout.**
   - Add the connector org-wide in claude.ai and upload the skill.
   - Growth team members need portal accounts. Staff admins see everything; anyone else sees what
     their org membership allows.
   - Hand over to Chris.

## Decisions

- ~~Which role does growth get?~~ **Resolved:** they're already staff `support`, which can read
  every org and write nothing. MCP tokens are GET-only and never use act-as, so a staff `admin`
  connecting through Claude gets no more than `support` would.
- ~~Lower `/api/report-admin` to `support`?~~ **Done:** it now uses `verifyStaff(req)` (2026-12-02).
- ~~Token lifetimes?~~ **Resolved:** once signed in, the client refreshes without logging in again.
  - Access tokens last 1h. Refresh tokens rotate on every use, with a sliding expiry matched to the
    portal's Privy session length (check the Privy dashboard; 30 days as a placeholder).
  - Every refresh checks the user with Privy (`privy.getUserById`). A deleted or blocked user's
    grant is revoked there and then.
  - Org membership and staff role are checked per request anyway, so losing access takes effect
    on the next call, without waiting for a refresh.
- ~~Rate limits?~~ **Deferred:** MCP traffic is under the existing limits for now. Revisit if
  `/api/transactions` load becomes a problem.
- ~~Retire Chris's connector?~~ **Yes, eventually.** Once this one covers its use cases (the
  phase 4 eval set should include the questions it answers today), remove it from the org's
  connectors.
- ~~Confidential swaps for growth?~~ **Resolved:** staff see all data, confidential swaps included, at
  row level. `confidentiality` is a filter and group-by, not a redaction.
