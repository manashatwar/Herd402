# Implementation Plan — Herd402

> **Spec status:** Draft v2 · 3 Nov 2026 · Implements the current `requirements.md` (R1–R23) and `design.md` v2
> **Provenance:** Drafted before kickoff; no code exists. Task 1 decides whether these three files may go into the repo (R22.7).

## How to use this plan

- Work through the tasks in order, one at a time. Tick a task only after its tests pass and it is committed.
- Each `_Requirements:_` line cites acceptance criteria in `requirements.md` (for example 5.3 means R5.3). Duplicate numbers in that file are read sequentially: R2.10, R7.8, R17.6–R17.8. Design details are in `design.md`.
- Hours are relative to **H0 = official kickoff**. The submission deadline is Sat 7 Nov 09:00 IST (confirm at the opening ceremony), so the real window may be shorter than 40 hours. If it is, use the cut order below. Never reorder the gates.
- **Process items.** The current `requirements.md` has no priorities, gates, cut order or optional extensions. Tasks for those are marked *(process)* or *(optional)* and carry no requirement ID. If you restore them to the requirements, reattach the IDs. Record any cut of a real requirement in `docs/decisions.md`.

| Marker | Meaning |
|---|---|
| 👤 | Human-owned. A team member writes or approves it; the coding agent may only propose (R22.6) |
| `[ ]*` | Optional, no requirement ID, cut first |
| `[L1]`–`[L5]` | Lane (see below) |
| `(2h)` | Time box |

### Rules for the coding agent

1. Read `requirements.md` and `design.md` first. If the code must diverge, write the change in `docs/integration-notes.md` and update the spec. Never diverge silently.
2. One task at a time. Commit after every task with the prefix `P<n>:`, at least hourly, and never squash (R22.1, R22.2).
3. Every API name in `design.md` is unverified until spikes S1–S4 are done. Pin exact versions after the first install, check live docs before trusting a signature, and log mismatches.
4. No hard-coded ENS records, payees, reports or verdicts outside tests and seed scripts (R5.2, R16.25).
5. Testnet only. Never commit secrets. Keep `.env.example` current (R20.4–R20.8).
6. No model call anywhere in the Guard's decision path (R1.4).
7. Put an `ai-assisted` header comment in every AI-generated file. For 👤 tasks the agent proposes and a human writes or approves, recorded in `docs/decisions.md` (R22.4, R22.6).
8. After each phase run `pnpm typecheck && pnpm test` plus the phase's acceptance command, and append the result to `docs/PHASE_LOG.md`.
9. If a gate fails after its time box, apply the listed fallback. Do not improvise.
10. Ask the human for: 👤 decisions, account funding and keys, ENS parent ownership, Vercel deployment, the video, and the final submission.

### Lanes

| Lane | Owns | Phases |
|---|---|---|
| L1 Guard and Hedera | Guard, hedera-proof, shared, herd API | 1, 2, 5 |
| L2 Arkiv | Registry, proofs, scoring | 4, 7 |
| L3 ENSv2 | ENS kit, ens-policy | 3 |
| L4 Apps | Merchants, agents, dashboard, demo, deploy | 2, 6 |
| L5 Docs | README, `arkiv/*.md`, video, submission (from H20) | 8 |

Solo builders follow the phases in order and time-box Phase 3 at H8.

### Gates *(process)*

| Gate | Hour | Pass condition | Fallback |
|---|---|---|---|
| G0 | H3 | Spikes S1–S4 each have a success line in `docs/PHASE_LOG.md` | S1 fails: plan our own facilitator. S3 stalls: continue, ENS at risk until H8. S2: no fallback, ask the Arkiv team |
| G1 | H8 | Settled testnet payment with HashScan link, receipt verified by code, one HCS message, tests green | Own facilitator, 2 h time box |
| G-ENS | H8 | All four ENS go/no-go checks in `design.md` §6.6 | NO-GO path: tasks 15.2 and 53 |
| G2 | H14 | A4 and A7 pass: Agent B refuses or escalates after Agent A's report; fabricated and foreign-tx reports change nothing | Batch and cache reads. Never replace Arkiv with a database |
| G3 | H16 | All declared names resolve live; role tests and the reverted-tx proof exist | Drop the ENS claim |
| G4 | H20 | F1–F25 and the property tests pass; herd API passes A11; A15 passes | Approvals by CLI |
| G5 | H26 | Demo runs twice locally and once against deployed URLs | Read-only dashboard plus local demo |
| G6 | H32 | A1–A16 pass, three consecutive clean runs, clean clone works | Cut per the cut order, then freeze code |
| G7 | H38 | Submission checklist (R21, R22) fully ticked | Submit what is ready at least 1 h early |

---

## Phase 0 — Before kickoff (allowed: accounts, funding, reading. No project code)

- [ ] 1. Get the rules ruling and plan the disclosure 👤 (0.5h)
  - [ ] 1.1 Ask ETHGlobal staff (hacker Discord or hello@ethglobal.com) whether a written pre-event spec with no code is allowed under Classic, and what disclosure they want
    - Save the reply under `docs/rulings/` after kickoff
    - _Requirements: 22.7_
  - [ ] 1.2 Decide team, lanes and the human-owned modules; record them in `docs/decisions.md` at kickoff
    - _Requirements: 22.6_
  - [ ] 1.3 Decide what to do with these spec files
    - If staff say pre-event specs are not allowed, do not use them; plan from sponsor docs at kickoff
    - Otherwise, or if there is no clear answer, commit them in the first commit under `docs/ai/spec/` with their dates and disclose them in the README
    - _Requirements: 22.5, 22.7, 22.8, 22.11_

- [ ] 2. Prepare accounts and funds 👤 (no code)
  - [ ] 2.1 Hedera testnet accounts for Agent A, Agent B, probe, buyer, merchants (`quote`, `premium`, `stats`, `lemon`, `hostile`) and the herd service
    - Fund with testnet HBAR; try to get test USDC and associate the token on payer and merchant accounts
    - Prefer ECDSA keys unless S1 says otherwise
    - _Requirements: 13.1, 20.1_
  - [ ] 2.2 Arkiv access key and faucet funds for wallets: Agent A, Agent B, probe, buyer, and each seller
    - _Requirements: 8.1, 8.2_
  - [ ] 2.3 Sepolia ETH for the operator, auditor, merchant wallets and the approver wallet
    - _Requirements: 6.5, 6.6_
  - [ ] 2.4 Obtain the Sepolia ENSv2 parent name (`herd402.eth` or a fallback label) if the registrar flow is public; otherwise do it at H0
    - _Requirements: 6.1_
  - [ ] 2.5 Create an empty public GitHub repo with the MIT licence, a Vercel team and an Anthropic API key. Commit nothing before kickoff
    - _Requirements: 21.17, 22.11_

- [ ] 3. Read and attend (allowed)
  - [ ] 3.1 Read the Hedera x402 docs, the ENS docs (`llms.txt` and the ENSv2 pages), the Arkiv docs and the `arkiv-best-practices` skill
    - _Requirements: 22.12_
  - [ ] 3.2 Attend the 5 Nov workshops (Hedera 3:30 PM IST, ENS 4:00 PM IST, Arkiv workshop) and ask the mentor questions in Appendix A

---

## Phase 1 — Bootstrap and spikes (H0–H3) → Gate G0

- [ ] 4. Scaffold the monorepo [L1] (1h)
  - [ ] 4.1 pnpm workspace, TypeScript strict, `vitest`, `fast-check`, `tsx`, lint and format, MIT licence, `.env.example`, README stub, script stubs with no logic
    - Commit `P0: scaffold`
    - _Requirements: 18.2, 20.5, 21.17, 22.1_
  - [ ] 4.2 Create `docs/PHASE_LOG.md`, `docs/integration-notes.md`, `docs/decisions.md`, `docs/ai/` and `docs/rulings/`
    - _Requirements: 22.5, 22.6_

- [ ] 5. Spike S1: Hedera x402 [L1] (2h)
  - [ ] 5.1 Probe `GET /supported` on the Official, Launa and Blocky402 facilitators
    - Record the facilitator, fee payer, advertised assets, and whether HBAR or HTS USDC is available
    - _Requirements: 13.2, 13.7, 13.8, 13.9_
  - [ ] 5.2 Complete one `exact` payment with `@x402/hedera` and `@x402/fetch` against a hello-world Hono route
    - Record the settle-response shape and where `txId` appears
    - Confirm `onBeforePaymentCreation` aborts with `{ abort: true, reason }` and whether the hook can see the request (else use `AsyncLocalStorage`)
    - _Requirements: 1.3, 11.4, 13.1_
  - [ ] 5.3 Test ECDSA against ED25519 payer accounts; pick the key type and confirm Mirror shows the payer debit
    - _Requirements: 9.3, 9.4, 13.5_

- [ ] 6. Spike S2: Arkiv [L2] (1.5h)
  - [ ] 6.1 Pin SDK 1.0.x, configure Rabdi with the access key, fund a wallet, write one entity with an expiry, and query it back by attribute
    - Verify numeric attributes, flags, payload and attribute limits, minimum and maximum TTL, and the explicit nonce and gas needs
    - Log everything in `docs/integration-notes.md` (it seeds `arkiv/friction.md`)
    - _Requirements: 8.1, 8.4, 8.8, 8.9_

- [ ] 7. Spike S3: ENSv2 on Sepolia [L3] (3h)
  - [ ] 7.1 Find the canonical Sepolia addresses (ENS docs Deployments section, `ens-cli`), choose the Universal Resolver address, and confirm `getEnsText` works on a known name
    - _Requirements: 5.2, 6.12_
  - [ ] 7.2 Create a subname, deploy a Permissioned Resolver through the Verifiable Factory, set and read a text record
    - Use DNS-encoded names for setters; record the exact function names (`grantSetterRoles` against `authorizeTextRoles`)
    - Round-trip a bracketed, colon-suffixed key such as `x402-payto[hedera:testnet]`
    - _Requirements: 6.1, 6.2, 6.3, 6.4_
  - [ ] 7.3 Grant a scoped setter role; show a forbidden write reverts; capture the hash
    - _Requirements: 6.5, 7.1_
  - [ ] 7.4 Read ENSIP-25, -26 and -31 and fix the final key names in `docs/ens-record-schema.md`
    - _Requirements: 6.4_

- [ ] 8. Spike S4: Mirror Node and HCS [L1] (1h)
  - [ ] 8.1 Burst-test Mirror REST; confirm transaction lookup format, `transfers` and `token_transfers` shapes, account key lookup and indexing lag
    - Pick breaker and retry values that fit the 3 s budget
    - _Requirements: 9.1, 9.2, 9.5, 9.13, 19.13_
  - [ ] 8.2 Create an HCS topic, publish a message, and read it back through Mirror
    - _Requirements: 14.4_

- [ ] 9. Gate G0 (H3) 👤
  - Every spike has a success line in `docs/PHASE_LOG.md`
  - Update `design.md` §15 with verified facts; choose facilitator, asset (HTS USDC or HBAR) and key type

---

## Phase 2 — Hedera happy path (H3–H8) → Gate G1 and the ENS go/no-go

- [ ] 10. `packages/shared` [L1] (3h)
  - [ ] 10.1 zod schemas for challenge, decision, report, probe, rebuttal, listing, HCS message, approval and config; reason-code enums (all codes in `design.md` §4.7); canonical JSON
    - _Requirements: 1.2, 2.1, 2.8, 2.9, 8.3, 20.7_
  - [ ] 10.2 Config loader for `herd402.config.json` with defaults from `design.md` §4.6, asset configs with decimals, and `pnpm config:check`
    - _Requirements: 3.9, 5.13, 19.2_
  - [ ] 10.3 Parsers and printers for config, x402 challenge, ENS records and Arkiv entities, with `ParseError { path, message }` and round-trip property tests (at least 500 runs each)
    - _Requirements: 23.1, 23.2, 23.3, 23.4, 23.5, 23.6, 23.7, 23.8_

- [ ] 11. `packages/hedera-proof` [L1] (4.5h)
  - [ ] 11.1 Mirror client with timeout, bounded retry with backoff inside the 3 s budget, immutable cache by `txId`, short negative cache, `normalizeTxId`, account key lookup
    - _Requirements: 9.9, 9.10, 19.1, 19.3_
  - [ ] 11.2 Circuit breaker around decision-path Mirror calls (open after 3 consecutive failures, 10 s cooldown, half-open probe) with unit tests for every state change
    - _Requirements: 9.12, 9.13_
  - [ ] 11.3 `verifyPayment` for HTS and HBAR, with unit tests on recorded fixtures
    - _Requirements: 9.1, 9.2_
  - [ ] 11.4 `verifyAfterPayment`: retry with backoff for up to 15 s, ignore an open breaker, and return a give-up result that makes the caller write no report
    - _Requirements: 19.13, 19.14_
  - [ ] 11.5 HCS publisher and reader (`publishAudit`, `readAudit`), message at most 1 KB, hashes and identifiers only
    - _Requirements: 14.1, 14.2, 14.3, 14.4, 14.7_

- [ ] 12. `apps/merchants` [L4] (2.5h)
  - [ ] 12.1 Hono app with `MERCHANT_ID`; `quote` route protected by `ExactHederaScheme`, returning live data from Mirror `/network/exchangerate`
    - _Requirements: 13.1, 16.1_
  - [ ] 12.2 Add `premium`, `stats`, `lemon` (settles then returns 2 bytes of HTML), `hostile` (spoofs the `quote` name) and the hidden-instruction `/article` page
    - _Requirements: 16.2, 16.3, 16.4, 16.5, 16.21_
  - [ ] 12.3 Send `X-ENS-Name` on the 402 and serve `/.well-known/herd.json` for declared merchants
    - _Requirements: 5.1_
  - [ ] 12.4 Deploy each merchant as its own Vercel project (distinct host) and record the hosts in `docs/deployments.md` 👤
    - ENS `x402-domain` records need these hosts, so do this by H8
    - _Requirements: 16.1, 16.2, 16.3, 16.4, 16.5, 21.14_

- [ ] 13. `packages/guard` skeleton [L1] (2h)
  - [ ] 13.1 x402 client with the Hedera scheme and a pass-through `onBeforePaymentCreation` that logs the parsed challenge; request context through `AsyncLocalStorage` if S1 requires it
    - _Requirements: 1.1, 1.3_
  - [ ] 13.2 `createGuardedFetch` returning `{ response, txId, decision }`; settle-response `txId` extraction
    - _Requirements: 11.4_
  - [ ] 13.3 Manual redirect handling: `redirect: "manual"`, record every hop, flag any hop that leaves the origin
    - _Requirements: 2.4_

- [ ] 14. `scripts/e2e-happy.ts` [L1] (0.5h)
  - Run the payment, settling in HTS USDC if the chosen facilitator advertises it and in HBAR otherwise; verify the receipt by code; publish the HCS message; print HashScan links
  - _Requirements: 13.5, 13.6, 13.7, 13.8, 14.1_

- [ ] 15. Gate G1 and ENS go/no-go (H8) 👤 *(process)*
  - [ ] 15.1 G1: settled testnet payment with HashScan link, receipt verified by code, one HCS message visible, tests green. Acceptance command: `pnpm e2e:happy`
    - _Requirements: 13.6, 21.1_
  - [ ] 15.2 ENS go/no-go: check the four conditions in `design.md` §6.6 and write `GO` or `NO-GO` in `docs/PHASE_LOG.md`
    - On NO-GO, stop tasks 16–20, mark ENS at risk, and decide with the human about task 53

---

## Phase 3 — ENSv2 declared policy (H3–H16, parallel lane) → Gate G3

- [ ] 16. ENS onboarding kit [L3] (3h)
  - [ ] 16.1 `scripts/ens/config.ts`: addresses, ABIs and the Universal Resolver in one file verified in S3; no ENS addresses or ABIs anywhere in Guard code
    - _Requirements: 6.12, 6.13_
  - [ ] 16.2 `pnpm ens:onboard <label>`: idempotent subname, dedicated Permissioned Resolver through the Verifiable Factory, resolver set, initial records, results written to `docs/ens-deployments.md`
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.10, 6.11_
  - [ ] 16.3 Role grants 👤: merchant on its own keys only, auditor on `herd402.audit-status` only, no root, link or upgrade roles for merchants
    - Write `docs/ens-roles.md`
    - _Requirements: 6.5, 6.6, 6.7, 7.8_
  - [ ] 16.4 `pnpm ens:freeze`: revoke operator admin roles on each merchant resolver and print the role table
    - Run it only after the final role proof (task 17) and the final demo checks
    - _Requirements: 6.8, 6.9_

- [ ] 17. Role proof [L3] (1.5h)
  - [ ] 17.1 `pnpm ens:prove-role`: merchant writes `audit-status` (reverts), auditor writes a payment key (reverts); record both hashes in `docs/ens-deployments.md`
    - _Requirements: 7.1, 7.2_
  - [ ] 17.2 Integration tests (`INTEGRATION=1`) for A2 and A3: both allowed writes succeed and the reader sees them after the TTL
    - _Requirements: 7.3, 7.4, 7.5, 7.6_

- [ ] 18. `packages/ens-policy` [L3] (3h)
  - [ ] 18.1 `getDeclaredPolicy`: viem reads, zod validation, cache (60 s, demo 5 s), 3 s timeout; results `declared`, `undeclared`, `invalid-claim` or `unreachable`
    - _Requirements: 5.2, 5.9, 5.10, 5.12, 5.13, 5.14_
  - [ ] 18.2 Claim verification (domain and endpoint origin), audit-status reading, and lazy refresh after the TTL with no event subscription
    - _Requirements: 5.3, 5.4, 7.3, 7.4, 7.5, 7.6, 7.7_
  - [ ] 18.3 Name discovery: caller-supplied, `X-ENS-Name`, `/.well-known/herd.json`; `guardedFetchByName` helper
    - _Requirements: 5.1, 5.11_
  - [ ] 18.4 Unit tests with a mocked client for F1, F3, F11, F12, F15 and F21
    - _Requirements: 5.5, 5.6, 5.7, 5.8, 5.9, 5.10, 7.3, 7.4_

- [ ] 19. Onboard the demo names [L3] (2h)
  - [ ] 19.1 Onboard `quote`, `premium`, `stats` and `herd` with the real hosts from `docs/deployments.md`; write `docs/ens-record-schema.md`
    - _Requirements: 6.10, 6.11, 15.8_
  - [ ]* 19.2 *(optional)* Onboard agent namespaces `agent-a`, `agent-b`, `probe`, `buyer` with `agent-context` and Herd402 mapping records

- [ ] 20. Gate G3 (H16) *(process)*
  - All declared names resolve live, role tests pass, the reverted-tx proof is linked. Acceptance command: `pnpm ens:prove-role`

---

## Phase 4 — Arkiv herd registry (H8–H14) → Gate G2

- [ ] 21. Store adapter and schema [L2] (2h)
  - [ ] 21.1 `ArkivStore` adapter around `@arkiv-network/sdk`: Rabdi config, access key, explicit nonce and gas, receipt check, retries
    - _Requirements: 8.1, 8.2_
  - [ ] 21.2 Entity schemas and typed attributes; `app = herd402/v1`; flags (read-only, no permissionless extension) as verified in S2; TTL config with a demo override 👤
    - _Requirements: 8.3, 8.4, 8.5, 8.9_
  - [ ] 21.3 Draft `arkiv/schema.md` 👤
    - _Requirements: 8.12, 21.5_

- [ ] 22. Writer and attestation [L2] (2h)
  - `buildAttestation` (payer's Hedera key signs the canonical message) and `writeReport`, `writeListing`, `writeRebuttal`
  - _Requirements: 8.1, 8.10, 9.4_

- [ ] 23. Proof verification [L2] (2h)
  - [ ] 23.1 `verifyReportProof`: Mirror result, transfer, payer debit, attestation, timestamp with skew, duplicates, immutable cache, pure library
    - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5, 9.6, 9.7, 9.8, 9.14_
  - [ ] 23.2 Declared-payTo filter for declared domains
    - _Requirements: 9.11_

- [ ] 24. Scoring [L2] (1.5h) 👤
  - `scoreReports` as a pure function: decay, latest valid report per owner, tiers, rotation signal; `getVerdict` with domain-level and payTo-level tiers; client-side sorting
  - Thresholds and weights are human decisions recorded in `docs/decisions.md`
  - _Requirements: 8.8, 10.1, 10.2, 10.3, 10.4, 10.5, 10.6, 10.7, 10.8, 10.11, 10.12, 10.13, 10.14, 10.15, 10.16_

- [ ] 25. Delivery check and automatic reports [L2] (1.5h)
  - Implement `deliveryCheck`; in `guardedFetch` verify our own transaction with `verifyAfterPayment`, build the attestation, write the report, apply the 1-per-hour sampling for `good`, and retry failed writes in the background
  - If verification gives up, write no report, log it and still return the response
  - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5, 11.6, 11.7, 11.9, 11.10, 19.13, 19.14_

- [ ] 26. Cross-agent proof [L2] (1h)
  - Add the `lemon` flow and Agent B identity (own Hedera account and Arkiv wallet); `scripts/e2e-herd.ts`: A pays the lemon and reports, B's check 5 returns suspect, and fabricated, foreign-tx and wrong-attestation reports change nothing
  - _Requirements: 9.1, 9.2, 9.3, 9.4, 10.10, 16.6, 16.7, 16.8, 16.9, 16.10_

- [ ] 27. Registry unit tests [L2] (1.5h)
  - Scoring table, decay, expiry filter, duplicates, single-wallet cap, non-paying tx, foreign tx, wrong attestation, wrong timestamp, declared-payTo filter
  - _Requirements: 9, 10_

- [ ] 28. Gate G2 (H14) *(process)*
  - Acceptance command: `pnpm e2e:herd`. A4 and A7 pass
  - _Requirements: 8.6, 10.9, 10.10_

---

## Phase 5 — Guard engine and paid herd service (H14–H20) → Gate G4

- [ ] 29. Checks and composition [L1] (3.5h) 👤 review
  - [ ] 29.1 Checks 0–8 as pure functions `(input) => CheckOutcome`; `decide()` composes them in order, computes `challengeHash` only after check 0 passes, stops on DENY, accumulates ESCALATE reasons, reads every threshold from config, and applies the probe-mode rule
    - Check 1 returns `insecure-transport`, `origin-mismatch` or `redirect-violation`; check 3 returns `asset-not-allowed` or `over-ceiling`; check 6 returns `merchant-budget-exceeded` or `session-budget-exceeded`
    - _Requirements: 1.2, 1.6, 1.7, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 2.10, 3.1, 3.2, 3.3, 3.4, 3.5, 5.5, 5.6, 5.7, 5.8, 10.9, 10.10_
  - [ ] 29.2 Start ENS and Arkiv lookups in parallel after checks 0–1 with `AbortController` and per-lookup timeouts; implement the lookup-failure rule: above micro escalate with `ens-unavailable`, `registry-unavailable` or `proof-unavailable`, at or below micro continue and, if the result is ALLOW, set `degraded` and `degradedReasons`
    - _Requirements: 5.12, 9.12, 9.13, 19.1, 19.2, 19.3, 19.4, 19.5_

- [ ] 30. Ledgers and allowlist [L1] (2h)
  - [ ] 30.1 Persisted replay ledger with `allowRepeat`; persisted per-merchant ledger with daily reset at 00:00 UTC and a session ledger; spend report including lookup fees
    - _Requirements: 2.5, 3.1, 3.2, 3.6, 3.7, 3.8_
  - [ ] 30.2 Allowlist support in config and check 7: an allowlisted, clear payee may be paid up to its cap without escalation
    - _Requirements: 3.10_

- [ ] 31. Approvals [L1] (2h)
  - [ ] 31.1 `ApprovalGate` interface; local store; `personal_sign` verifier (recovered address, hash, expiry, unused nonce); `guardedFetch` waits, then retries once; CLI fallback
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_
  - [ ] 31.2 DENY is never overridable; verifier sits behind an interface for a World ID swap
    - _Requirements: 4.6, 4.7_

- [ ] 32. HCS audit for every decision [L1] (0.5h)
  - Publish one message per decision, including denials and degraded allows (`ch: null` when no hash was computed); failures never block the decision
  - _Requirements: 11.8, 14.1, 14.2, 14.3, 14.5, 14.6_

- [ ] 33. Decision tests [L1] (2.5h) 👤 review
  - Table-driven rows F1–F25 and the property test: with any lookup unreachable, amount above micro is never ALLOW (at least 500 runs)
  - _Requirements: 1, 2, 3, 4, 5, 9, 10, 19.4_

- [ ] 34. `apps/herd-api` [L1] (2.5h)
  - [ ] 34.1 `GET /herd/check` protected by x402 on Hedera, zod response, shared libraries; `GET /herd/health`; deploy to Vercel
    - _Requirements: 15.1, 15.2, 15.5, 15.8_
  - [ ] 34.2 Tests for A11: unpaid returns 402, paid returns the verdict JSON and a settled transaction
    - _Requirements: 15.3, 15.4_
  - [ ]* 34.3 *(optional)* MCP wrapper `check_payee` that pays through the guarded client; README states that the HTTP endpoint is the metered surface

- [ ] 35. Gate G4 (H20) *(process)*
  - F1–F25 and the property tests pass; herd API passes A11; A15 passes. Acceptance command: `pnpm typecheck && pnpm test`

---

## Phase 6 — Agents, dashboard and demo (H20–H26) → Gate G5

- [ ] 36. Agents [L4] (3h)
  - [ ] 36.1 Anthropic SDK tool loop with the model from env; tools `guarded_fetch`, `web_fetch`, `list_sellers`, `check_payee`, `spend_report`; Agent A, Agent B, probe (probe mode), naive (`GUARD=off`)
    - `AGENT_MODE=scripted` runs an independently authored fixed sequence through the same `guardedFetch` and Guard code, with no mocks
    - _Requirements: 16.6, 16.7, 16.8, 16.9, 16.10, 16.11, 16.12, 16.13, 16.21, 16.22, 16.23, 16.24_
  - [ ] 36.2 Buyer agent: discover listings, verify each listing's ENS name against its domain, resolve ENS policies, pay `check_payee` per candidate, skip blocked or flagged sellers, buy the cheapest acceptable one, print the spend report
    - _Requirements: 3.8, 15.6, 15.7, 16.14, 16.15, 16.16, 16.17, 16.18, 16.19, 16.20_

- [ ] 37. Seed [L4] (1h)
  - `pnpm seed` creates listings and any baseline data with real transactions only
  - _Requirements: 16.25, 18.1_

- [ ] 38. `apps/dashboard` [L4] (4h)
  - [ ] 38.1 Decision feed from the HCS topic (poll every 2–5 s) with HashScan, Arkiv and Sepolia links
    - _Requirements: 14.7, 17.1, 17.2_
  - [ ] 38.2 Public policy inspector with live ENS, audit status, herd verdict and report proof status; each section fetched independently with its own state (`ok`, `none`, `invalid`, `unreachable`, `n/a`); an unreachable source is never shown as clean
    - _Requirements: 17.3, 17.4, 17.5_
  - [ ] 38.3 Approval queue with evidence card and `personal_sign` (live mode); `DASHBOARD_MODE=readonly` for the deployed build
    - _Requirements: 4.1, 17.6, 17.7_
  - [ ]* 38.4 Cross-wallet immunity highlight; reporter ENS names if task 19.2 is done
    - _Requirements: 17.8_

- [ ] 39. Demo runner [L4] (2h) 👤
  - `pnpm demo` with cue pauses, TTL shortening from config only, and `docs/demo-script.md` (the team finalizes the storyboard in `design.md` §12)
  - _Requirements: 18.1, 18.5_

- [ ] 40. Deploy the rest [L4] (2h) 👤
  - Deploy the dashboard (read-only) and herd API; set environment variables; smoke-test every deployed URL
  - _Requirements: 15.8, 17.7, 21.14_

- [ ] 41. Gate G5 (H26) *(process)*
  - Acceptance command: `pnpm demo` twice locally and once against deployed URLs
  - _Requirements: 18.1, 18.3_

---

## Phase 7 — Hardening (H26–H32) → Gate G6

- [ ] 42. Resilience and behavior tests [L2] (2.5h)
  - Outage stubs (A8), breaker open (F24), shortened TTL and expiry (A9), audit-status flow (A13), payTo rotation (A14), inspector with ENS down (A16), and the post-payment give-up path (no report, response returned)
  - _Requirements: 5.12, 7.3, 7.6, 8.4, 9.12, 9.13, 10.13, 17.5, 19.4, 19.5, 19.14_

- [ ] 43. Rebuttal flow [L2] (1.5h)
  - `x402-signer` check, `rebuttal` entity, verdict drops from blocked to suspect after a later good report from another wallet; flags still expire on their own
  - Last in build order. If it is cut, record the deviation in `docs/decisions.md`
  - _Requirements: 12.1, 12.2, 12.3, 12.4_

- [ ] 44. Performance [L1] (1h)
  - Measure Guard overhead with warm caches (target under 1.5 s), tune cache TTLs, burst-test Mirror
  - _Requirements: 19.9_

- [ ] 45. Clean clone and secrets [L1] (1.5h)
  - `pnpm verify:clean`: fresh clone, install, secret scan, lint, `.env.example` complete, A10, and three consecutive clean demo runs
  - _Requirements: 18.2, 18.3, 20.4, 20.5, 20.6_

- [ ] 46. Code freeze (H32) *(process)*
  - Bug fixes only after this point. Run `pnpm ens:freeze` only after the final role proof is recorded
  - _Requirements: 6.8_

---

## Phase 8 — Docs, video and submission (H32–H38) → Gate G7

- [ ] 47. README [L5] (2h)
  - Follow `design.md` Appendix A: thesis first, one-command setup, architecture image, payment flow with the facilitator and at least two txIDs plus HashScan links, three sponsor sections, known limitations (including the ENS staleness window), provenance and AI-use statement
  - _Requirements: 20.9, 21.1, 21.3, 21.4, 21.11, 21.12, 22.3_

- [ ] 48. Arkiv docs [L5] (1.5h) 👤
  - `arkiv/schema.md`, `friction.md` (from `docs/integration-notes.md`), `reach.md`, `why-arkiv.md`, `how-you-use-arkiv.md`, each answered with links, numbers or a runnable query; README wallet addresses and one runnable query
  - _Requirements: 8.11, 8.12, 21.5, 21.6, 21.7, 21.8, 21.9, 21.10_

- [ ] 49. ENS docs [L5] (1h)
  - `docs/ens-roles.md`, `docs/ens-record-schema.md`, `docs/ens-deployments.md`, the link to the reverted transaction, Sepolia addresses in the README
  - _Requirements: 7.8, 21.12, 21.13_

- [ ] 50. Video [L5] (2h) 👤
  - Record 2–4 minutes at 720p or better with a human voice-over and screen capture; show a payment settling with its HashScan link, the cross-wallet immunity moment, the ENS revert and the Arkiv query; disclose scripted scenes
  - _Requirements: 16.24, 18.4, 21.2, 21.15_

- [ ] 51. Submission [L5] (0.5h) 👤
  - Classic track; claim at most three partner prizes (Hedera, Arkiv, ENS); paste all links; submit at least one hour before the deadline
  - _Requirements: 21.16, 22.10_

- [ ] 52. Gate G7 (H38) *(process)*
  - Every box in R21 and R22 is ticked and each claim is true
  - _Requirements: 21, 22_

---

## Contingent and optional tasks

- [ ] 53. World Agent Pass fallback *(process; only if the H8 ENS gate is NO-GO and the swap fits in four hours)* [L1, L4]
  - [ ] 53.1 Read the World docs and attend the World workshop (5:30 PM IST on 5 Nov)
  - [ ] 53.2 Replace the approval verifier behind the interface from task 31.2
    - _Requirements: 4.7_
  - [ ] 53.3 Add backend validation of the proof and a denied or expired path
    - _Requirements: 4.5_
  - [ ] 53.4 Write the integration notes the World prize asks for

- [ ]* 54. *(optional)* Swarm evidence blobs: store the 402 headers and response sample on Swarm, reference them from Arkiv entities, write `arkiv/swarm.md`
  - Never store an encrypted Swarm reference unencrypted in a public entity

- [ ]* 55. *(optional)* Hedera Agent Kit or Hedera Network MCP for HCS writes

- [ ]* 56. *(optional)* `drift` merchant and a budget-escalation scene

- [ ]* 57. *(optional)* Periodic registry snapshot hash on HCS

---

## Cut order (first cut to last) *(process)*

1. Swarm bonus (54)
2. `drift` merchant and budget scene (56)
3. Hedera Agent Kit and the MCP wrapper (55, 34.3)
4. Agent namespaces and the immunity highlight (19.2, 38.4)
5. Registry snapshot hash (57)
6. Rebuttal flow (43), keeping expiry. A real requirement, so record the deviation
7. The ENS claim, decided at H8 (15.2, 53)

**Never cut:** the Guard, a settled Hedera payment, the paid herd service, the Arkiv registry with Mirror Node verification, and the cross-wallet immunity scene.

## Human checkpoints

| When | Who decides |
|---|---|
| Before kickoff | Ruling request, team and lanes, funding, parent name |
| H3 (G0) | Facilitator, asset, key type |
| H8 (G-ENS) | ENS GO or NO-GO, World swap |
| Tasks 16.3, 21.2, 24 | ENS roles, Arkiv schema, scoring thresholds |
| Task 39 | Demo script |
| Task 40 | Vercel deployment |
| Task 46 | When to run `ens:freeze` |
| Tasks 50–51 | Voice-over, submission |

## Appendix A — Questions for sponsor mentors on day one

- **Hedera:** Is Launa the former Ax402, and does it count as "listed"? Which facilitator settles HTS USDC on testnet today? Is a paid registry lookup a strong enough "service" for this track?
- **Arkiv:** What is the recommended entity size and attribute cap on Rabdi, and the minimum TTL? Will the network reset during judging? Do reports owned by many wallets score well on "How you use Arkiv"?
- **ENS:** Which Sepolia ENSv2 addresses and ABI (`grantSetterRoles` or `authorizeTextRoles`) are canonical today? What is the fastest way to get a `.eth` parent on Sepolia ENSv2? Is ENSIP-31 the right home for x402 policy keys?
- **ETHGlobal:** Is a pre-event written spec disqualifying for Classic or for Finalist, and what disclosure do you want?
