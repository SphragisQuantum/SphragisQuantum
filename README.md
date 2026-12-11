<p align="center"><img src="header.webp" alt="A crystal vein running through rock layers" width="100%"></p>

# Sphragis

> This repository is only the profile page. The code is in [sphragis-chain](https://github.com/SphragisQuantum/sphragis-chain)
> (node, miner, wallet), [sphragis-wallet](https://github.com/SphragisQuantum/sphragis-wallet),
> [sphragis-bridge](https://github.com/SphragisQuantum/sphragis-bridge) and
> [sphragis-verifier](https://github.com/SphragisQuantum/sphragis-verifier) (Rust). Not related to other projects named
> Sphragis on GitHub; this one lives at [sphragis.sbs](https://sphragis.sbs).

Sphragis is a post-quantum, proof-of-work layer 1 blockchain. Anyone can mine it. Every payment needs two signatures
built on different maths, **ML-DSA-65** and **SLH-DSA-SHA2-128s**, and both must be valid.

Addresses and ids start with `0x`, but Sphragis isn't EVM. MetaMask and other Ethereum wallets can't use it, because
they can't make post-quantum signatures.

## Where things stand

| Part | State |
|---|---|
| Mainnet, `sphragis-mainnet-1` | Live since 11 December 2026: RandomX mining, encrypted post-quantum links between nodes. [mainnet.sphragis.sbs](https://mainnet.sphragis.sbs) |
| Testnet, `sphragis-testnet-1` | Live. Its coins have no value. [sphragis.sbs](https://sphragis.sbs) |
| The post-quantum wallet | Live: [wallet.mainnet.sphragis.sbs](https://wallet.mainnet.sphragis.sbs), [wallet.sphragis.sbs](https://wallet.sphragis.sbs) for the testnet, and a desktop app for Mac, Windows and Linux |
| Miner and node | `curl -fsSL https://sphragis.sbs/install.sh \| sh`, then `sphragis mine --network mainnet` |
| Bridge from $SPHR (Robinhood Chain) | One way, 2 $SPHR for 1 coin. Built; opens once $SPHR launches. [sphragis.sbs/bridge](https://sphragis.sbs/bridge) |

## Code

| Repository | What it is |
|---|---|
| [sphragis-chain](https://github.com/SphragisQuantum/sphragis-chain) | The node, the miner, the command-line wallet, the reserve signers' tool and the bridge watcher. |
| [sphragis-wallet](https://github.com/SphragisQuantum/sphragis-wallet) | The post-quantum wallet for the web and the desktop. Keys never leave your device. |
| [sphragis-bridge](https://github.com/SphragisQuantum/sphragis-bridge) | The vault on Robinhood Chain: $SPHR goes in with a Sphragis address and never comes out. |
| [sphragis-proof](https://github.com/SphragisQuantum/sphragis-proof) | Flip one bit in either signature and watch the payment get refused. |
| [two-signatures](https://github.com/SphragisQuantum/two-signatures) | Why every payment carries two post-quantum signatures. |
| [sphragis-verifier](https://github.com/SphragisQuantum/sphragis-verifier) | A second implementation of the rules, in Rust. It re-checks every block and both signatures, and compares with the node. |

## What we say out loud

- Nobody outside the team has checked the code yet. There's no audit.
- The mainnet's first blocks come mostly from the project's own computers. With few miners, someone could rent enough
  computing power to rewrite recent blocks.
- A serious break of SHA-256 would hurt this blockchain, as it would most others.

## Learn more

[How it works](https://sphragis.sbs/how-it-works) · [Whitepaper](https://sphragis.sbs/whitepaper) ·
[Papers](https://sphragis.sbs/papers) · [Limits](https://sphragis.sbs/limits) · [Docs](https://sphragis.sbs/docs)

Progress is posted on X: [@SphragisQuantum](https://x.com/SphragisQuantum).
