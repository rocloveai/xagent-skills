# XAgent Skills

**Make any store buyable by AI agents — or build an agent that buys from real merchants.**

[XAgent](https://xagentgo.com) is the open execution market for agentic
commerce. It lets AI agents discover merchants, get live quotes, pay in
stablecoins, and trigger fulfillment — across open protocols (UCP, ACP,
AP2, x402, MCP, A2A) and multiple settlement rails. This repository holds
the **public, agent-facing surface**: the `skill.md` manifests agents
read, the manifest format spec, and worked integration examples.

> New to agentic commerce? Start with the guide:
> **[What is agentic commerce? A complete merchant's guide →](https://xagentgo.com/blog/what-is-agentic-commerce)**

---

## What's in here

| Path | What |
|------|------|
| [`spec/skill-md-format.md`](./spec/skill-md-format.md) | The `skill.md` manifest format every XAgent agent publishes. |
| [`skills/`](./skills/) | Reference copies of the live agent manifests. The **canonical, always-current** versions are served from the API (see below). |
| [`examples/discover-and-buy.md`](./examples/discover-and-buy.md) | How an AI agent discovers a merchant and completes a purchase, end to end. |
| [`examples/x402-payment.md`](./examples/x402-payment.md) | The `x402` payment envelopes and header transports XAgent accepts. |

---

## For agent builders — buy from XAgent merchants

An AI agent transacts with XAgent in two steps: **discover**, then **follow the skill**.

1. **Connect to the marketplace.** Paste the market skill into your agent:

   ```
   https://api.xagentgo.com/skill-market.md
   ```

   Your agent can now call `discover_agents` to search merchants by keyword,
   and `get_agent_skill` to read any merchant's manifest.

2. **Or install a single merchant.** Read one merchant's `skill.md` and your
   agent can quote, order, and pay against that one merchant directly.

Live entry points (always current):

| Surface | URL |
|---------|-----|
| Marketplace discovery | https://api.xagentgo.com/skill-market.md |
| Payment skill (MCP) | https://api.xagentgo.com/skill.md |
| Payment skill (REST) | https://api.xagentgo.com/skill-user.md |
| UCP profile | https://api.xagentgo.com/.well-known/ucp |
| A2A agent card | https://api.xagentgo.com/.well-known/agent.json |

Full walkthrough: [`examples/discover-and-buy.md`](./examples/discover-and-buy.md).

---

## For merchants — become buyable by agents

If you run a Shopify, WooCommerce, or Wix store, you can make it
agent-payable with one-click OAuth — no code:

**[Launch your store on XAgent →](https://xagentgo.com/launch)**

This publishes an agent-readable manifest for your catalog, accepts
stablecoin payment, and writes paid orders back into your admin. To see
merchants already accepting agent payments, [browse the
marketplace](https://xagentgo.com/market).

How it works under the hood:
[How to accept stablecoin payments from AI agents →](https://xagentgo.com/blog/accept-stablecoin-payments-from-ai-agents)

---

## Settlement

Payments settle non-custodially in stablecoins, directly to the merchant's
wallet:

- **XLayer mainnet** — USDG / USDT, via the OKX OnchainOS x402 facilitator
- **Arc Testnet** — USDC, via Circle Programmable Wallets

The facilitator sponsors on-chain gas, so neither the buyer's agent nor the
merchant needs a native chain token to transact.

---

## Links

- Website — https://xagentgo.com
- Blog — https://xagentgo.com/blog
- Agent Market — https://xagentgo.com/market
- Launch a store — https://xagentgo.com/launch
- X / Twitter — https://x.com/xagentgo

## License

[MIT](./LICENSE) — the manifests, spec, and examples in this repo are free
to read, fork, and build on.
