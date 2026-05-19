# GameDAO — Token Economic Model
**Version:** 1.6 (Draft)
**Status:** Internal Working Document
**Authors:** GameDAO Founding Team
**Date:** May 2026

---

## 1. Overview

GameDAO is a decentralized platform for funding game development and distributing economic ownership of games to the communities that support them. The token economic model is built on a single core principle: **value accrues to participants through real ownership, not through fees or artificial incentive mechanisms.**

The DAO does not tax game revenue. It earns from game revenue the same way every other participant does — by holding Game Shares. Every funded game has a defined set of shareholders: the Game Makers who built it, the investors who funded it, the community who supported it, and the DAO itself. All shareholders earn proportionally from the game's success. No party extracts value above and beyond their ownership stake.

GameDAO does not pre-fund a treasury through a token sale. It launches with one or two games already in development, each raising capital directly from the community through individual funding rounds. Treasury income is generated organically: from a platform fee charged on each funding round, and from revenue distributions on the DAO's own Game Share holdings.

The GAMEDAO token is never sold. It is earned through positive contributions to the ecosystem — funding games, participating in governance, contributing to the platform. This makes governance a reflection of demonstrated participation rather than purchased influence.

---

## 2. Token Architecture

GameDAO operates a two-token architecture. The two tokens serve distinct but complementary purposes and are designed not to interfere with each other's value mechanics.

### 2.1 GAMEDAO — The Earned Protocol Token

GAMEDAO is the native governance and value-accrual token of the GameDAO platform. It is an ERC-20 token deployed on Arbitrum One.

**GAMEDAO is not sold or purchased directly.** It is earned exclusively through positive contributions to the GameDAO ecosystem. This ensures that governance influence reflects demonstrated commitment to the ecosystem rather than capital alone.

**Primary functions:**

- Governance participation — voting on platform parameters, treasury allocation, and funding proposals
- Revenue accrual — proportional entitlement to distributions from the DAO treasury, which is funded by the platform fee and the DAO's Game Share holdings across all funded games
- Treasury ownership — GAMEDAO holders collectively govern the DAO treasury

**What GAMEDAO does not do:**

- GAMEDAO cannot be purchased directly from the protocol
- GAMEDAO does not grant rights to any specific game's revenue — that is the role of Game Shares
- GAMEDAO is not used to fund games directly

**Relationship to Game Shares:**

GAMEDAO and Game Shares are complementary instruments operating at different levels. Game Shares give holders a direct revenue stake in one specific game. GAMEDAO gives holders governance rights over the platform and a claim on treasury distributions, which are sourced from the DAO's aggregate Game Share portfolio across all funded games. A participant who funds a game receives both — Game Shares for that specific game, and GAMEDAO tokens as a reward for ecosystem participation.

### 2.2 Game Shares — Per-Game Revenue Tokens

**Game Shares** are fungible ERC-20 tokens minted on a per-game basis when a funding round is approved. Each Game Share represents a proportional ownership stake in that specific game's revenue stream. All Game Share holders — Game Makers, investors, the DAO, and community participants — earn revenue from the game in exactly the same way: proportionally to their holdings, with no party receiving preferential extraction above their ownership stake.

Game Shares are distinct from GAMEDAO and operate independently. They are tradeable, transferable, and can form secondary markets.

**Naming convention:**

Each game has its own unique Game Share token with the ticker format `GS_<GAMENAME>` — for example, `GS_NEBULA` for *Nebula Drift* or `GS_VALOR` for *Valor Crown*. Tickers are kept short (3–6 characters after the prefix) for exchange and wallet compatibility. The `GS_` prefix unambiguously identifies the token as a GameDAO-issued Game Share.

**Game Share properties:**

- Fixed total supply, defined at minting
- Proportional revenue claim — all holders receive distributions pro-rata to their share of total supply
- Revenue split shifts progressively in favor of Game Makers as milestones are completed (see Section 3.2)
- No governance rights over the GameDAO platform — platform governance is reserved for GAMEDAO holders
- May carry limited governance rights over game-specific decisions if agreed in the funding terms

---

## 3. Economic Flows

### 3.1 Treasury Income Sources

The DAO treasury is a single unified fund that finances the GameDAO platform itself — team compensation, infrastructure, smart contract development, audits, legal, the AI assessment system, community programs, and all other platform operations. The treasury does not fund game development; games are funded exclusively through their own funding rounds.

The treasury has two income sources:

**A) Platform Fee on Funding Rounds**

When a game's funding round closes successfully, the platform retains a percentage of the total amount raised. This fee is charged once per game, collected in USDC, and flows directly into the DAO treasury.

| Parameter | Default | Governance Adjustable |
|---|---|---|
| Platform fee rate | 5% of total raised | Yes (Tier 1 vote) |
| Platform fee floor | 2% | Yes (supermajority) |
| Platform fee ceiling | 10% | Yes (supermajority) |

This fee is a platform service charge for hosting the funding round infrastructure — not a tax on game revenue. It is paid once, at the time of the raise, and does not affect the ongoing revenue distribution to Game Share holders.

**B) Game Share Revenue Distributions**

The DAO treasury holds a standard allocation of Game Shares in every funded game (see Section 4.3). As funded games generate revenue, the treasury receives distributions from its Game Share holdings proportionally, exactly as any other Game Share holder would. There is no separate extraction mechanism — the DAO earns as an owner, not as a taxing authority.

These two income sources together mean the treasury earns immediately when a game raises capital, and then continues to earn over the long term as funded games generate revenue. The treasury's income grows as more games are funded and as the portfolio of funded games matures.

### 3.2 Progressive Revenue Split

Game Share revenue is not distributed with a static split. Instead, the revenue distribution uses a **milestone-triggered progressive split** that shifts in favor of Game Makers as the game matures and proves itself.

**The rationale:** Early investors take maximum risk — they are funding a game that does not yet exist. They should be compensated with a higher revenue share early on. As milestones are completed and the game proves its viability, the split progressively normalizes toward a Game Maker-favorable equilibrium. At full maturity, Game Makers earn the majority of their game's revenue — a fair outcome for the team that built and maintains it.

**How it works:**

At funding approval, the revenue split is at its most investor-favorable setting. Each verified milestone completion shifts the split one step toward the Game Maker-favorable equilibrium. The number of steps corresponds to the number of milestones in the funding agreement (typically 4, producing 5 phases including the initial state).

**Proposed default split progression (% of gross game revenue distributed to all Game Share holders combined):**

| Phase | Trigger | Investors + DAO + Community (combined Game Share pool) | Game Makers |
|---|---|---|---|
| Phase 1 | Funding round closes | 60% | 40% |
| Phase 2 | Milestone 1 complete | 50% | 50% |
| Phase 3 | Milestone 2 complete | 40% | 60% |
| Phase 4 | Milestone 3 complete | 30% | 70% |
| Phase 5 (equilibrium) | Game launches | 20% | 80% |

Within the investor/DAO/community pool, distributions are always pro-rata to Game Share holdings — no holder in this pool receives preferential treatment over another.

Specific split percentages are a default template, adjustable per deal through governance within defined bounds:

| Parameter | Default | Floor | Ceiling |
|---|---|---|---|
| Investor pool share at Phase 1 | 60% | 40% | 75% |
| Investor pool share at equilibrium | 20% | 10% | 35% |
| Number of phases | 5 | 3 | 7 |

### 3.3 Revenue Flow Diagram

```
   Game Sale / In-Game Transaction
            (100% gross revenue)
                    │
                    ▼
       Revenue Distribution Contract
                    │
        ┌───────────┴────────────┐
        │                        │
   Game Maker Share          Investor Pool Share
  (40% → 80% over            (60% → 20% over
    milestones)                  milestones)
                                     │
                    ┌────────────────┼─────────────────┐
                    │                │                  │
              DAO Treasury      Investors          Community
              (its GS_ holdings)  (pro-rata        Reserve
                                  to GS_ held)
```

*All percentages are of gross revenue and sum to 100% at every level. The DAO treasury participates in the investor pool as a Game Share holder — it receives no preferential distribution beyond its ownership stake.*

### 3.4 DAO Treasury Structure

The treasury uses two internal earmarked buckets to prevent governance from inadvertently conflating operational and strategic capital:

**Operations Bucket** — funds ongoing platform operations: team compensation, infrastructure, legal, audits, smart contract maintenance, AI assessment system, and community programs. Fed primarily by the platform fee on funding rounds. Governed through the standard operational budget process (Tier 3 vote below $50,000, Tier 2 above).

**Strategic Reserve Bucket** — long-term capital for platform growth: ecosystem grants, partnerships, future development initiatives, and emergency reserves. Fed by Game Share revenue distributions. Governed through Tier 1 or Tier 2 votes depending on deployment size.

**Incoming fund routing:**

| Source | Operations Bucket | Strategic Reserve |
|---|---|---|
| Platform fee (5% of raise) | 80% | 20% |
| Game Share revenue distributions | 20% | 80% |

### 3.5 GAMEDAO Holder Distributions

GAMEDAO holders receive quarterly distributions from the Strategic Reserve Bucket. The default distribution rate is **50% of quarterly Strategic Reserve income**, paid pro-rata to GAMEDAO holders of record at the snapshot date, in USDC, within 14 days of the snapshot.

This is a protocol commitment, not a governance decision made quarterly. The rate is governance-adjustable through a Tier 1 vote within bounds of 20%–80% of Strategic Reserve income.

GAMEDAO holders also retain claim on full treasury NAV through governance — the Game Share portfolio, stablecoin reserves, and accumulated income all back the long-term value of GAMEDAO as a treasury ownership instrument.

### 3.6 Treasury Discipline

**Burn rate cap:** Operations Bucket disbursements for non-recurring expenditures in any rolling 90-day window cannot exceed 15% of the Operations Bucket balance. This prevents depletion from a single large commitment and forces expenditure to scale with actual treasury health.

**Treasury yield strategy:** Idle stablecoin reserves in the Strategic Reserve Bucket may be deployed in conservative, audited yield protocols (Aave, Compound, or equivalent RWA instruments) up to 60% of idle reserves, with 40% maintained liquid. Yield flows back into the Strategic Reserve Bucket. Suspendable by Tier 2 governance vote.

---

## 4. Game Funding Mechanism

### 4.1 Funding Currency

All game development capital is raised and disbursed in **USDC**. Game Makers are not exposed to GAMEDAO token price volatility. This protects development budgets and makes GameDAO attractive relative to token-denominated alternatives.

### 4.2 Milestone-Based Disbursement

Capital raised in a funding round is not disbursed as a lump sum to the Game Makers. It is held in escrow by the funding contract and released in milestone-based tranches:

- **Tranche 1 (20%)** — Released upon funding round closing successfully
- **Tranche 2 (30%)** — Released upon delivery of a verified playable prototype or vertical slice
- **Tranche 3 (30%)** — Released upon completion of a content-complete build and commencement of QA
- **Tranche 4 (20%)** — Released upon game launch and verified revenue routing integration

Each tranche release simultaneously triggers the next step in the progressive revenue split (Section 3.2). Milestone verification requires on-chain evidence reviewed by governance.

### 4.3 Game Share Issuance

When a funding round is approved, Game Shares for that game are minted with a fixed total supply. The distribution is as follows:

**Proposed default Game Share distribution:**

| Recipient | Allocation | Notes |
|---|---|---|
| Funding Round Investors | 45% | Distributed pro-rata to capital contributed; investors also receive GAMEDAO token rewards (see Section 5.2) |
| Game Makers | 30% | Founding allocation, vested over the development period |
| DAO Treasury | 20% | Standard fixed allocation per deal; permanent position, not for sale |
| Community Reserve | 5% | Player incentives, early access rewards, community airdrops |
| **Total** | **100%** | |

The DAO treasury's 20% allocation is a fixed standard condition of listing on the GameDAO platform. It is not negotiable per deal — it is the price of accessing the platform's funding infrastructure, investor community, and AI assessment tooling. This allocation is how the DAO earns long-term revenue from every game it helps bring to life.

Game Maker allocations vest over the development period to align their incentives with successful delivery. Unvested allocations are subject to the default protocol (see Section 4.5).

### 4.4 Revenue Routing Integration

As a condition of receiving disbursements, Game Makers integrate GameDAO's revenue routing contract into their game's payment flow before launch. This contract:

- Receives game revenue (on-chain transactions)
- Distributes to all Game Share holders pro-rata, adjusted for the current milestone phase
- Emits on-chain events for full transparency and auditability

For games with significant off-chain revenue (Steam, App Store, console storefronts), Game Makers commit to quarterly self-reporting and manual settlement, with governance retaining audit rights. A portion of the Game Maker's Game Share vesting is contingent on verified remittance compliance. Oracle-based off-chain revenue verification is a future protocol milestone.

### 4.5 Game Maker Default and Failure Modes

**Honest failure:** Game Makers experiencing genuine difficulties may request milestone extensions or scope revisions through a Tier 3 governance process. The platform treats honest difficulty with flexibility — missed timelines are normal in game development.

**Disengagement:** A graduated escalation applies:
1. *Soft inquiry (30 days)* — governance contacts the Game Maker. A credible response returns the process to honest-failure track.
2. *Public notice (30 days)* — if no response, the Game Maker is flagged as non-responsive on-chain.
3. *Default (day 60+)* — governance votes to declare default. Undisbursed tranches return to the funding round investors pro-rata. Unvested Game Maker Game Shares are revoked. Already-disbursed funds are absorbed as a loss.

**Fraud:** Addressed through legal mechanisms in the Funding Agreement. On-chain mechanisms cannot recover disbursed funds.

**Commercial failure:** An expected and normal outcome. Game Shares reflect actual revenue performance through market price. The platform does not penalize commercial failure beyond the natural outcome of holding lower-value Game Shares. The AI assessment system (Section 4.6) is the primary defense against consistently poor project selection.

### 4.6 Proposal Pipeline and AI Assessment

**Overview**

GameDAO uses an AI assessment agent to review every game proposal before it is exposed to the community for a governance vote. The agent replaces a human committee for the screening and feedback function, making the process faster, more consistent, available at any time, and accessible to Game Makers regardless of their familiarity with DAO processes.

The AI agent is not a gatekeeper that permanently blocks projects. It is a collaborative tool that helps Game Makers strengthen their proposals, identifies weaknesses, and provides a structured assessment that the community uses to make informed governance decisions.

**Stage 1: Initial Submission**

Any individual, team, or studio may submit a game proposal at any time through the GameDAO portal. There are no prerequisites — the platform is explicitly open to solo developers and small teams, not just established studios.

The initial submission is a structured document. Required components are specified in the Proposal Requirements Specification (companion document, to be developed). At minimum it covers: game concept and genre, team composition and relevant experience, funding target and development timeline, target platform and audience, milestone schedule, budget breakdown, revenue projections, and Game Share split parameters.

**Stage 2: AI Assessment**

Upon submission, the AI agent produces a comprehensive public assessment report covering:

- **Completeness review** — are all required sections present and adequately detailed?
- **Internal consistency** — does the budget match the milestone scope? Is the timeline realistic for the stated team size and scope?
- **Market context** — comparable titles, genre landscape, target audience reachability
- **Economic model review** — is the funding target reasonable? Are revenue projections in a realistic range relative to comparable games?
- **Risk identification** — common failure modes given the project type, team size, genre, and technical complexity
- **Milestone quality** — are milestones specific, verifiable, and appropriately scoped?
- **Overall assessment score** — a structured rating across dimensions, not a single pass/fail

The assessment report is published publicly alongside the proposal. Both the Game Maker and the community can read the full report before the governance vote opens.

**Stage 3: Revision and Resubmission**

Game Makers may revise and resubmit their proposal any number of times in response to AI assessment feedback. Each resubmission generates a new assessment report. There is no penalty for resubmission — the process is explicitly designed to help Game Makers iterate toward a stronger proposal.

Only proposals that meet a minimum assessment threshold (defined as a governance parameter) proceed to a community governance vote. Proposals that do not meet the threshold remain in the revision loop until they do, or are withdrawn by the Game Maker.

**Stage 4: Community Review and Governance Vote**

Proposals that pass the AI assessment threshold are published on-chain for a 14-day community review period. GAMEDAO holders engage with the proposal, review the AI assessment report, ask questions, and form opinions. After the review period, a governance vote opens (Tier 2 process). If approved, the funding round opens for investor participation.

**What the AI agent does not replace:**

The AI agent handles objective, structured assessment well. It does not replace human judgment on creative quality, team intuition, or genuinely novel concepts with no comparable precedent. The community governance vote is where these subjective dimensions are weighed. The agent's role is to ensure that proposals reaching governance are complete, coherent, and adequately polished — not to make the final funding decision.

---

## 5. GAMEDAO Token — Emission and Distribution

### 5.1 Token Nature

GAMEDAO is an earned token. It is never sold by the platform. Its supply grows over time through ecosystem activity. The total maximum supply is **1,000,000,000 GAMEDAO**. Emission follows a decaying schedule — more tokens are available per unit of qualifying activity early in the platform's life, tapering as the ecosystem matures. Specific emission rate parameters are defined in a companion GAMEDAO Emission Specification (to be developed).

### 5.2 How GAMEDAO Tokens Are Earned

**Game funding participation (primary mechanism):**

Investors who participate in a game's funding round receive a GAMEDAO token allocation in addition to their Game Shares, proportional to the amount they invested. This allocation vests as the game's milestones complete — encouraging sustained engagement rather than immediate liquidation. Early participants in GameDAO's first games receive an enhanced allocation from the Community Bootstrap Pool (see Section 5.4) as a reward for first-mover participation.

**Governance participation:**

GAMEDAO holders who actively participate in governance (voting on proposals, milestone reviews, committee service) earn incremental GAMEDAO allocations through governance-approved contributor programs. This rewards sustained engagement over passive holding.

**Platform contribution:**

Verified contributions to the platform — code, documentation, audits, governance design, community programs — earn GAMEDAO allocations through governance-approved programs.

**Additional qualifying actions:** Defined in the GAMEDAO Emission Specification. Governance may add or modify qualifying actions through a Tier 1 vote.

### 5.3 Anti-Gaming Protections

- **Minimum participation threshold:** A minimum contribution per funding round must be met to qualify for GAMEDAO token rewards (proposed: $100 USDC equivalent). Contributions below this threshold receive Game Shares but do not earn GAMEDAO tokens.
- **Proportional-only emission:** GAMEDAO token rewards are strictly proportional to capital contributed — no flat per-participation bonus exploitable through fragmented small contributions.
- **Milestone-vested rewards:** GAMEDAO tokens earned through funding vest as milestones complete. Investors in games that fail before completing milestones receive proportionally fewer GAMEDAO tokens.

### 5.4 Founding Team and Bootstrap Allocations

A pre-mine at genesis covers allocations that cannot be earned through ecosystem activity before the ecosystem exists:

| Recipient | Allocation | Vesting |
|---|---|---|
| Founding Team (combined) | 15% of max supply | 12-month cliff, 36-month linear vest |
| Ecosystem & Grants Reserve | 10% of max supply | Governance-controlled, milestone-gated |
| Community Bootstrap Pool | 5% of max supply | Distributed to first-game investors as enhanced launch reward |

The remaining 70% of maximum supply is reserved for ongoing ecosystem emission as described in Section 5.2.

**Pre-launch founder compensation:** Before game funding rounds generate treasury income, founders draw a cost-of-living appropriate stipend from the Operations Bucket, funded by grants and platform fees from the first game funding rounds. Specific amounts are defined in the operational budget.

---

## 6. Governance Model

### 6.1 What GAMEDAO Holders Vote On

**Tier 1 — Platform-level (highest stakes):**
- Changes to platform fee parameters
- Token supply policy modifications
- Core smart contract upgrades
- Treasury allocation above threshold (>$500,000 USDC equivalent)
- Changes to governance rules themselves
- Authorization of supplementary capital raises

*Requirements: 10% quorum, 67% supermajority, 7-day voting period, 3-day timelock.*

**Tier 2 — Funding decisions (core operations):**
- Approving game funding proposals
- Ratifying Game Share issuance and split parameters
- Approving milestone completions and tranche releases
- Declaring a Game Maker in default
- Elections of governance committee members

*Requirements: 5% quorum, simple majority, 5-day voting period, 24-hour timelock.*

**Tier 3 — Operational adjustments:**
- Operational budget line items below $50,000
- Treasury distribution schedule adjustments within bounds
- Community and ecosystem programs below threshold
- Game Maker milestone extension requests

*Requirements: 3% quorum, simple majority, 3-day voting period, no timelock.*

**Emergency actions:**
A Security Council — a 5-of-9 multisig of elected community members — handles contract pausing, address freezing, and exploit response. All emergency actions require mandatory ratification by full governance within 14 days or are automatically reversed.

### 6.2 Voting Power

**Baseline:** 1 GAMEDAO = 1 vote

**Active participation multiplier:**

| Participation tier | Criteria (trailing 6 months) | Multiplier |
|---|---|---|
| Baseline | No qualifying activity | 1.0x |
| Engaged | Voted on ≥ 25% of eligible proposals | 1.15x |
| Active | Voted on ≥ 50% of proposals AND funded ≥ 1 game | 1.3x |
| Committed | Voted on ≥ 75% of proposals AND funded ≥ 2 games | 1.5x |

Maximum multiplier capped at **1.5x baseline**. The goal is to nudge governance toward engaged participants, not to allow any individual to override a broader majority through activity alone.

*A more elaborate reputation and credentialing system — granting domain-specific governance weight based on demonstrated track record — is acknowledged as a future direction, to be designed once the platform has operating history.*

---

## 7. Capital Formation

### 7.1 Game Funding Rounds

Each approved game raises capital directly from the community:

- Investors contribute USDC to the funding round in exchange for Game Shares
- The platform retains its fee (default 5%) from the total raised, flowing to the DAO treasury Operations Bucket
- The remaining 95% is held in escrow and released to Game Makers in milestone-based tranches
- Investors receive GAMEDAO token rewards in addition to Game Shares (Section 5.2)

Funding rounds have a defined duration (typically 30 days). If the funding target is not met, committed capital is returned and the proposal may be revised and resubmitted.

### 7.2 Grant Strategy

Grants are pursued in parallel and do not affect the token model:

- **Platform development grants** (Arbitrum Foundation, Ethereum Foundation ESP) → Operations Bucket
- **Game development grants** (Epic MegaGrants, Game7, SKALE) → Game Makers directly, reducing their required raise
- **Audit grants** (Arbitrum Audit Program) → Applied directly against audit invoices

Grant income during the pre-launch phase is the primary mechanism for covering founder costs before funding rounds generate treasury income.

### 7.3 Founder Compensation

**Pre-launch:** Cost-of-living appropriate stipend from the Operations Bucket once any capital is available. Amounts defined in the operational budget, not this document.

**Long-term:** The founding team's 15% GAMEDAO token allocation (Section 5.4), subject to 12-month cliff and 36-month vesting. This is the primary long-term compensation mechanism.

---

## 8. The First Games

### 8.1 Launch Strategy

GameDAO launches with one or two games already in development by the co-founding team. These games serve as the platform's proof of concept — live demonstrations of the full funding round, milestone disbursement, Game Share issuance, progressive revenue split, and GAMEDAO token reward mechanisms.

Launching with existing games eliminates the cold-start problem: the platform has real activity from day one, early participants have immediate investment opportunities, and the GAMEDAO token reward mechanism activates immediately through the first funding rounds.

### 8.2 Bootstrapping Policy

During the bootstrapping phase, the co-founding team operates under the same funding terms as any external Game Maker, with the following acknowledged exceptions:

- The founding team discloses their conflict of interest publicly on all votes relating to their own games
- Game Share split parameters for the first games are set by the founding team and disclosed in launch documentation
- The first games' milestone structures are defined in companion Game Development Specification documents

Once external Game Makers are onboarded, all funding decisions follow the full governance process with no founder exceptions.

### 8.3 First Game — Proposed Game Share Parameters

| Recipient | Allocation | Notes |
|---|---|---|
| Funding Round Investors | 45% | + enhanced GAMEDAO rewards from Community Bootstrap Pool |
| Co-Founding Game Makers | 25% | Vested over development period |
| DAO Treasury | 25% | Higher than default (25% vs 20%) to maximize founding portfolio position |
| Community Reserve | 5% | Early access and community rewards |
| **Total** | **100%** | |

The treasury allocation for the first game is set higher than the default (25% vs 20%) to compensate for the reduced governance process during bootstrapping and to maximize the DAO's initial portfolio position. First-game investors receive enhanced GAMEDAO token rewards from the Community Bootstrap Pool in addition to the standard investment-proportional emission, rewarding early ecosystem participation.

---

## 9. Open Parameters (To Be Defined)

- GAMEDAO emission schedule — decay rate, tokens per qualifying action, milestone-vesting parameters (GAMEDAO Emission Specification)
- Minimum funding threshold for GAMEDAO token rewards (proposed: $100 USDC)
- AI assessment threshold score required for a proposal to proceed to governance vote
- Specific progressive revenue split percentages and per-deal governance bounds (default template in Section 3.2)
- Off-chain revenue oracle design for games with significant non-on-chain sales (Steam, App Store, console storefronts)
- Game Maker buyback rights — whether Game Makers can repurchase DAO treasury Game Share positions and under what terms
- Multi-chain strategy — whether Game Shares can be bridged and traded on chains other than Arbitrum One
- Governance quorum calculations — total supply vs circulating supply
- Specific design of any future reputation or credentialing system for domain-specific governance weight
- Proposal Requirements Specification — required components of a complete game proposal
- Treasury Management Specification — yield strategy operational parameters
- GAMEDAO Emission Specification — full emission schedule, qualifying actions, vesting parameters

---

## 10. Design Principles

**Ownership over extraction.** The DAO earns from game revenue because it owns Game Shares, not because it taxes participants. Every shareholder — Game Makers, investors, the DAO, the community — earns through the same mechanism. No party has a privileged extraction right above their ownership stake.

**Earned governance, not bought governance.** GAMEDAO tokens are earned through ecosystem contribution, not purchased. Governance influence reflects demonstrated participation.

**Investor-first economics early, Game Maker-first at equilibrium.** The progressive revenue split compensates early investors for their risk, then shifts toward Game Makers as the game matures. At equilibrium, Game Makers earn the majority of their game's revenue — the right long-term outcome for the team sustaining it.

**AI-assisted quality, human-decided outcomes.** The AI assessment agent ensures proposals are complete, coherent, and polished before reaching the community. The governance vote — not the AI — makes the final funding decision.

**Transparency over complexity.** Every economic flow is traceable on-chain. All AI assessment reports are public. All governance votes are on-chain. No participant needs to trust any individual actor.

**Proportional but not unlimited founder control.** The founding team is compensated fairly. Their influence decays as the community grows and the vesting schedule progresses. Bootstrapping exceptions are documented, not hidden.

**Progressive decentralization.** GameDAO launches with more founder influence than it will eventually have. This is honest. The roadmap to full decentralization is written in from day one.

**Sustainability over growth.** The burn rate cap, earmarked treasury buckets, and operations-first funding routing prioritize the platform's ability to operate indefinitely. A GameDAO that serves Game Makers and investors consistently for a decade is more valuable than one that grows fast and collapses.

---

*This document is a living specification. Parameters marked as proposed are subject to revision through the governance process prior to the first game funding round. All changes after the first funding round require a Tier 1 governance vote.*

*Version history:*
*v1.0 — Initial draft, May 2026*
*v1.1 — Critical review pass: fixed revenue split math; added Supporter Pool; replaced vote-budget with conviction staking; replaced passive time-weighted multiplier with active participation multiplier; lowered multiplier cap to 1.5x; removed hardcoded stipend cap; expanded open parameters.*
*v1.2 — Sustainability pass: added Treasury Recoupment Priority; raised protocol fee to 7%; added Treasury Burn Rate Cap.*
*v1.3 — Token renaming: GAME → GAMEDAO; GRT → GDS; removed badge system; added Greenlight Committee; resolved yield ambiguity.*
*v1.4 — Sustainability and scaling: added operational carve-out; added Treasury Scaling Mechanisms; added Proposal Submission Pipeline.*
*v1.5 — Architectural rewrite: GAMEDAO token as earned/reward token; per-game funding rounds as primary capital formation; progressive revenue split replacing recoupment; single unified treasury with earmarked buckets; conviction staking superseded by direct investment model.*
*v1.6 — Model correction and refinement: removed all "protocol fee" language — DAO earns exclusively as a Game Share holder; treasury clarified as platform operations fund only (not game funding); Greenlight Committee replaced by AI assessment agent; Game Makers replaces "studios" as the term for game proposers; funding round platform fee introduced as distinct from revenue sharing; DAO Game Share allocation fixed at 20% per deal as standard platform condition; progressive split diagram updated; design principles rewritten to reflect ownership-over-extraction model.*
