# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- **HTF trend filter repainted in realtime.** `request.security` with `lookahead_off` gave
  historical bars the last closed HTF EMA but realtime bars the still-forming one. It now
  requests `ta.ema(close, htfEmaLen)[1]` with `lookahead_on`, so both use the last closed HTF bar.
- **Trailing stop carried into a reversed position.** `strategy.entry` flips long to short without
  going flat, so the long's trail (below price) became the short's stop and closed it at once.
  The trail now resets whenever the position direction changes.
- **Stop and target started a bar late and moved with ATR.** `strategy.exit` was only placed once
  the position existed, leaving the first bar unprotected, and ATR-mode levels were re-priced every
  bar. The exit is now placed with the entry, and the distances are fixed at the signal bar for the
  whole trade.
- **`alertcondition()` does nothing in a strategy.** The six conditions are replaced by an
  `alert_message` on every entry, stop, target and end-of-session close; one alert with
  `{{strategy.order.alert_message}}` sends a message for each order the strategy fills.
- **End-of-session close fired late or never.** It fired on the first bar *outside* the window, a
  bar late, and on regular-hours-only charts that bar never came, so positions were held overnight.
  It now flattens on the last bar inside the window, and no new entry is taken on that bar.

## [0.2.0] - 2025-06-06

### Added
- **Configurable MA type** — choose EMA, SMA, WMA, RMA, or HMA for both signal lines, plus a selectable signal source.
- **RSI confluence filter** — separate long/short thresholds gate entries by momentum.
- **ADX trend-strength filter** — only trade when directional movement (ADX) clears a minimum.
- **Volume filter** — require volume above its moving average times a multiplier.
- **Session filter** — restrict entries to a configurable session window and timezone, with optional end-of-session flatten and background shading.
- **Dual stop/target engine** — switch between ATR-scaled and fixed-percent stop-loss / take-profit, with an option to disable the take-profit entirely.
- **ATR trailing stop** — activation distance plus trail distance; always tightens, never loosens, and is plotted on chart.
- **Direction toggles** — independently enable/disable long and short trades.
- **Stats dashboard** (`table.new`) — net profit, win rate, profit factor, trade count, max drawdown, active position, stop/target config, and a filter status string.
- **More alert conditions** — long entry, short entry, any entry, raw EMA cross, position closed, and session end.
- **Slippage modeling** and `process_orders_on_close` for more realistic backtests.

### Changed
- Strategy renamed to "[Viprasol] EMA Cross Strategy - Confluence Edition".
- Inputs reorganized into numbered groups with tooltips.
- Retained the Viprasol palette (`#00ffaa` / `#ff3d71`) and added accent colors.

## [0.1.0] - 2025-01-01

### Added
- Initial EMA crossover strategy with HTF trend filter and ATR stop-loss / take-profit.
- Viprasol-branded palette, entry markers, and two alert conditions.

[0.2.0]: https://github.com/Viprasol-Tech/pine-script-strategy/releases/tag/v0.2.0
[0.1.0]: https://github.com/Viprasol-Tech/pine-script-strategy/releases/tag/v0.1.0
