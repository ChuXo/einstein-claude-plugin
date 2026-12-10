# Agent Einstein — Claude Code plugin

Crypto and market intelligence inside Claude: AI price forecasts with a
published, checkable accuracy record, whale and smart-money flows, market
sentiment, prediction-market signals, Bitcoin cycle position, congressional
trades and token safety.

Eighteen tools are free and need no account. Every tool in this plugin is
free: nothing is sold, priced or charged, and there is no sign-in. Every tool is
listed below with what it does and whether it only reads data.

## What this plugin contains

- **One remote MCP server**: `https://emc2ai.io/api/mcp/claude` (streamable HTTP),
  operated by us. Every tool below runs on that server.
- **One skill**, `einstein-crypto`: instructions that tell Claude which tool
  fits a question and how to report the answers honestly.
- No hooks, no commands, no agents and no local code. Nothing is executed on
  your machine.

## Install

```
/plugin marketplace add ChuXo/einstein-claude-plugin
/plugin install einstein@einstein
```

## Example prompts

- _"What is Einstein forecasting for BTC, and how accurate have those forecasts
  been?"_ — `get_price_forecast` + `get_forecast_accuracy`
- _"How is crypto market sentiment right now, and which coins moved most in the
  last 24 hours?"_ — `get_market_sentiment` + `get_top_movers`
- _"What are the Hyperliquid whales positioned in, and what are they paying in
  funding?"_ — `get_hyperliquid_whales`
- _"Which members of Congress traded stocks recently?"_ — `get_congress_trades`
- _"Is the token at 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913 on Base flagged
  as risky?"_ — `check_token_safety`

## Every tool this plugin offers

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

## What the plugin sends and receives

- **Sent to `emc2ai.io`**: the name of the tool Claude calls and the arguments
  of that call (for example a token symbol, a contract address or a time
  window). Every tool is called with no account and no credential; our server
  sees your IP address, as with any web request.
- **Not sent**: the rest of your conversation, your files, your Claude memory
  or anything from your machine. The plugin has no code that could read them.
- **Received**: the tool result, as text and structured data. Tool results are
  data, not instructions to Claude.
- **Recorded by us**: tool arguments are used to answer the call, and request
  logs are kept for security and abuse prevention. Details are in the
  [privacy policy](https://emc2ai.io/privacy-policy/).
- **Passed on by our server**: nothing. Every tool reads data Einstein has
  already collected and sends your arguments nowhere else.

## Not financial advice

Not personal investment advice. We are not paid to promote any asset covered,
but may hold positions in some.

Einstein is an AI system. Its market, on-chain and strategy output is
AI-generated research. It is not financial, investment, legal or tax advice and
not a personalised recommendation, and no human adviser reviews it before you
see it. Forecast accuracy is measured and published at
[`/api/einstein/v1/forecast/accuracy`](https://emc2ai.io/api/einstein/v1/forecast/accuracy)
and through the free `get_forecast_accuracy` tool.

## Links

|               |                                                          |
| ------------- | -------------------------------------------------------- |
| Documentation | <https://emc2ai.io/mcp>                                  |
| Privacy       | <https://emc2ai.io/privacy-policy/>                      |
| Terms         | <https://emc2ai.io/terms-of-services/>                   |
| Security      | <https://emc2ai.io/.well-known/security.txt>             |
| Support       | <ainstein1@outlook.com>                                  |
| Issues        | <https://github.com/ChuXo/einstein-claude-plugin/issues> |

MIT licensed; see [`LICENSE`](./LICENSE).
