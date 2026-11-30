# Stellar Cross-Chain Settlement Kit

> [!WARNING]
> **Work in progress.** We're building this repository in the open. Expect empty folders, changing interfaces and no stable release yet. **Do not use it with real funds until v1.0.0.**

An open-source kit for wallets, fintechs and payment companies that receive stablecoins on other chains and want to settle them in **USDC on Stellar**. You start a transfer with one instruction and can see the status of every step.

JoonaPay settles international payments for businesses in West Africa. Our clients pay us in USDC on Ethereum and in USDT on Ethereum, Polygon and Tron. Today we move those funds to Stellar by hand, one transfer at a time. This kit turns that work into a product, and we're publishing it so any Stellar application can do the same.

## Why a kit

No single bridge brings every stablecoin and chain into Stellar:

- **CCTP** moves only USDC.
- **USDT0** has no route from Tron.

This kit combines them behind one API, so you don't have to build the routes or run the relayers yourself.

## What the kit does

### Routes

| Route | From | To | How |
|---|---|---|---|
| **Circle CCTP** | USDC on Ethereum | USDC on Stellar | Burns USDC on Ethereum and mints it on Stellar. A relayer fetches Circle's attestation and completes the mint, so the user signs only once. |
| **USDT0 + Soroswap** | USDT on Ethereum or Polygon | USDC on Stellar | Moves USDT to Stellar with USDT0 (LayerZero), then swaps it to USDC through the Soroswap aggregator. The user sees a quote before signing. |
| **Allbridge + USDT0** | USDT on Tron | USDC on Stellar | Moves USDT from Tron to Ethereum with Allbridge Core, then continues automatically on the USDT0 route. |

### Around the routes

- **One API for every route.** Your back office asks for a quote, gets the transactions to sign and follows each transfer until the USDC lands on Stellar.
- **Status of every step.** Each transfer reports `burned` → `attested` → `minted` → `bridged` → `swapped` → `settled`, with an explorer link for each transaction.
- **Embedded wallet signing.** Works with non-custodial embedded wallets ([Privy](https://privy.io) or Para) through one wallet interface. No browser extension needed.
- **A reference front end.** A public interface, co-branded JoonaPay × Soroswap, where you can try every route.

## Status

| Component | Folder | Status |
|---|---|---|
| Circle CCTP with relayer | `packages/cctp-relayer` | 🚧 In progress |
| USDT0 with Soroswap swap | `packages/usdt0-soroswap` | 🚧 In progress |
| Allbridge route from Tron | `packages/allbridge-tron` | ⏳ Planned |
| Kit API and transfer status | `packages/core` | ⏳ Planned |
| Embedded wallet signing | `packages/wallets` | ⏳ Planned |
| Reference front end | `apps/web` | ⏳ Planned |
| Integration guide | `docs/` | ⏳ Planned |

### Milestones

1. **Routes working end to end.**
2. **Testnet:** kit API and wallet signing.
3. **Mainnet:** public front end and integration guide.

## Repository layout

```text
stellar-crosschain-settlement-kit/
├── packages/
│   ├── core/              kit API, quotes, transfer status
│   ├── cctp-relayer/      USDC Ethereum → Stellar, one signature
│   ├── usdt0-soroswap/    USDT Ethereum/Polygon → USDC on Stellar
│   ├── allbridge-tron/    USDT Tron → Ethereum → Stellar
│   └── wallets/           embedded wallet interface (Privy, Para)
├── apps/
│   └── web/               reference front end
└── docs/                  integration guide
```

## Built with

Stellar · Circle CCTP · USDT0 on LayerZero · Soroswap · Allbridge Core · Privy · Para

## Out of scope

JoonaPay's own systems run on top of this kit and are not part of it:

- settlement with payout partners
- client ledgers
- treasury

The kit's job ends when the USDC reaches the receiving Stellar account.

## Contributing

We'll welcome issues and pull requests once the first route is merged. Until then, if you want to use the kit, open an issue and tell us which route matters to you.

## Security

**Do not report vulnerabilities in public issues.** Email `security@joonapay.com` and we'll reply within 48 hours.

---

Built by **JoonaPay**.
