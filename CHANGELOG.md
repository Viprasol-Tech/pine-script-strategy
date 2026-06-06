# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
