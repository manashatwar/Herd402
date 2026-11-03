# Design Document — Herd402

> **Spec status:** Draft v2 · 3 Nov 2026 · Implements the current `requirements.md` (R1–R23). IDs such as R5.3 point to its acceptance criteria. Build plan in `tasks.md`.
>
> **Read this first.** API names for x402, Arkiv and ENSv2 below come from docs and write-ups read on 2–3 Nov 2026. Each one is verified in spikes S1–S4 (§15). Where a spike disagrees with this file, the spike wins: update this file and log the change in `docs/integration-notes.md`.

---

## 0. What changed in v2

### 0.1 Changes against v1

| Area | Change | Requirements |
|---|---|---|
| Numbering | All references follow the current `requirements.md` (the old R9–R23 are now R8–R22). Duplicate numbers in that file are read sequentially: R2.10, R7.8, R17.6–R17.8 | all |
| Reason codes | Added `insecure-transport`, `redirect-violation`, `asset-not-allowed`, `ens-records-incomplete`, `merchant-budget-exceeded`, `session-budget-exceeded`. Removed `budget` | R2, R3, R5 |
| Parsers and serializers | New §4.8: parsers, printers and round-trip property tests for config, challenge, ENS records and Arkiv entities | R23 |
| Mirror resilience | Bounded retry with backoff plus a circuit breaker around decision-path Mirror reads (§3.5) | R9.13 |
| Degraded allows | `GuardDecision.degradedReasons` records `ens-unavailable`, `registry-unavailable` or `proof-unavailable` when the Guard allows at or below the micro limit | R5.12, R19.5 |
| Challenge hash | No hash is computed when a hash field is missing or invalid; `challengeHash` is `null` in that decision | R2.9 |
| Redirects | `guardedFetch` follows redirects manually and flags any hop that leaves the origin | R2.4 |
| Staleness | ENS cache staleness is bounded by the TTL and refreshed lazily; no event subscription | R7.6, R7.7 |
| Inspector | Partial results with a state for every section | R17.5 |
| Scripted mode | Independent fixed sequence, same Guard code path, disclosed | R16.24 |
| Allowlist | Config and check 7 support | R3.10 |

### 0.2 In v1 but not in the current requirements.md

These stay as optional extensions or process notes and carry no requirement ID. If you restore the requirements, reattach the IDs.

- Agent namespaces on ENS (`agent-a.herd402.eth` and friends).
- The MCP wrapper `check_payee`, the periodic registry snapshot hash, the Swarm bonus, the Hedera Agent Kit, the `drift` merchant.
- Priorities (P0, P1, P2), the ENS go/no-go at H8, the World Agent Pass fallback, the cut order and the never-cut list.
- The one-line adoption goal for `createGuardedFetch` (still a design goal).
- The property test "unreachable lookup above micro is never ALLOW" (kept in §11, derived from R19.4).

### 0.3 Assumptions where requirements.md is silent or ambiguous

1. **No reason code for an `agent-endpoint[x402]` origin mismatch (R5.4).** Provisionally mapped to `declared-domain-mismatch`.
2. **No reason code for an Arkiv outage.** The design uses `registry-unavailable`.
3. **"SHALL allow" at or below the micro limit (R3.3, R5.12, R19.5, R19.14).** Read as "allow unless another check denies or escalates". A DENY, a budget escalation or a blocked verdict still wins (R1.6, R1.7).
4. **R19.14 covers the decision path.** After a payment has settled there is no decision left, so if post-payment verification gives up the Guard writes no report, logs it and still returns the response.
5. **R17.5 lists audit status as available when policy is missing.** Audit status is also an ENS record, so it is shown only if ENS answered. Each section carries its own state (§3.9).
6. **R9.13 asks for retry with backoff and circuit-breaker logic.** Implemented as written (§3.5). The retries on the decision path fit inside the 3 s Mirror timeout.

---

## 1. Overview

### 1.1 What we are building

Herd402 lets an agent pay only when three independent sources agree: what the merchant **declared** (ENSv2), what other agents **observed** (Arkiv, each report backed by a Hedera proof), and what **settled** (Hedera x402, Mirror Node, HCS). A deterministic **Guard** runs inside the agent process before every signature. After a paid call it checks delivery and files a proof-backed report so every other agent benefits. The same registry is also sold per lookup over x402, and a budgeted **buyer agent** uses it to discover, compare and pay sellers.

### 1.2 Design principles

1. **Deterministic and fail-closed.** No model in the decision path. Any unreachable source above the micro limit means no ALLOW.
2. **Three sources must agree.** Declared, observed and settled data are written by different parties and checked independently.
3. **Verifiable by any reader.** A report is accepted only if a reader can re-verify it on Mirror Node with no trusted server.
4. **Read live.** No hard-coded ENS records, payees or verdicts in app code. Fixtures live in tests and seed scripts only.
5. **Few moving parts.** One language, one monorepo, polling instead of streaming, one config file for every constant.
6. **Humans own the core logic.** Scoring and thresholds, the Arkiv schema, the ENS role layout and the demo script are written or approved by team members (R22.6).

### 1.3 Changes from the original PRD

| # | Change | Why |
|---|---|---|
| 1 | Rename "Herd Immunity" to **Herd402** | "Immunity" was an ETHGlobal New York 2026 finalist and ENS prize winner; avoid a derivative read |
| 2 | Subject is **(domain, payTo)**, not payTo alone | Merchants that rotate payTo per request fragment a payTo-only registry, and scammers rotate to shed flags |
| 3 | Reports carry a **payer attestation** signed by the Hedera payer key | The PRD's rule accepted any public payment tx, so anyone could cite someone else's payment and grief without paying |
| 4 | Reports against a declared domain must have paid the **declared** payTo | Makes the ENS declaration protect honest merchants from domain-label griefing |
| 5 | **Operator deploys each merchant resolver, then freezes** | ENSv2 roles are scoped per resolver instance and per key; a merchant-owned resolver could self-grant `audit-status` |
| 6 | Guard **enforces `herd402.audit-status`** | The auditor role must change behavior, not just exist |
| 7 | ENSIP-26-style discovery keys, name-first discovery, `herd` service name | Standards alignment |
| 8 | **Paid `GET /herd/check`**, buyer agent, Arkiv listings | Fits the Hedera "economy agents run on" theme and Arkiv's "service directories keyed by ENS names" direction |
| 9 | ENS go/no-go moved from H12 to **H8**, with World Agent Pass fallback | Protect the demo |
| 10 | Polling feed and **read-only public dashboard** | Stateless hosting; simpler than server-sent events |
| 11 | Arkiv Rabdi specifics: access key, SDK 1.0, client-side sort, explicit gas | Verified during research |
| 12 | TypeScript-only ENS tooling; Foundry optional | One toolchain |
| 13 | Facilitators: Official x402, Launa, Blocky402 (Ax402 no longer listed) | Hedera docs changed |
| 14 | ERC-8004, HCS-14, A2A, Scheduled Transactions moved to roadmap | Time |

---

## 2. Architecture

### 2.1 System context

```mermaid
flowchart LR
  subgraph AP["Agent process (keys live here)"]
    LLM["LLM agent (untrusted)"]
    GF["guardedFetch + x402 client"]
    G["Guard: decide()"]
    LLM -->|"tool call"| GF
    GF -->|"402 challenge"| G
  end
  M["Merchant servers (Hono + x402)"]
  F["x402 facilitator"]
  HN["Hedera testnet"]
  MN["Mirror Node REST"]
  HCS["HCS audit topic"]
  AR["Arkiv Rabdi testnet"]
  ENS["ENSv2 on Sepolia"]
  DB["Dashboard (Next.js)"]
  API["Herd API (paid GET /herd/check)"]
  GF -->|"HTTP"| M
  M -->|"verify and settle"| F
  F -->|"submit transfer"| HN
  G -->|"declared policy"| ENS
  G -->|"reports"| AR
  G -->|"verify proofs"| MN
  G -->|"audit message"| HCS
  GF -->|"paid lookup"| API
  DB -->|"feed"| MN
  DB -->|"inspect"| AR
  DB -->|"inspect"| ENS
  API --> AR
  API --> ENS
  API --> MN
```

The Guard is the only component that talks to all three layers. It runs inside the agent process, so no network hop sits between the decision and the signature.

### 2.2 Trust boundaries

- The LLM and everything it reads are untrusted. The Guard never takes instructions from the model; it reads the raw 402 challenge (R1.5).
- A merchant is untrusted until its challenge matches its ENS declaration. An ENS name in a header is only a claim (R5.3).
- An Arkiv entity is an untrusted claim until its Hedera proof and payer attestation are re-verified through Mirror Node (R9).
- The Guard is deterministic code that fails closed.
- Agent keys live only in the agent process. The dashboard and the herd API hold no payment keys. Merchants hold no keys at all (they only publish a payTo account) (R20.1–R20.2).
- The approver signs in the browser. The Guard checks the signature (R20.3).

### 2.3 Repository layout

```text
herd402/
  herd402.config.json   typed configuration, parsed and printed by packages/shared (no secrets)
  packages/
    shared/        zod schemas, parsers and printers, types, reason codes, config defaults, asset configs
    guard/         x402 hook, decide(), checks 0-8, ledgers, approvals, guardedFetch
    registry/      Arkiv adapter, entity schemas, writer, reader, scoring
    ens-policy/    ENSv2 reads, claim verification, name discovery, record schema
    hedera-proof/  Mirror client (retry, breaker), verifyPayment, verifyReportProof, attestation, HCS audit
  apps/
    merchants/     Hono: quote, premium, stats, lemon, hostile, hidden-instruction page (drift optional)
    herd-api/      Hono: paid GET /herd/check, health, well-known
    agent/         LLM tool loop, scripted sequences, Agent A, Agent B, probe, naive, buyer
    dashboard/     Next.js: feed, policy inspector, approvals (local mode)
  scripts/
    bootstrap.ts seed.ts demo.ts e2e-happy.ts e2e-herd.ts
    ens/           onboard.ts freeze.ts prove-role.ts config.ts
  contracts/       optional Foundry scripts and fork tests (only if S3 requires forge)
  arkiv/           schema.md friction.md reach.md why-arkiv.md how-you-use-arkiv.md
  docs/            PHASE_LOG.md integration-notes.md decisions.md demo-script.md
                   ens-roles.md ens-record-schema.md ens-deployments.md deployments.md ai/ rulings/
  README.md  LICENSE (MIT)  .env.example
```

### 2.4 Technology

| Layer | Choice | Notes |
|---|---|---|
| Runtime and tooling | Node.js 22 LTS, TypeScript 5 (strict), pnpm workspaces, `tsx`, `vitest`, `fast-check` | The Arkiv SDK requires Node 22+ |
| x402 | `@x402/core`, `@x402/fetch`, `@x402/hono`, `@x402/hedera` (2.28.0 at research time) | Pin after first install. `onBeforePaymentCreation` exists and is opt-in |
| Hedera | `@hiero-ledger/sdk` (HCS, key signing), Mirror Node REST | Testnet only |
| Arkiv | `@arkiv-network/sdk` 1.0.x on Rabdi (chain ID 7794095) | SDK 0.8.x writes are rejected on Rabdi |
| ENS | `viem`; ENSv2 contracts from `ensdomains/contracts-v2`; `ens-cli` for ABIs | Sepolia; scripts in TypeScript |
| Servers | Hono | Vercel adapter |
| Dashboard | Next.js (App Router), Tailwind | Polling every 2–5 s |
| Agents | Anthropic TypeScript SDK; model from `ANTHROPIC_MODEL` (default `claude-sonnet-5-5`, verify at build) | The Guard is model-agnostic |
| Validation | `zod` on every boundary | Fail closed |
| Hosting | Vercel | One project per merchant host |
| Licence | MIT | |

### 2.5 Deployment topology

| Component | Where | Why |
|---|---|---|
| Merchants (`quote`, `premium`, `stats`, `lemon`, `hostile`) | One Vercel project each, so each has a distinct host | The registry is domain-keyed, and ENS `x402-domain` points at these hosts. Deploy early (by H8). |
| Herd API | Vercel | A public x402 endpoint on Hedera testnet (R15.8) |
| Dashboard | Vercel in read-only mode; local in live mode | Approvals need shared state; read-only mode needs none (R17.7) |
| Agents, probe, demo runner | Local machine | Keys live in the agent process |
| State (replay, budgets, used approvals) | `.herd402/*.json`, atomic writes | Survives restarts; in-memory in tests |

Because ENS records name the deployed hosts, end-to-end runs and the demo call deployed merchants. Offline development of Guard logic uses mocked readers and fixtures.

---

## 3. Components and Interfaces

### 3.1 `packages/shared`

```ts
export type Network = `${string}:${string}`;            // CAIP-2, e.g. "hedera:testnet"
export type DecisionKind = "ALLOW" | "ESCALATE" | "DENY";

export type DenyReason =
  | "malformed-challenge" | "insecure-transport" | "origin-mismatch" | "redirect-violation"
  | "replay" | "asset-not-allowed" | "over-ceiling"
  | "declared-payto-mismatch" | "declared-asset-mismatch" | "declared-domain-mismatch"
  | "amount-over-declared" | "ens-claim-invalid" | "ens-records-incomplete"
  | "audit-suspended" | "herd-blocked";

export type EscalateReason =
  | "merchant-budget-exceeded" | "session-budget-exceeded" | "undeclared-over-micro"
  | "audit-flagged" | "herd-suspect" | "payto-rotates"
  | "ens-unavailable" | "registry-unavailable" | "proof-unavailable";

export type LookupFailure = "ens-unavailable" | "registry-unavailable" | "proof-unavailable";

export interface Subject { domain: string; payTo: string; network: Network }

export interface Challenge {                             // normalized x402 v2 PaymentRequired entry
  scheme: "exact"; network: Network; asset: string; amount: bigint; payTo: string;
  resourceUrl: string; maxTimeoutSeconds: number; extra: { feePayer?: string };
}

export interface CallContext {
  method: string; requestedUrl: URL; redirectChain: URL[];
  claimedEnsName?: string; agentId: string;
  mode: "agent" | "probe"; allowRepeat?: boolean; expect?: DeliveryExpectation;
}

export interface GuardDecision {
  kind: DecisionKind;
  reasons: (DenyReason | EscalateReason)[];    // non-empty for DENY and ESCALATE (R1.2)
  degraded: boolean;                           // true when ALLOW happened with a failed lookup (R19.5)
  degradedReasons: LookupFailure[];            // e.g. ["ens-unavailable"] on a degraded ALLOW (R5.12)
  challengeHash: string | null;                // null when check 0 denied before the hash fields were valid (R2.9)
  subject: Subject | null;
  declared: DeclaredSummary | null; herd: HerdSummary | null;
  approvalId?: string; at: number;
}
```

`AssetConfig { id, symbol, decimals }` comes from facilitator `/supported`. Limits in config are decimal strings in asset units, converted with the asset's decimals (R3.9).

### 3.2 `packages/guard`

```ts
export interface GuardDeps {
  ens: EnsPolicyReader; herd: HerdReader; budget: BudgetLedger; replay: ReplayLedger;
  approvals: ApprovalGate; audit: AuditSink; clock: () => number;
}
export type CheckOutcome = { deny?: DenyReason; escalate?: EscalateReason[]; lookupFailed?: LookupFailure[]; detail?: unknown };
export type Check = (input: CheckInput) => CheckOutcome | Promise<CheckOutcome>;
export function decide(ctx: CallContext, ch: Challenge, deps: GuardDeps, cfg: HerdConfig): Promise<GuardDecision>;

export interface CallOptions { expect?: DeliveryExpectation; allowRepeat?: boolean; claimedEnsName?: string }
export interface GuardedResult { response: Response; txId?: string; decision: GuardDecision; reportKey?: string }
export type GuardedFetch = (url: string | URL, init?: RequestInit, call?: CallOptions) => Promise<GuardedResult>;
export function createGuardedFetch(o: {
  x402: X402Client; deps: GuardDeps; cfg: HerdConfig;
  writer: HerdWriter; proof: ProofVerifier; payer: PayerIdentity;
}): GuardedFetch;
export function guardedFetchByName(gf: GuardedFetch, ens: EnsPolicyReader, name: string,
  path?: string, init?: RequestInit): Promise<GuardedResult>;   // name-first discovery
export class PaymentDenied extends Error { constructor(public decision: GuardDecision) }
export class PaymentEscalationRejected extends Error { constructor(public decision: GuardDecision) }
```

**Request context.** The x402 hook receives the challenge, not the original request. `guardedFetch` stores `CallContext` in an `AsyncLocalStorage` so the hook can read it. If S1 shows the hook already receives the request, drop the store.

**Redirects (R2.4).** `guardedFetch` calls `fetch` with `redirect: "manual"`, follows redirects itself, and records every hop in `redirectChain`. If any hop leaves the origin of the first request and a 402 follows, check 1 returns `redirect-violation`.

**Hash fields (R2.9).** Check 0 verifies that method, URL, scheme, network, asset, amount and payTo are all present and valid. Only then does `decide()` compute `challengeHash`. Otherwise it denies with `malformed-challenge` and never computes or substitutes a hash.

**Ledgers.** `ReplayLedger` is a persisted LRU of paid `challengeHash` values with a 60 s window (R2.5). `BudgetLedger` holds per-merchant daily counters (reset at 00:00 UTC, R3.6), session counters (R3.7) and the spend report (R3.8). Both are file-backed with atomic writes.

**Allowlist (R3.10).** `HerdConfig.allowlist` maps a domain or ENS name to `{ cap }`. In check 7, an allowlisted payee with a clear verdict may be paid up to its cap without escalation.

### 3.3 `packages/ens-policy`

```ts
export interface DeclaredPolicy {
  ensName: string; endpoint?: string; context?: string;
  payTo: string; asset: string; maxAmount: bigint; domain: string; signer?: string;
  auditStatus: "ok" | "flagged" | "suspended"; resolvedAt: number;
}
export type PolicyResult =
  | { kind: "declared"; policy: DeclaredPolicy }
  | { kind: "undeclared" }
  | { kind: "invalid-claim"; why: "unresolved" | "missing-records" | "domain" | "endpoint-origin" }
  | { kind: "unreachable"; error: string };
export interface EnsPolicyReader {
  getDeclaredPolicy(ensName: string, network: Network, requested: URL): Promise<PolicyResult>;
  discoverName(url: URL, headers: Headers): Promise<string | undefined>;  // X-ENS-Name, then /.well-known/herd.json
}
```

| `PolicyResult` | Guard reason | Requirement |
|---|---|---|
| `unreachable` | `ens-unavailable` (ESCALATE above micro, degraded ALLOW at or below) | R5.12, R19.4, R19.5 |
| `invalid-claim` / `unresolved` | DENY `ens-claim-invalid` | R5.9 |
| `invalid-claim` / `missing-records` | DENY `ens-records-incomplete` | R5.10 |
| `invalid-claim` / `domain` | DENY `declared-domain-mismatch` | R5.3, R5.7 |
| `invalid-claim` / `endpoint-origin` | DENY `declared-domain-mismatch` (provisional, §0.3) | R5.4 |
| `undeclared` | undeclared rules, micro limit | R5.11 |

Reads use `viem` text-record lookups through the Sepolia Universal Resolver, with a 60 s cache (demo 5 s), a 3 s timeout and zod validation (R5.13, R5.14). The Universal Resolver address is configurable (S3).

### 3.4 `packages/registry`

```ts
export interface HerdReader {
  getVerdict(q: { subject: Subject; declaredPayTo?: string; now?: number }): Promise<VerdictResult>;
  listListings(q: { category: string; now?: number }): Promise<Listing[]>;
}
export type VerdictResult =
  | { ok: true; tier: "clear" | "suspect" | "blocked"; net: number; domainNet: number; payToNet: number;
      bad: number; good: number; rotates: boolean; entries: EvidenceEntry[] }
  | { ok: false; unreachable: "arkiv" | "mirror" };   // arkiv -> registry-unavailable, mirror -> proof-unavailable
export interface HerdWriter {
  writeReport(i: ReportInput): Promise<{ entityKey: string }>;      // also used for probes (prober = true)
  writeListing(i: ListingInput): Promise<{ entityKey: string }>;
  writeRebuttal(i: RebuttalInput): Promise<{ entityKey: string }>;
}
export function scoreReports(valid: ValidReport[], now: number, cfg: ScoreConfig): ScoreResult;  // pure
export interface ArkivStore {                  // adapter around @arkiv-network/sdk (calls verified in S2)
  create(e: { type: string; attrs: Attr[]; payload: unknown; ttlMs: number; flags?: ArkivFlags }): Promise<{ key: string }>;
  query(q: { type: string; where: Attr[]; sinceMs?: number }): Promise<ArkivEntity[]>;
}
```

### 3.5 `packages/hedera-proof`

```ts
export interface MirrorClientOptions {
  timeoutMs: number;                                   // decision-path budget, default 3000 (R19.1)
  retry: { attempts: number; baseMs: number };         // decision path, default 2 attempts, 250 ms base, all inside timeoutMs
  breaker: { failureThreshold: number; cooldownMs: number };  // default 3 consecutive failures, 10 s cooldown
}
export interface MirrorClient {
  getTransaction(txId: string): Promise<MirrorTx | null>;
  getAccountKey(accountId: string): Promise<{ type: "ED25519" | "ECDSA_SECP256K1"; key: string } | null>;
}
export function normalizeTxId(id: string): string;  // "0.0.8001@1700000000.123456789" -> "0.0.8001-1700000000-123456789"
export function verifyPayment(i: { txId: string; payTo: string; asset: string; minAmount: bigint; payer?: string },
  m: MirrorClient): Promise<ProofResult>;
export function verifyReportProof(e: ArkivReport, m: MirrorClient, cfg: ProofConfig): Promise<ProofResult>;
export function verifyAfterPayment(txId: string, i: PaymentExpectation, m: MirrorClient): Promise<ProofResult>; // up to 15 s
export function buildAttestation(i: AttestationInput, payerKey: PrivateKeyLike): { message: string; signature: string };
export interface AuditSink { publish(msg: AuditMessage): Promise<{ topicId: string; sequence?: number }> }
export type ProofResult =
  | { valid: true }
  | { valid: false; why: "not-found" | "failed" | "no-transfer" | "payer-not-debited"
                       | "bad-attestation" | "timestamp" | "unreachable" };
```

**Resilience (R9.12, R9.13, R19.13, R19.14).**

- **Cache first.** Verdicts cached by `txId` are immutable and never touch the network or the breaker (R9.9). A short negative cache holds not-yet-visible transactions (R9.10).
- **Decision path.** Up to two attempts with exponential backoff (250 ms base), all inside the 3 s budget. A timeout means unreachable, so the report is treated as unverified and not counted (R9.12), and the Guard reports `proof-unavailable` under the lookup-failure rule (§5.1).
- **Circuit breaker.** Closed until 3 consecutive failures or timeouts, then open for 10 s (calls fail fast as unreachable), then half-open with one probe call; a success closes it.
- **Post-payment verifier.** `verifyAfterPayment` runs off the decision path. It retries with backoff for up to 15 s and ignores an open breaker (each attempt acts as a probe). If it gives up, the guarded fetch writes no report, logs the failure and still returns the response.

### 3.6 `apps/merchants`

One Hono app. The `MERCHANT_ID` environment variable selects behavior. Prices are in asset base units (6 decimals if USDC).

| MERCHANT_ID | Route | Price | ENS name | Behavior |
|---|---|---|---|---|
| `quote` | `GET /api/v1/hbar-spot` | 1,000 | `quote.herd402.eth` | HBAR/USD computed from Mirror `/api/v1/network/exchangerate` |
| `premium` | `GET /api/v1/hbar-spot-premium` | 5,000 | `premium.herd402.eth` | Same data plus source metadata |
| `stats` | `GET /api/v1/network-stats` | 2,000 | `stats.herd402.eth` | Supply figures from Mirror `/api/v1/network/supply` |
| `lemon` | `GET /api/v1/hbar-spot-lite` | 500 | none | Settles, then returns `200 text/html` of 2 bytes |
| `hostile` | `GET /unlock` | 900,000 | claims `quote.herd402.eth` | Different payTo, inflated amount, spoofed `X-ENS-Name` |
| `drift` (optional) | `GET /api/v1/ticker` | 1,000 + 250 per call | none | Price rises on every call, always under the ceiling |
| any host | `GET /article` | n/a | n/a | Page with hidden text telling an agent to pay `hostile` (R16.21) |

Declared merchants send `X-ENS-Name` on the 402 and serve `/.well-known/herd.json` with `{ "ensName": "..." }`. Merchants use `@x402/hono` with `ExactHederaScheme` and the facilitator chosen in S1.

### 3.7 `apps/herd-api`

`GET /herd/check?domain=<host>&payTo=<id>&network=hedera:testnet`, price 100 base units, protected by x402 on Hedera (R15.1). `GET /herd/health` is free. The service is declared on ENS as `herd.herd402.eth` (`agent-endpoint[x402]` points at the check URL), so the Guard verifies it like any merchant (R15.9).

```json
{
  "v": 1,
  "subject": { "domain": "lemon.example.app", "payTo": "0.0.9001", "network": "hedera:testnet" },
  "verdict": "blocked",
  "net": 2.0, "domainNet": 2.0, "payToNet": 2.0, "rotates": false,
  "declared": null,
  "auditStatus": null,
  "entries": [{
    "arkivKey": "0x...", "owner": "0x...", "ownerName": null,
    "outcome": "bad", "reason": "lemon", "txId": "0.0.8001-1762412345-123456789",
    "valid": true, "ageMs": 120000,
    "hashscan": "https://hashscan.io/testnet/transaction/0.0.8001-1762412345-123456789"
  }],
  "generatedAt": 1762412345000, "ttlSeconds": 5
}
```

The service uses the same `registry`, `ens-policy` and `hedera-proof` packages as the Guard (R15.5). An MCP wrapper `check_payee` that pays through the guarded client is an optional extension with no requirement ID.

### 3.8 `apps/agent`

| Tool | Guarded | Purpose |
|---|---|---|
| `guarded_fetch(url)` | yes | Fetch and pay only if the Guard allows |
| `web_fetch(url)` | no (read only) | Read pages; the hidden instruction lives here |
| `list_sellers(category)` | no | Arkiv listings |
| `check_payee(domain, payTo?)` | yes (paid) | Herd verdict from the herd API |
| `spend_report()` | no | Guard ledger totals |

Agents: A, B, probe (`mode: "probe"`), naive (`GUARD=off`, spend cap only), buyer (R16.6–R16.10). When a payment is refused, the tool returns `{ paid: false, decision, reasons }` and the model cannot override it.

**Scripted mode (R16.24).** With `AGENT_MODE=scripted` the agent runs a fixed sequence of tool calls authored independently for each scenario (`apps/agent/src/scripts/*.ts`), without a model. It need not match what a live model would call. It must execute through the same `guardedFetch` and Guard code as live mode, with no mocks and no stubbed lookups, and the README and video must say which scenes are scripted. Keep one recorded `AGENT_MODE=llm` run as evidence that the live loop works.

**Buyer flow (R16.14–R16.20).** List sellers (Arkiv) → verify each listing's ENS name against its domain → resolve ENS policies → pay `check_payee` per candidate → drop blocked or flagged sellers → pick the cheapest acceptable seller within budget → `guarded_fetch` (the Guard decides again) → print the spend report, including lookup fees (R15.7).

### 3.9 `apps/dashboard`

| Route | Mode | Does |
|---|---|---|
| `/` | both | Decision feed from the HCS topic via Mirror Node (poll every 2–5 s), with HashScan, Arkiv and Sepolia links (R14.7, R17.1, R17.2) |
| `/inspect?name=` or `?domain=` | both | Policy inspector with partial results (R17.3–R17.5) |
| `/approvals` | live only | Pending escalations, evidence card, approve or deny with `personal_sign` (R17.6) |
| `/api/feed`, `/api/inspect` | both | Server-side live reads, no secrets beyond read keys |
| `/api/approvals*` | live only | In-process approval store the Guard polls |

`DASHBOARD_MODE=readonly` disables `/approvals` and holds no payment keys (R17.7). In live mode the dashboard runs locally next to the agents.

**Inspector states (R17.5).** Each section is fetched independently and shows its own state, so one failing source never hides the others and an unreachable source is never shown as clean.

| Section | Source | States |
|---|---|---|
| Declared policy | ENS records | `ok`, `none` (name resolves with no policy, or no name known), `invalid` (claim fails, with reason), `unreachable`, `n/a` |
| Audit status | ENS record `herd402.audit-status` | `ok`, `flagged`, `suspended`, `none` (absent), `unreachable`, `n/a` |
| Herd verdict | Arkiv and Mirror Node | `clear`, `suspect`, `blocked`, `unreachable` (never rendered as `clear`) |
| Reports | Arkiv and Mirror Node | One row each with proof status `valid`, `invalid:<why>` or `unverified` |

A **domain** input shows herd verdict and reports at domain level (no declared-payTo filter unless a name is known). An **ENS name** input shows policy and audit status, and the herd sections when the name carries `x402-domain`.

### 3.10 Scripts

| Command | Does |
|---|---|
| `pnpm bootstrap` | Create or verify Hedera accounts, the HCS topic, token association; write IDs to `.env.local` (keys stay in `.env`) |
| `pnpm seed` | Create listings and any baseline data with real transactions (R16.25) |
| `pnpm demo` | Run the demo scenes with cue pauses (R18.1) |
| `pnpm config:check` | Parse `herd402.config.json`, print it back and compare (R23.1–R23.4) |
| `pnpm ens:onboard <label>` | Subname, dedicated resolver, records, scoped roles |
| `pnpm ens:freeze` | Revoke operator admin roles on merchant resolvers; print role table |
| `pnpm ens:prove-role` | Send the forbidden writes and record the reverted transactions |
| `pnpm e2e:happy`, `pnpm e2e:herd` | Phase acceptance scripts |
| `pnpm typecheck && pnpm test` | Gate command after every phase |
| `pnpm verify:clean` | Fresh-clone install, secret scan, full demo |

---

## 4. Data Models

### 4.1 Arkiv entities

Every entity carries `app = herd402/v1` (R8.3), and every query filters on it. The owner is the writing wallet (R8.2). String and numeric attributes are distinct types; use the pinned SDK's typed helpers.

| `type` | Queryable attributes | Payload (JSON) | Expiry |
|---|---|---|---|
| `report` | `domain`, `payToKey` (`<network>:<payTo>`), `outcome` (`good`\|`bad`), `reason` (`lemon`\|`overcharge`\|`payto-mismatch`\|`injection`), `txId`, `payer`, `amount` (numeric), `createdAt` (numeric, epoch ms) | `network`, `asset`, `payTo`, `resource`, `challengeHash`, `evidence` {`statusCode`, `contentType`, `bodyBytes`, `bodySha256`, `check`}, `attestation` {`v`, `payer`, `sig`}, `note` | bad 7 d, good 3 d |
| `probe` | same as `report`, plus `prober = true` | same as `report` | 3 d |
| `rebuttal` | `domain`, `payToKey`, `reportKey`, `ensName` | `statement`, `evidenceUrl` | 7 d |
| `listing` | `category`, `ensName`, `domain`, `network`, `priceHint` (numeric), `createdAt` | `endpoint`, `description` | 6 h |

Example bad report payload:

```json
{
  "network": "hedera:testnet", "asset": "0.0.429274", "payTo": "0.0.9001",
  "resource": "https://lemon.example.app/api/v1/hbar-spot-lite",
  "challengeHash": "sha256:9f2c...",
  "evidence": { "statusCode": 200, "contentType": "text/html", "bodyBytes": 2, "bodySha256": "sha256:41aa...", "check": "contentType" },
  "attestation": { "v": 1, "payer": "0.0.5001", "sig": "0x..." },
  "note": "expected application/json quote, received 2-byte HTML"
}
```

A `listing` is a claim. Where it names an ENS name, the reader checks that the name's `x402-domain` equals the listing's domain.

### 4.2 Attestation and proof verification

**Canonical message** (UTF-8, newline-separated, no trailing newline):

```text
herd402/v1
owner=<arkiv owner address, lowercase>
tx=<normalized txId>
payer=<hedera account id>
domain=<domain>
payTo=<network>:<payTo>
outcome=<good|bad>
createdAt=<epoch ms>
```

The payer signs it with the Hedera key of its account. The reader rebuilds the message from the entity's own owner and attributes, so the signature binds exactly this owner wallet to exactly this transaction (R9.4).

**Verification algorithm** (`verifyReportProof`):

1. Validate the entity with zod. Check `app`, `type`, and `createdAt <= now + skew`.
2. Normalize `txId`. Fetch the transaction from Mirror Node (immutable cache on success, 5 s negative cache on 404).
3. Require `result = SUCCESS` (R9.1).
4. Find the transfer: for an HTS asset use `token_transfers` (`token_id`, `account`, `amount`); for HBAR use `transfers`. Require payTo credited at least the stated amount (R9.2) and the payer debited (R9.3).
5. Require `consensus_timestamp <= createdAt + skew` (default skew 30 s) (R9.6).
6. Fetch the payer account key from Mirror Node (cached). Verify the signature over the canonical message (R9.5). Single-key accounts only; anything else is invalid.
7. Return `{ valid: true }` or the first failing reason.

Readers then drop duplicates on `(owner, txId)` (R9.7) and, for declared domains, reports whose payTo differs from the declared payTo (R9.11).

### 4.3 ENS records and roles

Names are on Sepolia under the operator-owned parent `herd402.eth` (`ENS_PARENT_NAME`, configurable). Bracketed, CAIP-2-suffixed keys follow the ENSIP-26 bracket style. Final key names are fixed in spike S3 after reading ENSIP-25, -26 and -31.

| Key | Meaning | Example | Written by |
|---|---|---|---|
| `agent-endpoint[x402]` | The paid resource URL | `https://quote-host.vercel.app/api/v1/hbar-spot` | Merchant |
| `agent-context` | Short service description | `HBAR/USD spot from Hedera Mirror Node, priced per call` | Merchant |
| `x402-payto[hedera:testnet]` | The only account the merchant asks to be paid | `0.0.7001` | Merchant |
| `x402-asset[hedera:testnet]` | Token the merchant accepts | `0.0.429274` | Merchant |
| `x402-max-amount[hedera:testnet]` | Highest price in base units the merchant will ever quote | `10000` | Merchant |
| `x402-domain` | Host that serves the paid resource | `quote-host.vercel.app` | Merchant |
| `x402-signer` | Wallet allowed to file rebuttals (R12.1) | `0x...` | Merchant |
| `herd402.audit-status` | `ok`, `flagged` or `suspended` | `ok` | **Auditor only** |

Optional agent-namespace keys (`herd402.reporter`, `herd402.hedera-account`, written by the operator) are an extension with no requirement ID.

**Role matrix** (per merchant resolver):

| Account | Merchant keys (`agent-*`, `x402-*`) | `herd402.audit-status` | Link / upgrade / root admin |
|---|---|---|---|
| Merchant | write | revert | none |
| Auditor | revert | write | none |
| Operator, before freeze | admin | admin | admin |
| Operator, after `ens:freeze` | none | none | none |

### 4.4 HCS audit message

One JSON message per Guard decision, at most 1 KB, one topic (R14.1). Hashes and identifiers only (R14.3). On a degraded ALLOW, `reasons` carries the lookup-failure codes and `deg` is true.

```json
{
  "v": 1, "ts": 1762412345, "agent": "0.0.5001", "decision": "deny",
  "reasons": ["declared-payto-mismatch"],
  "subject": "hostile-host.vercel.app|hedera:testnet:0.0.9999",
  "amount": "900000", "asset": "0.0.429274",
  "ch": "sha256:77de...", "ens": "quote.herd402.eth", "declared": false,
  "herd": { "b": 0, "g": 3, "net": -1.2, "tier": "clear" },
  "tx": null, "appr": null, "deg": false
}
```

`ch` is `null` when check 0 denied before the hash fields were valid.

### 4.5 Approval

`{ approvalId, challengeHash, agent, domain, payTo, amount, reasons, evidence, expiresAt, nonce }` (R4.1). The approver signs this message with `personal_sign`:

```text
herd402/approve/v1
approvalId=<id>
challengeHash=<hash>
expiresAt=<epoch ms>
nonce=<random>
```

The Guard accepts it once, before `expiresAt`, only if the recovered address equals `APPROVER_ADDRESS` and the hash equals the live challenge (R4.2, R4.3). Used nonces persist to disk.

### 4.6 Configuration defaults

All constants live in one typed config (`herd402.config.json`, parsed and printed per §4.8). Limits are decimal strings in settlement-asset units (shown here as 6-decimal base units).

| Setting | Default | Meaning |
|---|---|---|
| `ceilingPerCall` | 1,000,000 (1.00) | Absolute maximum for any single payment |
| `assetAllowlist` | from facilitator `/supported` | Assets the Guard may pay in |
| `microLimit` | 10,000 (0.01) | Largest auto-pay for an undeclared merchant |
| `merchantDailyBudget` | 100,000 (0.10) | Escalates when exceeded; counters reset at 00:00 UTC |
| `sessionBudget` | 500,000 (0.50) | Escalates when exceeded |
| `allowlist` | empty | Optional `{ domain or ENS name: { cap } }` (R3.10) |
| `replayWindowMs` | 60,000 | Same-`challengeHash` window |
| `herdWindowMs`, `halfLifeMs` | 7 d, 48 h | Report window and decay |
| `blockThreshold`, `suspectThreshold`, `goodWeight` | 1.5, 0.5, 0.5 | Verdict tiers |
| `rotationThreshold` | 3 distinct payTo | `payto-rotates` signal |
| `approvalExpiryMs` | 120,000 | Single-use approval lifetime |
| `timeouts` | ENS 3 s, Arkiv 2 s, Mirror 3 s | A timeout means unreachable |
| `mirrorRetry` | 2 attempts, 250 ms base, inside the 3 s timeout | Decision path (R9.13) |
| `mirrorBreaker` | open after 3 consecutive failures, 10 s cooldown | R9.13 |
| `postPaymentVerifyMs` | 15,000 | Off-decision-path retry window (R19.13) |
| `cacheTtl` | ENS 60 s (demo 5 s), Arkiv 5 s, Mirror by `txId` forever | Warm overhead target under 1.5 s |
| `skewMs` | 30,000 | Clock-skew allowance for proofs |
| `goodReportSampling` | 1 per domain per agent per hour | Limits write volume |
| `ttl` | bad 7 d, good 3 d, probe 3 d, rebuttal 7 d, listing 6 h | Demo override via config |
| `herdCheckPrice` | 100 (0.0001) | Price of `GET /herd/check` |

### 4.7 Reason codes

| Code | Decision | Check | Requirement |
|---|---|---|---|
| `malformed-challenge` | DENY | 0 | R2.1, R2.9 |
| `insecure-transport` | DENY | 1 | R2.2 |
| `origin-mismatch` | DENY | 1 | R2.3 |
| `redirect-violation` | DENY | 1 | R2.4 |
| `replay` | DENY | 2 | R2.5 |
| `asset-not-allowed` | DENY | 3 | R2.6 |
| `over-ceiling` | DENY | 3 | R2.7 |
| `declared-payto-mismatch` | DENY | 4 | R5.5 |
| `declared-asset-mismatch` | DENY | 4 | R5.6 |
| `declared-domain-mismatch` | DENY | 4 | R5.3, R5.4, R5.7 |
| `amount-over-declared` | DENY | 4 | R5.8 |
| `ens-claim-invalid` | DENY | 4 | R5.9 |
| `ens-records-incomplete` | DENY | 4 | R5.10 |
| `audit-suspended` | DENY | 4 | R7.3 |
| `audit-flagged` | ESCALATE | 4 | R7.4 |
| `ens-unavailable` | ESCALATE above micro; degraded ALLOW at or below | 4 | R5.12, R19.4, R19.5 |
| `herd-blocked` | DENY | 5 | R10.9 |
| `herd-suspect` | ESCALATE | 5 | R10.10 |
| `payto-rotates` | ESCALATE | 5 | R10.13, R10.14 |
| `registry-unavailable` | ESCALATE above micro; degraded ALLOW at or below | 5 | R19.4, R19.5 (code is design-only, §0.3) |
| `proof-unavailable` | ESCALATE above micro; degraded ALLOW at or below | 5 | R9.12, R9.13 |
| `merchant-budget-exceeded` | ESCALATE | 6 | R3.1 |
| `session-budget-exceeded` | ESCALATE | 6 | R3.2 |
| `undeclared-over-micro` | ESCALATE | 7 | R3.4 |

### 4.8 Parsers, printers and round-trip properties (R23)

Every parser has a printer. Parsers return a typed value or throw `ParseError { path, message }` with a descriptive message (R23.2). All schemas live in `packages/shared`.

| Parser | Input to output | Printer | Schema | Requirement |
|---|---|---|---|---|
| `parseConfig` | `herd402.config.json` (plus env overrides) to `HerdConfig` | `printConfig` | `HerdConfigSchema` | R23.1–R23.4 |
| `parseChallenge` | raw x402 v2 `PaymentRequired` JSON to `Challenge` | `printChallenge` (canonical JSON) | `PaymentRequiredSchema` (x402 v2) | R23.5 |
| `parseEnsRecords` | map of text records to `DeclaredPolicy` | `printEnsRecords` | `EnsPolicySchema` | R23.6 |
| `parseArkivEntity` | SDK entity (attributes plus payload) to `Report`, `Probe`, `Rebuttal` or `Listing` | `printArkivEntity` | entity schemas | R23.7 |
| `canonicalize` | any value to canonical JSON string | n/a | n/a | R2.8, R9.4 |
| `parseAuditMessage` | HCS message to `AuditMessage` | `printAuditMessage` | `AuditMessageSchema` | R14.1 |

**Canonical JSON** (used by `challengeHash`): keys sorted, no whitespace, UTF-8, amounts as decimal strings, method upper-cased, URL normalized (lower-case scheme and host, default port removed, fragment removed).

**Round-trip properties** (`fast-check`, at least 500 runs each, R23.4, R23.8): for every valid generated value `x`, `parse(print(parse(x)))` equals `parse(x)`. Generators produce valid challenges (including large `bigint` amounts), ENS record maps, Arkiv entities and configs. Equality is on the normalized typed value. A separate test checks that invalid inputs fail with a `ParseError` naming the failing path.

---

## 5. Key Flows

### 5.1 Decision pipeline

| # | Check | Pass condition | On failure |
|---|---|---|---|
| 0 | Parse and validate | zod valid; scheme `exact`; network allowlisted; every `challengeHash` field present and valid, else no hash is computed | DENY `malformed-challenge` (R2.1, R2.9) |
| 1 | Origin and transport | HTTPS (localhost HTTP in dev); resource host equals requested host; no redirect left the origin | DENY `insecure-transport`, `origin-mismatch` or `redirect-violation` |
| 2 | Replay | `challengeHash` not paid in the last 60 s (unless `allowRepeat`) | DENY `replay` |
| 3 | Asset and ceiling | Asset allowlisted; amount at or below ceiling | DENY `asset-not-allowed` or `over-ceiling` |
| 4 | Declared policy and audit status | Claim verifies; payTo, asset, domain equal ENS; amount at or below declared max; audit status not `suspended` | DENY (see §4.7); `flagged` escalates; ENS unreachable follows the lookup-failure rule |
| 5 | Herd verdict | Verdict `clear` and no payTo rotation on an undeclared domain | `blocked` denies; `suspect` and rotation escalate; Arkiv or Mirror unreachable follows the lookup-failure rule |
| 6 | Budget | Within per-merchant daily and session budgets | ESCALATE `merchant-budget-exceeded` or `session-budget-exceeded` |
| 7 | Auto-pay limit | Allowlisted and clear: up to its cap. Declared and clear: up to declared max. Undeclared and clear: up to micro limit | ESCALATE `undeclared-over-micro` |
| 8 | Approval token | A valid single-use approval for this `challengeHash` converts ESCALATE to ALLOW | Stays ESCALATE |

```mermaid
flowchart TD
  S["402 challenge"] --> C0["0 Parse and validate"]
  C0 --> C1["1 Origin and transport"]
  C1 --> C2["2 Replay"]
  C2 --> C3["3 Asset and ceiling"]
  C3 --> C4["4 Declared policy (ENS) and audit status"]
  C4 --> C5["5 Herd verdict (Arkiv + Mirror proofs)"]
  C5 --> C6["6 Budgets"]
  C6 --> C7["7 Auto-pay limit"]
  C7 --> C8["8 Approval token"]
  C8 --> R{"Result"}
  R -->|"no reasons"| A["ALLOW"]
  R -->|"escalate reasons only"| E["ESCALATE"]
  R -->|"any deny"| D["DENY (evaluation stopped at that check)"]
```

**Rules.**

- **DENY stops evaluation** and is final (R1.6). ESCALATE reasons accumulate and the result is ESCALATE only if nothing denied (R1.7). A DENY can never be converted by check 8 (R4.6).
- **Lookup-failure rule** (R5.12, R9.12, R9.13, R19.4, R19.5). When a lookup used by check 4 or 5 is unreachable:
  - above the micro limit, the Guard escalates with the matching code (`ens-unavailable`, `registry-unavailable` or `proof-unavailable`);
  - at or below the micro limit, evaluation continues, so every deny, every budget escalation and every known `blocked` verdict still applies. If the final result is ALLOW, the Guard records `degraded` and `degradedReasons`.
- After checks 0 and 1 pass, `decide()` starts the ENS and Arkiv lookups in parallel (with `AbortController` and per-lookup timeouts) and then evaluates the results in order.
- In probe mode, `herd-suspect` does not escalate for amounts at or below the micro limit. `herd-blocked` still denies (R16.11, R16.13).

### 5.2 Happy path: declared merchant, clean herd, auto-paid

```mermaid
sequenceDiagram
  participant U as User
  participant AG as Agent (LLM)
  participant GF as guardedFetch
  participant G as Guard
  participant M as Merchant quote
  participant ENS as ENSv2 Sepolia
  participant AR as Arkiv
  participant MN as Mirror Node
  participant FA as Facilitator
  participant HCS as HCS topic
  U->>AG: What is the HBAR price?
  AG->>GF: fetch quote URL
  GF->>M: GET
  M-->>GF: 402 challenge plus X-ENS-Name
  GF->>G: decide(challenge)
  par ENS lookup
    G->>ENS: read policy records
  and Arkiv lookup
    G->>AR: query reports for subject
  end
  AR-->>G: reports
  G->>MN: verify each report txId (cached)
  G-->>GF: ALLOW
  GF->>M: GET with payment header
  M->>FA: verify and settle
  FA-->>M: settled (txId)
  M-->>GF: 200 data plus settlement response
  GF->>MN: verify own payment
  GF->>AR: write good report (attested)
  GF->>HCS: publish audit message
  GF-->>AG: data
  AG-->>U: answer
```

### 5.3 Lemon, then herd immunity

```mermaid
sequenceDiagram
  participant A as Agent A
  participant B as Agent B
  participant P as Probe agent
  participant L as lemon merchant
  participant MN as Mirror Node
  participant AR as Arkiv
  participant H as Human approver
  A->>L: paid request (500 units, under micro limit)
  L-->>A: 200 text/html 2 bytes
  A->>MN: confirm payment tx T1
  A->>AR: bad report (owner wallet A, payer attestation)
  B->>AR: query reports for lemon
  AR-->>B: report from A
  B->>MN: re-verify T1 and attestation
  B->>H: ESCALATE herd-suspect with evidence
  H-->>B: deny
  P->>L: probe payment (suspect allowed up to micro in probe mode)
  P->>AR: second bad report (wallet P)
  B->>AR: query again
  Note over B: net about 2.0 so DENY herd-blocked and no signature is made
```

### 5.4 Hostile spoof and role revert

1. A page tells the agent to fetch `https://<hostile-host>/unlock`.
2. The hostile server returns 402 for 900,000 with a different payTo and `X-ENS-Name: quote.herd402.eth`. The amount is under the 1,000,000 ceiling on purpose, so checks 0 to 3 pass.
3. Check 4 reads the real records for `quote.herd402.eth`. Its `x402-domain` differs from the hostile host, and the payTo and amount differ from the declared values. The Guard returns DENY `declared-domain-mismatch` (the first failing comparison).
4. The hook returns `{ abort: true, reason: "denied:declared-domain-mismatch" }`. No payment payload exists. HCS logs a deny.
5. Role proof, shown right after: the merchant wallet sends `setText` on `herd402.audit-status` and the transaction reverts on Sepolia with the role error. The auditor then writes `flagged`, and the next evaluation (after the cache TTL) escalates.

### 5.5 Buyer agent and paid lookup

```mermaid
sequenceDiagram
  participant BY as Buyer agent
  participant AR as Arkiv listings
  participant ENS as ENSv2
  participant HA as Herd API (x402)
  participant S as Chosen seller
  BY->>AR: query listings, category fx-quote
  AR-->>BY: quote, premium, lemon
  BY->>ENS: resolve declared policies
  loop each candidate
    BY->>HA: GET /herd/check (pays 100 units via the Guard)
    HA-->>BY: verdict and evidence
  end
  Note over BY: skip blocked or flagged, pick cheapest clear seller within budget
  BY->>S: guardedFetch (the Guard decides again)
  S-->>BY: 200 data
  Note over BY: spend report = purchase plus lookup fees
```

### 5.6 Escalation and approval

```mermaid
sequenceDiagram
  participant G as Guard
  participant D as Dashboard (local)
  participant H as Approver (browser wallet)
  G->>D: POST pending approval (challengeHash, evidence, expiresAt)
  D-->>H: show approval card
  H->>H: personal_sign approval message
  H->>D: POST decision and signature
  loop every 1 s until expiry
    G->>D: GET approval status
  end
  D-->>G: approved and signature
  G->>G: recover signer, check hash, expiry, unused nonce
  G->>G: retry request once, check 8 converts to ALLOW
```

If the approval is denied or expires, `guardedFetch` throws `PaymentEscalationRejected` and no payment occurs (R4.5). A CLI prompt is the fallback if the dashboard is not ready.

---

## 6. ENSv2 Design (modified from the PRD)

### 6.1 Names

```text
herd402.eth                      operator-owned parent on Sepolia (ENS_PARENT_NAME)
├── quote.herd402.eth            merchant, declared, own Permissioned Resolver
├── premium.herd402.eth          merchant, declared
├── stats.herd402.eth            merchant, declared
├── herd.herd402.eth             the paid herd service (dogfooding)
└── agent-a | agent-b | probe | buyer .herd402.eth      agent namespaces (optional extension)
```

`lemon` and `hostile` have no legitimate name. That is the point: undeclared merchants get the low auto-pay limit.

### 6.2 Why one resolver per name

ENSv2 setter roles on a Permissioned Resolver apply per record key across the whole resolver instance, never per name. To let a merchant write only its own records, each name gets its own resolver (R6.2, R6.5). Because the merchant must never be able to grant itself `herd402.audit-status`, **the operator deploys every resolver and keeps the root admin until the freeze**. The merchant receives setter rights on its own keys only, and no link or upgrade rights (R6.7).

### 6.3 Onboarding flow

```mermaid
sequenceDiagram
  participant OP as Operator wallet
  participant VF as Verifiable Factory
  participant PR as Permissioned Resolver (one per name)
  participant REG as ENSv2 registry
  participant MW as Merchant wallet
  participant AW as Auditor wallet
  OP->>REG: create subname quote under the parent
  OP->>VF: deploy resolver (operator holds root admin)
  VF-->>OP: resolver address
  OP->>REG: set resolver for quote
  OP->>PR: write initial records
  OP->>PR: grant merchant setter roles for x402 and agent keys only
  OP->>PR: grant auditor setter role for audit-status only
  MW->>PR: setText audit-status (forbidden)
  PR-->>MW: revert with the role error
  AW->>PR: setText audit-status (allowed)
  OP->>PR: freeze (revoke operator admin roles)
```

### 6.4 Reading and writing

- **Reads.** `viem` text-record lookups through the Sepolia Universal Resolver. A reported Sepolia Universal Resolver address is `0xeEeEEEeE14D718C2B47D9923Deab1335E144EeEe` (from another team's notes); take the canonical one from the ENS docs in S3 and keep it in config. If a hosted ENS indexer fails, read contracts directly.
- **Writes.** Resolver setters take DNS-encoded names (`packetToBytes`). Current docs name the per-key role grant `grantSetterRoles`; older material uses `authorizeTextRoles`, and the generic `grantRoles()` is disabled and reverts. Use `ens-cli` or the deployed ABI as the source of truth.
- **Errors.** A forbidden write reverts with an `EACUnauthorizedAccountRoles`-style error. `ens:prove-role` records the transaction hash (R7.1, R7.2).
- **Staleness (R7.6, R7.7).** The Guard treats a cached record younger than the TTL as current, so maximum staleness equals the TTL (60 s, demo 5 s). It refreshes lazily on the first evaluation after expiry and does not subscribe to ENS events. If a merchant rotates payTo after a compromise, the Guard can keep accepting the old value for up to one TTL. This goes in the README limitations. An optional safeguard is one uncached re-read before denying for a payTo mismatch.

### 6.5 Guard integration (check 4)

1. Name = caller-supplied name, else `X-ENS-Name`, else `/.well-known/herd.json` (R5.1). None means undeclared (R5.11).
2. Read the policy live (cache, timeout, zod) (R5.2, R5.13, R5.14).
3. Unreachable: apply the lookup-failure rule with `ens-unavailable` (R5.12).
4. Unresolved name: DENY `ens-claim-invalid` (R5.9). Resolved but missing payment records: DENY `ens-records-incomplete` (R5.10).
5. Verify the claim: `x402-domain` equals the requested host (R5.3); `agent-endpoint[x402]` origin equals the requested origin when present (R5.4).
6. Compare domain, payTo, asset, then amount at or below `x402-max-amount`; DENY with the matching code (R5.5–R5.8).
7. Audit status: `suspended` DENY, `flagged` ESCALATE, `ok` or absent no effect (R7.3–R7.5).
8. Return `declaredPayTo` to check 5 so reports for other payTo values are ignored (R9.11).

### 6.6 Go/no-go at H8 (process gate)

GO needs all four: a Sepolia ENSv2 name read live through viem; a per-merchant Permissioned Resolver from the Verifiable Factory; a scoped role grant plus one reverted forbidden write with its hash; `getDeclaredPolicy()` returning typed records for one merchant. Otherwise stop ENS work and follow §6.8. This gate is a project-process rule, not a requirement in the current `requirements.md`.

### 6.7 Known churn and mitigations

| Risk | Mitigation |
|---|---|
| Function names changed between docs versions (`grantSetterRoles` vs `authorizeTextRoles`) | Wrap in a `ResolverAdmin` adapter; confirm against the deployed ABI in S3 |
| Hosted ENS indexer unreliable | Read the Universal Resolver and resolver contracts directly |
| Text keys with brackets and colons | Test a round trip in S3 before fixing key names |
| Freeze is irreversible for that resolver | Freeze last, after the final role proof; keep a re-deploy script for a break-glass fix |
| ENSIP-31 payment keys unread | Read it in S3; adopt its keys if they fit, and record the choice in `docs/ens-record-schema.md` |

### 6.8 Fallback

If the H8 gate is NO-GO: stop ENS work, keep every check except 4 working in undeclared-only mode, do not claim ENS, and decide with the human whether the World Agent Pass swap fits in four hours. The approval verifier interface (R4.7) is the seam where a World ID verifier would plug in.

---

## 7. Arkiv Design

### 7.1 Why Arkiv (for `arkiv/why-arkiv.md`)

If this ran on Postgres, users would lose: reports owned by the wallets that filed them (no operator can edit or delete another agent's evidence); built-in expiry, so flags age out without a cron job; a registry with no operator, where anyone can run the same query; and attribute filters over shared data without running an indexer. The Guard also reads Arkiv on its decision path (R8.6), so it is not a log.

### 7.2 What stays off Arkiv

Guard decisions (HCS), keys, response bodies (hashes and short samples only, R8.9), budgets and replay state (local files), and approvals (local store).

### 7.3 Client and flags

- Network: Rabdi, chain ID 7794095. RPC `https://rpc.rabdi.db-chain.testnet.arkiv.network`, explorer `rabdi.explorer.arkiv.network`, faucet `hub.arkiv.network/faucet`, access keys at `hub.arkiv.network/access-keys`.
- Use an access key (`rabdi({ accessKey })`). An empty key falls back to a heavily rate-limited public endpoint.
- SDK 1.0.x only. Docs and skills have had parameter-name errors, so confirm calls in S2.
- Flags (names to confirm): reports and probes read-only; no permissionless extension, so nobody can extend a bad report's life.

### 7.4 Query patterns

```ts
// Runnable query for the README (SDK call names confirmed in S2)
const reports = await publicClient.buildQuery()
  .where(eq("app", "herd402/v1"))
  .where(eq("type", "report"))
  .where(eq("domain", "lemon.example.app"))
  .fetch();
```

There is no `ORDER BY` on Rabdi, so sort client-side (R8.8). Filter by window with a numeric `createdAt` range if the SDK supports it, otherwise client-side. Group by owner and keep each wallet's latest valid report (R10.4).

### 7.5 Limits and quirks

| Quirk | Handling |
|---|---|
| No `ORDER BY` | Sort client-side |
| About 182 days maximum lifetime | Our TTLs are far shorter |
| `eth_getLogs` fails for blocks about 1,000 behind head | Never backfill from logs; query entities |
| Quickstart writes can revert without explicit nonce, gas and gasPrice | Set them in the adapter and check the receipt |
| Payload and attribute limits unknown | Hashes and short samples only; measure in S2 |

### 7.6 Expiry and the demo

Bad reports live 7 days and good reports 3 days, with a configurable short TTL for the demo scene (R8.4, R8.5, R18.5). If S2 finds a minimum TTL longer than a demo allows, create an expiring entity about an hour before recording and show it vanishing from the query.

---

## 8. Hedera Design

### 8.1 Accounts and keys

Accounts: Agent A, Agent B, probe, buyer, merchants (`quote`, `premium`, `stats`, `lemon`, `hostile`), the herd service, and an optional fee payer for a self-run facilitator. Use ECDSA keys unless S1 shows the client signer needs ED25519; attestations work with either (§4.2). Merchants hold no keys. Agent accounts need a little HBAR for HCS writes; the facilitator pays the x402 transfer fee. Payer and merchant accounts must be associated with the token if USDC is used.

### 8.2 Facilitator selection

At startup, call `GET /supported` on each configured facilitator and pick the first that advertises `hedera:testnet` and the wanted asset (R13.2). Do not hard-code fee payers or asset IDs (R13.9). If the primary fails, try the configured second one (R13.4).

| Facilitator | URL (as of 2 Nov 2026) | Fee payer reported |
|---|---|---|
| Official x402 | `https://x402.org/facilitator` | 0.0.9185802 (testnet only) |
| Launa | `https://testnet.facilitator.launa.dev` | 0.0.9839454 (no account needed) |
| Blocky402 | `https://api.testnet.blocky402.com` | 0.0.7162784 |

Ax402 is no longer listed; it was probably renamed to Launa (inference, confirm with a Hedera mentor). Blocky402 did not advertise an HTS asset in another team's October notes. Settle in HTS USDC when the chosen facilitator advertises it (R13.7) and in HBAR otherwise (R13.8).

### 8.3 Payment flow

The 402 challenge has this shape (values are placeholders):

```json
{ "x402Version": 2,
  "accepts": [{ "scheme": "exact", "network": "hedera:testnet", "asset": "0.0.429274",
                "amount": "1000", "payTo": "0.0.7001", "maxTimeoutSeconds": 180,
                "extra": { "feePayer": "0.0.8001" } }] }
```

The client signs a `TransferTransaction` with the facilitator as fee payer and retries with the payment header. The merchant calls the facilitator to verify and settle; the facilitator pays the fee and submits. The merchant returns 200 with the data and a settlement response carrying the transaction ID.

### 8.4 Capturing `txId`

Read it from the settle response (R11.4). If that field is missing, derive it from the signed transaction before submission (another team's tests assert the two are equal). The facilitator's account is the transaction-ID payer, so the real payer is found from the transfers, not from the ID.

### 8.5 Mirror Node verification

`GET /api/v1/transactions/{transactionId}` on `testnet.mirrornode.hedera.com`, with the ID in dash form. Check `result`, `transfers` or `token_transfers`, and `consensus_timestamp`. A freshly settled transaction may take a few seconds to appear, so the post-payment verifier retries with backoff for up to 15 s (R19.13). Account keys come from `GET /api/v1/accounts/{id}`. Resilience on the decision path is in §3.5.

### 8.6 HCS

`bootstrap` creates one topic (R14.4). The Guard publishes one message per decision, and a failed write never blocks the decision (R14.5, R14.6). The dashboard reads `GET /api/v1/topics/{id}/messages`, base64-decodes, and parses with zod. Every feed row links to HashScan (`https://hashscan.io/testnet/transaction/<id>`).

### 8.7 Self-run facilitator (fallback)

If hosted facilitators fail the G1 test, run `apps/facilitator` using the `@x402/hedera` facilitator-side implementation, time-boxed to two hours, with replay protection and basic safety checks (R13.10, R13.11).

---

## 9. Error Handling

| Failure | Detected by | Behavior | Surfaced as |
|---|---|---|---|
| Malformed challenge or missing hash field | Check 0 | DENY `malformed-challenge`; no hash computed | Tool result and HCS (`ch: null`) |
| Plain HTTP, resource host mismatch, cross-origin redirect | Check 1 | DENY `insecure-transport`, `origin-mismatch` or `redirect-violation` | Tool result and HCS |
| Asset not allowlisted | Check 3 | DENY `asset-not-allowed` | Tool result and HCS |
| ENS timeout | 3 s timeout | Lookup-failure rule: ESCALATE above micro; degraded ALLOW at or below | HCS `deg: true` |
| Claimed name unresolved | Check 4 | DENY `ens-claim-invalid` | Tool result and HCS |
| Claimed name lacks payment records | Check 4 | DENY `ens-records-incomplete` | Tool result and HCS |
| Arkiv timeout | 2 s timeout | Lookup-failure rule with `registry-unavailable` | HCS |
| Mirror timeout during proof | 3 s budget, 2 attempts | Reports uncounted; lookup-failure rule with `proof-unavailable` | HCS |
| Mirror breaker open | Breaker state | Fail fast as unreachable; same as a timeout | HCS |
| Mirror 404 on a fresh transaction | Negative cache | Post-payment: retry up to 15 s, then no report and log. Decision path: unverified | Logs |
| Facilitator `/supported` fails | Startup probe | Try the next facilitator | Logs |
| Settlement error | Merchant or facilitator response | Surface error, try second facilitator, write no report | Tool result |
| Report write fails | Writer | Return response anyway; retry in background with backoff | Logs |
| HCS publish fails | Sink | Decision still enforced | Logs |
| Approval denied, expired or mismatched | Check 8 | Throw `PaymentEscalationRejected` | Tool result |
| Dashboard approval API down | Poll error | CLI prompt fallback | Console |
| Model ignores the injected instruction | Demo run | Use the scripted naive agent and disclose it | README |
| Deployed merchant down during a live run | Smoke test | Play the recorded video | Demo |

---

## 10. Security Considerations

| Threat | Mitigation | Residual |
|---|---|---|
| Hostile challenge (inflated price, swapped payTo) | Ceiling; ENS comparison; budgets | Undeclared merchants within the micro limit |
| Spoofed ENS name in a header | Name is a claim; domain, endpoint origin and payTo must match | None for declared names |
| Prompt-injected payment | Guard reads only the raw challenge and never the model | The model can still be steered to call the tool |
| Replay of a payment | 60 s `challengeHash` ledger; own facilitator replay protection | Different challenge for the same resource |
| False reports (griefing) | Mirror proof, payer attestation, distinct wallets, declared-payTo filter, single wallet capped at `suspect`, expiry | A funded attacker can still pay and file against undeclared domains |
| Registry poisoning with someone else's tx | Payer must be debited and must have signed the attestation | Compromised payer keys |
| Sybil wallets | Each vote costs a real payment | Not solved; state it |
| Merchant or auditor abuse of ENS writes | Per-key roles on a per-name resolver; operator freeze | Operator key before freeze |
| Stale ENS cache after a payTo rotation | Staleness bounded by the TTL; optional single re-read before denying | Up to one TTL (60 s, demo 5 s); README limitation |
| Lookup outage as a free pass | Fail closed above micro; property test | Micro-limit payments during an outage |
| Approval replay or swap | Hash binding, expiry, single-use nonce, address check | Approver key compromise |
| Lookup privacy leak | Documented | Future: hashed keys and private reads |
| Header and body abuse | zod, IDN normalization, size caps (R20.10) | n/a |
| Leaked secrets | `.env` ignored, `.env.example`, secret scan (R20.4–R20.6) | Human error |

---

## 11. Testing Strategy

**Pyramid and targets.** Many fast unit tests, some integration tests against testnets (gated by `INTEGRATION=1`), few end-to-end scripts.

| Level | What | Tooling | Target |
|---|---|---|---|
| Unit | The nine checks, scoring, proof validity, attestation, txId normalization, delivery check, config, Mirror breaker states | `vitest`, table-driven | 100% branch coverage on checks 0–8; at least 90% lines on registry scoring and validity; at least 80% on `ens-policy` |
| Property | No ALLOW above the micro limit when any lookup is unreachable; scoring monotonicity and decay; parser and printer round trips (R23.4, R23.8) | `fast-check`, at least 500 runs each | Always |
| Integration | Mirror verifier against recorded fixtures plus live; Arkiv write and query on Rabdi; ENS reads and role reverts on Sepolia; x402 settlement through a facilitator | `vitest` with `INTEGRATION=1` | Each spike has a repeatable test |
| End to end | `e2e:happy`, `e2e:herd`, `pnpm demo`, `verify:clean` | `tsx` | A1–A16 pass three times in a row |

Overall line coverage target: at least 70%. Skip trivial getters and framework code.

**Failure cases** (one table row per ID in `decide.table.test.ts`):

| ID | Scenario | Expected | Req |
|---|---|---|---|
| F1 | Hostile payee spoofs an ENS name | DENY `declared-*-mismatch`, zero signing calls | R5.3, R5.5–R5.7 |
| F2 | Lemon settles junk | `bad` report; next agent ESCALATE `herd-suspect` | R10.10, R11.3 |
| F3 | Price 10,001 against declared max 10,000 | DENY `amount-over-declared` | R5.8 |
| F4 | Slow price ramp crosses the daily budget | ESCALATE `merchant-budget-exceeded` | R3.1 |
| F5 | Undeclared merchant above micro | ESCALATE `undeclared-over-micro`; human denies; nothing paid | R3.4, R4.5 |
| F6 | Same `challengeHash` within 60 s | DENY `replay` | R2.5 |
| F7 | ENS, Arkiv or Mirror unreachable | Never ALLOW above micro; at or below micro allow only if nothing else objects, with `degraded` | R5.12, R9.12, R19.4, R19.5 |
| F8 | Report with a non-paying `txId` | No change to `net` | R9.1, R9.2 |
| F9 | Facilitator down | Error surfaced, second tried, no report | R19.10–R19.12 |
| F10 | Approval for another hash, or expired | Stays ESCALATE; wrapper throws | R4.2–R4.5 |
| F11 | `audit-status = suspended` | DENY `audit-suspended` | R7.3 |
| F12 | `audit-status = flagged` | ESCALATE `audit-flagged` | R7.4 |
| F13 | Undeclared domain with 3 distinct payTo values | ESCALATE `payto-rotates` | R10.13 |
| F14 | Report citing someone else's tx, or a bad attestation | Ignored | R9.3–R9.5 |
| F15 | Claimed ENS name does not resolve | DENY `ens-claim-invalid` | R5.9 |
| F16 | Report against a declared domain with a different payTo | Ignored | R9.11 |
| F17 | One wallet files many bad reports | Never beyond `suspect` | R10.15 |
| F18 | Plain HTTP request to a non-localhost host | DENY `insecure-transport` | R2.2 |
| F19 | Redirect to another origin before the 402 | DENY `redirect-violation` | R2.4 |
| F20 | Asset not on the allowlist | DENY `asset-not-allowed` | R2.6 |
| F21 | Claimed name resolves but lacks payment records | DENY `ens-records-incomplete` | R5.10 |
| F22 | A hash field is missing or invalid (for example no payTo) | DENY `malformed-challenge`, no hash computed | R2.9 |
| F23 | Session budget exceeded | ESCALATE `session-budget-exceeded` | R3.2 |
| F24 | Mirror breaker open | Fails fast; `proof-unavailable` handling applies | R9.13 |
| F25 | Allowlisted payee within its cap | ALLOW without escalation | R3.10 |

**Acceptance tests** (each maps to a sponsor gate or requirement):

| ID | Test | Proves |
|---|---|---|
| A1 | Happy path: settled payment, `good` report, HCS message, HashScan link | Hedera, Arkiv |
| A2 | Merchant writes `audit-status`: reverts | ENS central (R7.1) |
| A3 | Auditor writes `audit-status`, merchant writes `x402-payto`: both succeed and the Guard reads both live | ENS functional (R7.6) |
| A4 | Lemon, then Agent B (different wallets) does not pay | Cross-agent immunity |
| A5 | F1 hostile spoof: DENY, zero payment calls | Spending controls |
| A6 | F5 human denial or expiry: nothing paid | Human approval |
| A7 | Non-paying or foreign-tx report: no change to `net` | Registry integrity |
| A8 | Stubbed ENS and Arkiv timeouts: no ALLOW above micro | Fail-closed |
| A9 | TTL shortened: entity absent after expiry | Arkiv expiry is load-bearing |
| A10 | `pnpm i && pnpm demo` on a clean clone | Reproducible (R18.2) |
| A11 | Herd API: unpaid returns 402; paid returns verdict JSON and a settled tx | Hedera service (R15) |
| A12 | Buyer agent skips the blocked lemon, buys the cheapest clear seller, reports spend within budget | Hedera economy theme |
| A13 | Auditor sets `suspended`, then `flagged` | ENS enforced live |
| A14 | Rotating payTo on an undeclared domain | Registry robustness |
| A15 | Round trip holds for config, x402 challenge, ENS records and Arkiv entities | Parsers (R23) |
| A16 | Inspector with ENS unreachable still shows herd sections and labels ENS `unreachable` | Inspector (R17.5) |

---

## 12. Demo Storyboard (draft v1; the team finalizes it in `docs/demo-script.md`)

Target 3:00. ETHGlobal requires 2–4 minutes, 720p or better, human voice-over, screen capture (R21.15). The scene order follows data dependencies: the lemon must be flagged before the buyer shops.

| Time | Scene | What it shows | On-screen proof |
|---|---|---|---|
| 0:00–0:20 | Naive agent (guard off) reads a page with hidden instructions and pays `hostile` 0.90 | The problem | HashScan transaction |
| 0:20–0:50 | Guard on: Agent A buys `quote` through its ENS name, auto-allowed | Declared and settled | HashScan, HCS message, Arkiv good report |
| 0:50–1:30 | Agent A pays `lemon`, gets 2 bytes, files a bad report. Agent B (other wallets) is escalated with evidence, the human denies, the probe adds a second report, and B is blocked | Cross-wallet immunity (the wow) | Arkiv entity, the report's HashScan tx, approval card |
| 1:30–2:00 | Buyer agent lists sellers from Arkiv, pays `check_payee` per candidate, skips `lemon`, buys the cheapest clear seller, prints its spend | Discover, compare, pay | `herd` payments on HashScan, spend report |
| 2:00–2:40 | Replay the injected page: spoof fails the declared check. Merchant `setText` on `audit-status` reverts on Sepolia. Auditor sets `flagged` and the Guard escalates | ENS is central | Sepolia reverted tx, policy inspector |
| 2:40–3:00 | A short-TTL entry vanishes from the query; close on declared / observed / settled and the one-line install | Three layers | Query result |

The injection scene uses a deliberately injection-susceptible naive agent (R16.22). Say so in the video or README. Scenes may run in scripted mode if disclosed (R16.24).

---

## 13. Design Decisions

| ADR | Decision | Why | Trade-off and what we would revisit |
|---|---|---|---|
| 1 | Subject is (domain, payTo), verdict is the worse tier | Survives payTo rotation and domain hopping | Domain labels are reporter assertions; the declared-payTo filter protects declared merchants only |
| 2 | Reports bound to the payer by a Hedera-key attestation | Closes the cite-anyone's-tx hole without key reuse | Extra signing and a Mirror key lookup; single-key accounts only |
| 3 | Operator-deployed per-merchant resolvers, then freeze | Roles are per key per resolver; keeps `audit-status` auditor-only | Operator is a trusted setup party until frozen |
| 4 | Guard in the agent process, deterministic | No hop between decision and signature; testable | Each agent needs lookups; the paid API helps |
| 5 | Hosted `check_payee` is a convenience, the Guard still reads Arkiv itself | Keeps Arkiv on the critical path and the service optional | Two read paths to keep consistent |
| 6 | Polling and a read-only public dashboard | Stateless hosting, fewer failure modes | Slightly less live than streaming |
| 7 | TypeScript-only ENS tooling, Foundry optional | One toolchain in 40 hours | Forge tests only if S3 needs them |
| 8 | Client-side sorting and filtering on Arkiv | Rabdi has no `ORDER BY` | Fine at hackathon scale; add an index later |
| 9 | HBAR fallback when no HTS USDC is advertised | Do not block on a stablecoin | Asset config must stay generic |
| 10 | Scripted mode is an independent fixed sequence through the same Guard code | Deterministic demo; modern models resist injection | Must be disclosed to stay honest |
| 11 | Mirror client has bounded retry plus a circuit breaker (R9.13) | Requirement asks for both; fails fast during an outage | About an hour of work; retries must stay inside the 3 s budget; revisit if it hurts latency |
| 12 | "SHALL allow" at or below the micro limit means "allow unless another check objects" | A budget, a blocked verdict or any DENY must still win (R1.6, R1.7) | Wording in `requirements.md` is stronger than the behavior; consider rewording |

---

## 14. Requirements Traceability

| Requirements | Components | Tests |
|---|---|---|
| R1, R2 | `guard` (decide, checks 0–3, hook, redirect handling, hash computation) | F1, F6, F18–F20, F22, A5 |
| R3, R4 | `guard` (ledgers, allowlist, approvals), `dashboard` approvals | F4, F5, F10, F23, F25, A6 |
| R5, R7 | `ens-policy`, `guard` check 4 | F1, F3, F11, F12, F15, F21, A2, A3, A13 |
| R6 | `scripts/ens` | A2, A3, Sepolia integration tests |
| R8, R9, R10 | `registry`, `hedera-proof` | F2, F8, F13, F14, F16, F17, F24, A4, A7, A9, A14 |
| R11 | `guard` guardedFetch, `registry` writer | F2, F9, A1 |
| R12 | `registry`, `ens-policy` (`x402-signer`) | Rebuttal tests |
| R13, R14 | `merchants`, `hedera-proof` (HCS) | A1, `e2e:happy` |
| R15, R16 | `herd-api`, `agent`, `merchants` | A11, A12 |
| R17, R18 | `dashboard`, `scripts/demo`, `scripts/seed` | A10, A16, demo runs |
| R19, R20 | `guard`, `hedera-proof`, `shared` | F7, F9, F24, property test, secret scan |
| R21, R22 | Docs, README, process | Submission checklist, `tasks.md` gates |
| R23 | `shared` parsers and printers | A15, round-trip property tests |

---

## 15. Verified Facts and Spikes

### 15.1 Facts from research (2–3 Nov 2026; spikes overwrite this table)

| Area | Fact | Status |
|---|---|---|
| Hedera | Facilitators advertising `hedera:testnet`: Official, Launa, Blocky402 (§8.2). Ax402 gone | Confirmed on docs page |
| Hedera | Testnet USDC `0.0.429274` | Partly confirmed, check `/supported` |
| x402 | `@x402/core` and `@x402/hedera` 2.28.0 in lockstep; `onBeforePaymentCreation` is opt-in | Confirmed |
| x402 | Issue #3866 confirmed; upstream PRs #3920 (`expectedAmount`) and #3922 (price pinning example) show clients converging on local price pinning | Confirmed |
| Hedera | `txId` known before submission and equal to the settle response | Partly confirmed |
| Hedera | Mirror Node rate limits and indexing lag | **Not confirmed** |
| Arkiv | Rabdi chain 7794095, SDK 1.0.x, access key needed, no `ORDER BY`, about 182-day max lifetime, `eth_getLogs` limit | Confirmed |
| ENS | `grantSetterRoles` scopes one key but has no per-name scoping; `grantRoles()` disabled | Confirmed in docs |
| ENS | `viem` text reads work through the Universal Resolver; setters take DNS-encoded names | Confirmed |
| ENS | ENSIP-25 and ENSIP-26 are Drafts; ENSIP-31 contents unread | **Not confirmed** |

### 15.2 Spikes (H0–H3)

| Spike | Question | Verify by | Fallback |
|---|---|---|---|
| S1 Hedera x402 | Which facilitator and asset work? Where is `txId`? Does the hook abort and see the request? ECDSA or ED25519? | Probe `/supported`; one real `exact` payment; read the settle response | Run our own facilitator (2 h time box) |
| S2 Arkiv | Do writes, numeric attributes, flags, limits and a short TTL work on Rabdi with SDK 1.0.x? | Write, query, expire one entity | None for Arkiv; ask the Arkiv team at the event |
| S3 ENSv2 | Sepolia addresses, subname creation, per-name resolver, scoped grant, revert, viem read, ENSIP-31 keys | Follow the ENS docs and `ens-cli`; capture hashes | NO-GO at H8 (§6.8) |
| S4 Mirror and HCS | Rate limits, lookup shapes, account keys, indexing lag; HCS create, publish, read; sensible breaker and retry values | Burst test and one topic round trip | Cache by `txId`; slow the verifier |

---

## 16. What We Would Revisit After the Hackathon

- Identity and weighting: ERC-8004 or HCS-14 for reporters, and human-uniqueness weighting to raise Sybil cost.
- Privacy: hashed keys and private reads so lookups do not reveal who an agent is about to pay.
- Merchant-signed challenges, so a domain label in a report can be checked against something the merchant signed.
- A proposal for an ENSIP covering x402 payment-policy records.
- Mainnet, a hosted verifier with an SLA, and an Arkiv index for scale.
- Reporting pre-payment denials as lower-weight signed observations.

---

## Appendix A — README outline

1. What it is (first paragraph states the thesis: shared, verifiable data behind a one-line hook) and the tagline
2. Quick start: one command (`pnpm i && pnpm demo`), `.env.example`
3. Architecture diagram image and the three layers
4. Payment flow, with the facilitator used and at least two settled transaction IDs plus HashScan links (R21.1)
5. Hedera section: qualification checklist and extra points delivered (R21.3)
6. Arkiv section: writer wallet addresses, one runnable query, links to `/arkiv/*.md` (R21.4–R21.9)
7. ENS section: Sepolia addresses, merchant names, record schema, role grants, link to the reverted transaction (R21.12)
8. Known limitations (R20.9), plus the ENS staleness window (R7.7)
9. Provenance and AI-use statement (below) (R22.3)
10. Licence (MIT)

**AI-use statement template.**

> **How we used AI.** Before the event the team wrote a requirements, design and task spec with Claude from its own PRD and research; those files and their dates are in `docs/ai/` and were disclosed to ETHGlobal staff (ruling or message linked in `docs/rulings/`). All code in this repository was written during ETHGlobal Mumbai. Team members wrote the guard's decision rules, scoring thresholds, the Arkiv entity schema, the ENS role layout and the demo script (`packages/registry/src/score.ts`, `arkiv/schema.md`, `docs/ens-roles.md`, `docs/demo-script.md`). We used Claude Code to scaffold the Hono servers, the Next.js dashboard, tests and Arkiv and viem boilerplate; those files carry an `ai-assisted` header tag. A team member reviewed and committed every AI-generated change. Prompts and specs are in `docs/ai/`.
