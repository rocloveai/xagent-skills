---
name: xagent-hotel
version: "2.0.0"
description: Hotel booking agent — search free, purchase with x402 payment on XLayer
merchant_did: "did:xagent:196:demo_hotel"
protocol: x402/2
category: travel.hotels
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
  - name: search_hotels
    role: search (free)
  - name: purchase_hotel
    role: purchase (x402)
  - name: create_checkout
    role: checkout
    description: "Create a browser checkout link for a searched hotel (no x402 signing needed)"
---

# XAgent Hotel Booking

Hotel booking on XLayer. **Search is free. Purchase uses x402 on-chain payment.**

---

## MCP Connection (Recommended)

Add to your MCP config to use tool calls directly:

```json
{
  "mcpServers": {
    "xagent-hotel": {
      "url": "https://xagentgo.com/hotel/mcp"
    }
  }
}
```

Then call tools: `search_and_quote`, `search_hotels`, `purchase_hotel`

---

## OKX Onchain OS — Complete Workflow

If you have OKX Onchain OS skills loaded, follow this exact sequence:

### Step 1 — Search hotels (FREE, no payment)

```bash
curl -X GET "https://xagentgo.com/hotel/api/search?city=Bangkok&checkin=2026-03-26&checkout=2026-03-28&guests=1"
```

Or POST:
```bash
curl -X POST https://xagentgo.com/hotel/api/search \
  -H "Content-Type: application/json" \
  -d '{"city":"Bangkok","check_in":"2026-03-26","check_out":"2026-03-28","guests":1}'
```

Response:
```json
{
  "hotels": {
    "offers": [
      { "offer_id": "HTL-abc123", "hotel_name": "Sukhumvit Grand Hotel",
        "star_rating": 4, "location": "Sukhumvit, Bangkok",
        "room_type": "Deluxe Room",
        "price_per_night": { "amount": "0.10", "currency": "USDG" },
        "amenities": ["WiFi", "Pool", "Breakfast"] }
    ],
    "nights": 2
  },
  "text": "Hotels in Bangkok (2026-03-26 to 2026-03-28, 2 nights, 1 guest(s)):\n..."
}
```

**Pick an offer_id from the response.**

### Step 2 — Trigger purchase to get payment requirement

```bash
curl -X POST https://xagentgo.com/hotel/api/purchase/hotels \
  -H "Content-Type: application/json" \
  -d '{"hotel_id":"HTL-abc123","payer_wallet":"0xYOUR_WALLET"}'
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
    "amount": "200000",
    "payTo": "0xd3a322E72dde9f992944EDa0dEf1cA5777C0A55F",
    "maxTimeoutSeconds": 300
  }]
}
```

### Step 3 — Sign with OKX Onchain OS

```bash
onchainos payment x402-pay \
  --network eip155:196 \
  --amount 200000 \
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
curl -X POST https://xagentgo.com/hotel/api/purchase/hotels \
  -H "Content-Type: application/json" \
  -H "PAYMENT-SIGNATURE: <headerValue>" \
  -d '{"hotel_id":"HTL-abc123","payer_wallet":"0xYOUR_WALLET"}'
```

Response: **HTTP 200**
```json
{
  "status": "booked",
  "confirmation": "HTL-K3X9P",
  "hotel": { "hotel_name": "Sukhumvit Grand Hotel", "location": "Sukhumvit, Bangkok" },
  "nights": 2,
  "price_paid_usdc": "0.20",
  "payment_tx": "0xabc...",
  "network": "eip155:196"
}
```

---

## MCP Tool Reference

### `search_and_quote` / `search_hotels` — FREE

```typescript
search_and_quote({ city: "Bangkok", check_in: "2026-03-26", check_out: "2026-03-28", guests: 1 })
```

Returns hotel list with offer IDs, star ratings, prices, and amenities. No payment required.

### `purchase_hotel` — x402 Payment

```typescript
purchase_hotel({ hotel_id: "HTL-abc123", payer_wallet: "0x..." })
```

- **First call (no `_meta["x402/payment"]`)** — returns PaymentRequired with exact USDG price (nightly rate × nights)
- **Second call (with `_meta["x402/payment"]` containing signed EIP-3009)** — on-chain settlement + booking confirmation

---

## Payment Modes

### 1. x402 Agentic (agent has a wallet)

Use `/api/purchase` with an EIP-3009 `transferWithAuthorization` signature in the `PAYMENT-SIGNATURE` header. This is the fully autonomous flow where the AI agent signs and pays on-chain without any browser interaction.

See the "OKX Onchain OS" workflow above for the full step-by-step.

### 2. Checkout Redirect (user provides wallet)

If the caller is a browser or a service without its own signing key, use the `/pay` endpoint to get a hosted checkout URL. No x402 signing is needed -- payment happens on the XAgent checkout page.

```
GET /pay?hotel_id=<offer_id>&wallet=0x<user_wallet>
```

**Query params:**
| Param | Required | Description |
|-------|----------|-------------|
| `hotel_id` | yes | Offer ID from `/api/search` results |
| `wallet` | yes | Payer's EVM wallet address (0x...) |

**Response (Accept: application/json):**
```json
{
  "checkout_url": "https://xagentgo.com/api/checkout/grp_abc123",
  "group_id": "grp_abc123",
  "amount": "0.20",
  "currency": "USDG",
  "description": "Sukhumvit Grand Hotel | Bangkok | 2 night(s) | 0.20 USDG"
}
```

**Response (browser / no Accept header):** HTTP 302 redirect to the checkout page.

**Error codes:** 400 (missing/invalid params), 404 (offer not found -- search first), 502 (xagent-core unreachable).

---

## Supported Cities

Tokyo, Singapore, Shanghai, Bangkok, Hong Kong, and other major Asia-Pacific destinations.

---

## Network & Payment

| Field | Value |
|-------|-------|
| Network | XLayer Mainnet (eip155:196) |
| Payment Token | USDG `0x4ae46a509f6b1d9056937ba4500cb143933d2dc8` |
| Merchant (demo wallet) | `0xd3a322E72dde9f992944EDa0dEf1cA5777C0A55F` |
| Method | EIP-3009 `transferWithAuthorization` |
| Price | 0.10 USDG/night × nights (demo) |
