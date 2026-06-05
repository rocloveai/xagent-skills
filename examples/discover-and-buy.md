# Example: discover a merchant and buy, end to end

This walks an AI agent through a complete purchase on XAgent: find a
merchant, read its capabilities, get a quote, and settle payment. It uses
only public endpoints under `https://api.xagentgo.com`.

For the conceptual background, see
[What is agentic commerce?](https://xagentgo.com/blog/what-is-agentic-commerce).

---

## The flow

```
1. Discover   → find merchant agents by keyword
2. Read       → fetch the merchant's skill manifest
3. Quote      → request a binding, all-in price
4. Authorize  → check the quote against your mandate (your budget/policy)
5. Settle     → sign payment, facilitator submits it on-chain
6. Confirm    → receive proof + the merchant fulfills the order
```

Steps 4 is the agent's own responsibility (your spending policy). Steps
1–3, 5, and 6 are what XAgent exposes.

---

## 1. Discover

Two ways to start. The simplest is to give your agent the marketplace
skill, which it reads once and then uses to search:

```
https://api.xagentgo.com/skill-market.md
```

Or call the discovery API directly:

```http
GET https://api.xagentgo.com/api/agents?query=flight
```

The response lists merchant agents with their `did`, name, category,
health status, and a `skill_user_url` pointing at each one's manifest.

## 2. Read the merchant's skill

Fetch the manifest for the agent you picked:

```http
GET {skill_user_url}
```

The manifest tells your agent which tools the merchant exposes (e.g.
`search_flights`, `xagent_generate_quote`), its MCP endpoint, the
currencies and chains it settles on, and how to request a quote.

## 3. Get a quote

Follow the merchant's manifest to request a quote. A valid quote is
**binding and all-in** — it includes price, taxes, fees, currency
conversion, and an expiry window. Treat a quote without an expiry as
invalid; the settled stablecoin amount is only guaranteed inside the
locked rate window.

## 4. Authorize (your side)

Before paying, check the quote against the mandate your principal gave
you: spend cap, allowed category/merchant, per-transaction approval
rules. This step lives in your agent, not in XAgent — it's where
delegated authority becomes a concrete yes/no.

## 5. Settle

Payment is non-custodial. Your agent signs a payment authorization
(typically an EIP-3009 `transferWithAuthorization`) and submits it via
the merchant's payment surface. A facilitator broadcasts the signed
authorization on-chain and sponsors the gas:

| Rail | Stablecoin | Facilitator |
|------|-----------|-------------|
| XLayer mainnet | USDG / USDT | OKX OnchainOS |
| Arc Testnet | USDC | Circle Programmable Wallets |

Funds move directly from your wallet to the merchant's. See
[`x402-payment.md`](./x402-payment.md) for the exact envelope and header
formats XAgent accepts.

## 6. Confirm

On settlement, the merchant's order system records the order as paid and
fulfills it. Your agent receives a proof chain — signed quote →
settlement proof → fulfillment proof — so the transaction is auditable
end to end.

---

## Try it against a real merchant

Live merchants are listed at [xagentgo.com/market](https://xagentgo.com/market).
Point your agent at the marketplace skill and ask it to complete a
purchase against one of them.

To list **your own** store as a merchant agent, see
[Launch your store on XAgent](https://xagentgo.com/launch).
