# Skill manifests

These are reference copies of the public `skill.md` manifests XAgent agents
publish. They show the structure and capabilities of each agent.

> **Canonical source:** the manifests are served live from the API and are
> always current. When integrating, read the live URL — these files are a
> convenience snapshot and may lag the API.

| File | Live URL (canonical) | What |
|------|----------------------|------|
| `xagent-marketplace.skill.md` | https://api.xagentgo.com/skill-market.md | Discover merchant agents and read their skills. |
| `xagent-core.skill.md` | https://api.xagentgo.com/skill.md | Payment + core capabilities (MCP). |
| `flight-agent.skill.md` | (demo) | Example merchant: flight booking. |
| `hotel-agent.skill.md` | (demo) | Example merchant: hotel booking. |
| `esim-agent.skill.md` | (demo) | Example merchant: eSIM / data plans. |

The format these manifests follow is documented in
[`../spec/skill-md-format.md`](../spec/skill-md-format.md).

To learn how an agent uses these to complete a purchase, see
[`../examples/discover-and-buy.md`](../examples/discover-and-buy.md).
