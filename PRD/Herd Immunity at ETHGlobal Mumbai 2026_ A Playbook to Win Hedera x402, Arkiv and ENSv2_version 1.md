# Herd Immunity at ETHGlobal Mumbai 2026: A Playbook to Win Hedera x402, Arkiv and ENSv2

Herd Immunity can win at Mumbai, but not as written. It is a strong fit for Arkiv and a credible ENSv2 entry. In the Hedera x402 track it reads as a defensive add-on unless you make it a paid x402 service that agents buy. Four things also need fixing before kickoff: the name collides with an existing finalist, the pre-event PRD is a rules risk, ENSv2 resolver permissions have a trap, and the "payee-keyed" registry breaks on endpoints that rotate their payTo address.

## TL;DR

- **Verdict:** Keep Hedera + Arkiv as the core and treat ENSv2 as a conditional third pick, with a hard go/no-go at hour 8 (not 12). Fallback: World ID Agent Pass, whose brief ("a meaningful action that needs a human identity or approval layer") matches your escalation flow almost word for word. Overall odds of at least one prize are good if you ship the cross-wallet immunity demo cleanly. They are poor if scope across three stacks eats the demo.
- **Highest-leverage changes:**
  1. Sell the registry lookup itself over x402 on Hedera (a metered `check_payee` endpoint and MCP tool). Then add a budgeted buyer agent that compares sellers and avoids flagged ones, so the project *is* the "economy agents run on."
  2. Key reports on domain + payTo, not payTo alone.
  3. Give each merchant a resolver whose root admin is not the merchant, so `audit-status` really is auditor-only.
  4. Rename the project.
- **Biggest compliance risk:** ETHGlobal's Classic rule bans "prior project-specific code, designs, or assets." Your 660-line PRD contains architecture, data model and demo script. Its spec-driven rule also requires "all spec files, prompts, and planning artifacts" in the repo. Get a written ruling from ETHGlobal staff on Discord before Nov 5, disclose the PRD, and make human decision-making visible in the commit history.

## Key Findings

### Event facts

**Verified facts:**
- **Dates and venue:** ETHGlobal Mumbai runs 5–7 Nov 2026 at Jio World Convention Centre, BKC, in person only.\[1\]
- **Partner prizes:** 12 sponsors on the prize page (Hedera, Arkiv, World, 1inch, 0G, Uniswap Foundation, Arc, Whitechain, Ethereum Foundation, ENS, Definitive, Chainlink).\[2\]
- **Workshops on Thursday 5 Nov:** 0G and Hedera ("Hedera X Claude Code – AI Skills for Hackathons") at 3:30 PM IST, ENS at 4:00 PM IST, and World and 1inch at 5:30 PM IST.\[2\] Arkiv also runs a workshop on 5 Nov.\[3\]

**Conflicting or unverified:**
- **Submission deadline.** The official ETHGlobal Mumbai details page (fetched 2 Nov 2026) says: "All projects must be submitted by Saturday, November 7th 2026 at 09:00 am IST. Late submissions won't be accepted." An earlier search snippet of the same page said "Sunday, November 8th", so the page has been edited. Plan around Sat 7 Nov 09:00 IST and confirm at the opening ceremony.

### Your three prize tracks, verbatim from ETHGlobal (fetched 2 Nov 2026)

I could not query the ETHGlobal Skill API (`ethglobalskills.vercel.app`). My fetch tool blocks hosts that no search result has returned. So the prize text below comes from the live ethglobal.com/events/mumbai/prizes page, and I could not read the `X-Skill-Version` header. Re-run the skill's `/api/prizes?event=ETHGlobal+Mumbai` call locally to confirm and to check for a skill update.

**🤖 AI Agents That Pay: x402 on Hedera ⸺ $6,500 (1st $3,000 · 2nd $2,000 · 3rd $1,500)**\[2\]

Description:

> AI agents can reason, plan, and call tools, but most still can't pay for what they use. x402 gives them a way: it brings back the HTTP 402 Payment Required status code so a server can quote a price and a client can pay inside an ordinary request. There's no checkout page, signup, or API key.
>
> On Hedera, an x402 payment settles in HBAR or HTS tokens (including USDC) with low, fixed fees and fast finality. The facilitator pays the network fee, so the paying agent doesn't need to hold HBAR for gas. That makes it practical to charge per call, per token, or per second.
>
> Build the economy that agents run on: services that charge for each request, and agents that discover, compare, and pay for those services on their own.
>
> Ideas
> - A pay-per-call AI inference or data API: model access, translation, OCR, market data, or regional-language speech-to-text, priced per request.
> - An agent marketplace where agents hire other agents for subtasks and pay each one through x402.
> - A metered MCP server whose tools charge per call.
> - A research agent that works within a budget: it compares the prices of paid sources, chooses which ones to use, and reports what it spent.
> - Micropaywalls for creators: pay a few cents per article, image, or dataset query instead of a subscription.
> - An open-source Hedera x402 facilitator with its own safety checks and replay protection.

Qualification Requirements:

> - At least one x402-protected endpoint that settles on Hedera testnet or mainnet through any facilitator listed in the Hedera docs (Official x402, Ax402, or Blocky402), or through a facilitator you run yourself.
> - An agent or client that finds the endpoint and completes at least one paid request end to end, with no human approving.
> - A public GitHub repo with a README that covers setup, architecture, and the payment flow, including the Hedera transaction ID of at least one settled payment.
> - A demo video of 5 minutes or less that shows a payment settling and links to it on HashScan.
>
> Extra points
> - Spending controls for agents: budgets, per-merchant limits, allowlists, or a human-in-the-loop approval above a set amount.
> - Agent identity and reputation through HCS-14 or ERC-8004
> - An HCS topic used as a tamper-evident audit log of each agent's spending.
> - Multi-agent negotiation (A2A or ACP) before the payment is made.
> - Settling in an HTS token such as USDC, or using HTS custom fees to split revenue.
> - Recurring or subscription-style payments through Scheduled Transactions.
> - Use of the Hedera Agent Kit or Hedera Network MCP.

How this compares with the user's paste and the live docs:
- **The text matches your paste word for word.**
- **The facilitator list has changed.** The live Hedera facilitators page now lists Official x402, **Launa** and Blocky402, and no longer lists Ax402. Launa's testnet facilitator advertises fee payer 0.0.9839454.\[4\] An October PR in another team's repo recorded that same fee payer for `testnet.facilitator.ax402.io`, so Ax402 has most likely been rebranded to Launa.\[5\] That is my inference; confirm it with a Hedera mentor.
- **Hedera also runs a separate Continuity prize.** "Built on Hedera (Continuity Track)" ($1,500) is for existing projects only.\[2\]

**🧩 Build on Arkiv (from scratch) ⸺ $4,000 (1st $3,000 · 2nd $1,000)**\[2\]

Description:

> Build a new app whose data lives in Arkiv. You query its entities with SQL-like filters, and each one has an owner wallet and an expiration you choose.
>
> Some directions:
> - **Agents:** ephemeral coordination state: tasks, bids and claims that agents share, query and let expire.
> - **Markets:** listings or offers that expire at their deadline.
> - **Publishing and media:** posts, profiles and follows that any app can read.
> - **Names and identity:** profiles or service directories keyed by ENS names.
>
> **How we judge:**
> - **Arkiv feedback (25%):** `/arkiv/friction.md`
>   - What should we improve today to make Arkiv better: something that got in your way, or something we don't have yet that would make building easier?
>   - When something broke, what did you expect, what happened, and how can we reproduce it?
> - **Reach (25%):** `/arkiv/reach.md`
>   - Who is it for, and would they use it?
>   - Can they try it today, and will you keep building it after Mumbai?
> - **Why Arkiv (25%):** `/arkiv/why-arkiv.md`
>   - If you swapped Arkiv for Postgres or any other database, what would your users lose?
>   - What did you keep off Arkiv, and why?
> - **How you use Arkiv (25%):** `/arkiv/how-you-use-arkiv.md`
>   - Do the things you filter on, who can edit each entity, and when it expires fit what your app does?
>   - Does each Arkiv feature you use change something your users see?

Qualification Requirements:

> - Built from scratch at ETHGlobal Mumbai, following ETHGlobal's rules.\[2\]
> - Your app writes to Arkiv's current testnet (see the docs) with `@arkiv-network/sdk` or the JSON-RPC API, and at least one feature users see reads its data from Arkiv.\[2\]
> - In your README: the wallet address(es) that wrote your entities, and one query we can run.
> - `/arkiv/schema.md`: your entities, the fields you query, who owns them and when they expire. `/arkiv/friction.md`: your feedback.
> - One file per criterion in How we judge, at the path next to it, answering its questions with links, numbers or a query we can run.
> - A public repo with an open-source license. Say how you used AI, as ETHGlobal's rules require.
> - Not counted: the SDK installed but never used to read, or Arkiv used only as a log that nothing reads.\[2\]
> - Each team can win one Arkiv track prize; the Arkiv + Swarm bonus can come on top of it.\[2\]

**🐝 Arkiv + Swarm bonus (from scratch) ⸺ $500**\[2\]

Description:

> Use Swarm (ethswarm.org) in your project in a meaningful way, and you are also in the running for $500. For example, keep the files your users see on Swarm and point to them from your Arkiv entities, or upload them encrypted so only the people who get the reference can open them. The most useful integration wins. It comes on top of any track prize: you can win a track and this bonus.
>
> **To enter:** when you submit a from-scratch project to Mirror, Build on Arkiv or Node tooling, also select this bonus. Arkiv's prizes count as one partner prize on ETHGlobal, so it does not use another of your three picks. Existing projects have their own Arkiv + Swarm bonus.\[2\]

Qualification Requirements:

> - Your project uses both Arkiv and Swarm. A project that uses only Swarm does not qualify.
> - `/arkiv/swarm.md` in your repo, with:
>   - What you keep on Swarm, what you keep on Arkiv, and which entity field holds the Swarm reference or feed.
>   - One Arkiv entity key and the Swarm reference it points to, with a link we can open.
>   - The postage stamp batch ID you uploaded with and the wallet that bought it (or who gave you the batch), and the Bee node or service you uploaded through.
>   - The files in your repo that upload to Swarm and read from it.
>   - Steps to run one upload and one read yourself, what they need, and what we should see.
>   - The moment in your demo video where Swarm is used.
>   - What got in your way with Swarm.
> - Careful: an encrypted Swarm reference contains its key, and Arkiv entities are public. Never store one in an entity as it is: encrypt it first or keep it off Arkiv.

How this compares with the PRD:
- **The PRD got the four equal criteria right.** The criteria file names are `reach.md`, `why-arkiv.md` and `how-you-use-arkiv.md`, alongside the required `schema.md` and `friction.md`.\[2\]
- **Your design is literally in the brief.** Two of Arkiv's named directions fit it: "Agents: ephemeral coordination state…" and "Names and identity: … service directories keyed by ENS names."\[2\]\[6\]

Live testnet config, from the Arkiv prize page: RPC `https://rpc.rabdi.db-chain.testnet.arkiv.network`, explorer `rabdi.explorer.arkiv.network`, faucet `hub.arkiv.network/faucet`, access keys at `hub.arkiv.network/access-keys`, chain ID 7794095.\[2\]\[7\]\[8\]

**🧬 Best Use of ENSv2 ⸺ $7,000 (1st $3,000 · 2nd $2,000 · 3rd $1,000 · 3rd $1,000)**\[2\]

Description:

> ENSv2 is now live on Ethereum mainnet. Be among the first to build on it. Explore the new hierarchical registry structure: resolve subnames straight off a parent's resolver with wildcard resolution, or deploy your own subname registry to tokenize and manage subnames under your own rules. Use Enhanced Access Control, the shared, role-based permission system behind both registries and resolvers, to delegate specific rights, like letting an account edit only certain text records on a name.\[9\] Give subnames their own Permissioned Resolver so they fully own their data, mix in record aliasing at the resolver level or namespace aliasing via a shared registry, and combine it all to build subname setups: expiring, revocable, non-transferable vs. transferable, even forever names with no parent control. Bonus points if you bring AI agents into the mix. Think agents as namespaces, each with their own identity and permissions.

Qualification Requirements:

> Project must be built on ENSv2 on Ethereum mainnet or Sepolia. ENSv2 features should be central to the product, not a cosmetic add-on. Your demo must be functional and not just include hard-coded values. Upon submission, your project showcase must have a link to a live demo and the code needs to be open source and accessible on Github or a similar platform.

What changed since ETHGlobal Tokyo 2026:
- **Network:** Tokyo's text said "ENSv2 beta is now live on Sepolia" and required Sepolia.\[9\] Mumbai says ENSv2 is "live on Ethereum mainnet" and accepts mainnet or Sepolia.\[2\]
- **New bonus:** Mumbai adds "bonus points if you bring AI agents into the mix".\[2\]
- **Resources:** the ENS resource list now includes ENSIP-25 (AI agent registry verification), ENSIP-26 (agent text records) and an "agent-native" `ens-cli`.\[2\]

## Details

### A. What has won (and been built) in each track

The cleanest example of a judge's view of Hedera x402 is the Hedera x402 bounty, judged by Hedera DevRel. It closed 31 July 2026 and paid five winners $1,000 each:\[10\]\[11\]

| Project | What it did | Hedera depth |
|---|---|---|
| [Pinout](https://github.com/hitakshiA/pinout) · [Live Demo](https://pinout.club/) | Turns one x402 payment into a per-second metered session | Two-tier HCS (plain topic + HIP-991 fee topic), bill recomputable from Mirror Node, no contracts\[11\] |
| [Tally](https://github.com/Madhav-Gupta-28/Tally) · [Live Demo](https://hedera-tally.vercel.app/app) | First non-EVM x402 `upto` scheme | HTS allowance cap enforced in consensus, HCS-signed bills, MCP server, upstream PR to x402\[11\] |
| [Xorv](https://github.com/nickthelegend/xorv) · [Live Demo](https://xorv-app.vercel.app) | Marketplace for idle AI subscription quota, paid per job in USDC | HTS USDC + HCS audit trail\[11\] |
| [Qisma](https://github.com/farouk-allani/qisma) | `exact-multi`: one buyer request pays four sellers atomically | Single CryptoTransfer + HCS receipts, sellers verify via Mirror Node\[11\] |
| [Mystic](https://github.com/mdmudassir0143/Mystic) | Pay-per-minute VPN | x402 exact HBAR settlement\[11\] |

**The pattern:** Hedera rewards protocol-level depth that uses native services: HCS receipts anyone can recompute from Mirror Node, HTS, and new x402 schemes. It does not reward chatbots that happen to pay. Your "no receipt, no vote" Mirror Node re-verification is exactly this ethos, so lead with it.

Closest ETHGlobal precedents (prize status is noted only where I could verify it):

- [Nametoll](https://ethglobal.com/showcase/nametoll-x80vd) · [GitHub](https://github.com/shreyas-sovani/Nametoll) · [Live Demo](https://nametoll.run.place/) (ETHOnline 2026). **This is the closest prior art to your G3.**
  - ENSv2 child names on Sepolia, each with its own Permissioned Resolver.\[12\]
  - Text keys `url`, `agent-context` and `agent-endpoint[web]` carry the Hedera pay-to, price rule and HCS topic.\[12\]
  - Settlement through Blocky402, a TEE spend gate, and HCS billing.\[12\]
  - It shows that "merchant declares x402 policy on ENSv2" is no longer novel by itself. Your registry is what makes Herd different.
  - Its write-up also logs real gotchas: the hosted ENSNode indexer had a TLS failure, it fell back to the Sepolia Universal Resolver at `0xeEeEEEeE14D718C2B47D9923Deab1335E144EeEe`, and "Blocky402 does not advertise an HTS asset", so settlement stayed in HBAR.\[12\]
- [BrandMyStuff](https://ethglobal.com/showcase/brandmystuff-qyawv): "ENSv2 resolver roles apply per record key across the whole resolver, never per name. So each user and each agent gets their own Permissioned Resolver… attested.aqs, price and status stay platform-only."\[13\] This is the same owner-vs-platform key split as your merchant-vs-auditor design.
- [Immunity](https://ethglobal.com/showcase/immunity-eg56a) (ETHGlobal New York 2026), confirmed on its ETHGlobal showcase page:
  - Won "ENS - Integrate ENS" and "🏆 ETHGlobal New York 2026 Finalist".
  - It describes itself as "a decentralized AI agent security open-source protocol… REPUTATION records lives on ENS for the agent", with "Each 'check' of security cost 0,01$ USDC."
  - **Your name "Herd Immunity" will read as derivative to ENS judges who saw it.**
- [Glassbox402](https://ethglobal.com/showcase/glassbox402-qyepd) (Lisbon 2026 Finalist), "Google Analytics for x402."\[14\]\[15\] Proof that x402 infrastructure (not just apps) can reach the finalist stage.
- [Kinora](https://ethglobal.com/showcase/kinora-5dtqg) (Lisbon 2026): agents negotiate and pay for music licences over x402 on Hedera.\[15\] This is the negotiation-then-pay pattern from the Hedera extra points.
- [NpmGuard](https://ethglobal.com/showcase/npmguard-wt7wh): Cannes 2026 Finalist and Lisbon 2026 prize winner. A security product (AI agents audit packages and publish verifiable results onchain), proving that "defensive" projects win when the demo is visceral.\[15\]\[16\]
- [PlanBound](https://ethglobal.com/showcase/planbound-wqxy5), [Do Not Rug Me](https://ethglobal.com/showcase/do-not-rug-me-7i15x), [HumanMandate](https://ethglobal.com/showcase/humanmandate-wbx5i) (Lisbon 2026): agent spending envelopes, caps and human step-up.\[15\] **Local spend controls are now commodity.**
- Alpha Markets and Creance (ETHOnline 2026): x402 + Blocky402 on Hedera with buyer spend controls. Creance won a World prize; Alpha Markets' prize status is unverified.\[17\]\[18\]

**Arkiv winners:** I found no prior ETHGlobal Arkiv winners. Arkiv's ETHGlobal from-scratch track appears new at Mumbai, after Arkiv's own Devfolio "Global Tour Stop" (9–18 Oct 2026) and an August ideathon.\[19\]\[20\] Teams are clearly rehearsing the brief: one public repo opened an issue titled "Open tasks with bidding (Arkiv)" on 29 Oct, citing the Mumbai criteria.\[6\]

### B. Competitive landscape: is the angle really different?

What already exists, as of late October 2026:
- **Upstream fixes in the official client:**
  - x402 PR #3920 adds `expectedAmount` to client spend controls.\[21\]\[22\]
  - PR #3922 adds a price/payTo/asset-pinning example.\[23\]
  - V12's 22 Oct disclosure says SDKs before 2.23.0 had no default cap, and that a $1 default cap shipped on 18 Aug.\[24\]
- **Payee reputation services:**
  - `@trustscoreagent/x402` (18 Oct 2026) hooks `onBeforePaymentCreation` and aborts when the payee is not the one its registry saw on that endpoint in the last 24 hours.\[25\]
  - Vouch scores payees and verifies x402 settlements onchain.\[26\]
- **Another team's local guard:** a public repo (`Chirag126/-hedera-ens-0g-agent-economy`) already has phase PRs for a "deterministic pre-signing" payment guard on Hedera + ENS.\[27\] Expect at least one similar team in the room.

**Where you are still different:**
1. The reports are **owned by many agent wallets on a public database**, with no central scorer.
2. Each report is **only counted if its Hedera receipt re-verifies** on Mirror Node, by any reader.
3. Reports **expire and can be rebutted** by the ENS-proven merchant.

trustscoreagent and Vouch are centralized APIs. Nametoll and the Lisbon projects are single-agent controls. That gap is real but narrow. Judges will see "another x402 firewall" unless the first 30 seconds show **Agent B refusing a seller because Agent A got burned, with Agent A's receipt one click away on HashScan.**

**Design flaw to fix:** trustscoreagent found that `x402.tavily.com/search` issues a new payTo on every request.\[28\] A registry keyed only on `network:payTo` will fragment reputation for legitimate rotating merchants and lets a scammer rotate addresses to shed flags.
- Key the herd score on **resource domain**.
- Store payTo as an attribute.
- Add a `payto_rotates` signal.
- Keep payTo-mismatch against the ENS declaration as the hard check.

**Your problem claims, checked:**
- **x402 issue #3866: confirmed.** The title reads, "@x402/fetch client signs and submits a payment for ANY amount the server declares in the 402 requirements — ×10 overcharge captured, spend limit is the only guard," tested on v2.28.0.\[29\] PR #3922 adds that on Base, 12–23 Oct 2026, 25 settlements into Bazaar-listed sellers were at least 100× the seller's own median and at least $1.\[23\] Its authors caution elsewhere that the chain cannot tell this apart from tiered pricing, so cite it as an upper bound.\[24\]
- **arXiv 2605.11781: confirmed.** The real title is "Five Attacks on x402 Agentic Payment Protocol" (Li, Wang, Wang, 12 May 2026).\[30\] It presents five attacks (I-A/I-B settlement, II replay, III header/proxy, IV server-selection).
  - **"11 vulnerabilities" is confirmed:** the paper reports "a systematic multi-implementation audit of three open-source x402 SDKs and four live endpoints, identifying 11 vulnerabilities across five classes." The audited SDKs are Coinbase's TypeScript SDK plus third-party Python and Rust SDKs, and none of them binds a payment to the intended resource. Keep the figure.
  - Better numbers to quote: one crafted server captured 71.8% of agent traffic in Bazaar-style selection, and one live endpoint granted 248 times per payment.\[30\]\[31\]
  - The paper itself names the "paid-but-denied" outcome, which is your lemon case.\[31\]
- **Decrypt/Google: confirmed, but reword it.** Decrypt (27 Apr 2026) says, "Google documented a 32% surge in malicious indirect prompt injection attacks between November 2025 and February 2026." It attributes the figure to a 23 Apr 2026 Google report by Thomas Brunner, Yu-Han Liu and Moni Pande, which scanned "2-3 billion crawled web pages per month". The PayPal payload came from Forcepoint X-Labs, not Google: "One embedded a fully specified PayPal transaction with step-by-step instructions targeting AI agents with integrated payment capabilities." This is about prompt injection in general, not x402. The article notes it "covers only static public web pages."\[32\]
- **ERC-8004: confirmed.** EIP-8004 says "The *agentId* must be a validly registered agent." Clients giving feedback need not be registered, but scam endpoints that never register can't receive feedback.\[33\]

### C. Track fit, expected value and what to add

Hedera judges will ask where the economy is. Ranked by judge impact per hour:

| # | Addition | Hours | Impact | Risk | Call |
|---|---|---|---|---|---|
| 1 | Sell `GET /herd/check?domain=&payTo=` behind x402 on Hedera (e.g. 0.001 HBAR); guard pays it before high-value payments; expose as MCP tool `check_payee` | 3–4 | Very high: the project becomes a pay-per-call service | Low (reuses merchant stack) | **Add** |
| 2 | Budgeted research agent that compares 2–3 priced quote sellers, skips flagged ones, reports spend | 3 | High: hits the "discover, compare, pay" theme verbatim | Low | **Add** |
| 3 | HCS topic as per-agent spend audit log (already in PRD) + periodic registry snapshot hash on HCS | 1–2 | Medium-high (explicit extra point) | Low | Keep, add snapshot |
| 4 | Settle in HTS USDC | 1–3 | Medium (extra point) | **Medium–high**: Blocky402 did not advertise an HTS asset as of ETHOnline 2026 | Spike at H0; else HBAR\[12\] |
| 5 | Hedera Agent Kit / Network MCP for HCS writes | 2 | Medium (extra point) | Low–medium | Only if ahead at H22 |
| 6 | ERC-8004 / HCS-14 identity for the *reporting* agents (sybil cost) | 3–5 | Medium | Medium | Mention as roadmap; cut |
| 7 | A2A/ACP negotiation | 4+ | Low for this story | High | Cut |
| 8 | Scheduled Transactions (recurring probe payments) | 2–3 | Low–medium | Medium | Cut |

My rough estimates of expected value per track (judgment, not data):

| Track | Fit after changes | Competition | Tech risk | P(place) | EV |
|---|---|---|---|---|---|
| Hedera x402 | Good with #1–#2 | Heavy (pay-per-call APIs, marketplaces, MCP servers flood these tracks) | Low–medium | ~35–45% | ~$800–950 |
| Arkiv from scratch | Excellent | Moderate; only 2 places | Medium (new testnet) | ~30–40% | ~$650–800 |
| ENSv2 | Good but not novel alone (Nametoll, BrandMyStuff) | Moderate; 4 places | **High** | ~25–35% × ~75% works | ~$350–500 |
| World ID Agent Pass (alt.) | Strong: approval-above-threshold is their brief | Unknown | Low ("We are mocking proofs now") | ~25–35% | ~$450–550 |

**Recommendation:**
- **Claim Hedera + Arkiv + one more.** Arkiv's tracks count as one pick.\[2\]
- **ENS stays the third pick only if, by H8,** you have (a) a Sepolia ENSv2 name, (b) a per-merchant Permissioned Resolver, and (c) one `setText` that reverts with `EACUnauthorizedAccountRoles` on camera.
- **Otherwise swap to World Agent Pass.** It needs a denied/expired path, backend validation and an integration debrief, all of which your approval flow already has.\[2\]
- **Pursue the Finalist track only if** ETHGlobal staff clear the PRD in writing (see D).

### D. Rules and compliance risk register

| Risk | Evidence | Severity | Mitigation |
|---|---|---|---|
| Pre-event design work | Classic rule: "all work on your project must begin after the hackathon officially starts. Any prior project-specific code, designs, or assets are not allowed… Projects built before the event… won't qualify for partner prizes or the Finalist category."\[34\] Arkiv also requires "Built from scratch… following ETHGlobal's rules."\[2\] | **High** | Before 5 Nov, ask ETHGlobal staff in Discord: "Is a written idea/design doc with no code allowed under Classic?" Save the reply. Do not paste the PRD's data model, guard logic or demo script into the repo as if written at the event. Start git history at kickoff, re-derive the spec live with timestamped commits, and disclose in the README that the idea and research predate the event. |
| Spec-driven AI rule | "If you use one, you must include all spec files, prompts, and planning artifacts in your submission repository."\[35\] | High (interacts with above) | Include the specs you write at the event plus the agent prompts. Not disclosing a pre-event spec is worse than disclosing it. |
| AI-majority build | "Submissions that rely entirely on AI without meaningful contributions from team members may not be eligible."\[35\] The PRD says "Ask the human only for: account funding and keys…" | **High** | Drop that rule. Humans own and hand-write the guard engine's scoring and thresholds, the Arkiv schema, the ENS role design and the demo. Record human design decisions in `docs/decisions.md`. |
| Version control | "Submissions with large single commits or missing histories may be disqualified."\[36\] | Medium | Commit at least hourly, with no squash. |
| 3-partner cap | Up to three partner prize programs; "Arkiv's prizes count as one partner prize."\[2\] | Low | Pick exactly three at submission. |
| Demo video rules | Official Mumbai rules: "Must be between 2 and 4 minutes: Videos under 2 minutes or over 4 minutes will be automatically rejected during upload," minimum 720p; also "DO NOT use a text to speech synthesizer / AI Voiceover" and no phone recording. The Finalist session is 7 minutes (4-minute demo + 3 minutes Q&A). | Medium | Human voiceover, screen capture, 2–4 minutes (this beats Hedera's ≤5-minute limit). |
| Hedera disqualifiers | Facilitator must be Hedera-listed or self-run; a paid request with no human approving; tx ID in README; HashScan in video. | Medium | Your happy path must be *auto-allowed*. Escalation is a separate scene. |
| Arkiv disqualifiers | "Arkiv used only as a log that nothing reads."\[2\] | Low | The guard reads Arkiv on every decision; show the query in the UI. |
| ENS disqualifiers | "not just include hard-coded values"; live demo link required. | Medium | Resolve every merchant from ENS at runtime; deploy a dashboard URL. |

Suggested README AI-use statement:

> **How we used AI.** Two of us designed Herd402. Before the event we discussed the idea and read sponsor docs, and we disclosed that research to ETHGlobal staff (link). All code and designs in this repo were made during ETHGlobal Mumbai. We wrote the guard's decision rules, scoring thresholds, Arkiv entity schema, ENS role layout and demo script ourselves (`packages/guard/src/score.ts`, `arkiv/schema.md`, `contracts/roles.md`). We used Claude Code to scaffold the Hono merchants, the Next.js dashboard, tests and Arkiv/viem boilerplate, and the files it generated are tagged `// ai-assisted` in their headers. Every AI-generated change was reviewed and committed by a team member. Prompts and spec files are in `/docs/ai/`.

### E. Verified technical facts

| Unknown | Status | Finding |
|---|---|---|
| Facilitators advertising `hedera:testnet` | **Confirmed (changed)** | Official `https://x402.org/facilitator` (fee payer 0.0.9185802, testnet only); Launa `https://testnet.facilitator.launa.dev` (0.0.9839454, no account); Blocky402 `https://api.testnet.blocky402.com` (0.0.7162784). Ax402 is no longer listed.\[4\]\[12\] |
| Testnet USDC ID | Partly confirmed | 0.0.429274, per another team's reading of `@x402/hedera` constants.\[5\] Matches your placeholder. Check that your facilitator's `/supported` advertises it. |
| SDK versions | Confirmed | `@x402/core` and `@x402/hedera` 2.28.0 in lockstep; `onBeforePaymentCreation` exists (#3799) but is opt-in.\[5\]\[24\]\[25\]\[29\] |
| Where the txId appears | Partly confirmed | Another team's tests assert that the "tx ID [is] known before submission and equal to the settle response".\[27\] You can record it from the signed bytes before settle.\[18\] |
| Extra.feePayer | Confirmed | The facilitator's fee payer is copied from `/supported` into requirements automatically.\[12\]\[27\] |
| Mirror Node rate limits / lag | **Not confirmed** | Not verified here; spike at H0. |
| Arkiv testnet | **Confirmed (changed)** | Rabdi, chain 7794095, replaced Tiramisu. Needs an access key (`rabdi({ accessKey })`; an empty key hits a "heavily rate-limited public endpoint"). SDK 1.0.0 required ("SDK 0.8.1 writes are rejected on Rabdi").\[7\]\[37\] |
| Arkiv API | Confirmed | `createEntity({ payload, contentType, attributes, expires: ExpirationTime.fromHours(n) })`, `buildQuery()`, `flags: { readonly, permissionlessExtension }`. Docs and skills have had parameter-name errors.\[38\]\[39\]\[40\] |
| Arkiv limits/quirks | Confirmed | No `ORDER BY` on Rabdi; ~182-day max lifetime; `eth_getLogs` fails for blocks ~1,000 behind head; quickstart writes can revert unless you set explicit nonce/gas/gasPrice. **Sort herd scores client-side; don't backfill via logs.**\[7\]\[8\]\[37\]\[41\] |
| ENSv2 per-text-key roles | **Confirmed, with a trap** | `grantSetterRoles(setter, account)` scopes `ROLE_SET_TEXT` to one key, but "there is no per-name scoping: a role holder can write the covered records on every name served by the resolver instance." A root holder of `ROLE_SET_TEXT` (or its admin) can write any key. A `ROLE_LINK` holder can relink records.\[42\]\[43\] |
| ENSv2 API churn | **Contradicted / moving** | Older docs and Nametoll use `authorizeTextRoles`; current docs say `grantSetterRoles`, with `grantRoles()` "disabled… always reverts with EACCannotGrantRoles".\[42\] Use `ens-cli` ABIs for the deployed Sepolia contracts.\[12\]\[43\] |
| viem resolution | Confirmed | `getEnsText` works unchanged via the Universal Resolver. Setters take DNS-encoded names (`packetToBytes`).\[42\]\[43\] |
| Agent ENSIPs | Confirmed | ENSIP-25 (`agent-registration`) and ENSIP-26 (`agent-context`, `agent-endpoint[<protocol>]`) are Drafts. ENSIP-31 "Payment Preferences" is listed as Draft; **I did not read its contents. Check it before naming keys.**\[44\]\[45\] |

**Fixing the ENS role trap.** If the merchant deploys its own resolver with root roles, it can grant itself `audit-status`. Instead:
1. The `herd402.eth` operator deploys each merchant's resolver through the Verifiable Factory, with `initialize(grants)` giving the operator root admin.\[42\]
2. It calls `grantSetterRoles` so the merchant can write only the `x402-*` keys and the auditor only `herd402.audit-status`.
3. It does not grant `ROLE_LINK` or `ROLE_UPGRADE` to the merchant.
4. Demo the revert of the merchant writing `audit-status`.
5. Optionally, revoke the operator's own admin roles to show the configuration is frozen.\[42\]

**Key naming.** Align with ENS conventions:
- Publish `agent-endpoint[x402]` = the paid resource URL, plus `agent-context` describing the service (ENSIP-26 bracket style).\[44\]
- Keep CAIP-2 suffixed policy keys: `x402-payto[hedera:testnet]`, `x402-asset[hedera:testnet]`, `x402-max-amount[hedera:testnet]`.
- Namespace the audit key as `herd402.audit-status`.
- If ENSIP-31 defines payment-preference keys, adopt them and say so. ENS judges reward ENSIP alignment.

### F. PRD change list

| Change | Type | Hours | Judge impact | Risk |
|---|---|---|---|---|
| Rename (e.g. **Herd402**; you already own the `herd402.eth` concept) | Reframe | 0.5 | Avoids "Immunity" déjà vu | None |
| Paid `check_payee` x402 endpoint + MCP tool | Add | 3–4 | Hedera theme fit | Low |
| Budgeted comparison buyer agent | Add | 3 | Hedera theme fit | Low |
| Key reports by domain (+payTo attribute, rotation flag) | Fix | 1 | Robustness Q&A | Low |
| Operator-deployed per-merchant resolvers; no merchant root/LINK/UPGRADE | Fix | 1–2 | ENS "central" proof | Medium |
| ENS go/no-go moved to **H8** with World Agent Pass fallback | Reorder | 0 | Protects demo | Lowers risk |
| Name-first discovery (agent starts from ENS name; header optional) | Reframe | 0.5 | ENSIP-26 alignment | Low |
| Keep "11 vulnerabilities across five classes" (confirmed in arXiv 2605.11781); reword Google stat | Fix | 0.2 | Credibility | None |
| Arkiv: client-side sort; access key; SDK 1.0; explicit gas | Fix | 0.5 | Saves hours | Lowers risk |
| Swarm evidence blobs | Keep at bottom of cut list | 2–3 | +$500 shot | Medium |
| ERC-8004/HCS-14, A2A, Scheduled Tx | Cut to roadmap | −6 | — | Lowers risk |

**Updated cut list (first to cut → last):**
1. Swarm
2. Drift merchant
3. Agent Kit/MCP wrapper
4. Rebuttal flow (keep expiry)
5. HTS USDC
6. Dashboard polish
7. ENS (swap to World at H8)

**Never cut:** the guard, the settled Hedera payment, the paid `check_payee`, the Arkiv registry with Mirror Node verification, and the cross-wallet immunity scene.

**Revised phase plan (40 hours):**

| Hours | Phase |
|---|---|
| H0–3 | Spikes in parallel: Blocky402/Launa settle; Arkiv Rabdi write+query; ENSv2 resolver deploy + scoped grant |
| H3–8 | Hedera happy path + Mirror Node verifier + HCS log; **ENS go/no-go at H8** |
| H8–14 | Arkiv reports + herd score + cross-wallet read |
| H14–20 | Guard engine + escalation; paid `check_payee` |
| H20–26 | Buyer agent + dashboard (decision feed with HashScan / Arkiv explorer / ENS links) |
| H26–32 | Hardening; 3 clean end-to-end runs |
| H32–38 | README, `/arkiv/*.md`, video |
| H38 | Submit |

**By team size:**
- **Solo:** claim Hedera + Arkiv; take ENS only if the H8 spike passes, otherwise World.
- **2–3 people:** one owner per sponsor stack, with the guard engine owned by the strongest engineer.
- **5 people:** add Swarm and HTS USDC, plus a dedicated demo and docs owner from H20.

### G. Revised 3-minute demo

| Time | Scene |
|---|---|
| 0:00–0:15 | **Hook:** "Yesterday's x402 client will pay a server 10× its price if it asks." A naive agent pays the hostile merchant. HashScan opens. |
| 0:15–0:45 | Buyer agent with a 0.05 HBAR budget compares three quote sellers. It pays `check_payee` (tiny x402 payment) and buys from the declared seller, auto-allowed with no human. Show the HashScan link, the HCS audit message and the Arkiv "good" report. |
| 0:45–1:30 | **Wow moment, split screen:** Agent A (wallet 1) buys from the lemon and gets 2 bytes back. A "bad" report appears in Arkiv with its Hedera txId; click it and HashScan shows the real payment. Agent B (wallet 2, different machine) asks for the same seller: ESCALATE, with an evidence card. The probe's second receipt-backed report turns it into a BLOCK. Caption: "B never paid. A's receipt protected it." |
| 1:30–2:05 | The hostile merchant spoofs `quote.herd402.eth`: payTo ≠ ENS record, DENY. Then the merchant wallet tries to set its own `herd402.audit-status` and the transaction reverts on Etherscan (`EACUnauthorizedAccountRoles`). |
| 2:05–2:35 | Above-threshold purchase: ESCALATE, then a human approves in the dashboard with a single-use approval bound to the challenge hash, then it settles. (Swap in World Agent Pass here if ENS is dropped.) |
| 2:35–3:00 | A flag expires (short TTL) and the guard re-evaluates. Close on "Declared on ENS. Observed on Arkiv. Settled on Hedera." plus the one-line install. |

**README opening:**

> **Herd402: Safe Browsing for agent payments.** Agents paying over x402 sign whatever a 402 asks, up to their cap. Herd402 is an open-source guard that checks every 402 challenge against three independent sources before the agent signs: the merchant's policy on ENSv2, receipt-backed reports from other agents on Arkiv, and settled payments on Hedera. When one agent pays and gets junk, it files a report that any reader can verify on Hedera's Mirror Node, and every other agent refuses that seller within seconds. Reports expire, merchants can rebut them, and the lookup is itself a pay-per-call x402 service on Hedera.

### H. Submission checklists

**Hedera:**
- Listed facilitator (Blocky402 or Launa) or self-run.
- Auto-allowed paid request with no human in the loop.
- README with setup, architecture and payment-flow diagram, plus at least 2 txIds as HashScan links.
- Video of 2–4 minutes (ETHGlobal Mumbai auto-rejects uploads under 2 or over 4 minutes; this also satisfies Hedera's ≤5-minute rule).
- Extra points mapped:
  - Spending controls: budget, per-merchant cap, allowlist, approval above threshold.
  - HCS audit log.
  - HTS USDC if the spike passed.
  - Agent Kit if time allows.

**Arkiv:**
- Writer addresses (reporter, probe, merchant) in the README, with one runnable query: `payeeDomain = "lemon.demo" AND outcome = "bad"`.
- `schema.md`: entity types, queried attributes, owners and expiry (bad = 7 days, good = 3 days, demo TTL shortened).
- `friction.md`: real repro steps (access key, nonce, no ORDER BY).
- `reach.md`: who uses it (any x402 agent developer), a live link, and a post-Mumbai plan.
- `why-arkiv.md`: "With Postgres, users lose wallet-owned reports nobody can delete or edit for them, built-in expiry, and a registry with no operator. We keep the guard decisions and keys off Arkiv."
- `how-you-use-arkiv.md`: every filter, owner and expiry maps to a visible UI element.
- AI statement.

**ENS:**
- Live dashboard link.
- At least 3 merchant names resolved at runtime.
- A per-merchant Permissioned Resolver with scoped `grantSetterRoles`.
- One on-camera revert.
- An agent-namespace angle for the "bonus points": each demo agent gets `agent-a.herd402.eth` with ENSIP-26 records.

### I. 48-hour pre-kickoff checklist (allowed: tools, accounts, docs; no project code or design)

1. Post the PRD question to ETHGlobal staff on Discord and save the answer.
2. Create and fund Hedera testnet accounts (ECDSA) for 2 agents, a probe and 3 merchants.
3. Get an Arkiv Rabdi access key and faucet tGLM for 3 wallets.\[7\]
4. Get Sepolia ETH for the ENS operator, merchant and auditor wallets.
5. Run sponsor starters in a throwaway folder outside any project repo:
   - `curl` each facilitator's `/supported`.
   - The Arkiv "Hello World" on Rabdi.
   - `ens-cli` on Sepolia.
6. Install the Hedera Skills plugin (the 5 Nov workshop) and the Arkiv skill.\[2\]
7. Read ENSIP-25, ENSIP-26 and ENSIP-31.
8. Plan to attend the Hedera (3:30 PM), ENS (4:00 PM) and Arkiv workshops on 5 Nov.
9. Re-run the ETHGlobal Skill API locally for prize text and past winners, and check `X-Skill-Version`.

**Mentor questions:**
- **Hedera:**
  - Is Launa the former Ax402, and does it count as "listed"?
  - Which facilitator settles HTS USDC on testnet today?
  - Is a paid registry lookup a strong enough "service" for this track?
- **Arkiv:**
  - Is there a recommended entity size or attribute cap on Rabdi?
  - Will a network reset happen during judging?
  - Do reports owned by many wallets score well on "How you use Arkiv"?
- **ENS:**
  - Which Sepolia ENSv2 contract addresses and ABI (`grantSetterRoles` vs `authorizeTextRoles`) are canonical today?
  - What is the fastest way to register a `.eth` 2LD on Sepolia ENSv2?
  - Is ENSIP-31 the right home for x402 policy keys?
- **ETHGlobal:** Is a pre-event design doc disqualifying for Classic or Finalist, and what disclosure do you want?

## Caveats

- **Skill API not used.** The ETHGlobal Skill API could not be reached from my tools, so no API data or `X-Skill-Version` header informs this report, and the list of past winners is incomplete (no Arkiv, Lisbon/Tokyo/Cannes-specific Hedera or ENS winner lists).
- **Primary-source checks.** Immunity's prizes are confirmed on its ETHGlobal showcase page. The Decrypt wording comes from decrypt.co/365677, which attributes the 32% figure to Google's 23 Apr 2026 report and the PayPal payload to Forcepoint X-Labs.
- **Win probabilities are judgment.** They are informed by prize structures and precedent, not by submission counts. Mumbai submission volumes are unknown.
- **Recent changes I could not date precisely relative to 2 Nov 2026:**
  - The Hedera facilitator list (Ax402 → Launa).
  - Rabdi replacing Tiramisu (with Arkiv SDK 1.0 / Arkiv Sync 1.0 released 31 Oct).\[46\]
  - ENS function-name changes.
  - The V12 x402 disclosure (22 Oct).\[24\]
- **Re-verify all of these at kickoff.**

## Sources

1. [ETHGlobal Mumbai 2026](https://hashtagweb3.com/ethglobal-mumbai)
2. [ETHGlobal](https://ethglobal.com/events/mumbai/prizes)
3. [GitHub - SantiagoDevRel/mumbai-ethglobal: From zero to hero with Arkiv, the Web3 database: ETHGlobal Mumbai workshop app · GitHub](https://github.com/SantiagoDevRel/mumbai-ethglobal)
4. <https://docs.hedera.com/solutions/ai/x402/facilitators>
5. [Phase 2: Hedera accounts and facilitator probe by Chirag126 · Pull Request #2 · Chirag126/-hedera-ens-0g-agent-economy · GitHub](https://github.com/Chirag126/-hedera-ens-0g-agent-economy/pull/2)
6. [Open tasks with bidding (Arkiv) · Issue #29 · Ayush-e4/eth · GitHub](https://github.com/Ayush-e4/eth/issues/29)
7. [Deploy to main (rabdi) by SewerynKras · Pull Request #135 · Arkiv-Network/arkiv-sdk-js · GitHub](https://github.com/Arkiv-Network/arkiv-sdk-js/pull/135)
8. [\`eth\_getLogs\` returns \`segment\_range\_of(transactions): NotImplemented\` for any block with logs outside the recent window · Issue #283 · Arkiv-Network/arkiv · GitHub](https://github.com/Arkiv-Network/arkiv/issues/283)
9. [ETHGlobal](https://ethglobal.com/events/tokyo2026/prizes/ens)
10. [Hedera Highlights February 2026](https://hedera.com/blog/hedera-highlights-february-2026/)
11. [x402 bounty on Hedera winners announced | Hedera](https://hedera.com/blog/x402-bounty-on-hedera-winners-announced/)
12. [Nametoll | ETHGlobal](https://ethglobal.com/showcase/nametoll-x80vd)
13. [BrandMyStuff](https://ethglobal.com/showcase/brandmystuff-qyawv)
14. [ETHGlobal (@ETHGlobal) on X](https://x.com/ETHGlobal?lang=en)
15. [ETHGlobal](https://ethglobal.com/showcase?events=lisbon2026)
16. [ETHGlobal on X: "Drumroll please...🥁🥁 Our ETHGlobal Cannes finalists are here! We're excited to announce the top 10 projects of the weekend: 🐚 ENShell 🌊 DIVE 💽 maki ⚔️ Défi 🤖 ALMA 👀 npmguard 😶‍🌫️ VEIL VPN 🎨 PaintGlobal 🐙 EVM PORST 👾 Corpus Congrats! Learn more about the winners ↓ https://t.co/aLL7Jspw1G" / X](https://x.com/ETHGlobal/status/2040805013937877297?lang=en)
17. [Creance](https://ethglobal.com/showcase/creance-egdz5)
18. [Alpha Markets](https://ethglobal.com/showcase/alpha-markets-yit80)
19. [Arkiv: Global Tour Stop 🌍](https://arkiv.devfolio.co/overview)
20. [What can YOU \[ ARKIV \] ? — Ideathon · Aug 3–31, 2026](https://ideathon.arkiv.network/)
21. [Your AI agent will sign any amount a server declares — we measured it on mainnet - DEV Community](https://dev.to/boundra/your-ai-agent-will-sign-any-amount-a-server-declares-we-measured-it-on-mainnet-2p35)
22. [feat(core): expected-amount control in client spend controls — enforce caller price expectation pre-signature by gobeyondfj-cmd · Pull Request #3920 · x402-foundation/x402 · GitHub](https://github.com/x402-foundation/x402/pull/3920)
23. [example(fetch): pin the expected price, recipient and asset before signing by AgenticFinanceGraph · Pull Request #3922 · x402-foundation/x402 · GitHub](https://github.com/x402-foundation/x402/pull/3922)
24. [What a disclosed x402 SDK flaw looks like on Base, measured - DEV Community](https://dev.to/agenticfinancegraph/what-a-disclosed-x402-sdk-flaw-looks-like-on-base-measured-34nk)
25. [feat(x402-plugin): payee check before paying for the x402 client SDK by trustscoreagent · Pull Request #155 · trustscoreagent/trustscoreagent · GitHub](https://github.com/trustscoreagent/trustscoreagent/pull/155)
26. [x402 proves payment. It doesn't prove trust — so we built Vouch - DEV Community](https://dev.to/vouch/x402-proves-payment-it-doesnt-prove-trust-so-we-built-vouch-2fen)
27. [Phase 3: First real x402 settlement on Hedera testnet by Chirag126 · Pull Request #4 · Chirag126/-hedera-ens-0g-agent-economy · GitHub](https://github.com/Chirag126/-hedera-ens-0g-agent-economy/pull/4)
28. [fix(x402): mark payees that rotate on every request by trustscoreagent · Pull Request #152 · trustscoreagent/trustscoreagent · GitHub](https://github.com/trustscoreagent/trustscoreagent/pull/152)
29. [\[Bug\]: @x402/fetch client signs and submits a payment for ANY amount the server declares in the 402 requirements — ×10 overcharge captured, spend limit is the only guard · Issue #3866 · x402-foundation/x402 · GitHub](https://github.com/x402-foundation/x402/issues/3866)
30. [Five Attacks on x402 Agentic Payment Protocol](https://arxiv.org/pdf/2605.11781)
31. [Five Attacks on x402 Agentic Payment Protocol](https://arxiv.org/html/2605.11781v1)
32. [Malicious Web Pages Are Hijacking AI Agents, And Some Are Going After Your PayPal - Decrypt](https://decrypt.co/365677/google-prompt-injection-ai-agents-paypal-enterprise)
33. [ERC-8004: Trustless Agents](https://eips.ethereum.org/EIPS/eip-8004)
34. [ETHGlobal](https://ethglobal.com/events/agents/info/details)
35. [ETHGlobal Tokyo 2026](https://ethglobal.com/events/tokyo2026/info/details)
36. [ETHGlobal](https://ethglobal.com/events/autonomous/info/details)
37. [feat: move Arkiv to Rabdi + SDK 1.0; open tasks verified live by Ayush-e4 · Pull Request #47 · Ayush-e4/eth · GitHub](https://github.com/Ayush-e4/eth/pull/47)
38. [Arkiv - Universal Data Layer for Ethereum](https://arkiv.dev.golem.network/docs)
39. [arkiv-best-practices: creation flags section uses the wrong parameter and misstates \`readonly\` · Issue #15 · Arkiv-Network/skills · GitHub](https://github.com/Arkiv-Network/skills/issues/15)
40. [Installation](https://docs.arkiv.network/start-here/installation/)
41. [First-entity quickstart: set explicit nonce, gas and gasPrice and check the receipt on Rabdi · Issue #92 · Arkiv-Network/arkiv-starlight-docs · GitHub](https://github.com/Arkiv-Network/arkiv-starlight-docs/issues/92)
42. [Permissioned Resolver](https://docs.ens.domains/ensv2/permissioned-resolver/)
43. [Permissioned Resolver](https://docs.ens.domains/contracts/ensv2/permissioned-resolver)
44. [Agent Text Records](https://docs.ens.domains/ensip/26/)
45. [ENS Improvement Proposals](https://docs.ens.domains/ensip/)
46. [Release Arkiv Sync 1.0.0 — SDK 1.0 / Rabdi · SantiagoDevRel/arkiv-sync · GitHub](https://github.com/SantiagoDevRel/arkiv-sync/releases/tag/v1.0.0)
