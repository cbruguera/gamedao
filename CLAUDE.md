## Who I am

A software engineer recently getting into the game business. I want to build games that are fun, unique and smart.

## GameDAO (this project)

Decentralized protocol for funding game development and distributing economic ownership to communities. Two-token architecture:

- **GAMEDAO** — fixed-supply ERC-20 governance and value-accrual token (Arbitrum One)
- **GDS (gameDAO Shares)** — per-game revenue tokens minted at funding time (`GDS_<GAMENAME>` format); proportional claim on a specific game's on-chain revenue stream

## Open parameters (check before implementing)

- `docs/GameDAO_Tokenomics_v1.4.md` Section 9 — parameters still undecided that may affect implementation

## Design docs (read before touching any component)

- `docs/GameDAO_Tokenomics_v1.4.md` — token architecture, economic flows, governance, and capital formation (authoritative)

## Tech stack

- pnpm
- hardhat
- target chain: Arbitrum One

## Always do

- Check if any document needs relevant and meaningful updates after any change. Keep all documents comprehensive yet concise and elegant.

## Git commits

- Do not include `Co-Authored-By` trailers
- Commit only files relevant to the change — do not bundle unrelated modifications

## Never do

- Change `docs/GameDAO_Tokenomics_v1.4.md` (any version), but you can point out any update suggestions if valuable.
