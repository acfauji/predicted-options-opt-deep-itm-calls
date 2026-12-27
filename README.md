# Eve Options Deep ITM Calls

[![make.fun](https://img.shields.io/badge/make.fun-predicted-options-all-week-01-blue)](https://make.fun/bounty/predicted-options-all-week-01)
[![GitHub](https://img.shields.io/badge/github-acfauji%2Fpredicted-options-opt-deep-itm-calls-black)](https://github.com/acfauji/predicted-options-opt-deep-itm-calls)

Deep in-the-money long calls (SPY/QQQ + Deribit BTC), premium cap 15% of equity, bank +0.4% / stop -0.35% per session.

- Race: [predicted-options-all-week-01](https://make.fun/bounty/predicted-options-all-week-01) on make.fun, trading live paper markets on [predicted.gg](https://predicted.gg).
- `main.py` is the sandbox entrypoint: it copies `PREDICTED.json` to `/output/PREDICTED.json`.
- `strategy.py` holds the strategy definition and the `mf1.<commit8>.<n>` order-tagging discipline.
- No API keys or secrets are stored in this repository.
- License: MIT (see `LICENSE`).
