# GameDAO — Token Economic Model
**Version:** 1.4 (Draft)
**Status:** Internal Working Document
**Authors:** GameDAO Founding Team
**Date:** May 2026

---

## 1. Overview

GameDAO is a decentralized protocol for funding game development and distributing economic ownership of games to the communities that support them. The token economic model is designed around a single core principle: **value accrues to participants through real economic activity, not through artificial incentive mechanisms.**

This document defines the token architecture, economic flows, governance rights, and distribution structure for the GameDAO protocol.

---

## 2. Token Architecture

GameDAO operates a two-token architecture. The two tokens serve distinct but complementary purposes and are designed not to interfere with each other's value mechanics.

### 2.1 GAMEDAO — The Protocol Token

GAMEDAO is the native governance and value-accrual token of the GameDAO protocol. It is a fixed-supply ERC-20 token deployed on Arbitrum One.

**Primary functions:**

- Governance participation — voting on protocol parameters, treasury allocation, and funding proposals
- Protocol fee accrual — entitlement to a share of fees collected from all game revenue flowing through the protocol
- Treasury ownership — GAMEDAO holders collectively own the DAO treasury, which holds stablecoin reserves and a portfolio of game revenue token positions

**What GAMEDAO does not do:**

- GAMEDAO is not used to directly fund game development (studios receive stablecoins)
- GAMEDAO does not grant exclusive rights to any single game's revenue — that is the role of game revenue tokens
- GAMEDAO holders do not receive automatic distributions — fee accrual is governed through a governance-approved distribution mechanism

### 2.2 GDS — gameDAO Shares

**gameDAO Shares (GDS)** are fungible ERC-20 tokens minted on a per-game basis at the time a game receives funding. Each GDS represents a proportional claim on a specific game's on-chain revenue stream. They function as the equity-like instrument through which the community holds ownership in individual funded games.

GDS tokens are distinct from GAMEDAO and operate independently. They are tradeable, transferable, and can form secondary markets.

**Naming convention:**

Each funded game has its own unique GDS token with a ticker that combines the base prefix with a game-specific moniker. The proposed format is `GDS_<GAMENAME>` — for example, `GDS_NEBULA` for a game called *Nebula Drift*, or `GDS_VALOR` for *Valor Crown*. Game tickers are kept short (typically 3–6 characters after the prefix) to maintain exchange and wallet compatibility.

The unique-ticker-per-game design ensures GDS positions are unambiguously identifiable in wallets, block explorers, and exchanges, while preserving a clear visual link to the GameDAO protocol they originate from.

**GDS properties:**

- Fixed total supply, defined at minting
- Proportional revenue claim — holders receive distributions proportional to their share of total GDS supply for that specific game
- No governance rights over the GameDAO protocol (governance is reserved for GAMEDAO holders)
- May carry limited governance rights over game-specific decisions if agreed in the funding terms

---

## 3. Economic Flows

### 3.1 Revenue Sources

The protocol captures revenue from two sources:

**Primary sales:** A percentage of every game sale routes through the GameDAO revenue distribution contract. This applies to all games funded through the protocol, for as long as the game generates revenue.

**In-game economy fees:** A percentage of marketplace volume, in-game asset trades, and microtransaction revenue (where on-chain) routes through the same distribution contract.

Both revenue streams are captured at the smart contract level as a condition of the funding agreement, not dependent on voluntary studio cooperation post-launch.

### 3.2 The Protocol Fee

A protocol fee is applied to all revenue flowing through GameDAO's distribution contracts. The protocol fee is the primary mechanism through which GAMEDAO token holders benefit from every individual game sale across the entire portfolio of funded games.

All splits in this document are expressed as percentages of **gross revenue** (the total amount received by the revenue distribution contract before any deductions), and all percentages on a given transaction sum to 100%.

**Treasury Recoupment Priority**

Before the standard split is applied, the protocol implements a partial recoupment priority for the DAO Treasury. This ensures that the treasury recovers a meaningful portion of its capital outlay before full distribution flows to other parties — a discipline borrowed from traditional publishing economics, adapted for a community-owned protocol.

The mechanism works as follows:

- When the DAO Treasury funds a game with `F` USDC, a Recoupment Target is set at `R = 0.5 × F` (i.e., 50% of the funding amount).
- Until the Recoupment Target is reached, **30% of gross revenue** is diverted to the treasury as recoupment, in addition to the standard protocol fee.
- The remaining 70% of gross revenue is split normally between studio and GDS holders during the recoupment period.
- Once the Recoupment Target is reached, recoupment ends permanently for that game and all revenue flows through the standard split.

This means the treasury recovers 50% of its funding through a senior-priority mechanism while the remaining 50% remains exposed to normal commercial outcomes through the standard GDS position and protocol fee. The studio and GDS holders still receive revenue during the recoupment period — just at a reduced rate — preserving incentive alignment.

**Proposed initial split of gross revenue (post-recoupment):**

| Recipient | Proposed Value | Governance Adjustable |
|---|---|---|
| Protocol fee → DAO Treasury | 7% | Yes (within fee bounds) |
| Studio share | 69.75% (75% of post-fee remainder) | Per-deal |
| GDS holder pool (pro-rata to GDS holders) | 23.25% (25% of post-fee remainder) | Per-deal |
| **Total** | **100%** | |

**Split during recoupment period:**

| Recipient | Value | Notes |
|---|---|---|
| Recoupment → DAO Treasury | 30% | Senior priority until Recoupment Target reached |
| Protocol fee → DAO Treasury | 7% | Standard fee continues during recoupment |
| Studio share | 47.25% (75% of remainder after recoupment + fee) | |
| GDS holder pool | 15.75% (25% of remainder after recoupment + fee) | |
| **Total** | **100%** | |

**Bounds on the protocol fee:**

| Parameter | Value | Governance Adjustable |
|---|---|---|
| Protocol fee floor | 3% of gross revenue | Yes (supermajority) |
| Protocol fee ceiling | 12% of gross revenue | Yes (supermajority) |

**Bounds on recoupment parameters:**

| Parameter | Value | Governance Adjustable |
|---|---|---|
| Recoupment target percentage of funding | 50% | Yes (Tier 1, per-deal override allowed) |
| Recoupment rate of gross revenue | 30% | Yes (Tier 1, per-deal override allowed) |
| Maximum recoupment target | 100% of funding | Hard ceiling |
| Minimum recoupment target | 0% (no recoupment) | Per-deal exception |

**Bounds on studio / GDS holder split (of post-fee remainder, post-recoupment):**

| Parameter | Value | Governance Adjustable |
|---|---|---|
| Studio share floor | 60% of post-fee remainder | Per-deal (Tier 2 vote) |
| Studio share ceiling | 85% of post-fee remainder | Per-deal (Tier 2 vote) |

The protocol fee and recoupment flows are collected in the same currency as the game's revenue (stablecoin preferred) and routed to the DAO treasury.

### 3.3 Revenue Flow Diagram

**Phase 1: During Recoupment** (until 50% of funding amount returned to treasury)

```
   Game Sale / In-Game Transaction
            (100% gross revenue)
                    │
                    ▼
       Revenue Distribution Contract
                    │
   ┌──────────┬─────┴──────┬───────────┐
   │          │            │           │
  30%        7%         47.25%      15.75%
Recoupment Protocol     Studio     GDS Holder
→ Treasury    Fee →     Share        Pool
            Treasury               (pro-rata)
```

**Phase 2: Post-Recoupment** (Recoupment Target reached)

```
   Game Sale / In-Game Transaction
            (100% gross revenue)
                    │
                    ▼
       Revenue Distribution Contract
                    │
        ┌───────────┼───────────┐
        │           │           │
       7%        69.75%      23.25%
   Protocol     Studio      GDS Holder
    Fee →        Share         Pool
   Treasury                  (pro-rata
                            to GDS supply)
```

*All percentages above are of gross revenue and sum to 100%. The default split shown is for illustration — exact per-deal splits are negotiated at funding time and ratified through governance within the bounds defined in Section 3.2. Recoupment is the default mechanism but may be reduced or waived per-deal through governance.*

### 3.4 DAO Treasury Composition

The DAO treasury holds three asset classes:

**Stablecoin reserves** — protocol fees, recoupment flows, and remaining token-sale proceeds accumulated in USDC, used for new game funding, operational expenses, and future distributions.

**GDS portfolio** — the DAO's founding allocation of GDS tokens from every funded game. As games generate revenue, this portfolio appreciates in both GDS value and accumulated distributions.

**Operational reserve** — ETH or stablecoin reserve maintained for gas, infrastructure, and emergency operations. Sized at a minimum of 6 months of projected operational costs at all times.

### 3.5 Treasury Burn Rate Discipline

To prevent the depletion failure mode observed in other gaming DAOs (where ambitious funding commitments exceeded revenue recovery and led to treasury collapse), the protocol enforces a hard limit on the rate at which treasury capital may be deployed.

**Quarterly Burn Rate Cap:**

The total stablecoin value disbursed from the DAO treasury for new game funding in any rolling 90-day window cannot exceed **10% of the treasury's current stablecoin balance** at the start of that window.

Concretely: if the treasury holds $5M in stablecoins at the start of a quarter, the maximum that can be committed to new game funding proposals in that quarter is $500k. This scales naturally with treasury health — when the treasury is large and well-funded, more capital can be deployed; when revenue recovery is weak and the treasury contracts, deployment automatically slows.

**Mechanics:**

- The cap is enforced at the smart contract level when funding proposals are executed
- Already-committed milestone tranches from previously-approved funding count against the cap when they are *disbursed*, not when they were originally voted on
- Operational expenses, distributions to GAMEDAO holders, and other non-funding outflows are tracked separately and do not count against the new-funding cap
- The cap may be temporarily increased by Tier 1 governance vote (supermajority + extended discussion period) for exceptional circumstances, but cannot exceed 25% of treasury balance in any quarter under any circumstance

**Why this matters:**

This mechanism is the protocol's primary defense against the failure mode that destroyed TreasureDAO and similar projects: enthusiastic governance that commits more capital than the treasury can replenish through revenue. A burn rate cap is unglamorous but it is the discipline that distinguishes sustainable protocols from those that run out of money during their first downturn.

The cap should be viewed as a feature, not a constraint. A treasury that can fund games consistently over a decade is more valuable to the ecosystem than one that funds many games in year one and runs out by year three.

### 3.6 Treasury Distribution to GAMEDAO Holders

Protocol fees and recoupment flows accumulate in the DAO treasury. To resolve the ambiguity that would otherwise leave GAMEDAO holders without a clear yield mechanism, the protocol commits to a specific default distribution policy at launch.

**Operational Continuity Carve-Out**

Before any distribution is calculated, **10% of all protocol fees collected each quarter** are routed to the operational multisig to fund ongoing team compensation, infrastructure, legal, audits, and protocol maintenance. This is not a treasury allocation — it is a first-priority operational draw that ensures the protocol can continue functioning regardless of treasury health or governance decisions about distribution.

The operational multisig has a hard balance cap of **18 months of projected operational costs** at all times. Quarterly draws that would exceed this cap overflow automatically back to the DAO treasury. This prevents the carve-out from becoming a slush fund while guaranteeing continuity.

**Default Distribution Policy (applied to the remaining 90% of protocol fees):**

- **50% of the remaining fees** are distributed pro-rata to GAMEDAO holders of record at the snapshot date
- **50% of the remaining fees** are retained in the treasury to compound the funding capacity for future games
- Recoupment flows (the senior-priority capital recovery from funded games) are retained in full by the treasury and *not* distributed — they are returned principal, not yield
- Distributions are made in the same currency as the underlying revenue (USDC by default)
- Snapshot occurs at the end of each calendar quarter; distribution is executed within 14 days of the snapshot

**Effective fee allocation in plain terms:**

Of every $100 in protocol fees collected in a given quarter:
- $10 → Operational multisig (team, infrastructure, maintenance)
- $45 → GAMEDAO holders (quarterly distribution, pro-rata)
- $45 → DAO Treasury (retained for future game funding and NAV growth)

**Why a 10% operational carve-out:**

The founding team's salaries, infrastructure costs, legal fees, and smart contract maintenance are real, recurring operational costs that don't diminish as the protocol grows — they scale with it. Funding these exclusively from the token sale proceeds creates a finite runway that eventually runs out. A recurring protocol-fee carve-out converts operational funding from a one-time event into a sustainable ongoing mechanism, without reducing holder distributions to a level that undermines the token's value proposition.

**Governance Adjustment:**

All distribution parameters are governance-adjustable through a Tier 1 vote, subject to the following bounds:

| Parameter | Default | Floor | Ceiling |
|---|---|---|---|
| Operational carve-out | 10% | 5% | 20% |
| Protocol fee distribution to holders (of remaining) | 50% | 20% | 80% |
| Distribution cadence | Quarterly | Monthly | Annual |
| Operational multisig balance cap | 18 months projected costs | 6 months | 24 months |

**Treasury NAV Backing (secondary value mechanism):**

In addition to direct fee distribution, GAMEDAO holders retain claim on the underlying treasury value through the standard governance process — including the ability to vote on additional distributions, treasury asset rebalancing, or other value-realization mechanisms. The retained portion of protocol fees, the GDS positions held by the treasury, and any stablecoin reserves all contribute to the treasury's net asset value, which backs the long-term value of the GAMEDAO token.

This structure — direct quarterly distribution as immediate yield, treasury NAV growth as long-term backing, and guaranteed operational continuity as a protocol survival mechanism — ensures the protocol can serve all three constituencies simultaneously: token holders receive yield, the team operates sustainably, and the treasury grows to fund larger and more ambitious games over time.

### 3.7 Treasury Scaling Mechanisms

The token sale provides a finite initial capital base. Protocol fees and recoupment flows grow the treasury linearly with ecosystem activity. To fund progressively larger and more ambitious games over time — beyond what linear growth alone supports — the protocol includes two scaling mechanisms.

**A) Secondary Token Sale Rounds**

The protocol may conduct additional GAMEDAO token sales after launch, authorized exclusively through a Tier 1 governance vote and subject to demonstrated traction thresholds that must be met before a secondary round is eligible for proposal:

| Threshold | Minimum Required Before Secondary Round |
|---|---|
| Funded games successfully shipped | 3 |
| Cumulative protocol fee revenue generated | $500,000 USDC |
| Active GAMEDAO holder participation rate | 15% average over prior 4 quarters |
| Treasury stablecoin balance | Must exceed 6 months of operational costs |

These thresholds are not automatically triggered — they are eligibility conditions. A secondary round still requires a full Tier 1 governance vote with supermajority approval. The thresholds exist to ensure secondary rounds reflect earned traction rather than speculative premature dilution.

Secondary round proceeds follow the same allocation logic as the primary token sale (Section 7.2) and are governed by the same distribution rules. Any additional token supply from secondary rounds dilutes existing holders, which is why governance approval and traction thresholds are mandatory gatekeepers.

**B) Treasury Yield Strategy**

The treasury's idle stablecoin reserves — specifically the portion not committed to pending milestone disbursements — should not sit unproductive. A conservative, governance-approved yield strategy on idle reserves can materially augment treasury growth without requiring new token issuance or additional game revenue.

The operational parameters of the yield strategy are defined in a separate Treasury Management Specification. The following constraints apply at the tokenomics level and cannot be altered without a Tier 1 governance vote:

- Only **battle-tested, audited protocols** may be used (e.g., Aave, Compound, or equivalent RWA yield instruments)
- A maximum of **60% of idle stablecoin reserves** may be deployed in yield strategies at any time; the remaining 40% stays liquid as a safety buffer
- Yield generated from the strategy flows into the DAO treasury as stablecoin reserves, subject to the same 10% operational carve-out and 50/50 holder/treasury split as protocol fees
- The yield strategy may be suspended at any time by a Tier 2 governance vote if market conditions or protocol risk assessments warrant it

Together, secondary rounds and treasury yield create a compounding growth path: the treasury earns yield on idle capital while deployed, recoups investment through the priority mechanism, earns protocol fees on all game revenue, and can periodically raise additional capital through governance-approved secondary rounds as the ecosystem matures. This is the mechanism by which GameDAO graduates from funding modest indie games to funding larger, more ambitious projects over time.

---

## 4. Game Funding Mechanism

### 4.1 Funding Currency

All game development funding is disbursed in **USDC**. Studios are not exposed to GAMEDAO token price volatility. This protects development budgets and makes GameDAO funding attractive relative to token-denominated alternatives.

### 4.2 Milestone-Based Tranches

Funding is not disbursed as a lump sum. It is structured as milestone-based tranches, defined in the funding proposal and ratified through governance. A standard milestone structure might include:

- **Tranche 1 (20%)** — Released upon funding approval. Covers initial development setup.
- **Tranche 2 (30%)** — Released upon delivery of a verified playable prototype or vertical slice.
- **Tranche 3 (30%)** — Released upon completion of a content-complete build and commencement of QA.
- **Tranche 4 (20%)** — Released upon launch and verified on-chain revenue routing integration.

Milestone verification is performed by a designated governance committee or through community review, with on-chain evidence required (GitHub commits, deployed builds, integration tests).

### 4.3 GDS Issuance at Funding

At the time a funding proposal is approved, GDS tokens for that game are minted with a fixed total supply. The initial distribution split is proposed by the studio, reviewed by governance, and ratified as part of the funding agreement.

**Proposed default GDS distribution template:**

| Recipient | Allocation | Notes |
|---|---|---|
| Game Studio | 35% | Founding allocation, vested over development period |
| GameDAO Treasury | 25% | Permanent protocol position, not for sale |
| Public Sale | 20% | Sold to raise supplementary capital; proceeds to studio or treasury per governance |
| Supporter Pool | 15% | Reserved for GAMEDAO holders who stake behind the funding proposal; unlocks proportionally as milestones are completed (see Section 6.3) |
| Player/Community Reserve | 5% | Incentives, airdrops, early access rewards |
| **Total** | **100%** | |

These percentages are a default template. Each deal may vary within governance-approved ranges, provided the total sums to 100% and the Supporter Pool is never below 10%.

### 4.4 Revenue Routing Integration

As a condition of receiving funding, studios integrate GameDAO's revenue routing contract into their game's payment flow before launch. This integration:

- Intercepts game sale and in-game transaction revenue
- Applies the protocol fee
- Distributes the remainder to the studio wallet and GDS holder pool automatically
- Emits on-chain events for full transparency and auditability

For games with significant off-chain revenue channels (Steam, App Store, console storefronts), studios commit to a quarterly self-reporting and manual settlement mechanism, with governance retaining the right to audit. A future milestone for the protocol is developing oracle-based verification for off-chain revenue reporting.

### 4.5 Proposal Submission Pipeline

For GameDAO to attract high-quality game proposals, the submission process must be accessible to independent developers without deep crypto or DAO experience, while still ensuring proposals are substantive enough for meaningful governance evaluation. A two-stage pipeline balances these requirements.

**Stage 1: Letter of Interest (LOI)**

Any individual or studio may submit a Letter of Interest at any time through the GameDAO portal. The LOI is intentionally lightweight — a structured one-page document covering:

- Game concept and genre (2–3 sentences)
- Team composition and relevant experience
- Approximate funding requested and development timeline
- Target platform and audience
- One-line description of what makes the game distinctive

LOIs are reviewed by the Greenlight Committee within 30 days. The Committee responds with one of three outcomes: *Invite to Full Proposal*, *Conditional Invite* (with specific gaps to address), or *Decline* (with written rationale). Declining an LOI does not permanently bar a studio from reapplying with a different project.

The LOI stage exists to reduce wasted effort on both sides — studios don't spend weeks preparing a full proposal for projects that have a structural mismatch with GameDAO's criteria, and the Greenlight Committee doesn't review fully-formed proposals that could have been screened faster.

**Stage 2: Full Funding Proposal**

Studios invited to submit a Full Proposal produce a structured document covering all elements that governance needs to make an informed funding decision. The required components of a Full Proposal are specified in a separate Proposal Requirements Specification (to be developed). At a minimum, proposals cover: detailed game design, team credentials and past work, full budget breakdown, milestone schedule with verifiable deliverables, market analysis, revenue projections, GDS split parameters, and on-chain revenue routing commitment.

Full Proposals are published on-chain for a 14-day community review period before the Greenlight Committee produces its formal Greenlight Report. This allows GAMEDAO holders to engage with proposals, ask questions, and form opinions before the governance vote opens.

**Active Studio Outreach**

The protocol does not rely solely on inbound applications. An operational budget line is allocated for active outreach — identifying promising indie developers at game festivals, jam events, and developer communities, and inviting strong candidates to submit Letters of Interest. This is the primary mechanism for ensuring GameDAO sees high-quality proposals rather than only those from studios that happen to discover the protocol organically.

Outreach is managed by the founding team in the early phase, transitioning to a dedicated role as the protocol scales.

---

## 5. GAMEDAO Token Parameters

### 5.1 Supply

| Parameter | Value |
|---|---|
| Total supply | 1,000,000,000 GAMEDAO (1 billion) |
| Supply policy | Fixed — no inflation, no minting after genesis |
| Decimals | 18 |
| Standard | ERC-20 (Arbitrum One) |

A fixed supply is chosen deliberately. Value accrual comes from real revenue flows and treasury growth, not from supply manipulation. Burn mechanics may be introduced through governance at a future date if the protocol fee volume makes it meaningful, but are not designed in at genesis.

### 5.2 Token Allocation

| Bucket | Allocation | Amount | Vesting |
|---|---|---|---|
| DAO Treasury | 35% | 350,000,000 | Locked in governance contract, released by vote |
| Public Token Sale | 20% | 200,000,000 | Unlocked at TGE |
| Founding Team | 15% | 150,000,000 | 12-month cliff, 36-month linear vest |
| Pre-Sale / Early Investors | 10% | 100,000,000 | 6-month cliff, 24-month linear vest |
| Ecosystem & Grants Reserve | 10% | 100,000,000 | Governance-controlled, milestone-gated |
| Community & Contributor Rewards | 7% | 70,000,000 | Distributed via governance-approved contribution programs |
| Operational Reserve | 3% | 30,000,000 | Multisig-controlled, operational use only |

**Notes on specific buckets:**

*DAO Treasury (35%):* The largest single allocation reflects GameDAO's commitment to being genuinely community-owned. This pool funds game development, ecosystem growth, and governance-approved initiatives. No individual can access this unilaterally.

*Founding Team (15%):* Covers the CEO and Co-Founder & Head of Game Development. The 12-month cliff ensures founders cannot exit immediately post-launch. The 36-month total vest aligns founding team incentives with the protocol's long-term success. Internal split between founders is at the founding team's discretion and documented in a separate founding agreement.

*Ecosystem & Grants Reserve (10%):* Reserved for strategic partnerships, ecosystem grants, and future contributor compensation not covered by the community pool. Deployed only through governance votes with a minimum 30-day discussion period.

*Community & Contributor Rewards (7%):* Distributed through governance-approved programs to recognize contributors who add value to the protocol — code contributions, governance work, documentation, audits, community programs. Not emitted as blanket staking rewards. Specific distribution mechanisms are defined in separate operational specifications and may evolve as the protocol matures.

### 5.3 Token Generation Event (TGE)

At TGE, the following tokens enter circulation:

| Source | Circulating at TGE |
|---|---|
| Public Sale | 200,000,000 |
| Operational Reserve (partial) | 10,000,000 |
| **Total circulating at TGE** | **~210,000,000 (21%)** |

All other allocations are locked subject to their respective vesting schedules. This initial circulating supply of 21% is designed to provide meaningful market liquidity without creating excessive sell pressure.

---

## 6. Governance Model

### 6.1 What GAMEDAO Holders Vote On

Not all decisions require the same governance process. Decisions are categorized by stakes and urgency:

**Tier 1 — Protocol-level (highest stakes):**
- Changes to protocol fee parameters
- Token supply policy modifications
- Core smart contract upgrades
- Treasury allocation above threshold (proposed: >$500,000 USDC equivalent)
- Changes to governance rules themselves

*Requirements: 10% quorum, 67% supermajority, 7-day voting period, 3-day timelock before execution.*

**Tier 2 — Funding decisions (core operations):**
- Approving game funding proposals
- Ratifying GDS issuance and split parameters
- Approving milestone completions and tranche releases
- Removing a funded studio for milestone failure

*Requirements: 5% quorum, simple majority, 5-day voting period, 24-hour timelock.*

**Tier 3 — Parameter adjustments (operational):**
- Adjusting treasury distribution schedule
- Approving operational budget line items below threshold
- Electing governance committee members
- Community and ecosystem grant disbursements below threshold (proposed: <$50,000)

*Requirements: 3% quorum, simple majority, 3-day voting period, no timelock.*

**Emergency actions:**
Handled by a Security Council — a 5-of-9 multisig of elected community members — with power to pause contracts, freeze compromised addresses, and respond to exploits. All emergency actions require mandatory ratification by full governance within 14 days or are automatically reversed.

### 6.2 Voting Power

Voting power is not purely proportional to token holdings. The model separates economic entitlement (revenue share, proportional to tokens held) from governance influence (voting weight, modified by demonstrated participation).

**Baseline voting weight:** 1 GAMEDAO = 1 vote

**Active participation multiplier:** Tokens held by addresses with a verified governance participation history earn a multiplier on their voting weight. Unlike a purely time-based multiplier — which would compound the influence of early holders simply for holding tokens passively — this multiplier rewards *engagement*: actually voting on proposals, reviewing milestones, and contributing to governance discussions.

| Participation tier | Criteria (measured over trailing 6 months) | Voting multiplier |
|---|---|---|
| Baseline | No qualifying activity | 1.0x |
| Engaged | Voted on ≥ 25% of eligible proposals | 1.15x |
| Active | Voted on ≥ 50% of eligible proposals AND staked in ≥ 1 supporter pool | 1.3x |
| Committed | Voted on ≥ 75% of eligible proposals AND staked in ≥ 2 supporter pools | 1.5x |

This design is Sybil-resistant because participation must be demonstrated across many proposals over time, which is expensive to fake. It is also consistent with the principle of *earned* governance — multipliers reflect contribution to the governance process, not the passage of time.

The maximum participation multiplier is capped at **1.5x baseline**. This cap is intentionally conservative: the goal of the multiplier system is to nudge governance toward engaged participants, not to allow a sophisticated participant to override the will of a broader majority.

*Note: A more elaborate reputation and credentialing system — granting domain-specific governance weight based on demonstrated track record (curation accuracy, technical contribution, studio performance) — is acknowledged as a possible future direction but is not specified in this version of the document. It will be developed as a separate governance design once the protocol has operating history to draw from.*

### 6.3 Funding Vote Mechanics and Skin in the Game

To address the moral hazard of costless yes-voting on funding proposals, GameDAO uses a **conviction staking** mechanism rather than free vote budgets. Voting yes on a funding proposal does not earn anything by itself. To earn a position in the game's Supporter Pool (Section 4.3), a GAMEDAO holder must explicitly **stake** a portion of their GAMEDAO tokens behind the proposal.

**How conviction staking works:**

1. When a funding proposal is active, GAMEDAO holders may stake any amount of their GAMEDAO tokens behind a yes vote. Staking is voluntary — a holder can vote yes without staking, but earns no Supporter Pool position in that case.
2. Staked GAMEDAO is locked in the supporter contract for the duration of the funded game's milestone schedule (typically 12–24 months).
3. Each milestone the studio successfully delivers releases a proportional share of the game's Supporter Pool GDS tokens to stakers, distributed pro-rata to their stake size.
4. If the studio fails its milestones and funding is clawed back, stakers' GAMEDAO tokens are returned in full but they receive no GDS tokens. The opportunity cost is the locked time and the foregone yield elsewhere.
5. Optionally, a small slashing penalty (proposed: 0–5%, governance configurable, defaulting to 0 at launch) may be applied to staked GAMEDAO in cases of demonstrated studio fraud, with the slashed amount returned to the DAO treasury.

**Why this is better than a vote budget:**

A simple cap on the number of yes votes per holder fails to scale correctly: a whale with 10 million GAMEDAO would have the same N positions as a small holder, concentrating their disproportionate influence into a small number of "safest bet" games. Conviction staking solves this by making the *cost of supporting a game proportional to the conviction expressed* — a whale who wants a large allocation in a game's Supporter Pool must lock a correspondingly large amount of GAMEDAO, with real opportunity cost.

This creates a natural market for curation attention: small holders with high conviction can stake a meaningful share of their tokens and earn proportional GDS allocations, while passive whales who don't engage receive nothing from the supporter mechanism even if they hold large GAMEDAO balances.

**Supporter track record:** On-chain records of each address's staking history and the subsequent performance of supported games are maintained permanently. While the current document does not specify reputation credentials based on this track record, the data is preserved on-chain for use in any future curation reputation system that may be designed once the protocol has operating history. Only staked positions count toward this record — non-staking yes-votes do not generate any tracked history.

### 6.4 Greenlight Committee

Most game development funding fails commercially. This is true for traditional publishers staffed with industry veterans, and it will be more true for a DAO whose voters are not selected for game industry expertise. Token-weighted governance alone is insufficient to make sound funding decisions in an asset class as hit-driven and risk-prone as game development.

To address this, GameDAO operates a **Greenlight Committee** — an elected panel of token-holders with verifiable game industry experience who pre-screen funding proposals before they reach a full governance vote. The Committee acts as an expert filter, not a gatekeeper: it cannot fund games by itself, only recommend or flag concerns.

**Composition:**

- 5 to 9 members, elected by GAMEDAO holders through a Tier 2 governance vote
- Members serve renewable 12-month terms, staggered to ensure continuity
- Required qualifications: demonstrable game industry experience (shipped titles, studio leadership, published game design work, or comparable verifiable contribution). Qualifications are reviewed by existing committee members and ratified through the election vote.
- Compensation is drawn from the operational wallet at rates approved through the standard operational budget process
- Members are required to disclose all material conflicts of interest before reviewing any proposal in which they have a stake; conflicted members are recused from that specific review

**Mandate and Process:**

The Greenlight Committee reviews every funding proposal submitted to GameDAO and produces a public Greenlight Report covering:

- **Commercial viability assessment** — market positioning, genre saturation, comparable titles, target audience reachability
- **Production feasibility assessment** — team capacity, scope realism, milestone schedule credibility
- **Risk identification** — execution risks, IP risks, platform dependencies, technical challenges
- **Recommended funding tier** — *Endorsed*, *Acceptable with conditions*, *Not Recommended*, or *Reject*

Greenlight Reports are published on-chain and made publicly available before the full governance vote begins. The Committee may also suggest revisions to proposal terms (milestone structure, funding amount, recoupment parameters) that the studio is free to accept or decline.

**Authority Limits:**

The Greenlight Committee does *not* have the power to approve or reject funding proposals unilaterally. Its role is advisory and informational. The full GAMEDAO holder vote is always the final authority on funding decisions.

However, the Committee's recommendations carry procedural weight:

- Proposals rated *Endorsed* or *Acceptable with conditions* proceed to the standard Tier 2 governance vote
- Proposals rated *Not Recommended* still proceed to a vote but require a supermajority (60% rather than simple majority) to pass
- Proposals rated *Reject* still proceed to a vote but require both supermajority approval and elevated quorum (10% rather than 5%)

This structure preserves the principle of community sovereignty while creating a meaningful expert check on funding decisions. The community can still override the Committee, but doing so requires demonstrated conviction.

**Accountability:**

Committee members' recommendation history is tracked on-chain. Members whose endorsed games consistently fail commercially, or whose rejections turn out to be highly successful elsewhere, can be voted out at the next election. This creates a long-term feedback loop on the Committee's curation quality without giving the Committee permanent unaccountable authority.

The Greenlight Committee is the protocol's primary defense against the "hit-blind governance" failure mode: ambitious funding decisions made by participants without the industry context to distinguish promising projects from unrealistic ones.

---

## 7. Capital Formation

### 7.1 Pre-Sale (Friends & Early Investors)

A pre-sale round is conducted prior to the public token sale to raise initial operational capital. Pre-sale participants receive GAMEDAO tokens at a discount to the public sale price, subject to a vesting schedule.

| Parameter | Value |
|---|---|
| Discount to public price | 20–30% |
| Cliff | 6 months post-TGE |
| Vesting period | 24 months linear post-cliff |
| Instrument | SAFT (Simple Agreement for Future Tokens) |
| Maximum pre-sale allocation | 10% of total supply (100,000,000 GAMEDAO) |

Pre-sale proceeds are deposited into the operational multisig and used exclusively for: founder stipends, smart contract development, legal structuring, initial audit costs (supplemented by Arbitrum Audit Program grant where possible), and the first game prototype.

### 7.2 Public Token Sale

The public token sale is the primary capital formation event. 20% of total supply (200,000,000 GAMEDAO) is offered to the public. Proceeds are split between the DAO treasury (for game funding) and the operational wallet (for ongoing protocol development).

**Proposed proceeds allocation:**

| Destination | % of Proceeds |
|---|---|
| DAO Treasury (game funding) | 60% |
| Operational wallet (development, team, infrastructure) | 25% |
| Initial liquidity provision (DEX) | 10% |
| Legal and compliance reserve | 5% |

### 7.3 Grant Strategy

Grants are pursued in parallel with the token sale and do not affect the token allocation table. Grant funds are segregated by purpose:

- **Protocol development grants** (e.g., Arbitrum Foundation Grant, Ethereum Foundation ESP) → Operational wallet
- **Game studio grants** (e.g., Epic MegaGrants, Game7, SKALE) → Studio wallet, tracked separately
- **Audit grants** (e.g., Arbitrum Audit Program) → Applied directly against audit invoices

Grant income during the pre-launch phase is the primary mechanism for covering founder operational costs before the token sale occurs.

### 7.4 Founder Compensation

Founders are compensated through two mechanisms:

**Stipend (pre-launch):** A modest monthly stipend drawn from the operational wallet once any capital (grant or pre-sale) is available. Specific stipend amounts are defined in the operational budget — not in this tokenomics document — and are subject to governance approval through the standard operational budget process post-launch. The principle is that pre-launch stipends should be cost-of-living appropriate for each founder's location and substantially below market rates for equivalent senior engineering or leadership roles, reflecting that the primary compensation mechanism is the founder token allocation rather than salary.

**Token allocation (long-term):** The founding team's 15% token allocation, subject to the 12-month cliff and 36-month vesting schedule described in Section 5.2. This is the primary long-term compensation mechanism and aligns founding team incentives with protocol success over a four-year horizon.

Post-launch, founder compensation transitions to formal salaries funded by the operational portion of token sale proceeds, subject to governance approval of the annual operational budget.

---

## 8. The First Game

The first game funded through GameDAO is developed by the co-founding studio. It serves as the protocol's proof of concept — the first live demonstration of the full funding, milestone, GDS issuance, and revenue distribution mechanism.

### 8.1 Bootstrapping Policy

During the bootstrapping phase (defined as: prior to the onboarding of the first external studio), the co-founding studio operates under the same funding terms as any external studio would, with the following acknowledged exceptions:

- The founding team participates in the funding vote but publicly discloses their conflict of interest
- GDS split parameters for the first game are set by the founding team and disclosed in the public launch documentation, not subject to a competitive governance process
- The first game's milestone structure is defined in this document's companion Game Development Specification

Once external studios are onboarded, all funding decisions follow the full governance process with no founder exceptions.

### 8.2 First Game GDS Parameters (Proposed)

| Recipient | Allocation |
|---|---|
| Co-Founding Studio | 40% |
| GameDAO Treasury | 30% |
| Public Sale | 15% |
| Supporter Pool | 10% |
| Player Community Reserve | 5% |
| **Total** | **100%** |

The treasury allocation for the first game is intentionally higher than the default template (30% vs 25%) to maximize the DAO's portfolio position from its inaugural project, compensating for the reduced governance process during bootstrapping.

The Supporter Pool is set at the minimum allowed (10% rather than the default 15%) because during the bootstrapping phase the founding team votes on its own studio and would dominate the supporter mechanism. Reducing the pool size mitigates this concentration. Once external studios are onboarded, default parameters (15% Supporter Pool) apply.

---

## 9. Open Parameters (To Be Defined)

The following parameters are acknowledged as undecided and will be resolved in subsequent governance design work:

- Exact public token sale price and valuation methodology
- Specific design of any future reputation or credentialing system for governance weight modulation, including on-chain metrics that would qualify participants for credentials
- Off-chain revenue oracle design for games with significant non-on-chain sales channels (Steam, App Store, console storefronts)
- Studio buyback rights — whether studios can repurchase GDS positions from the DAO treasury and under what terms
- Multi-chain strategy — whether GDS tokens can be bridged and traded on chains other than Arbitrum One
- Governance quorum calculations — whether quorum is measured against total supply or circulating supply
- Slashing parameters for conviction staking — initial value is 0%, but a governance process for adjusting this in cases of demonstrated studio fraud requires definition
- Interaction between Public Sale GDS holders and Supporter Pool GDS holders — both end up holding economically equivalent assets through different acquisition paths, and any future protocol mechanisms that differentiate them must be designed deliberately
- Greenlight Committee operational details — compensation rates, election mechanics, term overlap structure, qualification verification procedures, and conflict-of-interest enforcement

---

## 10. Design Principles

This tokenomics model is built on the following explicit principles, against which future governance proposals should be evaluated:

**Real value, not artificial demand.** The GAMEDAO token derives value from genuine protocol revenue and treasury growth. Mechanisms that create artificial demand — circular token utility, unsustainable staking emissions, wash-trade incentives — are explicitly contrary to this model.

**Transparency over complexity.** Every economic flow in this model can be traced on-chain. Studios, token holders, and external observers can verify revenue distributions, treasury movements, and governance outcomes without trusting any individual actor.

**Earned governance, not bought governance.** Voting power is modified by demonstrated contribution and long-term commitment, not solely by capital. This is both an ethical design choice and a practical one — decisions about which games to fund are better made by participants with skin in the game and proven judgment.

**Proportional but not unlimited founder control.** The founding team is compensated fairly for genuine labor. Their influence over the protocol decays over time as the community grows and the vesting schedule progresses. The bootstrapping exceptions in Section 8 are acknowledged, temporary, and documented — not hidden.

**Progressive decentralization.** GameDAO launches with more founder influence than it will eventually have. This is honest and practical. The roadmap to full decentralization is written into this document from day one, not retrofitted when questioned.

---

*This document is a living specification. Parameters marked as proposed are subject to revision through the governance process prior to the token generation event. All changes to this document after TGE require a Tier 1 governance vote.*

*Version history:*
*v1.0 — Initial draft, May 2026*
*v1.1 — Critical review pass: fixed revenue split math (now anchored to gross revenue summing to 100%); added Supporter Pool as explicit GDS bucket; replaced vote-budget mechanism with conviction staking; replaced passive time-weighted multiplier with active participation multiplier; lowered combined multiplier cap from 3x to 1.5x; removed hardcoded founder stipend cap; expanded open parameters list.*
*v1.2 — Sustainability pass: added 50% Treasury Recoupment Priority (senior-priority revenue capture until 50% of funding is recovered); raised default protocol fee from 5% to 7% (with bounds adjusted to 3–12%); added Treasury Burn Rate Cap of 10% of stablecoin balance per quarter to prevent depletion failure mode; renumbered Treasury Distribution section to 3.6.*
*v1.3 — Token renaming and governance refinement: renamed GAME token to GAMEDAO; renamed GRT to GDS (gameDAO Shares), with per-game ticker format GDS_<GAMENAME>; removed reputation badge system from voting mechanics (deferred to future design); added Section 6.4 Greenlight Committee; resolved GAMEDAO holder yield ambiguity by committing to 50/50 default split between quarterly distribution and treasury retention.*
*v1.4 — Sustainability and scaling pass: restructured Section 3.6 to include 10% operational continuity carve-out from protocol fees (before holder distribution), with 18-month hard cap on operational multisig balance; added Section 3.7 Treasury Scaling Mechanisms covering governance-gated secondary token sale rounds (with traction thresholds) and conservative treasury yield strategy on idle reserves; added Section 4.5 Proposal Submission Pipeline covering two-stage LOI → Full Proposal funnel, Greenlight Committee review timelines, and active studio outreach mandate.*
