# Rishi Kabir Verma

**Systematic Intraday Futures Research · Prop-Firm-Aware Risk Modelling · Production C / C++ Engineering**

Quantitative Researcher at [Variance Technologies](https://github.com/rishikabirverma) — a boutique UK-based proprietary trading firm focused on systematic intraday futures and quantitative risk research across US and Indian markets.

B.Sc. (Hons.) Economics from IIT Kharagpur (Jul 2021 – May 2025) · JEE Advanced AIR 3,400.

---

### What I work on

- **Backtest evaluation infrastructure** — co-designed VTScore, a 75-metric framework spanning return, drawdown, risk-adjusted performance, and overfitting-aware statistics (CSCV-based PBO). Built the Python reference and ported to a production C11 engine with 100% lockstep parity and ~50× speedup.
- **Prop-firm risk simulation** — MAE-augmented Monte Carlo modelling Lucid Direct / Pro / Flex 50K specs end-to-end. Demonstrated realized-only sims understate intra-bar max-loss-limit breaches by an order of magnitude, prompting firm-wide redesign of position sizing.
- **Multi-asset strategy R&D** — systematic research across US equity-index futures (NQ / ES / YM, ~10y Databento tick data), FX (sub-second C engine, OpenMP sweeps), and Indian derivatives (NSE option-chain VRP) under pre-registered hypothesis discipline.
- **Personal book** — discretionary Nifty index options strategy exploiting implied-volatility expansion / contraction cycles. +20% calendar-year return on ₹30L (~$36K USD) capital, max drawdown ~10%, Calmar ~2.0.

### How I work

- Pre-registered hypothesis lists before observing data, Bonferroni-corrected family-wise significance, multi-instrument replication, and sealed out-of-sample hold-outs.
- IS / OOS discipline with explicit time-conditioned splits, never reusing the hold-out for tuning.
- Production code with C11 + OpenMP achieving 1.72M parameter variants in 63 s on a 10-core M4.

---

### Pinned projects

- **[eurusd-mean-reversion-ea](https://github.com/rishikabirverma/eurusd-mean-reversion-ea)** — the MetaTrader 5 Expert Advisor that led to my hire at Variance. EUR/USD M15 mean reversion combining Bollinger Bands + Williams %R + EMA trend filter with structure-based stops and 1 : 3.5 R:R.

### Contact

- **Email**: [rk250674@gmail.com](mailto:rk250674@gmail.com)
- **Phone**: +91 99148 44777
- **Location**: India (open to UK / Singapore / US relocation)
