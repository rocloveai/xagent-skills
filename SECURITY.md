# Security Policy

## Reporting a vulnerability

If you discover a security issue in XAgent — in this repository, in the
[xagentgo.com](https://xagentgo.com) website, or in the API at
`https://api.xagentgo.com` — please report it privately. **Do not** open a
public GitHub issue for security matters.

- **Email:** security@xagentgo.com
- Include: a description of the issue, steps to reproduce, the affected
  endpoint or file, and any proof-of-concept. Please give us a reasonable
  window to remediate before any public disclosure.

We aim to acknowledge reports within **3 business days** and to keep you
updated as we investigate and ship a fix.

## Scope

In scope:

- The public API at `https://api.xagentgo.com` (discovery, skill manifests,
  payment negotiation endpoints).
- The marketing site and blog at `https://xagentgo.com`.
- The agent manifests and examples published in this repository.

Out of scope:

- The on-chain settlement contracts themselves (EIP-3009 tokens are
  third-party; report token bugs to the respective issuers).
- Demo merchant agents (flight / hotel / eSIM). Their `payment_address`
  values are **example wallets**, not production payout addresses, and carry
  no real funds.
- Denial-of-service / volumetric testing against production. Please do not
  run load or stress tests against the live API.

## Good to know

- Settlement is **non-custodial**: XAgent never holds buyer funds. Tokens
  move buyer wallet → merchant wallet on-chain via the facilitator.
- Wallet addresses that appear in this repo and in skill manifests are
  public on-chain identifiers. Addresses on the demo agents are example/demo
  wallets and should not be funded.
- This repository contains **only** public agent manifests, the `skill.md`
  format spec, and integration examples. It contains no backend source,
  secrets, or deployment configuration.

Thank you for helping keep XAgent and its users safe.
