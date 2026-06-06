<p align="center">
  <img src="docs/assets/logo.png" width="120" alt="Viprasol Tech logo">
</p>

<h1 align="center">Pine Script Strategy</h1>

<p align="center">
  <strong>A complete TradingView Pine Script v6 strategy — EMA crossover with an HTF trend filter and ATR stops.</strong>
</p>

<p align="center">
  <em>Built and maintained by <a href="https://viprasol.com">Viprasol Tech</a> — Fintech Experts. Full-Stack Builders.</em>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Viprasol-Tech/pine-script-strategy?style=flat-square&color=blue" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/TradingView-Pine%20v6-2962FF?style=flat-square" alt="Pine v6">
  <a href="https://t.me/viprasol_help"><img src="https://img.shields.io/badge/Telegram-support-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

---

> ## ⚠️ Disclaimer
> This strategy is for **educational purposes only** and is **not financial advice**. Backtest results on TradingView are **not** indicative of future performance and can be affected by repainting, slippage, and commission assumptions. Forward-test before risking capital. **Use at your own risk** — Viprasol Tech assumes no responsibility for your trading results.

---

## ✨ What it does

- 📈 **EMA crossover entries** — long on fast-over-slow, short on fast-under-slow.
- 🧭 **HTF trend filter** — only take longs above (and shorts below) the higher-timeframe 50-EMA.
- 🛡️ **ATR stop-loss & take-profit** — risk scales with volatility.
- 🔔 **Alert conditions** with `{{ticker}}`/`{{close}}` placeholders for automation.
- 🎨 Viprasol palette (`#00ffaa` / `#ff3d71`).

## 🚀 Use it

1. Open [TradingView](https://www.tradingview.com/) → **Pine Editor**.
2. Paste the contents of `src/viprasol_ma_cross_strategy.pine`.
3. Click **Add to chart**, then open **Strategy Tester** to backtest. Tune inputs in the settings panel.

## ⚙️ Inputs

| Group | Input | Default |
|-------|-------|---------|
| Signal | Fast / Slow EMA | 12 / 26 |
| Filters | HTF trend filter / timeframe | on / D |
| Risk | ATR length | 14 |
| Risk | Stop / Take-profit (× ATR) | 2.0 / 3.0 |

## Contact — Viprasol Tech Private Limited

- 🌐 Website: [viprasol.com](https://viprasol.com)
- ✉️ Email: [support@viprasol.com](mailto:support@viprasol.com)
- 💬 Telegram: [t.me/viprasol_help](https://t.me/viprasol_help) · 📱 WhatsApp: +91 96336 52112
- 🐙 GitHub: [@Viprasol-Tech](https://github.com/Viprasol-Tech) · 📈 [TradingView @viprasol](https://in.tradingview.com/u/viprasol/) · 💼 [LinkedIn](https://www.linkedin.com/in/viprasol/)

> *Viprasol Tech — algorithmic trading systems, TradingView Pine strategies, MT4/MT5 bots, and fintech software. Need a custom strategy? [Get in touch](mailto:support@viprasol.com).*

## License

[MIT](LICENSE) © 2025 Viprasol Tech Private Limited
