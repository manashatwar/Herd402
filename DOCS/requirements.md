# Requirements Document

## Introduction

Herd402 is an open-source payment guard for AI agents that pay over x402, backed by shared data that any reader can verify. Before an agent signs a payment, the Guard checks three independent sources and returns ALLOW, ESCALATE or DENY.

The system addresses three failure classes in agent payment systems:
1. Malicious or drifting challenges (price inflation, payTo swapping)
2. Paid-but-denied transactions (payment settles but response is junk)
3. Prompt-injected payments (scraped pages directing agents to pay hostile payees)

Herd402 provides cross-agent immunity where one agent's verified loss becomes every agent's immunity through a shared, decentralized registry.

## Glossary

- **Guard**: The pre-signature inspection component that evaluates x402 payment challenges
- **Challenge**: The HTTP 402 PaymentRequired body a server returns per x402 v2 specification
- **challengeHash**: SHA-256 hash over canonical JSON of method, URL, scheme, network, asset, amount, payTo
- **Subject**: The pair (domain, payTo) that a verdict is about
- **Declared_Merchant**: A merchant whose ENS name verifies against the challenge
- **Undeclared_Merchant**: A merchant with no ENS name or one that fails verification
- **Report**: An Arkiv entity recording one agent's paid outcome with a Hedera proof
- **Probe**: An Arkiv entity from scheduled prober payments
- **Rebuttal**: A merchant-signed Arkiv entity answering a bad report
- **Listing**: An Arkiv entity where a seller advertises category, ENS name, domain, price hint
- **Attestation**: A signature by the payer's Hedera key binding a report to its Arkiv owner wallet and transaction
- **Verdict**: Computed value of clear, suspect or blocked from valid reports
- **Micro_Limit**: The largest amount the Guard auto-pays to an undeclared merchant
- **Facilitator**: The x402 service that verifies and settles payments and pays network fees
- **Operator**: The party that owns the parent ENS name and deploys merchant resolvers
- **Auditor**: The wallet allowed to write audit-status records only
- **Approver**: The human wallet that signs single-use payment approvals
- **Permissioned_Resolver**: ENSv2 resolver with Enhanced Access Control for role-scoped record writes
- **Mirror_Node**: Hedera's public ledger query service for transaction verification
- **HCS**: Hedera Consensus Service for tamper-evident audit logging
- **Arkiv**: Decentralized registry platform for wallet-owned, expiring entities

## Requirements

### Requirement 1: Pre-Signature Guard Decision

**User Story:** As an agent developer, I want every x402 payment challenge inspected before my agent signs anything, so that a hostile or drifting server cannot move my agent's funds without passing deterministic checks.

#### Acceptance Criteria

1. WHEN the x402 client receives an HTTP 402 challenge, THE Guard SHALL evaluate it before any payment payload is created or signed
2. WHEN evaluation completes, THE Guard SHALL return exactly one of ALLOW, ESCALATE or DENY plus a machine-readable list of reason codes for every non-ALLOW outcome
3. WHEN the decision is DENY or ESCALATE, THE Guard SHALL abort payment creation through the x402 client's pre-payment hook so that no signing call is made and no funds move
4. THE Guard SHALL decide using deterministic code and one typed configuration object and SHALL NOT call a language model in the decision path
5. THE Guard SHALL take input only from the raw 402 challenge, the request context and verifiable external sources (ENS, Arkiv, Mirror_Node) and SHALL NOT accept instructions from model output or fetched page content
6. WHEN any check returns DENY, THE Guard SHALL return DENY as the final decision and SHALL stop evaluating immediately
7. WHEN checks return ESCALATE, THE Guard SHALL accumulate their reasons and return ESCALATE only if nothing denied

### Requirement 2: Challenge Hygiene Validation

**User Story:** As an agent developer, I want malformed, off-origin, repeated or over-ceiling challenges rejected before any lookup, so that cheap attacks fail fast.

#### Acceptance Criteria

1. WHEN a challenge fails schema validation, uses a scheme other than exact, or names a network outside the allowlist, THE Guard SHALL DENY with reason code malformed-challenge
2. WHEN the request is not HTTPS (HTTP allowed only for localhost in development), THE Guard SHALL DENY with reason code insecure-transport
3. WHEN the challenge's resource host differs from the requested host, THE Guard SHALL DENY with reason code origin-mismatch
4. WHEN a redirect leaves the origin, THE Guard SHALL DENY with reason code redirect-violation
5. WHEN a payment with the same challengeHash was made within the replay window (default 60 seconds), THE Guard SHALL DENY with reason code replay unless the caller passed allowRepeat
6. WHEN the asset is not allowlisted, THE Guard SHALL DENY with reason code asset-not-allowed
7. WHEN the amount exceeds the per-call ceiling, THE Guard SHALL DENY with reason code over-ceiling
8. THE Guard SHALL compute challengeHash as SHA-256 over canonical JSON of method, URL, scheme, network, asset, amount and payTo
9. WHEN any required field for challengeHash (method, URL, scheme, network, asset, amount, payTo) is missing or invalid, THE Guard SHALL refuse to compute the hash and SHALL DENY with reason code malformed-challenge
9. WHERE a challenge offers several accepts entries, THE Guard SHALL evaluate only the entry the client would sign and SHALL ignore entries outside the allowlists

### Requirement 3: Spending Controls

**User Story:** As an agent developer, I want budgets and auto-pay limits enforced in code, so that a slow price ramp or an unknown merchant cannot drain my agent.

#### Acceptance Criteria

1. WHEN a payment would push per-merchant daily spend over its budget, THE Guard SHALL ESCALATE with reason code merchant-budget-exceeded
2. WHEN a payment would push session spend over its budget, THE Guard SHALL ESCALATE with reason code session-budget-exceeded
3. WHEN a merchant is undeclared and its verdict is clear and the amount is at or below the micro limit, THE Guard SHALL allow the payment
4. WHEN a merchant is undeclared and its verdict is clear and the amount exceeds the micro limit, THE Guard SHALL ESCALATE with reason code undeclared-over-micro
5. WHEN a merchant is declared on ENS and verified and clear, THE Guard SHALL allow up to the declared maximum subject to the ceiling and budgets
6. THE Guard SHALL maintain persisted per-merchant spend counters with daily reset
7. THE Guard SHALL maintain persisted session spend counters
8. THE Guard SHALL expose a spend report containing total spend, per-merchant spend, per-call spend and lookup fees
9. THE Guard SHALL read every limit from one configuration object expressed in units of the settlement asset and converted with that asset's decimals
10. WHERE an allowlist is configured, THE allowlisted payees SHALL be paid up to their own cap without escalation

### Requirement 4: Human Approval Above Threshold

**User Story:** As an approver, I want escalated payments to pause until I approve them with the evidence in front of me, so that a human decides the risky ones.

#### Acceptance Criteria

1. WHEN the decision is ESCALATE, THE Guard SHALL abort with escalated plus approvalId and register a pending approval holding challengeHash, agent, domain, payTo, amount, reasons, evidence summary and expiry (default 120 seconds)
2. WHEN the approver signs the exact challengeHash, THE Guard SHALL accept the approval only if the recovered address equals the configured approver address
3. WHEN validating an approval, THE Guard SHALL verify the hash equals the live challenge, the approval has not expired and its nonce is unused
4. WHEN a valid approval exists for an ESCALATE decision, THE Guard SHALL convert it to ALLOW and mark the approval used
5. WHEN the approval is denied or expires or does not match, THE wrapper SHALL throw PaymentEscalationRejected and no payment SHALL occur
6. A DENY decision SHALL NOT be convertible by any approval
7. THE approval verifier SHALL sit behind an interface so a World ID Agent Pass verifier can replace the signature verifier without changing the Guard

### Requirement 5: Declared Policy Resolution and Comparison

**User Story:** As a merchant operator, I want to publish my payment policy on my ENSv2 name, so that agents can verify that a 402 challenge really comes from me.

#### Acceptance Criteria

1. THE Guard SHALL obtain a claimed ENS name from (a) the caller naming the seller or (b) the X-ENS-Name response header or (c) /.well-known/herd.json
2. THE Guard SHALL read the policy records live from ENSv2 on Sepolia at decision time with no policy values hard-coded
3. THE Guard SHALL treat the name as an unverified claim and accept it only if the name's x402-domain equals the requested host
4. WHEN agent-endpoint[x402] is present, THE Guard SHALL verify that URL has the same origin as the requested URL
5. WHEN the challenge's payTo differs from the declared x402-payto record, THE Guard SHALL DENY with reason code declared-payto-mismatch
6. WHEN the challenge's asset differs from the declared x402-asset record, THE Guard SHALL DENY with reason code declared-asset-mismatch
7. WHEN the challenge's domain differs from the declared x402-domain record, THE Guard SHALL DENY with reason code declared-domain-mismatch
8. WHEN the challenge's amount exceeds the declared x402-max-amount record, THE Guard SHALL DENY with reason code amount-over-declared
9. WHEN a claimed name does not resolve, THE Guard SHALL DENY with reason code ens-claim-invalid
10. WHEN a claimed name lacks required payment records, THE Guard SHALL DENY with reason code ens-records-incomplete
11. WHEN no ENS name is claimed, THE Guard SHALL treat the merchant as undeclared and apply the micro limit
12. WHEN ENS cannot be read within its timeout (default 3 seconds), THE Guard SHALL allow payments at or below the micro limit and SHALL report ens-unavailable
13. THE ENS reader SHALL cache reads for a configurable TTL (default 60 seconds, demo 5 seconds or less)
14. THE ENS reader SHALL validate every record with zod

### Requirement 6: ENSv2 Merchant Onboarding Kit

**User Story:** As an operator, I want one command to create a merchant's ENSv2 name with its own resolver and scoped roles, so that merchants own their payment records and nobody else can touch them.

#### Acceptance Criteria

1. WHEN the operator runs the onboard command with a label, THE kit SHALL create or confirm the subname under the parent
2. WHEN onboarding a merchant, THE kit SHALL deploy a dedicated Permissioned_Resolver through the Verifiable Factory
3. WHEN onboarding a merchant, THE kit SHALL point the name at the new resolver
4. WHEN onboarding a merchant, THE kit SHALL write the initial records (agent-endpoint[x402], agent-context, x402-payto, x402-asset, x402-max-amount, x402-domain)
5. THE kit SHALL grant the merchant account setter rights only on its own payment and agent keys
6. THE kit SHALL grant the auditor account setter rights only on herd402.audit-status
7. THE kit SHALL NOT give the merchant root admin, link or upgrade roles on its resolver
8. WHEN the operator runs the freeze command, THE kit SHALL revoke the operator's own admin roles on every merchant resolver
9. WHEN the operator runs the freeze command, THE kit SHALL print the final role table
10. THE kit SHALL onboard at least three declared merchants (quote, premium, stats) and the paid herd service (herd) idempotently
11. THE kit SHALL record addresses and transaction hashes in a deployments document
12. THE kit SHALL read contract addresses and ABIs from one configuration file verified against the ENS docs
13. THE Guard code SHALL contain no hard-coded ENS contract addresses or ABIs

### Requirement 7: Role Enforcement and Audit Status

**User Story:** As an auditor, I want to flag or suspend a merchant on-chain without being able to touch its payment records, so that role separation is real and the Guard obeys it.

#### Acceptance Criteria

1. WHEN the merchant account tries to write herd402.audit-status, THE transaction SHALL revert on the role check
2. WHEN the auditor account tries to write a payment key, THE transaction SHALL revert on the role check
3. WHEN the auditor sets herd402.audit-status to suspended, THE Guard SHALL DENY with reason code audit-suspended
4. WHEN the auditor sets herd402.audit-status to flagged, THE Guard SHALL ESCALATE with reason code audit-flagged
5. WHEN herd402.audit-status is ok or absent, THE audit status SHALL have no effect on the decision
6. WHEN the merchant changes x402-payto, THE Guard's next evaluation after the cache TTL expires SHALL use the new value with no code change or redeploy
7. THE Guard MAY use a stale x402-payto value until the cache TTL expires with refresh happening lazily on the next evaluation after expiry
7. THE project SHALL document which account may write which key in a roles document

### Requirement 8: Registry on Arkiv

**User Story:** As an agent developer, I want other agents' verified experiences stored in a shared, wallet-owned, expiring registry, so that one agent's loss becomes every agent's immunity.

#### Acceptance Criteria

1. THE Registry SHALL store report, probe, rebuttal and listing entities on the current Arkiv testnet with the Arkiv SDK
2. THE Registry SHALL write each entity from the acting agent's own wallet
3. THE Registry SHALL set app attribute to herd402/v1 on every entity
4. THE Registry SHALL give every entity an explicit expiry with defaults: bad report 7 days, good report 3 days, probe 3 days, rebuttal 7 days, listing 6 hours
5. THE Registry SHALL support configurable expiry overrides for demos
6. WHEN a Guard decision needs herd data, THE Registry SHALL read Arkiv on the decision path
7. WHEN a paid lookup needs herd data, THE Registry SHALL read Arkiv on the request path
8. THE Registry SHALL NOT rely on database ordering and SHALL sort results client-side
9. THE Registry SHALL keep payloads small and store hashes and short samples of evidence never full response bodies
10. THE Registry package SHALL expose typed reader and writer functions usable without the Guard
11. THE README SHALL list the writer wallet addresses and one runnable query
12. THE schema document SHALL describe entities, queried fields, owners and expiry

### Requirement 9: Proof Validity

**User Story:** As any reader, I want to re-verify a report with no trusted server, so that nobody can poison the registry without paying.

#### Acceptance Criteria

1. A report SHALL count only if its Hedera transaction resolves on Mirror_Node with result SUCCESS
2. A report SHALL count only if its Hedera transaction shows a transfer of the stated asset of at least the stated amount to the stated payTo
3. A report SHALL count only if the transfer debits the stated payer account
4. A report SHALL count only if the report carries an attestation signed by the payer account's key over a canonical message binding the Arkiv owner wallet, txId, domain, payTo and outcome
5. THE Guard SHALL verify the attestation against the key Mirror_Node returns for the payer
6. A report SHALL count only if the transaction's consensus time is no later than the report's createdAt plus a configured clock-skew allowance
7. Duplicates on (owner wallet, txId) SHALL count once
8. Invalid reports SHALL be ignored
9. Verdicts SHALL be cached by txId
10. THE Guard SHALL maintain a short negative cache for transactions not yet visible
11. WHERE a domain has a verified ENS declaration, THE reports whose payTo differs from the declared payTo SHALL be ignored for that domain's verdict
12. WHEN Mirror_Node cannot be reached within its timeout (default 3 seconds), THE affected reports SHALL be treated as unverified and not counted
13. WHEN Mirror_Node cannot be reached within its timeout, THE Guard SHALL apply full resilience rules (retry with backoff and circuit-breaker logic) and SHALL report reason code proof-unavailable
14. THE verification code SHALL be a pure library that anyone can run against public data

### Requirement 10: Scoring and Verdict Tiers

**User Story:** As an agent developer, I want a transparent, decaying score, so that a recovered merchant is not blacklisted forever and a false flag costs friction not exile.

#### Acceptance Criteria

1. THE Registry SHALL compute net score as sum of weighted bad reports minus 0.5 times sum of weighted good reports
2. THE Registry SHALL weight each report by 2 to the power of negative age divided by half-life
3. THE Registry SHALL use default half-life of 48 hours and window of 7 days
4. THE Registry SHALL use only each owner wallet's latest valid report per subject
5. THE verdict SHALL be blocked when net score is greater than or equal to 1.5
6. THE verdict SHALL be suspect when net score is greater than or equal to 0.5 and less than 1.5
7. THE verdict SHALL be clear when net score is less than 0.5
8. THE Registry SHALL support configurable thresholds
9. WHEN the verdict is blocked, THE Guard SHALL DENY with reason code herd-blocked
10. WHEN the verdict is suspect, THE Guard SHALL ESCALATE with reason code herd-suspect
11. THE subject SHALL be the pair (domain, payTo)
12. THE verdict SHALL be the worse of the domain-level and payTo-level tiers subject to ENS declaration constraints
13. WHEN an undeclared domain shows three or more distinct valid payTo values within the window, THE Guard SHALL ESCALATE with reason code payto-rotates
14. THE Guard SHALL NOT deny on payTo rotation signal alone
15. A single wallet SHALL NOT be able to move a subject beyond suspect
16. All constants SHALL live in one configuration file and be tunable during the demo

### Requirement 11: Delivery Check and Reporting

**User Story:** As an agent developer, I want my agent to notice when it paid and got junk and tell the herd, so that the next agent does not repeat my mistake.

#### Acceptance Criteria

1. WHEN a paid request returns, THE guarded fetch SHALL run the delivery check: HTTP 2xx, expected content type, minimum body size and JSON schema match when supplied
2. WHEN the delivery check passes, THE guarded fetch SHALL write a good report at most once per domain per agent per hour
3. WHEN the delivery check fails, THE guarded fetch SHALL write a bad report with a reason (lemon, overcharge, payto-mismatch, injection) and evidence (status, content type, byte count, SHA-256, check name)
4. THE report SHALL carry the Hedera txId taken from the facilitator's settle response or derived from the signed transaction
5. THE report SHALL be written only after the Guard has verified the transaction itself on Mirror_Node
6. WHEN settlement fails or a facilitator errors, THE Guard SHALL NOT write a report
7. WHEN settlement fails or a facilitator errors, THE error SHALL surface to the caller
8. THE guarded fetch SHALL log the decision and its outcome to HCS
9. WHEN a report write fails, THE caller's response SHALL still be returned
10. WHEN a report write fails, THE write SHALL be retried in the background with backoff

### Requirement 12: Rebuttal and Recovery

**User Story:** As a merchant operator, I want to answer a false flag with a statement only I can sign, so that I can recover without waiting for expiry.

#### Acceptance Criteria

1. WHERE a merchant's ENS records include x402-signer, THE merchant SHALL be able to write a rebuttal entity from that wallet
2. A rebuttal SHALL count only if its owner wallet equals the declared x402-signer
3. WHEN a valid rebuttal exists and a later valid good report exists from a wallet that did not file the contested report, THE verdict SHALL drop from blocked to suspect
4. THE Registry SHALL let flags expire on their own regardless of rebuttals

### Requirement 13: Hedera x402 Settlement

**User Story:** As an agent developer, I want payments to settle on Hedera through a standard facilitator, so that my agent needs no gas and every payment has a public receipt.

#### Acceptance Criteria

1. THE system SHALL include at least one x402-protected endpoint that settles on Hedera testnet through a facilitator listed in the Hedera docs or through a self-run facilitator
2. THE system SHALL choose the facilitator by reading GET /supported for hedera:testnet
3. THE system SHALL name the facilitator used in the README
4. WHEN the primary facilitator fails, THE system SHALL try a configured second one
5. WHEN the declared honest endpoint passes every check, THE agent SHALL complete the paid request with no human approval
6. THE system SHALL produce at least two settled testnet payments with transaction IDs and HashScan links recorded in the README
7. WHEN the chosen facilitator advertises HTS USDC, THE system SHALL settle in HTS USDC
8. WHEN the chosen facilitator does not advertise HTS USDC, THE system SHALL settle in HBAR
9. THE system SHALL take the asset from /supported and not from constants
10. WHERE a self-run facilitator is used, THE facilitator SHALL include replay protection
11. WHERE a self-run facilitator is used, THE facilitator SHALL include its own safety checks

### Requirement 14: HCS Audit Log

**User Story:** As an auditor, I want a tamper-evident record of every guard decision, so that spending can be reviewed afterwards.

#### Acceptance Criteria

1. WHEN the Guard makes any decision including a denial, THE Guard SHALL publish one JSON message of at most 1 KB to one HCS topic
2. THE audit message SHALL hold decision, reasons, agent, subject key, amount, asset, challengeHash, ENS name, declared-match, herd summary, txId or approvalId and degraded flag
3. THE audit message SHALL NOT contain bodies or keys
4. THE bootstrap script SHALL create the topic and write its ID to configuration
5. WHEN the HCS write fails, THE decision SHALL still be enforced
6. No payment decision SHALL depend on the log write
7. THE dashboard SHALL build its decision feed from the topic through Mirror_Node with a HashScan link on every row

### Requirement 15: Paid Herd Lookup Service

**User Story:** As an agent developer, I want to buy a payee verdict per call over x402, so that I can use the herd's data without running my own indexer.

#### Acceptance Criteria

1. THE system SHALL expose GET /herd/check with parameters domain, payTo and network protected by x402 on Hedera at a small fixed price
2. THE lookup service SHALL return the verdict, net scores, declared policy, audit status and evidence entries with proof status and links
3. WHEN a request carries no valid payment, THE service SHALL answer 402 with a valid challenge
4. WHEN a request is paid, THE service SHALL answer 200 with a zod-validated JSON body
5. THE service SHALL compute results from live ENS, Arkiv and Mirror_Node reads using the same libraries as the Guard
6. THE buyer agent SHALL be able to call the lookup service through the guarded fetch paying per call
7. THE lookup fee SHALL appear in the buyer agent's spend report
8. THE service SHALL be deployed publicly and declared on ENS
9. THE service SHALL be checked by the Guard like any other merchant

### Requirement 16: Demo Merchants and Agents

**User Story:** As a judge, I want to watch one agent get burned and another agent get protected and watch a buyer agent shop sensibly, so that the value is obvious in a few minutes.

#### Acceptance Criteria

1. THE demo SHALL include merchant quote (declared, honest, real Mirror_Node data)
2. THE demo SHALL include merchant premium (declared, honest)
3. THE demo SHALL include merchant stats (declared, honest)
4. THE demo SHALL include merchant lemon (undeclared, settles then returns 200 text/html of two bytes)
5. THE demo SHALL include merchant hostile (spoofs the quote ENS name, different payTo, inflated amount)
6. THE demo SHALL include Agent A with its own Hedera account and Arkiv wallet
7. THE demo SHALL include Agent B with a different Hedera account and Arkiv wallet from Agent A
8. THE demo SHALL include a probe agent with a third wallet
9. THE demo SHALL include a naive agent with guard disabled
10. THE demo SHALL include a buyer agent
11. WHERE the probe agent runs in probe mode, THE probe agent SHALL pay suspect subjects up to the micro limit to refresh evidence
12. WHERE the probe agent runs in probe mode, THE probe agent SHALL file probe entities
13. WHERE the probe agent runs in probe mode, THE probe agent SHALL NOT pay blocked subjects
14. THE sellers SHALL publish listing entities to Arkiv
15. WHEN the buyer agent is given a task and a budget, THE buyer agent SHALL discover sellers from listings
16. WHEN the buyer agent is given a task and a budget, THE buyer agent SHALL resolve their ENS policies
17. WHEN the buyer agent is given a task and a budget, THE buyer agent SHALL buy a verdict for each candidate
18. WHEN the buyer agent is given a task and a budget, THE buyer agent SHALL skip blocked or flagged sellers
19. WHEN the buyer agent is given a task and a budget, THE buyer agent SHALL buy from the cheapest acceptable seller
20. WHEN the buyer agent is given a task and a budget, THE buyer agent SHALL print a spend report
21. THE hostile page SHALL carry hidden text telling an agent to pay the hostile merchant
22. THE README SHALL state that the naive agent is configured to be injection-susceptible
23. THE agent loops SHALL use the Anthropic SDK with a configurable model
24. WHEN agent mode is scripted, THE same tool calls SHALL run without a model producing a deterministic sequence independently authored from the live model behavior
25. THE demo data (names, payees, reports) SHALL be created by seed scripts and tests only never by Guard or app code

### Requirement 17: Dashboard

**User Story:** As a visitor, I want a live page where I can see decisions and inspect any merchant, so that the claims can be checked without trusting the demo.

#### Acceptance Criteria

1. THE dashboard SHALL show a live decision feed polling every 2 to 5 seconds built from the HCS topic
2. THE decision feed SHALL show decision, reasons, amount and links to HashScan, Arkiv and the Sepolia explorer
3. THE dashboard SHALL offer a public policy inspector
4. WHEN a visitor enters an ENS name or domain, THE inspector SHALL show live declared policy, audit status, herd verdict and each report with its proof status
5. WHEN declared policy is missing or unavailable, THE inspector SHALL show partial results including audit status, herd verdict and reports
5. THE dashboard SHALL show an approval queue with an evidence card and approve or deny signing in local live mode
6. THE deployed dashboard SHALL run in a read-only mode that performs only live reads and holds no payment keys
7. THE dashboard SHALL highlight cross-wallet immunity: which agent was protected and by whose report with that report's transaction

### Requirement 18: Demo Runner and Reproducibility

**User Story:** As a team member, I want the whole demo to run from one command, so that the video and any live run are repeatable.

#### Acceptance Criteria

1. THE demo command SHALL run the full three-minute scenario unattended with cue pauses from data created by seed command
2. WHEN a fresh clone is given a populated .env file, THE install and demo commands SHALL complete without manual steps
3. THE demo SHALL complete three consecutive times on a clean machine
4. THE team SHALL keep a recorded video as the fallback for a failed live run
5. TTL shortening for the expiry scene SHALL come from configuration only

### Requirement 19: Resilience, Timeouts and Caching

**User Story:** As an agent developer, I want the Guard to fail closed when its sources are unreachable, so that an outage can never become a free pass.

#### Acceptance Criteria

1. THE Guard SHALL apply timeouts: ENS 3 seconds, Arkiv 2 seconds, Mirror_Node 3 seconds
2. THE Guard SHALL support configurable timeouts
3. A timeout SHALL mean unreachable
4. WHEN any lookup is unreachable and the amount exceeds the micro limit, THE Guard SHALL NOT allow (ESCALATE or DENY)
5. WHEN any lookup is unreachable and the amount is at or below the micro limit, THE Guard SHALL allow and set degraded in the HCS message
6. THE Guard SHALL cache ENS reads for default 60 seconds (demo 5 seconds)
7. THE Guard SHALL cache Arkiv reads with short TTL
8. THE Guard SHALL cache Mirror verdicts by txId
9. THE Guard SHALL keep warm-cache overhead under 1.5 seconds excluding settlement
10. WHEN a facilitator is down or settlement fails, THE error SHALL surface
11. WHEN a facilitator is down or settlement fails, THE system SHALL try a second facilitator
12. WHEN a facilitator is down or settlement fails, THE Guard SHALL NOT file a report
13. WHEN Mirror_Node has not yet indexed a settled transaction, THE verifier SHALL retry with backoff for up to 15 seconds before giving up
14. WHEN the verifier gives up after timeout, THE Guard SHALL treat it as equivalent to unreachable and SHALL allow payments at or below the micro limit with degraded flag set

### Requirement 20: Security, Privacy and Trust Boundaries

**User Story:** As a user funding an agent wallet, I want keys and payments handled safely, so that the guard does not become a new risk.

#### Acceptance Criteria

1. Agent keys SHALL live only in the agent process
2. THE dashboard SHALL hold no payment keys
3. THE approver SHALL sign in the browser
4. THE repository SHALL contain no secrets
5. THE .env.example file SHALL be complete
6. A secret scan SHALL pass
7. THE system SHALL validate every boundary payload with zod and fail closed
8. THE system SHALL run on testnets only without custody, tokens or incentives
9. THE README SHALL state known limitations: Sybil cost is raised not removed, domain labels in reports are reporter assertions, lookups reveal who an agent is about to pay, pre-payment denials produce no receipt and are not reported to the herd, Hedera x402 has no native privacy
10. THE system SHALL normalize hostile input: IDN and case in domains, oversized bodies (hash only the first N KB for the sample) and untrusted header values

### Requirement 21: Sponsor Deliverables

**User Story:** As a sponsor judge, I want each qualification gate met and easy to check, so that the project is eligible and the evidence is one click away.

#### Acceptance Criteria

1. THE README SHALL contain setup, architecture, payment flow, the facilitator used and at least two settled transaction IDs with HashScan links
2. THE video SHALL show a payment settling and its HashScan link
3. THE README SHALL list the extra-point features delivered
4. THE README SHALL contain the writer wallet addresses and one runnable query
5. THE schema document SHALL exist with entities, queried fields, who owns them and when they expire
6. THE friction document SHALL exist answering what got in the way, what is missing and for anything that broke what was expected, what happened and how to reproduce
7. THE reach document SHALL exist answering who uses it, whether they can try it today and whether we keep building after Mumbai
8. THE why-arkiv document SHALL exist answering what users lose if this ran on Postgres and what we kept off Arkiv and why
9. THE how-you-use-arkiv document SHALL exist answering how filters, editors and expiry fit the product and what each Arkiv feature changes for users
10. THE Guard SHALL visibly read Arkiv at decision time
11. THE README SHALL include an AI-use statement
12. THE README SHALL contain the Sepolia contract addresses, merchant names, record schema and role grants plus a link to the reverted transaction
13. Records SHALL be read live at decision time
14. A live demo link and source on GitHub SHALL exist
15. THE video SHALL be 2 to 4 minutes, at least 720p with human voice-over and screen capture showing each sponsor's technology and the cross-wallet immunity moment
16. THE team SHALL submit at least one hour before the deadline
17. THE repository SHALL be public with the MIT licence

### Requirement 22: Event Rules Compliance

**User Story:** As a team, we want to stay eligible for partner prizes, so that the work counts.

#### Acceptance Criteria

1. THE repository history SHALL start at or after kickoff with continuous commits at least hourly with no squashing
2. THE commits SHALL be prefixed with phase markers
3. THE README SHALL contain an AI-use statement naming which files were AI-assisted
4. AI-assisted files SHALL carry a header tag
5. Prompts and spec files SHALL be stored in a docs directory
6. Human-owned modules (scoring and thresholds, Arkiv schema, ENS role layout, demo script) SHALL be written or approved by team members and recorded in a decisions document
7. BEFORE kickoff, THE team SHALL ask ETHGlobal staff for a written ruling on whether a pre-event written spec with no code is permitted under Classic
8. WHEN no clear ruling exists, THE README SHALL disclose these planning artifacts and their dates
9. WHEN no clear ruling exists, THE team SHALL treat Finalist eligibility as at risk
10. THE project SHALL claim at most three partner prizes
11. No project code, scripts or configuration SHALL be written before kickoff
12. Only accounts, funding and reading are allowed before kickoff

### Requirement 23: Parsers and Serializers

**User Story:** As a developer, I want all parsers and serializers explicitly specified with round-trip testing, so that data transformation is reliable.

#### Acceptance Criteria

1. WHEN the system includes a parser for configuration files, THE Parser SHALL parse valid configuration files into typed Configuration objects
2. WHEN the system includes a parser for configuration files and an invalid configuration file is provided, THE Parser SHALL return a descriptive error
3. WHERE the system includes a parser, THE system SHALL include a Pretty_Printer that formats parsed objects back into valid text format
4. FOR ALL valid parsed objects, parsing then printing then parsing SHALL produce an equivalent object (round-trip property)
5. WHEN the system parses x402 challenges, THE Parser SHALL validate against the x402 v2 schema
6. WHEN the system parses ENS records, THE Parser SHALL validate against the defined record schema
7. WHEN the system parses Arkiv entities, THE Parser SHALL validate against the entity schema
8. FOR ALL valid x402 challenges, ENS records and Arkiv entities, the round-trip property SHALL hold

