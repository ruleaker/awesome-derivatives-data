# Awesome Derivatives Data [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for crypto derivatives data — funding, open interest, basis, liquidations, options, and microstructure.

Spot price is the headline. Derivatives data is the plumbing — funding rates reveal positioning skew, OI deltas show conviction, basis term structure prices carry, options surfaces price tails, and liquidation cascades mark the moments when leverage breaks. This list collects the venues, aggregators, datasets, and tools that practitioners use to read it.

Companion list: [awesome-macro-liquidity](https://github.com/ruleaker/awesome-macro-liquidity) — for the macro drivers that move all of this.

## Contents

- [Exchange APIs — Spot & Perp](#exchange-apis--spot--perp)
- [Funding Rate Data](#funding-rate-data)
- [Open Interest & Positioning](#open-interest--positioning)
- [Liquidations](#liquidations)
- [Basis & Term Structure](#basis--term-structure)
- [Options — IV, Skew, Greeks](#options--iv-skew-greeks)
- [Aggregators & Dashboards](#aggregators--dashboards)
- [Orderbook & Microstructure Data](#orderbook--microstructure-data)
- [Research & Newsletters](#research--newsletters)
- [Open-Source Tools & Libraries](#open-source-tools--libraries)
- [Related Awesome Lists](#related-awesome-lists)
- [Contributing](#contributing)

## Exchange APIs — Spot & Perp

- [Binance Futures API](https://binance-docs.github.io/apidocs/futures/en/) — USDⓈ-M and COIN-M perp endpoints; deepest liquidity venue.
- [Bybit V5 API](https://bybit-exchange.github.io/docs/v5/intro) — Unified API across spot/linear/inverse/options.
- [OKX V5 API](https://www.okx.com/docs-v5/en/) — Spot, perps, futures, options on one unified account model.
- [Deribit API](https://docs.deribit.com/) — Reference venue for crypto options; clean ws + JSON-RPC.
- [Bitget API](https://www.bitget.com/api-doc/contract/intro) — Strong copy-trading + retail perp flow.
- [BitMEX API](https://www.bitmex.com/api/explorer/) — Inverse perp originator; historical reference.
- [CME Group — Crypto Futures](https://www.cmegroup.com/markets/cryptocurrencies.html) — Regulated BTC/ETH futures and options specs.
- [Hyperliquid API](https://hyperliquid.gitbook.io/hyperliquid-docs/) — On-chain perp DEX with CEX-class throughput.
- [dYdX v4 API](https://docs.dydx.exchange/) — Decentralized perp on its own Cosmos chain.
- [GMX Docs](https://docs.gmx.io/) — On-chain perp protocol; pool-based, no orderbook.
- [Drift Protocol](https://docs.drift.trade/) — Solana perp DEX with hybrid orderbook.
- [Aevo](https://docs.aevo.xyz/) — Options + perp DEX (formerly Ribbon).

## Funding Rate Data

- [Coinglass — Funding Rate](https://www.coinglass.com/FundingRate) — Cross-venue funding heatmap; the de-facto retail standard.
- [Coinalyze — Funding Rates](https://coinalyze.net/futures-markets/funding-rates/) — Free, clean tables across 30+ venues.
- [Laevitas — Funding](https://app.laevitas.ch/derivs/funding-perpetuals) — Institutional dashboard with historical drilldown.
- [Velo Data — Funding](https://velodata.io/) — Multi-venue funding with API access; institutional-grade. *(paid tiers)*
- [Binance Funding History API](https://binance-docs.github.io/apidocs/futures/en/#get-funding-rate-history) — Primary source; full history per symbol.
- [Bybit Funding Rate History](https://bybit-exchange.github.io/docs/v5/market/history-fund-rate) — Per-symbol historical funding.
- [ccxt — `fetch_funding_rate*`](https://docs.ccxt.com/) — Unified funding endpoints across 100+ venues.

## Open Interest & Positioning

- [Coinglass — Open Interest](https://www.coinglass.com/BitcoinOpenInterest) — Aggregated OI across major perp venues.
- [Coinalyze — OI](https://coinalyze.net/futures-markets/open-interest/) — Free OI dashboards + per-venue breakdown.
- [Velo — OI Analytics](https://velodata.io/) — Institutional OI with regime overlays.
- [Glassnode — Derivatives Studio](https://studio.glassnode.com/categories/derivatives) — On-chain-aware derivatives analytics.
- [CryptoQuant — Derivatives](https://cryptoquant.com/asset/btc/chart/derivatives/) — Exchange-segmented derivatives metrics.
- [Binance — Top Trader Long/Short Ratio](https://binance-docs.github.io/apidocs/futures/en/#top-trader-long-short-ratio-positions) — Positioning skew of top accounts.
- [Bybit — Account Ratio](https://bybit-exchange.github.io/docs/v5/market/long-short-ratio) — Per-symbol long/short account ratio.
- [OKX — Position Information](https://www.okx.com/docs-v5/en/#rest-api-trade-get-positions) — Per-account position endpoint.
- [CME — Commitments of Traders (COT)](https://www.cftc.gov/MarketReports/CommitmentsofTraders/) — Regulated BTC/ETH futures positioning by category.

## Liquidations

- [Coinglass — Liquidation Heatmap](https://www.coinglass.com/pro/futures/LiquidationHeatMap) — The most-referenced liquidation visualization.
- [Hyblock Capital](https://hyblockcapital.com/) — Heatmap + liquidity zones; institutional positioning. *(paid)*
- [Coinalyze — Liquidations](https://coinalyze.net/futures-markets/liquidations/) — Free historical liquidations across venues.
- [Binance Liquidation WS](https://binance-docs.github.io/apidocs/futures/en/#all-market-liquidation-order-streams) — Real-time liquidation feed.
- [Bybit Liquidation WS](https://bybit-exchange.github.io/docs/v5/websocket/public/liquidation) — Real-time liquidations by symbol.
- [datamish.com](https://datamish.com/) — Bitfinex-focused position + liquidation tracker.
- [Parsec Finance](https://parsec.fi/) — On-chain perp liquidation monitoring (GMX, dYdX, etc.).

## Basis & Term Structure

- [Coinglass — Basis](https://www.coinglass.com/Basis) — Perp vs spot basis across venues.
- [Velo — Term Structure](https://velodata.io/) — Quarterly basis curves + spreads.
- [Deribit — Futures](https://www.deribit.com/futures) — Reference quarterly forwards; clean basis curve.
- [Laevitas — Term Structure](https://app.laevitas.ch/) — Multi-venue futures curve with historical playback.
- [Block Scholes — Basis Research](https://www.blockscholes.com/research) — Recurring writeups on basis dislocations.
- [Glassnode — Futures Basis](https://studio.glassnode.com/) — Annualized basis as on-chain-aware leverage proxy.

## Options — IV, Skew, Greeks

- [Deribit Insights](https://insights.deribit.com/) — Weekly options market commentary from the dominant venue.
- [Deribit DVOL Index](https://www.deribit.com/statistics/BTC/dvol) — BTC implied vol index (BVIV analog).
- [Laevitas — Options](https://app.laevitas.ch/options) — IV surfaces, skew, term structure across Deribit + others.
- [Greeks.live](https://greeks.live/) — Options dashboard with block trades and flow.
- [Genesis Volatility (Gvol)](https://gvol.io/) — Institutional options analytics — surfaces, vol cones, RV/IV. *(paid)*
- [Block Scholes](https://www.blockscholes.com/) — Options indices (BVIV, EVIV) + research desk.
- [Volmex](https://volmex.finance/) — On-chain BVIV/EVIV vol indices.
- [Amberdata Derivatives](https://www.amberdata.io/derivatives) — Options data feed + analytics. *(paid)*
- [Paradigm](https://www.paradigm.co/) — Institutional block trading platform; tape worth watching.
- [T3 Index](https://t3index.com/) — BVIX/BVOL methodology.

## Aggregators & Dashboards

- [Coinglass](https://www.coinglass.com/) — All-in-one derivatives dashboard; the retail standard.
- [Velo Data](https://velodata.io/) — Institutional-grade aggregator with API access. *(paid tiers)*
- [Coinalyze](https://coinalyze.net/) — Free, fast, broad coverage; underrated.
- [Laevitas](https://app.laevitas.ch/) — Strong on options and term structure.
- [The Block — Data Dashboard](https://www.theblock.co/data/crypto-markets/futures) — Curated charts for derivatives markets.
- [CryptoQuant — Derivatives](https://cryptoquant.com/) — Exchange-segmented metrics with on-chain overlays.
- [Glassnode Studio — Derivatives](https://studio.glassnode.com/categories/derivatives) — Best for cross-referencing derivatives with on-chain.
- [Checkonchain](https://charts.checkonchain.com/) — Free dashboards including derivatives composites.

## Orderbook & Microstructure Data

- [Tardis.dev](https://tardis.dev/) — Historical L2/L3 orderbook + trades for 20+ exchanges. The reference vendor. *(paid; free samples)*
- [Kaiko](https://www.kaiko.com/) — Institutional market data — orderbook snapshots, trades, references. *(paid)*
- [Amberdata](https://www.amberdata.io/) — Tick + L2 historical + real-time. *(paid)*
- [CCData (CryptoCompare)](https://developers.cryptocompare.com/) — Free + paid tiers; OHLCV, trades, OB snapshots.
- [Binance Vision](https://data.binance.vision/) — Free historical tick / aggTrade / kline / orderbook snapshots, daily archives.
- [Bybit Public Data](https://public.bybit.com/) — Free historical trades and funding archives.
- [OKX — Historical Trades](https://www.okx.com/data-download) — Public trade dumps.
- [Crypto Lake](https://crypto-lake.com/) — Parquet-formatted historical crypto datasets.
- [ccxt.pro](https://docs.ccxt.com/#/ccxt.pro.manual) — Unified ws streams across venues. *(commercial)*
- [cryptofeed](https://github.com/bmoscon/cryptofeed) — Open-source async ws aggregator for trades, OB, funding.
- [LOBSTER](https://lobsterdata.com/) — Nasdaq L2/L3 academic dataset; reference for microstructure research.

## Research & Newsletters

- [Deribit Insights](https://insights.deribit.com/) — Weekly options + derivatives commentary from the venue itself.
- [Block Scholes — Research](https://www.blockscholes.com/research) — Quant research on options, basis, structured products.
- [Coinglass Blog](https://www.coinglass.com/learn) — Walkthroughs on funding, OI, liquidation interpretation.
- [Glassnode Insights — Derivatives](https://insights.glassnode.com/category/derivatives/) — Derivatives-flavored on-chain research.
- [Galaxy Research](https://www.galaxy.com/research/) — Sell-side institutional crypto research including derivatives.
- [Pantera Capital — Blockchain Letter](https://panteracapital.com/blockchain-letter/) — Monthly macro + derivatives positioning notes.
- [Arthur Hayes — Substack](https://cryptohayes.substack.com/) — Long-form macro essays with deep perp positioning context.
- [Paradigm Research](https://www.paradigm.xyz/research) — Trading-firm research outlet.
- [BIS Quarterly Review](https://www.bis.org/publ/quarterly.htm) — Sovereign-side analyses of crypto derivatives & their systemic role.
- [SSRN — Crypto Derivatives](https://www.ssrn.com/index.cfm/en/) — Search "crypto derivatives" / "perpetual swap" for academic papers.
- [arXiv q-fin.TR](https://arxiv.org/list/q-fin.TR/recent) — Trading & market microstructure preprints.

## Open-Source Tools & Libraries

- [ccxt](https://github.com/ccxt/ccxt) — Unified REST API across 100+ exchanges, including derivatives endpoints.
- [cryptofeed](https://github.com/bmoscon/cryptofeed) — Async ws aggregator for trades, OB, funding, liquidations.
- [Hummingbot](https://github.com/hummingbot/hummingbot) — Open-source market-making + algo trading framework.
- [nautilus_trader](https://github.com/nautechsystems/nautilus_trader) — High-perf event-driven backtesting + live, written in Rust + Python.
- [vnpy](https://github.com/vnpy/vnpy) — Mature Chinese-origin algo trading framework; strong derivatives support.
- [Freqtrade](https://github.com/freqtrade/freqtrade) — Crypto bot framework with futures mode.
- [Backtrader](https://github.com/mementum/backtrader) — Classic Python backtester; community-extended for crypto.
- [Lean (QuantConnect)](https://github.com/QuantConnect/Lean) — C#/Python engine; supports crypto futures.
- [python-binance](https://github.com/sammchardy/python-binance) — Maintained Binance SDK including futures.
- [hyperliquid-python-sdk](https://github.com/hyperliquid-dex/hyperliquid-python-sdk) — Official Hyperliquid SDK.
- [dydx-v4-client-py](https://github.com/dydxprotocol/v4-clients) — Official dYdX v4 SDKs (Python, TS, Rust).
- [tardis-python](https://github.com/tardis-dev/tardis-python) — Client for Tardis historical OB/trades.
- [coinglass-api](https://github.com/dineshpinto/coinglass-api) — Community Python wrapper for Coinglass.

## Related Awesome Lists

- [awesome-macro-liquidity](https://github.com/ruleaker/awesome-macro-liquidity) — Sister list; macro drivers behind derivatives flows.
- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) — Quantitative finance ecosystem.
- [awesome-systematic-trading](https://github.com/edarchimbaud/awesome-systematic-trading) — Systematic strategy frameworks and references.
- [awesome-deep-learning-for-time-series](https://github.com/lmmentel/awesome-time-series) — Time-series ML — useful for feature engineering on derivatives data.
- [awesome-defi](https://github.com/0xsequence/awesome-defi) — DeFi protocols including on-chain perp venues.

## Contributing

Contributions welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Open a PR with new resources that meet the bar:

- Actively maintained, with a stable home
- Substantively about **derivatives data** — funding, OI, basis, liquidations, options, microstructure
- Primary source preferred over derivative writeups
- One-line description that tells the reader *why it matters*

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the curator has waived all copyright and related or neighboring rights to this work.
