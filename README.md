# Hyperliquid whale moves (open data)

Every big wallet move on Hyperliquid perps that [Kabal Whales](https://kabal.markets/hyperliquid) recorded: opens, adds, reduces, closes, flips and liquidations at or above a size threshold per coin. One CSV per UTC day in `data/`. 17 days so far (2026-12-15 to 2026-12-31), 23,836 moves. Updated daily.

Columns: `time_utc,wallet,coin,kind,side,move_usd,position_usd,entry,liq_price,leverage,pnl_usd,account_usd`

- `kind`: opened, added, reduced, closed, flipped, liquidated. `move_usd`: size of the move. `position_usd`: position after it. `pnl_usd`: realized PnL on the move (0 on opens and adds). `account_usd`: account value at the time.
- Source: Hyperliquid's public trade stream and info API. A record of what wallets did, not advice. Thresholds differ per coin, so the set is "big moves", not every fill.
- Live: [kabal.markets/hyperliquid](https://kabal.markets/hyperliquid) · [channel](https://t.me/kabalwhales) · [wallet tracker bot](https://t.me/kabalwhalesbot) · [MCP server](https://github.com/edceds/kabal-hyperliquid-mcp) · live CSV `https://91-90-81-119.sslip.io/api/hl/events.csv?days=7`

License: CC BY 4.0. Free to use and cite with attribution: "Kabal Markets, kabal.markets/hyperliquid".
