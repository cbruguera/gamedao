# GameDAO

**Decentralized protocol for funding game development and distributing economic ownership to the communities that support it.**

Built on Arbitrum One.

---

## What is GameDAO?

GameDAO lets communities co-fund games and share in their success — not through speculation, but through actual revenue ownership. Every funded game issues its own revenue token. Every shareholder — developers, investors, community, and the DAO itself — earns proportionally from that game's revenue. No privileged extraction, no treasury tax. The DAO earns the same way everyone else does: by owning a stake.

Governance is earned, not bought. The GAMEDAO token is never sold — it's distributed as a reward for ecosystem participation.

---

## Two-Token Architecture

### GAMEDAO — Protocol governance & value-accrual token

- ERC-20, fixed max supply of 1,000,000,000 GAMEDAO
- **Never sold.** Earned through funding games, participating in governance, and contributing to the platform
- Voting rights on platform-level decisions (fees, contract upgrades, treasury allocation)
- Quarterly distributions from the DAO treasury's Strategic Reserve (default: 50% of quarterly income)
- Deployed on Arbitrum One

### GS\_\<GAMENAME\> — Per-game revenue tokens (Game Shares)

- One ERC-20 per funded game (e.g. `GS_NEBULA`, `GS_VALOR`)
- Fixed supply minted at funding round approval
- Proportional claim on that specific game's on-chain revenue stream
- No platform governance rights — they're a revenue instrument, not a governance one
- Tradeable and transferable; secondary markets can form naturally

---

## How It Works

### 1. A game proposes a funding round

Game Makers submit a proposal: scope, team, budget, milestone schedule, and Game Share split parameters. An AI assessment agent reviews every proposal for completeness, consistency, and economic soundness before it reaches a community governance vote.

### 2. The community votes

GAMEDAO holders review the proposal and AI assessment report, then vote. Approved proposals open a USDC funding round.

### 3. Investors fund, receive Game Shares + GAMEDAO rewards

Investors contribute USDC. In return they receive:
- **Game Shares** — proportional revenue stake in the funded game
- **GAMEDAO tokens** — earned rewards for ecosystem participation, vesting as milestones complete

### 4. Capital is released in milestone tranches

Raised capital is held in escrow. Tranches release as verified milestones are hit — not as a lump sum. Each milestone also shifts the revenue split one step in favor of Game Makers.

| Tranche | Release condition | % of raise |
|---------|------------------|-----------|
| 1 | Round closes successfully | 20% |
| 2 | Playable prototype delivered | 30% |
| 3 | Content-complete build + QA start | 30% |
| 4 | Game launches, revenue routing verified | 20% |

### 5. Revenue flows on-chain

Once the game ships, a revenue routing contract distributes all on-chain game revenue to Game Share holders pro-rata, adjusted for the current milestone phase. No manual intervention required.

**Progressive revenue split** (default template):

| Phase | Trigger | Game Makers | Investors + DAO + Community |
|-------|---------|-------------|----------------------------|
| 1 | Round closes | 40% | 60% |
| 2 | Milestone 1 | 50% | 50% |
| 3 | Milestone 2 | 60% | 40% |
| 4 | Milestone 3 | 70% | 30% |
| 5 (equilibrium) | Launch | 80% | 20% |

Early investors take more risk → earn more early. As the game proves itself, earnings shift toward the team sustaining it.

---

## Default Game Share Distribution

| Recipient | Allocation |
|-----------|-----------|
| Funding round investors | 45% |
| Game Makers | 30% (vested over development) |
| DAO Treasury | 20% (standard platform condition) |
| Community Reserve | 5% |

The DAO's 20% is fixed — it's the price of accessing the platform's funding infrastructure, not a negotiable parameter. It's how the DAO builds a long-term game portfolio.

---

## Governance

Three-tier system:

| Tier | Scope | Quorum | Threshold | Voting period |
|------|-------|--------|-----------|---------------|
| 1 | Platform-level (fees, supply policy, major treasury) | 10% | 67% supermajority | 7 days |
| 2 | Funding decisions (approvals, milestones, defaults) | 5% | Simple majority | 5 days |
| 3 | Operational (budgets <$50k, extensions, programs) | 3% | Simple majority | 3 days |

Voting power: 1 GAMEDAO = 1 vote, with an activity multiplier up to 1.5x for consistently engaged participants.

---

## Treasury

The DAO treasury funds platform operations — not game development. It has two income sources:

- **Platform fee** (default 5%) charged once per successful funding round
- **Game Share revenue distributions** from the DAO's 20% position in every funded game

Two earmarked buckets:
- **Operations** — team, infrastructure, audits, legal, AI systems
- **Strategic Reserve** — ecosystem grants, partnerships, emergency reserves; 50% distributed quarterly to GAMEDAO holders

---

## Tech Stack

- **Chain:** Arbitrum One
- **Smart contracts:** Hardhat
- **Package manager:** pnpm

---

## Status

> **Design phase.** Tokenomics and economic model are defined; smart contract implementation has not started.
>
> Open parameters that affect implementation are tracked in [`tokenomics.md` §9](tokenomics.md#9-open-parameters-to-be-defined).

---

## Docs

| Document | Contents |
|----------|---------|
| [`tokenomics.md`](tokenomics.md) | Authoritative token architecture, economic flows, governance, and capital formation spec |
| [`GameDAO_Tokenomics_v2.0.md`](GameDAO_Tokenomics_v2.0.md) | v2.0 draft (in progress) |
| [`GameDAO_Financial_Model_Guide.md`](GameDAO_Financial_Model_Guide.md) | Financial model methodology and assumptions |

---

## Design Principles

- **Ownership over extraction** — the DAO earns as a shareholder, never as a taxing authority
- **Earned governance, not bought governance** — GAMEDAO reflects participation, not capital
- **Investor-first early, Game Maker-first at equilibrium** — the progressive split compensates risk, then rewards the builders
- **AI-assisted quality, human-decided outcomes** — AI screens proposals; the community funds them
- **Transparency over complexity** — every economic flow is traceable on-chain
- **Sustainability over growth** — burn rate caps and earmarked buckets keep the platform viable long-term
