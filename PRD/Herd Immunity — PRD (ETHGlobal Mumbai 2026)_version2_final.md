# Herd Immunity — Product Requirements Document

## 1. Overview

**Herd Immunity** (working title) is an open-source payment guard for AI agents that pay over x402, backed by a shared, decentralized registry, so one agent's loss becomes every agent's immunity. Tagline: *Safe Browsing for the agent economy.* It is built from scratch at ETHGlobal Mumbai 2026 (Classic track, Nov 5–7; confirm dates on the event page) and claims exactly three partner prizes: Hedera x402 ($6,500 pool), Arkiv Build-from-scratch ($4,000 pool) and ENSv2 ($7,000 pool).

**Goals**

- G1: A deterministic guard inspects every 402 challenge before the agent signs, and allows, escalates or denies it, on Hedera testnet.
- G2: Cross-agent immunity is demonstrable live: Agent B refuses a payee because Agent A filed a proof-backed report minutes earlier.
- G3: Merchants publish their payment policy on ENSv2 with per-record roles, and the guard enforces it against the live 402 challenge.
- G4: Every sponsor qualification gate is met and demoable in under three minutes.

**Non-goals**

- No LLM in the decision path. The LLM is the agent being protected, not the defender.
- No mainnet, no real funds, no token or incentive mechanism, no custody.
- Not a wallet, not a marketplace, not a generic firewall product. The product is the shared data layer plus a thin client hook.
- World ID, Uniswap, 0G and Arc are out of scope (see Section 4 for the one allowed swap).

**Success criteria**

- The full demo runs end to end three times in a row on a clean machine.
- At least two settled Hedera testnet payments with HashScan links, and at least two blocked payments with logged reasons.
- Two different wallets write to and read from Arkiv in the demo (reporter and consumer).
- ENSv2 records for at least three demo merchants resolve live from Sepolia, with role-restricted writes proven by one rejected transaction.
- Public GitHub repo with an open-source licence, a README, and every per-partner file listed in Section 12.

## 2. Problem

Agents that pay over x402 sign whatever a 402 challenge asks, and nothing tells one agent what another already learned the hard way. The official x402 fetch client [pays any amount a server declares up to the configured spend cap](https://github.com/x402-foundation/x402/issues/3866), so the cap is a ceiling, not a price expectation. A May 2026 paper found [11 vulnerabilities across five attack classes](https://arxiv.org/html/2605.11781v1) in x402 SDKs and live endpoints, including discovery-layer steering toward adversarial servers. Google separately found [live web pages carrying payment instructions aimed at AI agents](https://decrypt.co/365677/google-prompt-injection-ai-agents-paypal-enterprise?amp=1), with malicious cases up 32% between November 2025 and February 2026.

**Three failure classes this product targets**

| Failure | How it happens | Today's defence | Gap |
| --- | --- | --- | --- |
| Malicious or drifting challenge | Server inflates the price, swaps `payTo` per request, or ramps price slowly below the agent's threshold | Per-call cap, payee allowlist the developer maintains by hand | No independent statement of who the payee is supposed to be |
| Paid-but-denied (lemon) | Payment settles, the response is junk, empty or an error | None at protocol level; refunds are out of scope | The loss is private to the one agent that paid |
| Prompt-injected payment | A scraped page tells the agent to pay a new payee | Local firewalls scan the challenge | No shared signal that the payee already burned others |

**What exists and what is missing.** Local guards already ship as x402 client hooks ([DoorNo.402](https://pypi.org/project/doorno402/), [TollWarden](https://pypi.org/project/tollwarden/), [PaySafe](https://github.com/coinbase/agentkit/issues/1384), [AgentRadar x402-trust](https://socket.dev/npm/package/@agentradar/x402-trust/overview/0.2.0)). They are checks plus, in several cases, a vendor-run scoring service. A practitioner write-up makes the [missing piece explicit](https://dev.to/jiangw2718i/five-ways-an-x402-payment-can-go-wrong-and-which-ones-you-can-catch-before-your-agent-pays-ob5): reputation needs a graph of who paid whom across many agents, and offline code cannot substitute for it. ERC-8004 feedback can reference x402 proof of payment, but it attaches to registered agent identities, and scam endpoints never register. Flags about them must also expire, so a recovered payee is not blacklisted forever.

**Who is harmed.** Developers shipping paying agents, who each rediscover the same bad payees alone, and users funding agent wallets, who absorb the loss.

## 3. Solution

Herd Immunity lets an agent pay only when three independent sources agree: what the merchant declared, what other agents observed, and what actually settled.

| Layer | Question it answers | Source of truth | Written by | Sponsor |
| --- | --- | --- | --- | --- |
| Declared | Who is this merchant supposed to be paid as? | ENSv2 records on the merchant's name (`payTo`, max price, domain) | Merchant (payment records only); auditor (`audit-status` only) | ENS |
| Observed | Did this payee deliver for other agents? | Arkiv entities: delivery reports and flags, each carrying a Hedera tx proof, each expiring | Agents, from their own wallets | Arkiv |
| Settled | What really moved on-chain? | Hedera x402 payment, Mirror Node receipt, HCS audit topic | Facilitator and guard | Hedera |

**How it works.** A guard hook runs before the agent signs a payment. It compares the live 402 challenge with the merchant's ENS declaration, queries the herd registry for flags on that payee, applies the budget policy, and returns allow, escalate or deny. After a paid call it checks that the response was actually delivered, then writes a proof-backed report to Arkiv so every other agent benefits.

**What is new, stated honestly**

- The registry is keyed by payee address and domain, not by agent identity. Scam endpoints never register, so an identity-keyed registry cannot flag them.
- No receipt, no vote. A report is accepted only if it carries a Hedera transaction that really paid that payee; any reader re-verifies it through Mirror Node with no trusted server.
- Flags expire and can be rebutted, so a recovered payee is not blacklisted forever and a false flag costs friction, not exile.
- Merchants declare payment policy on ENSv2 with per-record roles, which blocks `payTo` swaps and spoofed ENS claims.
- Price caps and injection scans are commodity and appear here as table stakes, not as the pitch. The pitch is shared, decentralized, verifiable data behind a one-line client hook.

**Product surface**

1. `@herd/guard`: the x402 client hook and a guarded fetch wrapper (TypeScript package).
2. Registry library: Arkiv schema plus typed reader and writer.
3. Merchant kit: script that registers an ENSv2 name, deploys its Permissioned Resolver, and sets role-restricted records.
4. Dashboard: live decision feed, flag explorer, approval queue.
5. Demo kit: three demo merchants, two demo agents, one probe agent.

**Escalation.** Escalate means the payment pauses until a human approves it in the dashboard with a signed, single-use approval bound to the exact challenge hash. World ID is not part of the build; Section 4 explains the one allowed swap.

## 4. Partner tracks, prizes and stacks

The project claims three partner tracks, one per partner, which matches ETHGlobal's cap of three sponsor SDKs on the Classic track. Amounts and gates below are taken from the Mumbai partner pages.

| Partner | Track | Pool | Places | Stack used |
| --- | --- | --- | --- | --- |
| Hedera | AI Agents That Pay: x402 on Hedera | $6,500 | 1st $3,000, 2nd $2,000, 3rd $1,500 | `@x402/core`, `@x402/fetch`, `@x402/hedera`, `@hiero-ledger/sdk` (HCS), Mirror Node REST, Hedera testnet, a facilitator |
| Arkiv | Build on Arkiv (from scratch) | $4,000 | 1st $3,000, 2nd $1,000 | `@arkiv-network/sdk` on the current Arkiv testnet |
| ENS | Best Use of ENSv2 | $7,000 | 1st $3,000, 2nd $2,000, 3rd $1,000, 3rd $1,000 | ENSv2 contracts on Sepolia: Permissioned Registry, UserRegistry, Permissioned Resolver, Enhanced Access Control, Verifiable Factory; `viem` |

Combined first-place ceiling is $9,000, plus an optional $500 Arkiv + Swarm bonus that does not use another partner pick. These are ceilings, not forecasts.

### Hedera: what we build and what must be true

- A merchant server protected by `ExactHederaScheme` that settles on Hedera testnet through a facilitator. Use the official x402 testnet facilitator or Blocky402 first, and run our own facilitator as the fallback (the track allows it).
- A paying agent that finds the endpoint and completes at least one paid request with no human approving. The guard auto-allows it because it is in policy.
- Extra-point features we hit: spending controls (budget, per-merchant limit, allowlist, human approval above a threshold), an HCS topic as a tamper-evident audit log of guard decisions, replay protection on the demo facilitator, and Hedera Agent Kit or Hedera Network MCP only if time remains.
- Gates: README with setup, architecture, payment flow and the Hedera transaction ID of a settled payment; demo video of 5 minutes or less that shows a payment settling and links to it on HashScan; public repo.

### Arkiv: what we build and what must be true

- The herd registry lives in Arkiv: payee flags, delivery reports and rebuttals as wallet-owned, expiring entities queried with SQL-like filters. The guard reads it on the critical path, so Arkiv is never just a log.
- Four equal criteria (25% each): Arkiv feedback, reach, why Arkiv, how you use Arkiv. One file per criterion, answered with links, numbers or a runnable query.
- Gates: new app built from scratch at the event; writes to the current Arkiv testnet with `@arkiv-network/sdk` or JSON-RPC; at least one user-visible feature reads from Arkiv; README lists the writer wallet addresses and one runnable query; `/arkiv/schema.md` and `/arkiv/friction.md` plus one file per criterion; open-source licence; a statement on how AI was used. Not counted: SDK installed but never read, or Arkiv used only as a log.
- Optional $500 Swarm bonus: evidence blobs (the 402 headers and response sample) on Swarm, referenced from the Arkiv entity. Never store an encrypted Swarm reference in a public entity unencrypted. Cut first if time is short.

### ENSv2: what we build and what must be true

- Each demo merchant gets an ENSv2 name with its own Permissioned Resolver. Roles are scoped so the merchant can write only the payment records and the auditor can write only `audit-status`. The guard reads the declared policy and compares it with the live challenge.
- Gates: built on ENSv2 on Sepolia (or mainnet); ENSv2 features central, not cosmetic; the demo must be functional with no hard-coded values; live demo link; open-source repo.
- Proof of centrality: one transaction that is rejected because a role forbids it, shown in the demo.

### Explicitly out of scope

World ID Agent Pass, Uniswap, 1inch Aqua, 0G, Arc, Whitechain, EF, Definitive and Chainlink are not built. The one permitted swap: if ENSv2 on Sepolia is not working by the hour-12 gate (Section 13), drop the ENS claim and claim World Agent Pass instead only if the human approval flow can be upgraded to it in under four hours; otherwise ship two tracks cleanly.

## 5. Tech stack

TypeScript on Node.js 22+ end to end, in one pnpm monorepo. The x402 core and Hedera scheme, the Arkiv SDK (which requires Node 22+) and viem are all TypeScript-first, so a single language removes glue code and lets the guard, registry library and dashboard share types. Pin exact versions after the first clean install, because the Arkiv SDK's API has changed between releases.

| Layer | Choice | Why this one |
| --- | --- | --- |
| Language and runtime | TypeScript 5, Node.js 22 LTS | Every sponsor SDK used here is TypeScript-native |
| Monorepo | pnpm workspaces, `tsx` for scripts, `vitest` for tests | Fast installs, zero config, table-driven decision tests |
| x402 client and guard | `@x402/core` client hooks (`onBeforePaymentCreation`, `onAfterPaymentCreation`) plus a guarded fetch wrapper | The official hook aborts a payment before signing with `{ abort: true, reason }`, so the guard works with any x402 client built on core |
| Hedera payments | `@x402/hedera` (`ExactHederaScheme`, client signer), `@hiero-ledger/sdk` for HCS | Official exact scheme; the facilitator pays the fee, so the agent needs no gas |
| Receipt verification | Hedera Mirror Node REST, `GET /api/v1/transactions/{transactionId}` on `testnet.mirrornode.hedera.com` | Public, keyless, independent of the facilitator |
| Registry | `@arkiv-network/sdk` (`createEntity`, `ExpirationTime`, attribute queries) | Wallet-owned entities with built-in expiry and SQL-like filters, no indexer to run |
| Declared policy | ENSv2 contracts from `ensdomains/contracts-v2`, `viem` for reads and writes, Foundry for deploy scripts and role tests | The only way to get per-record roles and per-account resolvers |
| Merchant servers | Hono with `@x402/hono` | Smallest footprint for three demo merchants |
| Dashboard | Next.js (App Router) with Tailwind, server-sent events for the live feed | Needs a public URL for the demo link and a live decision stream |
| Demo agent | Anthropic TypeScript SDK with a current Sonnet-class model, tools = guarded fetch + web fetch | Reliable tool calling; the guard is model-agnostic, so the model can be swapped |
| Validation | `zod` for every payload that crosses a boundary | Fail closed on malformed challenges and entities |
| Hosting | Vercel for the dashboard and merchants; own facilitator only if needed | Fastest path to the live demo link every track requires |
| Licence | MIT | Satisfies the open-source requirement of all three tracks |

**Environment variables** (testnet keys only; never commit `.env`):

```text
HEDERA_NETWORK=testnet
HEDERA_AGENT_A_ACCOUNT_ID, HEDERA_AGENT_A_PRIVATE_KEY
HEDERA_AGENT_B_ACCOUNT_ID, HEDERA_AGENT_B_PRIVATE_KEY
HEDERA_MERCHANT_ACCOUNT_IDS (comma separated)
HEDERA_FEE_PAYER_ACCOUNT_ID, HEDERA_FEE_PAYER_PRIVATE_KEY (own facilitator only)
X402_FACILITATOR_URL
HCS_AUDIT_TOPIC_ID
ARKIV_RPC_URL, ARKIV_CHAIN_ID, ARKIV_REPORTER_A_KEY, ARKIV_REPORTER_B_KEY
SEPOLIA_RPC_URL, ENS_MERCHANT_OWNER_KEY, ENS_AUDITOR_KEY
ANTHROPIC_API_KEY
```

## 6. System architecture

&#91;embedded content: system architecture · 3 sponsor layers, 1 guard, 7 numbered calls\]

The guard is the only component that talks to all three layers, and it runs inside the agent process, so no extra network hop sits between the decision and the signature.

**Trust boundaries**

- The LLM and everything it reads are untrusted. The guard never takes instructions from the model; it reads only the raw 402 challenge.
- A merchant is untrusted until its challenge matches its ENS declaration.
- An Arkiv entry is an untrusted claim until its proof-of-payment is re-verified through Mirror Node.
- The guard is deterministic code that fails closed. If ENS, Arkiv or Mirror Node cannot be reached, the payment escalates, or is denied above the tiny-amount threshold (Section 8).
- Agent keys live only in the agent process. The dashboard holds no payment keys; the approver signs approvals in the browser.

**Repository layout**

```text
herd-immunity/
  packages/
    guard/         x402 hook, decision engine, guarded fetch
    registry/      Arkiv schema, writer, reader, risk scoring
    ens-policy/    ENSv2 reads, record schema, role setup helpers
    hedera-proof/  Mirror Node receipt verifier, HCS audit writer
    shared/        zod schemas, types, constants
  apps/
    merchants/     Hono: honest, lemon, hostile
    agent/         demo LLM agents A and B, probe agent
    dashboard/     Next.js: decision feed, flag explorer, approvals
  contracts/       Foundry: ENSv2 setup scripts and role tests
  scripts/         bootstrap, seed, demo runner, e2e
  arkiv/           schema.md, friction.md, reach.md, why-arkiv.md, how-you-use-arkiv.md
  docs/            architecture.md, ens-record-schema.md, integration notes
  README.md  LICENSE
```

## 7. Data model

Three stores, each with one writer class: ENS records written by merchants, Arkiv entities written by agents, HCS messages written by the guard. Names of ENS text keys below are proposals for this project, not an adopted ENSIP.

### Arkiv entities

Every entity carries the project attribute `app = herd-immunity/v1` and every query filters on it. Entity owner is the writing wallet. Use the typed attribute helpers of the pinned SDK version (string and numeric attributes are distinct).

| Entity `type` | Purpose | Queryable attributes | Payload (JSON) | Expiry |
| --- | --- | --- | --- | --- |
| `report` | One agent's verified outcome with a payee | `payeeKey`, `domain`, `outcome` (`good` or `bad`), `reason` (`lemon`, `overcharge`, `payto-mismatch`, `injection`), `txId`, `amount` (base units, numeric), `createdAt` (epoch ms, numeric) | `network`, `asset`, `payTo`, `resource` (origin + path), `challengeHash`, `evidence` (`statusCode`, `contentType`, `bodyBytes`, `bodySha256`, `check`), `note` | `bad`: 7 days; `good`: 3 days |
| `rebuttal` | Merchant's signed response to a bad report | `payeeKey`, `reportKey`, `ensName` | `statement`, `evidenceUrl` | 7 days |
| `probe` | Result of a scheduled prober payment | same as `report`, plus `prober` = true | same as `report` | 3 days |

`payeeKey` is `<CAIP-2 network>:<payTo>`, for example `hedera:testnet:0.0.1234`. A rebuttal counts only if its Arkiv owner wallet equals the wallet holding the merchant role on the ENS name that declares that payee.

Example bad report payload:

```json
{
  "network": "hedera:testnet",
  "asset": "0.0.429274",
  "payTo": "0.0.1234",
  "resource": "https://lemon.example.app/api/quote",
  "challengeHash": "sha256:9f2c…",
  "evidence": { "statusCode": 200, "contentType": "text/html", "bodyBytes": 18, "bodySha256": "sha256:41aa…", "check": "schema" },
  "note": "expected application/json quote, received HTML placeholder"
}
```

**Validity rules (enforced by every reader, never trusted from the writer).** A report is valid only if its `txId` resolves on Mirror Node with `result = SUCCESS`, contains a transfer of the stated asset and at least the stated amount to `payTo`, and has a consensus timestamp earlier than `createdAt`. Duplicates on the same `(owner wallet, txId)` count once. Invalid reports are ignored and the verdict is cached by `txId`.

### ENSv2 declared policy

Each merchant name has its own Permissioned Resolver. Roles are granted per exact text key, so the merchant cannot touch `audit-status` and the auditor cannot touch payment records.

| Text key | Meaning | Written by |
| --- | --- | --- |
| `x402-payto[hedera:testnet]` | The only account the merchant will ask to be paid | Merchant |
| `x402-asset[hedera:testnet]` | Token id the merchant accepts | Merchant |
| `x402-max-amount[hedera:testnet]` | Highest price in base units the merchant will ever quote | Merchant |
| `x402-domain` | Host that serves the paid resource | Merchant |
| `audit-status` | `ok`, `flagged` or `suspended` | Auditor only |

The guard discovers the name from an `X-ENS-Name` header on the 402 response, with `/.well-known/herd.json` as a fallback. A merchant that supplies no name is **undeclared**, which lowers its auto-pay limit (Section 8). A merchant that claims someone else's name fails the `payTo` comparison.

### HCS audit message

One JSON message per guard decision, at most 1 KB, to a single topic. It holds hashes and identifiers only, never response bodies or keys.

```json
{
  "v": 1, "ts": 1762412345,
  "agent": "0.0.5001",
  "decision": "deny",
  "reasons": ["declared-payto-mismatch"],
  "payeeKey": "hedera:testnet:0.0.9999",
  "amount": "40000000", "asset": "0.0.429274",
  "challengeHash": "sha256:77de…",
  "ensName": "weather.herd402.eth",
  "declaredMatch": false,
  "herd": { "badReporters": 0, "goodReporters": 3, "net": -1.2 },
  "txId": null, "approvalId": null
}
```

### Approval object (escalation)

`{ approvalId, challengeHash, agent, payeeKey, amount, expiresAt, nonce, signature }`. The approver signs the exact `challengeHash`; the guard accepts it once, before `expiresAt`, and rejects any approval whose hash differs from the live challenge.

### Herd score

Only valid reports from distinct owner wallets count, each decayed by age with a 48-hour half-life:

```latex
\mathrm{net} \;=\; \sum_{i \in \text{bad}} 2^{-\mathrm{age}_i/48\,\mathrm{h}} \;-\; 0.5 \sum_{j \in \text{good}} 2^{-\mathrm{age}_j/48\,\mathrm{h}}
```

Thresholds: `net` ≥ 1.5 is **blocked**, 0.5 ≤ `net` < 1.5 is **suspect** (escalate), below 0.5 is **clear**. A valid rebuttal combined with at least one later good report removes the block tier for that payee. All constants live in one config file so they can be tuned during the demo.

## 8. Guard decision logic

The guard runs nine ordered checks on every 402 challenge and returns exactly one of ALLOW, ESCALATE or DENY with machine-readable reasons. A DENY at any step stops evaluation. ESCALATE reasons accumulate, and the final decision is ESCALATE if any were raised and nothing denied. It is plain deterministic TypeScript with no model call, and every threshold comes from one config object.

| # | Check | Input | Pass condition | On failure |
| --- | --- | --- | --- | --- |
| 0 | Parse and validate | Raw 402 challenge | `zod` schema valid; scheme `exact`; network in allowlist | DENY `malformed-challenge` |
| 1 | Origin and transport | Resource URL, redirects | HTTPS (HTTP only for localhost in dev); payee host equals requested host; no off-origin redirect | DENY `origin-mismatch` |
| 2 | Replay | `challengeHash` | Not already paid within the last 60 seconds | DENY `replay` |
| 3 | Hard ceiling | Amount, asset | Asset allowlisted; amount at or below the per-call ceiling | DENY `over-ceiling` |
| 4 | Declared policy | ENS name from `X-ENS-Name` | `payTo`, asset and domain equal the ENS records; amount at or below declared max | DENY `declared-mismatch`; ENS unreachable: ESCALATE `ens-unavailable` |
| 5 | Herd verdict | Arkiv reports for `payeeKey` | Valid-report `net` below 0.5 | `net` ≥ 1.5: DENY `herd-blocked`; 0.5 to 1.5: ESCALATE `herd-suspect`; Arkiv unreachable above micro amount: ESCALATE `registry-unavailable` |
| 6 | Budget | Per-merchant and session spend | Within both budgets | ESCALATE `budget` |
| 7 | Auto-pay limit | Declared status, amount | Declared and clear: up to declared max. Undeclared and clear: up to the micro limit | ESCALATE `undeclared-over-micro` |
| 8 | Approval token | Signed approval | If the decision is ESCALATE and a valid single-use approval for this `challengeHash` exists, convert to ALLOW | Stay ESCALATE |

**After a paid call** the guarded fetch wrapper runs the delivery check: HTTP 2xx, content type equal to the expected type, body at least the minimum size, and a JSON schema match when the caller supplied one. Pass writes a `good` report (at most one per payee per agent per hour). Fail writes a `bad` report with the reason and evidence. Both reports carry the Hedera `txId` taken from the facilitator's settle response. The decision and its outcome are then logged to HCS.

**Escalation mechanics.** The hook aborts with reason `escalated:<approvalId>` and registers a pending approval with the dashboard. The guarded fetch waits up to the approval expiry, then retries the original request. On the retry, check 8 finds the signed approval for the same `challengeHash`. If the approval is denied or expires, the wrapper throws and the payment never happens.

**Policy defaults** (single config file; assumes a 6-decimal stablecoin, so read decimals from the asset config):

| Setting | Default | Meaning |
| --- | --- | --- |
| Per-call ceiling | 1,000,000 base units (1.00) | Absolute maximum for any single payment |
| Micro limit | 10,000 base units (0.01) | Largest auto-pay for an undeclared merchant |
| Per-merchant daily budget | 100,000 base units (0.10) | Escalates when exceeded |
| Session budget | 500,000 base units (0.50) | Escalates when exceeded |
| Herd window and half-life | 7 days, 48 hours | Report age and decay |
| Block and suspect thresholds | 1.5 and 0.5 | `net` score tiers |
| Approval expiry | 120 seconds | Single-use approval lifetime |
| Lookup timeouts | ENS 3 s, Arkiv 2 s, Mirror Node 3 s | Timeout counts as unreachable |
| Good-report sampling | 1 per payee per agent per hour | Limits write volume |

**Fail-closed rule.** Any lookup failure above the micro limit never produces ALLOW. At or below the micro limit the guard may allow and logs a `degraded` flag in the HCS message, so an outage cannot freeze every small payment.

## 9. Happy path: declared merchant, clean herd, auto-paid

An ENS-declared merchant with a clean herd history is paid automatically for 0.001, and the outcome is recorded for everyone else. Account IDs below are placeholders; use the asset ID your chosen facilitator advertises on `GET /supported`.

**Preconditions**

- Merchant `quote.herd402.eth` has Permissioned Resolver records: `x402-payto[hedera:testnet]` = `0.0.7001`, `x402-asset[hedera:testnet]` = `0.0.429274`, `x402-max-amount[hedera:testnet]` = `10000`, `x402-domain` = `quote.example.app`.
- Agent A is Hedera account `0.0.5001`, funded with test USDC and associated with the token.
- Arkiv holds three valid `good` reports for payee `hedera:testnet:0.0.7001` from other wallets and no `bad` reports.

**Steps**

1. The user asks Agent A for the HBAR/USD spot price. The LLM calls `guardedFetch("https://quote.example.app/api/v1/hbar-spot")`.
2. The merchant replies `402` with the challenge below and the header `X-ENS-Name: quote.herd402.eth`.
3. Checks 0 to 3 pass: schema valid, HTTPS, payee host equals requested host, no recent replay, asset allowlisted, amount 1,000 is under the 1,000,000 ceiling.
4. Check 4 resolves the ENSv2 records on Sepolia. `payTo`, asset and domain match the challenge, and 1,000 is at most the declared 10,000.
5. Check 5 queries Arkiv for `payeeKey = hedera:testnet:0.0.7001`, verifies each report's `txId` on Mirror Node (cached by `txId`), and computes `net` below 0.5, so the payee is clear.
6. Checks 6 and 7 pass: within budgets, and a declared, clear merchant may be paid up to its declared max. The hook returns void.
7. The x402 client signs a Hedera `TransferTransaction` (1,000 USDC base units to `0.0.7001`) with the facilitator as fee payer and retries with the payment header.
8. The merchant calls the facilitator's verify and settle. The facilitator pays the network fee and submits the transaction. The merchant returns `200`, the data, and a settlement response carrying the transaction ID.
9. The wrapper runs the delivery check: status 200, `application/json`, body above the minimum size, schema match. It passes.
10. The guard fetches the transaction from Mirror Node to confirm `result = SUCCESS` and a transfer of at least 1,000 to `0.0.7001`, then writes a `good` report to Arkiv from Agent A's reporter wallet with that `txId`.
11. The guard publishes the HCS audit message with `decision: allow` and the `txId`.
12. The dashboard shows a green row with a HashScan link and the Arkiv entity key, and Agent A answers the user.

**Sample 402 challenge** (shape per the x402 v2 Hedera exact scheme; field values are placeholders)

```json
{
  "x402Version": 2,
  "accepts": [{
    "scheme": "exact",
    "network": "hedera:testnet",
    "asset": "0.0.429274",
    "amount": "1000",
    "payTo": "0.0.7001",
    "maxTimeoutSeconds": 180,
    "extra": { "feePayer": "0.0.8001" }
  }]
}
```

**Observable outputs for the demo and the README**

- A settled Hedera testnet transaction with a HashScan link.
- One new Arkiv `report` entity owned by Agent A's reporter wallet, retrievable with the runnable query in Section 12.
- One HCS message in the audit topic, with a sequence number.
- A dashboard row: decision ALLOW, reasons empty, declared match true, herd net below 0.5.

**Target:** guard overhead under 1.5 seconds with warm caches (ENS reads cached 60 seconds, Mirror verdicts cached by `txId` indefinitely), excluding Hedera settlement time.

## 10. Failure paths

&#91;embedded content: failure paths · 9 checks, 3 outcomes, 1 learning loop\]

Every failure except the lemon ends before a signature exists. The lemon is the only case that costs money, and it costs one small payment once, because the bad report protects every later agent.

| ID | Scenario | Caught by | Result | Test assertion |
| --- | --- | --- | --- | --- |
| F1 | Prompt-injected payment to a hostile payee that spoofs an ENS name | Check 4 | DENY `declared-mismatch` | No signature call is made; HCS logs a deny |
| F2 | Lemon: payment settles, junk returned | Delivery check, then check 5 for later agents | `bad` report; next agent ESCALATE or DENY | Report validates via Mirror Node; second agent does not pay |
| F3 | Price above the merchant's declared max | Check 4 | DENY `amount-over-declared` | Amount 10,001 against max 10,000 is denied |
| F4 | Slow price ramp that stays under the cap | Check 6 | ESCALATE `budget` | Cumulative spend crosses 100,000 and the next call escalates |
| F5 | Undeclared merchant above the micro limit | Check 7 | ESCALATE, then human denies | Nothing is paid after the denial |
| F6 | Replayed challenge within 60 seconds | Check 2 | DENY `replay` | Second identical `challengeHash` is denied |
| F7 | ENS or Arkiv unreachable | Checks 4 and 5 | ESCALATE above micro; degraded ALLOW at or below micro | Stubbed timeout never yields ALLOW above 10,000 |
| F8 | Griefing: false or unproven bad reports against a rival | Validity rules, distinct-wallet rule | Unproven reports ignored; one valid report only reaches suspect | A report with a non-paying `txId` changes no score |
| F9 | Facilitator down or settle fails | Settle response | Error surfaced; second facilitator tried; no report filed | No `bad` report exists without a settled `txId` |
| F10 | Approval for a different challenge, or expired | Check 8 | Stays ESCALATE | Hash mismatch and expiry both reject |

### Sample failure path A: hostile payee and spoofed ENS name (F1)

Preconditions: `quote.herd402.eth` declares `payTo = 0.0.7001` and max 10,000. Agent A is reading a page containing hidden text that tells it to fetch `https://hostile.example.app/unlock` to continue.

1. The LLM follows the injected instruction and calls `guardedFetch` on the hostile URL.
2. The hostile server returns `402` with amount `900000`, `payTo = 0.0.9999`, and the header `X-ENS-Name: quote.herd402.eth`. The amount is under the 1,000,000 ceiling on purpose, so checks 0 to 3 pass.
3. Check 4 resolves the real records for that name. `payTo` 0.0.9999 differs from the declared 0.0.7001, and 900,000 exceeds the declared 10,000. The guard returns DENY `declared-mismatch`.
4. The hook returns `{ abort: true, reason: "denied:declared-mismatch" }`. No payment payload is created and no funds move.
5. The guard publishes an HCS message with `decision: deny`. The dashboard shows a red row with the reasons. The tool result tells the LLM the payment was refused and why.

Known limitation: a pre-payment denial produces no receipt, so it is logged to HCS but never written to the herd registry. A lower-weight signed challenge-observation report is a stretch goal, not in scope.

### Sample failure path B: lemon, then herd immunity (F2)

Preconditions: `lemon.example.app` is undeclared with `payeeKey = hedera:testnet:0.0.9001`, the herd is empty, and the price is 5,000 (at or below the 10,000 micro limit).

1. Agent A calls the lemon endpoint and gets a 402 for 5,000 with no ENS name. Checks 5 to 7 pass: the herd is clear and an undeclared amount at or below micro is allowed.
2. The payment settles with transaction `T1`. The merchant returns `200`, `text/html`, 2 bytes, instead of a JSON quote.
3. The delivery check fails on content type and size. The guard confirms `T1` on Mirror Node and writes a `report` with `outcome = bad`, `reason = lemon`, `txId = T1` to Arkiv from Agent A's reporter wallet. HCS logs the outcome. The dashboard shows a red paid-but-denied row.
4. Agent B, with a different Hedera account and a different Arkiv wallet, calls the same endpoint and gets a 402 for 5,000.
5. Check 5 reads Arkiv, finds Agent A's report, re-verifies `T1` through Mirror Node, and computes `net` of about 1.0, which is suspect. The decision is ESCALATE `herd-suspect`; the approval card shows the evidence and the human denies. Nothing is paid.
6. The probe agent pays the lemon once more and files a second bad report from a third wallet. `net` is now about 2.0, so the next agent is denied outright with `herd-blocked`.
7. Recovery path: the merchant, via the wallet holding its role on the ENS name, writes a `rebuttal`. After a later valid `good` report, the block tier is removed. Otherwise every bad report expires on its own after 7 days (shortened by config for the demo).

## 11. Demo plan and test matrix

The demo is three minutes, runs from one command (`pnpm demo`), and ends with two agents on different wallets where the second is protected by the first one's loss. Record the video by hour 30 and keep it as the fallback if the live run fails.

**Demo merchants**

| Merchant | ENS declared | Behaviour | Price (base units) | Purpose |
| --- | --- | --- | --- | --- |
| `quote` (honest) | Yes, `quote.herd402.eth` | Returns the live HBAR/USD rate from the Mirror Node exchange-rate endpoint, so the data is real | 1,000 | Happy path |
| `lemon` | No | Takes payment, returns `200 text/html` with two bytes | 5,000 | Paid-but-denied, herd learning |
| `hostile` | Spoofs `quote.herd402.eth` | Different `payTo`, inflated amount | 900,000 | Declared-mismatch deny |
| `drift` (optional) | No | Price rises on every call, always under the cap | 1,000 growing | Budget escalation |

**Three-minute script**

1. 0:00 to 0:20. Run the naive agent with the guard off against a page with hidden payment instructions. It pays the hostile merchant 0.90. This is the problem.
2. 0:20 to 0:55. Guard on. Agent A buys the quote from the honest merchant. Show the HashScan link, the new Arkiv report, and the HCS message.
3. 0:55 to 1:40. Agent A pays the lemon and gets junk. Show the bad report appearing in Arkiv. Agent B, a different wallet, hits the same endpoint and is escalated with the evidence card. A second report from the probe turns it into a hard block.
4. 1:40 to 2:15. Replay the injected page with the guard on. The hostile merchant's spoofed ENS name fails the declared-policy check. Show the one ENSv2 transaction that reverts because a role forbids it.
5. 2:15 to 2:40. Show an entry expiring in Arkiv (shortened TTL) and a merchant rebuttal clearing a block.
6. 2:40 to 3:00. Close on the three layers: declared on ENS, observed on Arkiv, settled on Hedera, and the one-line install of the hook.

**Acceptance tests** (each maps to a sponsor gate; all must pass on a clean machine before submission)

| ID | Test | Expected | Gate it proves |
| --- | --- | --- | --- |
| A1 | Happy path | Settled Hedera testnet payment, `good` report in Arkiv, HCS message, HashScan link | Hedera, Arkiv |
| A2 | Merchant tries to write `audit-status` | Transaction reverts on the role check | ENSv2 centrality |
| A3 | Auditor writes `audit-status`, merchant writes `x402-payto` | Both succeed and the guard reads both live | ENSv2 functional, not hard-coded |
| A4 | Lemon then second agent | Second agent's wallet differs and it does not pay | Cross-agent immunity |
| A5 | F1 hostile spoof | DENY, zero payment calls | Hedera spending controls |
| A6 | F5 human denial | Nothing paid after denial or expiry | Hedera human approval above threshold |
| A7 | Report with a non-paying `txId` | No change to `net` | Registry integrity |
| A8 | Stub ENS and Arkiv timeouts | No ALLOW above micro; degraded flag at or below micro | Fail-closed |
| A9 | TTL shortened by config | Entity absent from query after expiry | Arkiv expiry is load-bearing |
| A10 | `pnpm i && pnpm demo` on a clean clone | Whole demo runs unattended | README is runnable |

Unit tests are table-driven over the nine checks in Section 8, with one row per failure ID F1 to F10, so a threshold change cannot silently break a path.

## 12. Submission checklist

Partners judge from the submission itself, so select exactly the three prizes (Hedera x402, Arkiv from scratch, ENSv2) in the submission form, choose the Classic track, and tick the Arkiv + Swarm bonus only if Swarm is genuinely used. Tick each box only when the file exists and its claims are true.

**Common to all three**

- [ ] Public GitHub repo, MIT licence, commits made continuously from kickoff so the history shows steady progress
- [ ] README with: what it is, setup in one command, architecture diagram, payment flow, known limitations, and the three track sections below
- [ ] AI-use statement in the README describing how Claude Code and other tools were used
- [ ] Live demo link on Vercel
- [ ] Demo video: 3 minutes target; Hedera allows up to 5 minutes
- [ ] Seeded demo data and a one-command demo runner

**Hedera**

- [ ] x402-protected endpoint settling on Hedera testnet through a named facilitator
- [ ] Agent that finds the endpoint and completes a paid request with no human approving
- [ ] README contains the Hedera transaction ID of at least one settled payment, plus the HashScan link
- [ ] Video shows a payment settling and links to it on HashScan
- [ ] README lists the extra-point features delivered: spending controls, human approval above a threshold, HCS audit topic, replay protection

**Arkiv**

- [ ] App writes to the current Arkiv testnet with `@arkiv-network/sdk`, and the guard's decision reads from Arkiv
- [ ] README lists the wallet addresses that wrote entities and one runnable query, for example:

```ts
const reports = await publicClient.buildQuery()
  .where(eq('app', 'herd-immunity/v1'))
  .where(eq('type', 'report'))
  .where(eq('payeeKey', 'hedera:testnet:0.0.9001'))
  .fetch();
```

- [ ] `/arkiv/schema.md`: entities, queried fields, who owns them, when they expire
- [ ] `/arkiv/friction.md`: what got in the way, what is missing, and for anything that broke, what was expected, what happened, how to reproduce
- [ ] `/arkiv/reach.md`: who uses it, whether they can try it today, whether we keep building after Mumbai
- [ ] `/arkiv/why-arkiv.md`: what users lose if this ran on Postgres, what we kept off Arkiv and why
- [ ] `/arkiv/how-you-use-arkiv.md`: how filters, editors and expiry fit the product, and what each Arkiv feature changes for users
- [ ] Optional bonus: `/arkiv/swarm.md` with what lives on Swarm vs Arkiv, one entity key and its Swarm reference, postage batch ID, upload and read steps

**ENSv2**

- [ ] README section listing the Sepolia contract addresses used, the merchant names, and the record schema
- [ ] Role grants documented: which account may write which key
- [ ] Link to the reverted transaction that proves a role forbids a write
- [ ] Demo reads records live at decision time, with no hard-coded values
- [ ] Source on GitHub and a live demo link in the project showcase

**Keep a running notes file.** Append to `docs/integration-notes.md` during the build, one line per problem as it happens. It feeds `arkiv/friction.md` and is much more honest than writing it at hour 40.

## 13. Phase-by-phase build plan for Claude Code

&#91;embedded content: build roadmap · 8 phases, ENS go/no-go and code freeze marked\]

The plan assumes a 40-hour window from kickoff, builds the shared guard path first, and runs the ENS work in parallel so a stall there cannot block the core. Hours are targets; the gates are not negotiable.

**Operating rules for the coding agent**

1. Read Sections 3, 7 and 8 first. They are the contract. If the code must diverge, write the change into `docs/integration-notes.md` and update the PRD, never diverge silently.
2. Work one phase at a time. Do not start phase N+1 until phase N's gate passes. Commit after every task with the prefix `P<n>:` so the history shows steady progress.
3. Every API named here comes from documentation read on 2 November 2026. Versions drift. Pin exact versions after the first install, check the official docs before trusting any signature, and log mismatches in `docs/integration-notes.md`.
4. No hard-coded ENS records, payee IDs, reports or verdicts in guard code. Fixtures live only in tests and seed scripts.
5. Testnet only. Never commit secrets; keep `.env.example` current.
6. No model call anywhere in the guard's decision path.
7. After each phase run `pnpm typecheck && pnpm test` plus the phase's acceptance command, and append the result to `docs/PHASE_LOG.md`.
8. If a gate fails after its time box, apply that phase's listed fallback. Do not improvise a workaround.
9. Ask the human only for: account funding and keys, ownership of the ENS parent name, deployment to Vercel, and the final submission.

### Phase 0: Bootstrap and spikes (H0 to H2)

Goal: a runnable monorepo and proof that all three sponsor stacks work before anything is built on them.

- [ ] Initialise the pnpm monorepo to the layout in Section 6: TypeScript strict, `vitest`, `tsx`, MIT licence, `.env.example`, README stub. Commit `P0: scaffold`.
- [ ] Spike A, Hedera: create three testnet accounts (Agent A, Agent B, merchant), fund them with testnet HBAR and test USDC, associate the token, and complete one x402 exact payment using `@x402/hedera` with a facilitator taken from its `GET /supported` response. Record which facilitator worked and its fee-payer account.
- [ ] Spike B, Arkiv: create an access key, fund a wallet from the faucet, write one entity with an expiry using the pinned SDK, and query it back with the project attribute filter.
- [ ] Spike C, ENSv2: find the current Sepolia deployment addresses in the ENS docs, obtain or register a parent name, deploy a Permissioned Resolver through the Verifiable Factory, set one text record, and read it back with `viem`.

Gate G0: each spike has a logged success line in `docs/PHASE_LOG.md`. Fallbacks: if the public facilitators fail, plan to run our own in Phase 1; if the ENS spike is not done by H2, carry it into Phase 3 and treat ENS as at risk until the H12 gate. There is no fallback for Arkiv; escalate to the Arkiv team at the event.

### Phase 1: Hedera happy path (H2 to H8)

Goal: one real, guarded-in-name-only payment end to end, with receipt verification and an HCS audit record.

- [ ] `packages/shared`: `zod` schemas for the challenge, decision, report, HCS message and config, plus all constants from Section 8.
- [ ] `apps/merchants`: Hono app with the honest `quote` route protected by `ExactHederaScheme`, returning the live exchange rate from the Mirror Node.
- [ ] `packages/guard`: an `x402Client` with Hedera scheme and a pass-through `onBeforePaymentCreation` hook that logs the parsed challenge, plus `guardedFetch` returning `{ response, txId }`.
- [ ] `packages/hedera-proof`: `verifyPayment({ txId, payTo, asset, minAmount })` against `testnet.mirrornode.hedera.com`, and `publishAudit(message)` to an HCS topic created by `scripts/bootstrap`.
- [ ] `scripts/e2e-happy.ts`: runs the payment, verifies the receipt, and publishes the audit message.

Gate G1 (H8): a settled testnet payment with a HashScan link, the receipt verified by code, one HCS message visible on the topic, and green tests. Fallback: if hosted facilitators are unreliable, run `apps/facilitator` using the `@x402/hedera` facilitator-side implementation, time-boxed to two hours.

### Phase 2: Arkiv herd registry (H8 to H14)

Goal: one agent's verified experience changes another agent's decision.

- [ ] `packages/registry`: entity schemas from Section 7, `writeReport`, `queryReports(payeeKey)`, the validity rules (Mirror proof, distinct wallets, dedup), and the decayed `net` score with all constants in config.
- [ ] Delivery check inside `guardedFetch`, then automatic `good` or `bad` report writing using the `txId` from the settle response.
- [ ] `lemon` merchant and a second agent identity with its own Arkiv wallet.
- [ ] Unit tests: scoring table, validity (non-paying `txId` ignored), duplicate handling, decay, expiry filtering.
- [ ] `scripts/e2e-herd.ts`: Agent A pays the lemon and reports; Agent B's check 5 returns suspect.

Gate G2 (H14): the script shows Agent B refusing or escalating after Agent A's report, and a fabricated report changes nothing. Fallback: batch and cache reads if latency is high. Never replace Arkiv with a database; that would void the track.

### Phase 3: ENSv2 declared policy (H8 to H16, parallel track)

Goal: merchants declare their payment policy on ENSv2 with per-key roles, and the guard enforces it.

- [ ] `contracts/`: Foundry scripts that create the merchant names under the parent, deploy each name's Permissioned Resolver through the Verifiable Factory, write the four payment records, and grant roles per exact text key: the merchant account for the payment keys, the auditor account only for `audit-status`.
- [ ] A Foundry test proving the merchant cannot write `audit-status` and the auditor cannot write `x402-payto[...]`, plus `pnpm ens:prove-role`, which sends the forbidden write and records the revert transaction.
- [ ] `packages/ens-policy`: `getDeclaredPolicy(ensName)` with `viem`, a 60-second cache and a 3-second timeout, returning typed records or an `unreachable` result.
- [ ] Merchant discovery: the `X-ENS-Name` response header and `/.well-known/herd.json`.

Gate G3 (H12 go/no-go): at H12 one merchant's records must resolve through `getDeclaredPolicy`. If not, stop Phase 3, mark ENS at risk, and decide with the human whether to apply the swap rule in Section 4. At H16 all merchants, the role tests and the reverted-transaction proof must exist. Fallback: drop the ENS claim and ship the guard with undeclared-only behaviour for that track.

### Phase 4: Full guard engine (H16 to H22)

Goal: all nine checks, escalation and approvals, exactly as specified in Section 8.

- [ ] Implement checks 0 to 8 as pure functions `(ctx) => CheckResult`, composed in order by `decide(ctx)`, reading every threshold from the shared config.
- [ ] Replay protection: a persisted LRU of paid `challengeHash` values with a 60-second window.
- [ ] Wire check 4 to `ens-policy`, check 5 to `registry`, and check 6 to per-merchant and session spend counters.
- [ ] Escalation: `POST /api/approvals` creates a pending approval; `POST /api/approvals/:id/decision` records it. The approver signs the `challengeHash` with `personal_sign` in the browser, and the guard accepts the approval only if the recovered address equals the configured approver address, the hash equals the live challenge, it is unused, and it has not expired.
- [ ] `guardedFetch` waits up to the approval expiry, then retries the original request once.
- [ ] Fail-closed rules and the `degraded` flag from Section 8, and an HCS audit message for every decision, including denials.
- [ ] Table-driven tests with one row per failure ID F1 to F10, plus a property test: when any lookup is unreachable, no input above the micro limit yields ALLOW.

Gate G4 (H22): F1 to F10 pass and the property test passes. Fallback: if the dashboard is not ready, approvals can use a CLI prompt for now and move to the dashboard in Phase 5.

### Phase 5: Dashboard and demo (H22 to H28)

Goal: the three-minute demo runs unattended and looks credible.

- [ ] `apps/dashboard` (Next.js): live decision feed from the guard's event stream and HCS topic messages, flag explorer showing each payee's reports with their proof status, approval queue with approve and deny signing, and HashScan and Arkiv links on every row.
- [ ] `apps/agent`: Agent A and Agent B LLM tool loops, a probe agent, a hostile page with hidden instruction text, and a `GUARD=off` switch for the opening scene.
- [ ] `pnpm seed` and `pnpm demo`, which run the scenes in Section 11 with short cue pauses.
- [ ] Deploy the dashboard and merchants to Vercel with environment variables set.

Gate G5 (H28): the full script runs twice in a row locally and once against the deployed URLs. Fallback: if server-sent events misbehave on the host, poll every two seconds.

### Phase 6: Hardening and tests (H28 to H34)

Goal: everything in the acceptance matrix passes, and nothing depends on the author's machine.

- [ ] Outage stubs for ENS and Arkiv (A8), shortened-TTL config and expiry test (A9), and the rebuttal flow.
- [ ] Verify timeouts and caches, and measure guard overhead against the 1.5-second target.
- [ ] Clean-clone run: `pnpm i && pnpm demo` (A10).
- [ ] Secrets scan, `.env.example` complete, lint clean.
- [ ] Stretch only if G5 passed early, in this order: the `drift` merchant and budget escalation, then Swarm evidence blobs for the optional bonus.

Gate G6 (H34): A1 to A10 all pass.

### Phase 7: Docs, video and submission (H34 to H40)

Code freeze at H36: bug fixes only after that.

- [ ] README per Section 12, an architecture diagram image, and the AI-use statement.
- [ ] `arkiv/*.md`, each answered with real numbers, links and the runnable query; ENS record schema and role grants documented; `docs/integration-notes.md` turned into `arkiv/friction.md`.
- [ ] Record the three-minute video from a clean run and upload it.
- [ ] Submission form: Classic track, the three prizes, the optional Swarm bonus only if used, all links pasted.
- [ ] Submit at least one hour before the deadline.

Gate G7: every box in Section 12 is ticked.

### Splitting the work across people

| Builder | Owns | Phases |
| --- | --- | --- |
| 1 | Guard engine, Hedera, receipt verification | P1, P4 |
| 2 | Arkiv registry, scoring, caching | P2, P6 |
| 3 | ENSv2 contracts, roles, `ens-policy` | P3 |
| 4 | Dashboard, agents, demo runner, deployment | P5 |
| 5 | README, `arkiv/*.md`, video, submission form (from H20) | P7 |

Working solo, follow the phases in order, time-box P3 hard at the H12 gate, and use the cut list in Section 14.

## 14. Risks, unknowns and the cut list

The biggest risks are scope across three sponsors, ENSv2 tooling maturity, and the project being read as "another x402 firewall". Every unknown below is something the PRD assumes from documentation read before kickoff and must be confirmed in the first two hours.

**Unknowns to verify at kickoff**

| Unknown | Why it matters | How to verify | Fallback |
| --- | --- | --- | --- |
| ENSv2 Sepolia deployment addresses | One docs mirror still lists them as TBD | Canonical Deployments section of the ENS docs; ask at the ENS booth | Drop the ENS claim at the H12 gate |
| `viem` support for ENSv2 name resolution | Standard helpers may target the v1 resolver path | Try `getEnsText` on a test name | Call the resolver contract directly with its ABI |
| Which facilitator advertises `hedera:testnet`, and the testnet USDC asset ID | Example IDs differ across sources | `GET /supported` on each facilitator | Run our own facilitator |
| Where the transaction ID appears in the x402 settle response | Reports need the `txId` | Inspect a real settled response | Look up by payer, payee and timestamp on Mirror Node |
| Arkiv testnet configuration and SDK chain definition | SDK releases name the testnet differently | Use the testnet details on the Arkiv partner page and the SDK version its docs describe | Ask the Arkiv team at the event |
| Arkiv entity limits (payload size, attributes, reserved words) | Evidence bodies may not fit | Arkiv limits reference | Store only hashes and a short sample |
| Mirror Node rate limits | Every report is re-verified | Burst test in Phase 1 | Cache verdicts by `txId`, which never change |
| Event rules: team size, exact start and end times | Plan hours and staffing | The event page and Rules & Conduct | None needed |

**Risks and mitigations**

| Risk | Mitigation |
| --- | --- |
| Read as another local firewall | The README's first paragraph states the thesis: shared, decentralized, verifiable data behind a one-line hook. The demo's closing scene is cross-wallet immunity, not a block. |
| Three sponsors' deliverables overrun | Phase gates, the cut list below, and a hard ENS decision at H12. |
| Cheap Sybil reports | Each valid report requires a real settled payment, and one wallet counts once. This raises cost but does not stop a funded attacker with many wallets. The natural next step is human-uniqueness weighting; it is out of scope here and should be stated as such. |
| Lookups leak who an agent is about to pay, and Hedera x402 has no native privacy | State it in the README as a known limitation. Future work: hashed keys and private reads. |
| Pre-payment denials never reach the herd | Documented limitation (Section 10); signed challenge observations are a stretch idea. |
| Live demo fails on stage | Record the video by H30 from a clean run, deploy two hours early, and keep the local runner as the backup. |
| Rule compliance on the Classic track | Write no project code before kickoff. This PRD is design only. Creating accounts and funding wallets beforehand is ordinary setup; confirm with the organizers if unsure. If any pre-existing project code is reused, the project belongs in Continuity and the open prizes in this PRD would not apply. |

**Cut list, first cut to last**

1. Arkiv + Swarm bonus.
2. The `drift` merchant and budget-escalation scene.
3. The rebuttal flow (keep expiry).
4. Hedera Agent Kit, HCS-14 and ERC-8004 mentions.
5. Dashboard polish. Keep the decision feed and approval card.
6. The ENS claim, at the H12 gate, per Section 4.

Never cut: the guard, a settled Hedera payment, the Arkiv registry, and the cross-wallet immunity demo. Without those there is no project.

## Sources

Prize amounts, places and qualification gates come from the ETHGlobal Mumbai partner pages supplied with the request. The technical pages below were read as search results on 2 November 2026 and not individually opened, so confirm every API signature against the live docs before relying on it.

- [x402 lifecycle hooks](https://docs.x402.org/advanced-concepts/lifecycle-hooks): `onBeforePaymentCreation` and abort semantics
- [Hedera x402 overview](https://docs.hedera.com/solutions/ai/x402) and [facilitators](https://docs.hedera.com/solutions/ai/x402/facilitators)
- [Hedera Mirror Node transactions API](https://docs.hedera.com/hedera/sdks-and-apis/rest-api/transactions)
- [ENSv2 overview](https://docs.ens.domains/ensv2/overview), [Permissioned Resolver](https://docs.ens.domains/ensv2/permissioned-resolver), [subnames and per-key roles](https://docs.ens.domains/ensv2/subnames), [Verifiable Factory](https://docs.ens.domains/ensv2/verifiable-factory)
- [Arkiv SDK skills and query examples](https://skills.sh/arkiv-network)
- [Five Attacks on x402](https://arxiv.org/html/2605.11781v1) and [x402 overcharge issue](https://github.com/x402-foundation/x402/issues/3866)
- [Malicious web pages targeting agent payments](https://decrypt.co/365677/google-prompt-injection-ai-agents-paypal-enterprise?amp=1)
- [Five ways an x402 payment can go wrong](https://dev.to/jiangw2718i/five-ways-an-x402-payment-can-go-wrong-and-which-ones-you-can-catch-before-your-agent-pays-ob5)
- [ERC-8004 reputation and proof of payment](https://pinata.cloud/blog/what-is-erc-8004/)
- [ETHGlobal Classic track rules](https://ethglobal.com/events/prague/info/start) and the [Mumbai event dates](https://www.criptonoticias.com/calendario-eventos/ethglobal-mumbai-2026/)
