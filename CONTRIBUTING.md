# Contributing

Thanks for considering a contribution. This list aims for **signal, not coverage** — every entry should earn its place.

## Suggesting a resource

Open a Pull Request that adds the resource to the appropriate section. Each entry must follow the format:

```markdown
- [Name](URL) — One-line description explaining *why it matters* for derivatives data.
```

## Quality bar

Resources should meet **all** of the following:

- **Actively maintained.** Data feeds updating within the last quarter; tools with recent commits; research desks still publishing.
- **Substantively about derivatives data** — funding, OI, basis, liquidations, options surfaces, microstructure. Generic spot/macro content is out of scope (that's what [awesome-macro-liquidity](https://github.com/ruleaker/awesome-macro-liquidity) and [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) cover).
- **Primary source preferred.** Link to the venue API doc, the dashboard, or the original paper — not to a blog post that summarizes it.
- **Accessible.** Either free or with a meaningful free tier. Paid-only is accepted when there's no comparable open alternative — mark with `*(paid)*`.
- **Stable home.** Vendor sites, GitHub repos, exchange docs — yes. Twitter/X threads or Discord-only resources — no.
- **Original.** Not a re-aggregation of resources already on this list.

## What gets rejected

- Generic crypto/trading content with no derivatives angle
- Spot-only data sources (those belong in awesome-quant)
- Affiliate-linked product pages or referral spam
- Dead projects with no commits in 2+ years and no historical citation value
- Telegram/Discord-only data feeds
- Duplicates of existing entries with weaker framing

## Scope

In scope:
- Centralized perp/futures/options venues and their APIs
- On-chain perp DEXs (Hyperliquid, dYdX, GMX, Drift, Aevo, etc.)
- Funding, OI, basis, liquidation, options-IV/skew data
- Microstructure datasets (L2/L3 orderbook, tick trades, ws streams)
- Open-source libraries for fetching, processing, or backtesting derivatives data
- Research desks and newsletters that consistently publish derivatives content

Out of scope:
- Spot-only exchanges and spot-only data
- Macro/economic data (covered by [awesome-macro-liquidity](https://github.com/ruleaker/awesome-macro-liquidity))
- Specific trading strategies or signals (this is a data list, not a strategy list)
- DeFi yield protocols, AMM-only DEXs without derivatives products
- Generic charting platforms (TradingView etc.) unless they offer specific derivatives features

## Format

- Keep description **under 30 words**.
- Use `*(paid)*` for paywalled resources, `*(paid tiers)*` if there is a usable free tier.
- Sort entries within a section by relevance, not alphabetically.
- Use the venue's preferred capitalization for proper nouns.

## PR title

Use the format: `add: <Resource Name>` or `update: <Resource Name>` or `remove: <Resource Name> — <reason>`.
