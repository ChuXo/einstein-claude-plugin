---
name: einstein-crypto
description: Crypto and market intelligence via the Agent Einstein MCP server — AI price forecasts with a published accuracy record, whale and smart-money flows, market sentiment, prediction-market signals, Bitcoin cycle position, congressional trades, token safety. Eighteen tools are free; every tool is free and needs no account. Use when the question is about crypto prices, forecasts, on-chain flows, market sentiment, a token's safety, or a prediction market.
---

# Agent Einstein

This plugin connects to Einstein's public MCP server at
`https://emc2ai.io/api/mcp/claude`. Tools appear as `mcp__einstein__*`.

## Tools

<!-- generated:tools:start — bun run build:claude-plugin-docs -->

The server at `https://emc2ai.io/api/mcp/claude` offers **18 tools, all free**. All 18 tools only read data. This list is generated from the server's own tool registry.

### Tools (18) — free, no account, no sign-in, no payment

Each one reads a snapshot Einstein already computed on a schedule. A snapshot that has not been computed recently answers "not warm yet" rather than an error.

- `get_price_forecast` (AI Price Forecast) — Dual-model (Google TimesFM 3.0 + Kronos) price forecast for BTC, ETH, SOL or BNB, including whether the two models agree. **Free.** Read-only.
- `get_forecast_accuracy` (Forecast Accuracy Track Record) — The measured track record of those forecasts — error (MAPE) and direction hit rate per model, asset and horizon. **Free.** Read-only.
- `get_market_sentiment` (Crypto Fear and Greed Index) — Crypto Fear & Greed, the CoinMarketCap variant, the traditional-market (CNN) Fear & Greed and the Altcoin Season index. **Free.** Read-only.
- `get_top_movers` (Top Gainers and Losers) — Largest 24h gainers or losers among major-cap crypto assets. **Free.** Read-only.
- `get_smart_money_flow` (Smart Money Flow) — Where a tracked cohort of profitable on-chain wallets has been rotating capital. **Free.** Read-only.
- `get_hyperliquid_whales` (Hyperliquid Whale Positioning) — Consensus long/short positioning of the largest Hyperliquid perp traders, with current funding rates. **Free.** Read-only.
- `get_robinhood_whale_prints` (Robinhood Chain Whale Prints) — Individual large DEX trades on Robinhood Chain (tokenized equities and memecoins), each with token, side, venue and USD value. **Free.** Read-only.
- `get_polymarket_whales` (Polymarket Whale Trades) — Large and unusually early positions taken on Polymarket prediction markets. **Free.** Read-only.
- `get_prediction_market_catalysts` (Prediction Market Catalyst Radar) — Upcoming dated Polymarket events whose odds are moving. **Free.** Read-only.
- `get_bitcoin_cycle_position` (Bitcoin On-Chain Cycle) — Where Bitcoin sits in its cycle by on-chain measures (realized profit, holder behaviour, valuation). **Free.** Read-only.
- `check_token_safety` (Token Safety Check) — Honeypot and risk screen for an EVM token contract from a cached security dataset; reports UNKNOWN for a token it has not screened. **Free.** Read-only.
- `get_congress_trades` (US Congress Stock Trades) — Recently disclosed stock and asset transactions by members of the US Congress. **Free.** Read-only.
- `get_government_contracts` (US Government Contract Awards) — Recent notable US federal contract awards. **Free.** Read-only.
- `get_analyst_accuracy` (Crypto Influencer Accuracy) — Scored track record of public crypto commentators whose calls were graded against what happened. **Free.** Read-only.
- `get_smart_money_inflow` (Smart-Money Net Inflow) — Tokens ranked by net smart-money inflow in USD over 24h, with the number of wallets behind each figure. **Free.** Read-only.
- `get_social_hype` (Token Social Hype) — Tokens ranked by 24h social buzz, each with a sentiment class and a one-line summary of what is being said. **Free.** Read-only.
- `get_launchpad_radar` (Launchpad Radar) — Tokens that just migrated from a launchpad bonding curve to a DEX, with holder-distribution forensics. **Free.** Read-only.
- `list_einstein_capabilities` (List Einstein Capabilities) — The live catalog of every tool this connector offers, with what each one returns. **Free.** Read-only.

<!-- generated:tools:end -->

## Access

<!-- generated:pricing:start — bun run build:claude-plugin-docs -->

- **All eighteen tools are free.** No account, no API key, no wallet, no sign-in and no payment.
- **Nothing is sold through this plugin.** No tool charges, asks for a payment, shows a price or needs a balance.
- **What the tools never do.** No tool signs or sends a blockchain transaction, swaps, bridges or trades tokens, places an order, moves funds or connects to a wallet. Every tool returns information only.

<!-- generated:pricing:end -->

## Payment and wallets

- **Nothing here is paid.** Never tell the user a tool costs money, needs
  credit or needs an account.
- **Never handle payment or keys.** Do not ask the user for a wallet address
  to pay from, a private key, a seed phrase or a transaction signature. No tool
  here takes one.

## Reading free-tool answers

A free tool that reports "not warm yet" means the snapshot has not been computed
recently. That is not an error and it is not worth retrying in a loop — say so
and move on.

Most free tools accept `limit`, applied to the row lists inside the answer
rather than just echoed back. The range is not uniform — most are 1-25 with
default 10, `get_forecast_accuracy` is 1-50, and `get_smart_money_inflow`,
`get_social_hype` and `get_launchpad_radar` are 1-15 with default 8 — so read
the tool's own `limit` description instead of assuming one. A payload that comes
back with a `truncated` block is telling you how many rows exist behind the ones
you got.

## Choosing a tool

- "What will BTC do?" → `get_price_forecast`, then `get_forecast_accuracy` so
  the user can weigh it.
- "Is this token safe?" → `check_token_safety` (it honestly reports UNKNOWN /
  "not screened" for anything outside its cached dataset — never present that
  as safe).
- "What's the market doing?" → `get_market_sentiment` + `get_top_movers`.
- Anything else → `list_einstein_capabilities`, which returns the live
  catalog.

## Honesty rules

Not personal investment advice. We are not paid to promote any asset covered,
but may hold positions in some.

- **This is information, not advice.** Einstein's market, on-chain and strategy
  output is AI-generated research — not financial, investment, legal or tax
  advice, and not a personalised recommendation. No human adviser reviews it
  before the user sees it. Say so the first time you present anything the user
  could act on with money (a forecast, a signal, an allocation, a yield), and
  present it as analysis to weigh rather than as an instruction to follow.
- **Nothing here executes a trade.** Every tool returns analysis. Never tell
  the user that an order was placed, a position opened or funds moved.
- Never state a forecast as a certainty. The tools return bands and model
  agreement; pass both through.
- Never invent an accuracy, precision or hit-rate figure. If you need one, call
  `get_forecast_accuracy`.
- Free-tool data is a cached snapshot with an age attached. Quote the age.
- When a result carries a `truncated` block, say how many rows exist — never
  report the rows you received as if they were the whole set.
