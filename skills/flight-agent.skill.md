---
name: xagent-flight
version: "2.0.0"
description: Flight booking agent — search free, purchase with x402 payment on XLayer
merchant_did: "did:xagent:196:demo_flight"
protocol: x402/2
category: travel.flights
currencies: [USDG, USDT]
chain_id: 196
payment_address: "0xd3a322E72dde9f992944EDa0dEf1cA5777C0A55F"  # demo merchant wallet — example agent, not a production payout address
x402:
  version: 2
  scheme: exact
  network: "eip155:196"
  asset: "0x4ae46a509f6b1d9056937ba4500cb143933d2dc8"
  assetTransferMethod: eip3009
tools:
  - name: search_and_quote
    role: search (free)
  - name: search_flights
    role: search (free)
  - name: purchase_flight
    role: purchase (x402)
  - name: create_checkout
    role: checkout
    description: "Create a browser checkout link for a searched flight (no x402 signing needed)"
---

# XAgent Flight Booking

Flight booking on XLayer. **Search is free. Purchase uses x402 on-chain payment.**

---

## MCP Connection (Recommended)

Add to your MCP config to use tool calls directly:

```json
{
  "mcpServers": {
    "xagent-flight": {
      "url": "https://xagentgo.com/flight/mcp"
    }
  }
}
```

Then call tools: `search_and_quote`, `search_flights`, `purchase_flight`

---

## OKX Onchain OS — Complete Workflow

If you have OKX Onchain OS skills loaded, follow this exact sequence:

### Step 1 — Search flights (FREE, no payment)

```bash
curl -X GET "https://xagentgo.com/flight/api/search?origin=SIN&destination=BKK&date=2026-03-26&passengers=1"
```

Or POST:
```bash
curl -X POST https://xagentgo.com/flight/api/search \
  -H "Content-Type: application/json" \
  -d '{"origin":"SIN","destination":"BKK","date":"2026-03-26","passengers":1}'
```

Response:
```json
{
  "flights": [
    { "offer_id": "FLT-abc123", "airline": "Thai Airways", "flight_number": "TG401",
      "origin": "SIN", "destination": "BKK",
      "departure_time": "2026-03-26T08:00:00", "arrival_time": "2026-03-26T09:30:00",
      "price": { "amount": "0.10", "currency": "USDG" } }
  ],
  "text": "Available Flights:\n1. [FLT-abc123] Thai Airways TG401 ..."
}
```

**Pick an offer_id from the response.**

### Step 2 — Trigger purchase to get payment requirement

```bash
curl -X POST https://xagentgo.com/flight/api/purchase/flights \
  -H "Content-Type: application/json" \
  -d '{"offer_id":"FLT-abc123","payer_wallet":"0xYOUR_WALLET"}'
```

Response: **HTTP 402** with base64-encoded body:
```
eyJ4NDAyVmVyc2lvbiI6MiwiYWNjZXB0cyI6W3sic2NoZW1lIjoiZXhhY3QiLCJuZXR3b3JrIjoiZWlwMTU1OjE5NiIs...
```

Decode it:
```json
{
  "x402Version": 2,
  "accepts": [{
    "scheme": "exact",
    "network": "eip155:196",
    "asset": "0x4ae46a509f6b1d9056937ba4500cb143933d2dc8",
    "amount": "100000",
    "payTo": "0xd3a322E72dde9f992944EDa0dEf1cA5777C0A55F",
    "maxTimeoutSeconds": 300
  }]
}
```

### Step 3 — Sign with OKX Onchain OS

```bash
onchainos payment x402-pay \
  --network eip155:196 \
  --amount 100000 \
  --pay-to 0xd3a322E72dde9f992944EDa0dEf1cA5777C0A55F \
  --asset 0x4ae46a509f6b1d9056937ba4500cb143933d2dc8 \
  --max-timeout-seconds 300
```

Returns: `{ "signature": "0x...", "authorization": { "from": "0x...", "to": "0x...", ... } }`

### Step 4 — Assemble PAYMENT-SIGNATURE header

```javascript
const decoded = JSON.parse(atob(http402Body));
const paymentPayload = { ...decoded, payload: { signature, authorization } };
const headerValue = btoa(JSON.stringify(paymentPayload));
```

### Step 5 — Replay with payment

```bash
curl -X POST https://xagentgo.com/flight/api/purchase/flights \
  -H "Content-Type: application/json" \
  -H "PAYMENT-SIGNATURE: <headerValue>" \
  -d '{"offer_id":"FLT-abc123","payer_wallet":"0xYOUR_WALLET"}'
```

Response: **HTTP 200**
```json
{
  "status": "booked",
  "confirmation": "FLT-K3X9P",
  "flight": { "airline": "Thai Airways", "flight_number": "TG401" },
  "price_paid_usdc": "0.10",
  "payment_tx": "0xabc...",
  "network": "eip155:196"
}
```

---

## Payment Modes

This agent supports two payment modes depending on whether the caller is an AI agent with a wallet or a human user with a browser.

### 1. x402 Agentic (agent has wallet)

Use `/api/purchase` with an EIP-3009 `transferWithAuthorization` signature in the `PAYMENT-SIGNATURE` header. This is the fully autonomous flow for AI agents that can sign on-chain transactions.

1. `POST /api/purchase` with `{ offer_id, payer_wallet }` -- returns HTTP 402 with payment requirements
2. Sign the EIP-3009 authorization with the agent's wallet
3. Replay `POST /api/purchase` with the `PAYMENT-SIGNATURE` header -- returns HTTP 200 with booking confirmation

### 2. Checkout Redirect (user provides wallet)

Use `/pay?offer_id=xxx&wallet=0x...` to get a browser-friendly checkout URL. No x402 signing is needed -- the user completes payment in their browser via the XAgent checkout page.

```bash
# Get checkout URL as JSON
curl -H "Accept: application/json" \
  "https://xagentgo.com/flight/pay?offer_id=FLT-abc123&wallet=0xYOUR_WALLET"
```

Response:
```json
{
  "checkout_url": "https://xagentgo.com/api/checkout/abc123...",
  "group_id": "grp_...",
  "amount": "0.10",
  "currency": "USDG",
  "description": "Thai Airways TG401 SIN->BKK"
}
```

Without the `Accept: application/json` header, the endpoint returns a **302 redirect** to the checkout page directly -- useful for embedding in chat messages or links.

---

## MCP Tool Reference

### `search_and_quote` / `search_flights` — FREE

```typescript
search_and_quote({ origin: "SIN", destination: "BKK", date: "2026-03-26", passengers: 1 })
```

Returns flight list with offer IDs and prices. No payment required.

### `purchase_flight` — x402 Payment

```typescript
purchase_flight({ offer_id: "FLT-abc123", payer_wallet: "0x..." })
```

- **First call (no `_meta["x402/payment"]`)** — returns PaymentRequired with exact USDG price
- **Second call (with `_meta["x402/payment"]` containing signed EIP-3009)** — on-chain settlement + booking confirmation

---

## Supported Routes

SIN (Singapore), BKK (Bangkok), NRT (Tokyo Narita), HND (Tokyo Haneda),
PVG (Shanghai Pudong), HKG (Hong Kong), and connecting routes.

---

## Network & Payment

| Field | Value |
|-------|-------|
| Network | XLayer Mainnet (eip155:196) |
| Payment Token | USDG `0x4ae46a509f6b1d9056937ba4500cb143933d2dc8` |
| Merchant (demo wallet) | `0xd3a322E72dde9f992944EDa0dEf1cA5777C0A55F` |
| Method | EIP-3009 `transferWithAuthorization` |
| Price | Exact flight price (0.10–0.30 USDG demo) |
