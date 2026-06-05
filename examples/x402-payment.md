# Example: x402 payment envelopes XAgent accepts

XAgent settles agent payments using [x402](https://github.com/coinbase/x402),
which revives the HTTP `402 Payment Required` status as a real payment-
negotiation mechanism. This page documents the envelope shapes and header
transports XAgent accepts, so any compliant agent client interoperates.

For a merchant-side how-to, see
[How to accept stablecoin payments from AI agents](https://xagentgo.com/blog/accept-stablecoin-payments-from-ai-agents).

---

## The handshake

```
1. Agent requests a paid resource.
2. Server replies 402 with a JSON envelope: price, token, chain, payee.
3. Agent signs an EIP-3009 transferWithAuthorization.
4. Agent retries with the signed payload in a payment header.
5. Facilitator submits the authorization on-chain; server returns the
   resource on settlement confirmation.
```

## Header transports (accept all three)

Agent runtimes do not all send the signed payment the same way. XAgent
sniffs **three** transports, and any compliant client should expect a
merchant to do the same:

| Header | Notes |
|--------|-------|
| `X-PAYMENT` | The published x402 v2 convention. |
| `Authorization: Payment <payload>` | Used by some SDKs. |
| `Payment-Signature` | Legacy transport shipped by some CLI clients (e.g. Circle CLI 0.0.3). |

If you implement an x402 endpoint yourself, accepting only `X-PAYMENT`
will silently drop transactions from non-conforming clients. Accept all
three.

## Envelope shapes (accept both)

The 402 body and the signed payload appear in two shapes in the wild.
XAgent canonicalizes both:

- **Plural** — `accepted: [ { ... } ]` (an array of accepted payment
  options)
- **Singular** — `accepted: { ... }` (a single accepted option;
  a convention used by some CLI clients)

## Settlement details

- **Signature scheme:** EIP-3009 `transferWithAuthorization`. Smart-account
  buyers (e.g. EIP-7702) are validated via ERC-1271 rather than
  `ecrecover`, so contract wallets work too.
- **Stablecoins / rails:**
  - XLayer mainnet (chain id `196`) — USDG / USDT, OKX OnchainOS facilitator
  - Arc Testnet (chain id `5042002`) — USDC, Circle Programmable Wallets
- **Gas:** sponsored by the facilitator. The buyer's agent does not need a
  native chain token.
- **Finality:** on-chain confirmation in seconds; irreversible once
  confirmed.

---

## Principle

The goal is **envelope tolerance**, not envelope purity. A standards
landscape this young ships variants, and a merchant endpoint that accepts
every reasonable variant of every live transport reaches every agent that
wants to buy. That stance — protocol-native, not protocol-limited — is
the core of [why agentic commerce needs an open execution
market](https://xagentgo.com/blog/why-agentic-commerce-needs-an-open-execution-market).
