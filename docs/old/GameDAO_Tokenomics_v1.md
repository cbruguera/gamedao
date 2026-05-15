# GameDAO — Token Economic Model
**Version:** 1.0 (Draft)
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

### 2.1 GAME — The Protocol Token

GAME is the native governance and value-accrual token of the GameDAO protocol. It is a fixed-supply ERC-20 token deployed on Arbitrum One.

**Primary functions:**

- Governance participation — voting on protocol parameters, treasury allocation, and funding proposals
- Protocol fee accrual — entitlement to a share of fees collected from all game revenue flowing through the protocol
- Treasury ownership — GAME holders collectively own the DAO treasury, which holds stablecoin reserves and a portfolio of game revenue token positions

**What GAME does not do:**

- GAME is not used to directly fund game development (studios receive stablecoins)
- GAME does not grant exclusive rights to any single game's revenue — that is the role of game revenue tokens
- GAME holders do not receive automatic distributions — fee accrual is governed through a governance-approved distribution mechanism

### 2.2 GRT — Game Revenue Tokens

Game Revenue Tokens (GRTs) are fungible ERC-20 tokens minted on a per-game basis at the time a game receives funding. Each GRT represents a proportional claim on that specific game's on-chain revenue stream.

GRTs are distinct from GAME and operate independently. They are tradeable, transferable, and can form secondary markets. Each game has its own GRT with a unique ticker (e.g., GRT-GAMENAME).

**GRT properties:**

- Fixed total supply, defined at minting
- Proportional revenue claim — holders receive distributions proportional to their share of total GRT supply
- No governance rights over the GameDAO protocol (governance is reserved for GAME holders)
- May carry limited governance rights over game-specific decisions if agreed in the funding terms

---

## 3. Economic Flows

### 3.1 Revenue Sources

The protocol captures revenue from two sources:

**Primary sales:** A percentage of every game sale routes through the GameDAO revenue distribution contract. This applies to all games funded through the protocol, for as long as the game generates revenue.

**In-game economy fees:** A percentage of marketplace volume, in-game asset trades, and microtransaction revenue (where on-chain) routes through the same distribution contract.

Both revenue streams are captured at the smart contract level as a condition of the funding agreement, not dependent on voluntary studio cooperation post-launch.

### 3.2 The Protocol Fee

A protocol fee is applied to all revenue flowing through GameDAO's distribution contracts. The protocol fee is the primary mechanism through which GAME token holders benefit from every individual game sale across the entire portfolio of funded games.

**Proposed initial parameters:**

| Parameter | Proposed Value | Governance Adjustable |
|---|---|---|
| Protocol fee | 5% of gross revenue | Yes |
| Studio share | ~70–80% (net of protocol fee and GRT distributions) | Per-deal |
| GRT holder share | ~15–25% (net of protocol fee) | Per-deal |
| Protocol fee floor | 2% | Yes (supermajority) |
| Protocol fee ceiling | 10% | Yes (supermajority) |

The protocol fee is collected in the same currency as the game's revenue (stablecoin preferred) and routed to the DAO treasury.

### 3.3 Revenue Flow Diagram

```
Game Sale / In-Game Transaction
            │
            ▼
   Revenue Distribution Contract
            │
     ┌──────┴───────┐
     │              │
  5% Protocol    95% Remaining
  Fee → DAO         │
  Treasury      ┌───┴───┐
                │       │
           Studio    GRT Holders
           Share      (pro-rata)
        (~75–80%)    (~20–25%)
```

*Exact splits are per-deal parameters negotiated at funding time and ratified through governance.*

### 3.4 DAO Treasury Composition

The DAO treasury holds three asset classes:

**Stablecoin reserves** — protocol fees accumulated in USDC, used for new game funding, operational expenses, and future distributions.

**GRT portfolio** — the DAO's founding allocation of GRTs from every funded game. As games generate revenue, this portfolio appreciates in both GRT value and accumulated distributions.

**Operational reserve** — ETH or stablecoin reserve maintained for gas, infrastructure, and emergency operations. Sized at a minimum of 6 months of projected operational costs at all times.

### 3.5 Treasury Distribution to GAME Holders

Protocol fees accumulate in the treasury and are distributed to GAME holders through a governance-approved schedule. Two mechanisms are available and may be used in combination:

**Periodic distribution:** Governance votes to distribute a percentage of accumulated protocol fees to GAME holders on a quarterly or annual basis. Distributed pro-rata to GAME holdings at a snapshot date.

**Treasury NAV model:** No direct distribution. Instead, the treasury's growing value — in stablecoins, GRT portfolio, and fee accumulation — backs the GAME token's fundamental value. Holders realize value by selling GAME at a price that reflects treasury NAV, or through future governance decisions to distribute.

The choice between these models, and any hybrid combination, is a standing governance decision reviewable annually.

---

## 4. Game Funding Mechanism

### 4.1 Funding Currency

All game development funding is disbursed in **USDC**. Studios are not exposed to GAME token price volatility. This protects development budgets and makes GameDAO funding attractive relative to token-denominated alternatives.

### 4.2 Milestone-Based Tranches

Funding is not disbursed as a lump sum. It is structured as milestone-based tranches, defined in the funding proposal and ratified through governance. A standard milestone structure might include:

- **Tranche 1 (20%)** — Released upon funding approval. Covers initial development setup.
- **Tranche 2 (30%)** — Released upon delivery of a verified playable prototype or vertical slice.
- **Tranche 3 (30%)** — Released upon completion of a content-complete build and commencement of QA.
- **Tranche 4 (20%)** — Released upon launch and verified on-chain revenue routing integration.

Milestone verification is performed by a designated governance committee or through community review, with on-chain evidence required (GitHub commits, deployed builds, integration tests).

### 4.3 GRT Issuance at Funding

At the time a funding proposal is approved, GRTs for that game are minted with a fixed total supply. The initial distribution split is proposed by the studio, reviewed by governance, and ratified as part of the funding agreement.

**Proposed default GRT distribution template:**

| Recipient | Allocation | Notes |
|---|---|---|
| Game Studio | 40% | Founding allocation, vested over development period |
| GameDAO Treasury | 30% | Permanent protocol position, not for sale |
| Public Sale | 20% | Sold to raise supplementary capital; proceeds to studio or treasury per governance |
| Player/Community Reserve | 10% | Incentives, airdrops, early access rewards |

These percentages are a default template. Each deal may vary within governance-approved ranges.

### 4.4 Revenue Routing Integration

As a condition of receiving funding, studios integrate GameDAO's revenue routing contract into their game's payment flow before launch. This integration:

- Intercepts game sale and in-game transaction revenue
- Applies the protocol fee
- Distributes the remainder to the studio wallet and GRT holder pool automatically
- Emits on-chain events for full transparency and auditability

For games with significant off-chain revenue channels (Steam, App Store, console storefronts), studios commit to a quarterly self-reporting and manual settlement mechanism, with governance retaining the right to audit. A future milestone for the protocol is developing oracle-based verification for off-chain revenue reporting.

---

## 5. GAME Token Parameters

### 5.1 Supply

| Parameter | Value |
|---|---|
| Total supply | 1,000,000,000 GAME (1 billion) |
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
| Community & Contributor Rewards | 7% | 70,000,000 | Distributed via reputation/contribution system |
| Operational Reserve | 3% | 30,000,000 | Multisig-controlled, operational use only |

**Notes on specific buckets:**

*DAO Treasury (35%):* The largest single allocation reflects GameDAO's commitment to being genuinely community-owned. This pool funds game development, ecosystem growth, and governance-approved initiatives. No individual can access this unilaterally.

*Founding Team (15%):* Covers the CEO and Co-Founder & Head of Game Development. The 12-month cliff ensures founders cannot exit immediately post-launch. The 36-month total vest aligns founding team incentives with the protocol's long-term success. Internal split between founders is at the founding team's discretion and documented in a separate founding agreement.

*Ecosystem & Grants Reserve (10%):* Reserved for strategic partnerships, ecosystem grants, and future contributor compensation not covered by the community pool. Deployed only through governance votes with a minimum 30-day discussion period.

*Community & Contributor Rewards (7%):* Distributed through the reputation and badge system as contributors earn recognition for governance participation, curation track record, and protocol contribution. Not emitted as blanket staking rewards — earned through verified activity.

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

### 6.1 What GAME Holders Vote On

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
- Ratifying GRT issuance and split parameters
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

Voting power is not purely proportional to token holdings. The model separates economic entitlement (revenue share, proportional to tokens held) from governance influence (voting weight, modified by participation).

**Baseline voting weight:** 1 GAME = 1 vote

**Time-weighted multiplier:** Tokens held continuously for longer periods earn a multiplier on their voting weight. This rewards long-term commitment and is Sybil-resistant because accumulating time requires genuine holding.

| Continuous holding period | Voting multiplier |
|---|---|
| < 3 months | 1.0x |
| 3–6 months | 1.25x |
| 6–12 months | 1.5x |
| 12–24 months | 1.75x |
| > 24 months | 2.0x |

**Reputation badge multipliers:** Applied on top of the time-weighted baseline for specific decision categories:

- *Curator badge* — earned by GAME holders whose supported games hit milestones and generate revenue. Applies a multiplier (up to 1.5x) to funding decision votes only. Track record is measured on-chain.
- *Builder badge* — earned by verified protocol contributors (merged code, completed audits, governance documentation). Applies a multiplier (up to 1.5x) to Tier 1 technical votes only.
- *Governance participant badge* — earned by consistent long-term governance participation. Applies a small multiplier (1.1x) to all vote categories.

The maximum combined multiplier is capped at 3x baseline to prevent runaway concentration of governance power through badge accumulation.

### 6.3 Funding Vote Mechanics and Skin in the Game

To address the moral hazard of costless yes-voting on funding proposals, the following mechanics apply:

**Milestone-contingent GRT distribution:** GAME holders who vote yes on a funding proposal are registered as supporters. They do not receive GRT allocations immediately. GRTs from the supporter pool unlock proportionally as the studio hits verified milestones. A studio that fails to hit milestones results in supporters receiving no GRTs for that project. This creates genuine skin in the game without requiring token lockups.

**Vote budget:** Each GAME holder has a limited number of active funding-support positions at any time (proposed: 5 concurrent active positions per holder). This forces genuine prioritization rather than indiscriminate yes-voting. Unused positions do not accumulate.

**Curator reputation tracking:** On-chain records of each address's funding vote history and the subsequent performance of supported games are maintained permanently. This record is the basis for Curator badge issuance and multiplier calculation.

---

## 7. Capital Formation

### 7.1 Pre-Sale (Friends & Early Investors)

A pre-sale round is conducted prior to the public token sale to raise initial operational capital. Pre-sale participants receive GAME tokens at a discount to the public sale price, subject to a vesting schedule.

| Parameter | Value |
|---|---|
| Discount to public price | 20–30% |
| Cliff | 6 months post-TGE |
| Vesting period | 24 months linear post-cliff |
| Instrument | SAFT (Simple Agreement for Future Tokens) |
| Maximum pre-sale allocation | 10% of total supply (100,000,000 GAME) |

Pre-sale proceeds are deposited into the operational multisig and used exclusively for: founder stipends, smart contract development, legal structuring, initial audit costs (supplemented by Arbitrum Audit Program grant where possible), and the first game prototype.

### 7.2 Public Token Sale

The public token sale is the primary capital formation event. 20% of total supply (200,000,000 GAME) is offered to the public. Proceeds are split between the DAO treasury (for game funding) and the operational wallet (for ongoing protocol development).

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

**Stipend (pre-launch):** A modest monthly stipend drawn from the operational wallet once any capital (grant or pre-sale) is available. Proposed at cost-of-living appropriate levels for each founder's location, not to exceed a combined total of $8,000/month for the two-person founding team during the pre-launch phase.

**Token allocation (long-term):** The founding team's 15% token allocation, subject to the 12-month cliff and 36-month vesting schedule described in Section 5.2. This is the primary long-term compensation mechanism and aligns founding team incentives with protocol success over a four-year horizon.

Post-launch, founder compensation transitions to formal salaries funded by the operational portion of token sale proceeds, subject to governance approval of the annual operational budget.

---

## 8. The First Game

The first game funded through GameDAO is developed by the co-founding studio. It serves as the protocol's proof of concept — the first live demonstration of the full funding, milestone, GRT issuance, and revenue distribution mechanism.

### 8.1 Bootstrapping Policy

During the bootstrapping phase (defined as: prior to the onboarding of the first external studio), the co-founding studio operates under the same funding terms as any external studio would, with the following acknowledged exceptions:

- The founding team participates in the funding vote but publicly discloses their conflict of interest
- GRT split parameters for the first game are set by the founding team and disclosed in the public launch documentation, not subject to a competitive governance process
- The first game's milestone structure is defined in this document's companion Game Development Specification

Once external studios are onboarded, all funding decisions follow the full governance process with no founder exceptions.

### 8.2 First Game GRT Parameters (Proposed)

| Recipient | Allocation |
|---|---|
| Co-Founding Studio | 45% |
| GameDAO Treasury | 35% |
| Public Sale | 15% |
| Player Community Reserve | 5% |

The treasury allocation for the first game is intentionally higher than the default template (35% vs 30%) to maximize the DAO's portfolio position from its inaugural project, compensating for the reduced governance process during bootstrapping.

---

## 9. Open Parameters (To Be Defined)

The following parameters are acknowledged as undecided and will be resolved in subsequent governance design work:

- Exact public token sale price and valuation methodology
- Whether treasury distributions to GAME holders are periodic or NAV-based (or hybrid), and at what cadence
- Specific badge issuance criteria and multiplier calculation methodology
- Off-chain revenue oracle design for games with significant non-on-chain sales channels
- Studio buyback rights — whether studios can repurchase GRT positions from the DAO treasury and under what terms
- Multi-chain strategy — whether GRTs can be bridged and traded on chains other than Arbitrum One
- Governance quorum calculations — whether quorum is measured against total supply or circulating supply

---

## 10. Design Principles

This tokenomics model is built on the following explicit principles, against which future governance proposals should be evaluated:

**Real value, not artificial demand.** The GAME token derives value from genuine protocol revenue and treasury growth. Mechanisms that create artificial demand — circular token utility, unsustainable staking emissions, wash-trade incentives — are explicitly contrary to this model.

**Transparency over complexity.** Every economic flow in this model can be traced on-chain. Studios, token holders, and external observers can verify revenue distributions, treasury movements, and governance outcomes without trusting any individual actor.

**Earned governance, not bought governance.** Voting power is modified by demonstrated contribution and long-term commitment, not solely by capital. This is both an ethical design choice and a practical one — decisions about which games to fund are better made by participants with skin in the game and proven judgment.

**Proportional but not unlimited founder control.** The founding team is compensated fairly for genuine labor. Their influence over the protocol decays over time as the community grows and the vesting schedule progresses. The bootstrapping exceptions in Section 8 are acknowledged, temporary, and documented — not hidden.

**Progressive decentralization.** GameDAO launches with more founder influence than it will eventually have. This is honest and practical. The roadmap to full decentralization is written into this document from day one, not retrofitted when questioned.

---

*This document is a living specification. Parameters marked as proposed are subject to revision through the governance process prior to the token generation event. All changes to this document after TGE require a Tier 1 governance vote.*

*Version history: v1.0 — Initial draft, May 2026*
