# From Hypothesis Test to Equity Curve — Part III

Python code, local H1 data, saved results, and reproducibility commands for the corrected Part III draft. No network download is required after installing dependencies. TA-Lib is not used.

## Install and reproduce

Use Python 3.11 or later in a virtual environment. From this directory:

```console
python -m pip install .
python -m fx_article render --output article_output
python -m fx_article verify --output verified_output
```

`requirements-tested.txt` records the exact scientific-library versions used in preparation. To run the prefix-causality checks, use `python -m unittest discover -s tests -v`. The installable wheel contains the causal code and H1 snapshot; use the full source ZIP for the separate descriptive-analysis scripts and their original data.

`render` makes the two combined net-equity/drawdown plots, orange-header performance tables, CSVs and an HTML report using saved results. `verify` recalculates trades from H1 bars, checks all 28 data hashes and all 20 equity curves against the saved results, and regenerates the report. The initial Numba compilation takes time. Verification on the preparation machine reproduced all 20 curves exactly.

```console
python -m fx_article replay --output replayed_output
python -m fx_article search --output fresh_search
```

`replay` calculates the ten saved configurations without searching. `search` evaluates the final article's 13,056 configurations, keeps compact method-leader results, selects ten distinct methods, and recreates their curves. It is optional and slower; the saved rankings are included to avoid repeating the search. It does not claim independent validation.

## The actual trading rules

The final study is USDJPY H1, all trading hours, from 1 April 2020 through October 2026. Data for all 28 pairs is included because individual currency strength is calculated from their component pairs. This package does not claim the USDJPY search command searches all 28 instruments.

For each currency, calculate the N-bar proportional change of each relevant smoothed pair price, reverse its sign when the currency is the quote currency, and average the seven contributions. These are the original RSA filter implementations. Compute one-bar changes in USD and JPY strength. Normalize the slopes by their preceding expanding population standard deviations, convert them to angles, and require opposing slopes with sufficient separation. A long requires USD strength rising and JPY strength falling; a short reverses both conditions. The final selected study also requires price above its matching filter for a long and below for a short. The optional widening condition is preserved in each saved configuration.

Signals use completed bars. Entry is at the next consecutive eligible H1 opening price. Close a long when price is below its matching filter, and a short when above, executing at the next eligible opening. A fixed stop is placed 2 × ATR(20) from entry. ATR is Wilder-smoothed and uses the preceding completed bar. An intrabar stop fills at the stop; a gap beyond it fills at the available open. No exit-bar re-entry is allowed. Remaining positions are closed at the final eligible opening price.

Risk sizing uses 2% of current net equity, with entry and stop-exit costs included in the size calculation:

```
units = 0.02 * entry_equity / (stop_distance + 0.0001 * (entry_price + stop_price))
```

Costs are 1 basis point of traded notional on entry and 1 on exit. Stops can lose more than 2% on gaps. The original model uses fractional units, a JPY-denominated account, no leverage cap, and no lot-size rounding. Swap, additional spread/slippage and margin liquidation are not modeled. Daily equity is marked using native closing prices. The fixed-notional comparison replays the same entries/exits and stops with `units = 100 / entry_price`, rather than searching for different winners.

## Search and reporting conventions

- 34 RSA method labels; windows **6–100 in steps of 2**; angle thresholds 22.5°, 45°, 90°, 135°; widening on/off. This is the final saved article grid, not the earlier 4–100/step-4 experiment.
- At least 100 completed trades and a completed trade in each sample year. Full-period net Sharpe selects the leaders. SMMA/WILDER is counted once in the distinct-method ranking.
- Same method and window for strength construction and price exit. EVWMA and HP are excluded from this causal strategy search.
- Warmup uses 5,000 native pre-April bars per pair and the last 2,001 common preperiod timestamps for strength normalization. No warmup PnL is included.
- Sharpe: daily percentage equity returns, sample standard deviation, zero risk-free rate, √252 annualization. The displayed ordinary t-statistic is mean/standard error over 1,718 business-day observations; it is not adjusted for serial dependence or the search.
- Total return is final equity/initial equity − 1. DD is the fall from the running equity peak; MDD is its largest magnitude. PF and win percentage use completed net trade PnL.

## Data

```python
from fx_article import load_bars
bars = load_bars('EURUSD')             # UTC-indexed H1 OHLC and quality flags
bars_with_warmup = load_bars('EURUSD', warmup=True)
```

The causal snapshot is about 37.84 MiB across 28 Parquet files. It contains the available sample through **2 November 2026 23:00 UTC**, plus warmup. It does not contain all of November. The trading study ends before 1 November. Bar timestamps denote bar openings; OHLC is known only after the hour completes. `complete`, `exact_open`, `exact_last_minute` and `m1_count` preserve the archive's quality information. No forward filling is performed. See `src/fx_article/assets/data_manifest.json` for pair-level dates and SHA256 hashes.

## Retrospective diagnostics

```console
python reproduce_diagnostics.py --suite article
python reproduce_diagnostics.py --suite network
python reproduce_diagnostics.py --suite combined
python reproduce_diagnostics.py --suite article --reshuffle
```

These commands use the original descriptive-study scripts and a **separate original input snapshot**, preserved to avoid changing two-sided HP endpoints. They regenerate variance-ratio, DFA, decile, state, temporal-stability and network-comparison figures. `article` uses the saved 1,000 DFA shuffles; `--reshuffle` recomputes them separately with the original seed. `combined` recomputes 300 shared permutations and can take considerably longer. Existing CSVs, figures and random draws are included.

**The two-sided HP(12) classifications use future prices.** Their conditional returns and uncertainty intervals are retrospective associations, not achievable backtests. Keeping them separate from the causal strategy code is essential. The original descriptions, sampling cutoffs, weekly clustering and correction choices remain in the scripts and their methodology files. Some descriptive panels have different sample cutoffs from the trading curves.

## Coverage and provenance

See `COVERAGE.md` for figure coverage and limitations, and `provenance/article_reference.json` for the supplied draft's hash and embedded-image inventory. `provenance/original_code` preserves the original trading scripts for audit; those archival scripts contain historical local paths and are not the portable entry points.

The supplied source is research code, not an MT4 execution bridge. No claim is made that retrospective winners will keep their ranking. In the saved ten-method selection, profitable results share opposing currency-strength slopes, a matching price filter and controlled exits; they generally have low win rates and positive payoff asymmetry. This is descriptive evidence from selected winners, not proof of an enduring edge.

The original port's MT4 comparison covered length 12 after initialization; other lengths were compared against the Python reference, not independently against MT4. Its original validation notes are preserved in `provenance/RSA_original_README.md`.

## Redistribution

The underlying bars are Dukascopy-derived and the RSA filter code attributes the original indicator to Maarten Huybrecht / forexdetox.com. No new license is granted over third-party data or code. Confirm redistribution rights before publishing. The repository-sized files are individually small; keep generated ZIPs, build folders and caches out of regular Git history. Publish a distribution ZIP as a release asset if desired. Nothing has been uploaded by this preparation task.
