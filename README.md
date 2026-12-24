# BEHAVIORAL-FINANCE-MINI-PROJECT
Investor Attention and Post-Earnings Announcement Drift Does retail attention speed up or delay the market’s reaction to earnings news?
# Investor Attention and Post-Earnings Announcement Drift

A reproducible Python mini-project that tests whether retail investor attention speeds up or delays how stock prices react to earnings surprises.

The project combines Yahoo Finance prices and earnings surprises, SEC EDGAR Item 2.02 8-K confirmation, and Google Trends search interest in a market-model event study followed by a cross-sectional interaction regression.

## Research question
## Project at a glance

- **Sample:** 228 earnings events across 12 US large-cap companies
- **Period:** April 2020 to November 2024
- **Data sources:** Yahoo Finance, SEC EDGAR, and Google Trends
- **Methods:** Python event study and regression analysis

The results suggest a stronger immediate reaction for high-attention
earnings surprises. The estimated interaction with subsequent drift is
negative, but not statistically significant at the 10% level. The
findings are exploratory and do not establish causation.

## Visualizations

### Returns by earnings surprise

![Cumulative abnormal returns by earnings surprise](examples/sample_output/figures/car_by_surprise.png)

### Returns by investor attention

![Cumulative abnormal returns by investor attention](examples/sample_output/figures/car_by_attention.png)

### Earnings surprise and subsequent drift

![Drift versus earnings surprise by attention level](examples/sample_output/figures/drift_vs_surprise_interaction.png)

[View the full sample report](examples/sample_output/summary_report.md)
**Does retail investor attention accelerate or delay the incorporation of earnings news into stock prices?**

The project distinguishes two outcomes:

- **Speed-up:** high-attention announcements react more on days 0-1 and have little subsequent drift.
- **Delay:** high-attention announcements react less on days 0-1 and drift more over the following 60 trading days.

## Default sample

| Item | Value |
|---|---|
| Universe | 12 US large caps: AAPL, MSFT, AMZN, GOOGL, META, NVDA, TSLA, JPM, XOM, JNJ, WMT, KO |
| Earnings events | 2020-04-01 to 2024-12-31 |
| Benchmark | SPY |
| Event window | CAR[0,1] immediate; CAR[2,60] drift |
| Final sample in the shipped run | 228 events across 12 firms (2020-04-14 to 2024-11-21) |
| SEC EDGAR match | 228 / 228 events (100%) |
| Google Trends coverage | 228 / 228 events (100%) |

Prices run from 430 calendar days before the first event through 110 days after the last event so every event has an estimation window and a complete 60-day drift window.

## Data sources

### Yahoo Finance (`yfinance`)

- Adjusted daily closes and volumes for each stock and SPY.
- Earnings announcement timestamps, EPS estimates, reported EPS and Yahoo's earnings surprise.
- The announcement timestamp drives event timing. If the timestamp has no intraday clock time, the EDGAR acceptance time is used as a fallback.

### SEC EDGAR

- Current ticker-to-CIK map from `company_tickers.json`.
- 8-K filings whose items include `2.02` (results of operations), including older archive files when the requested date range predates the recent-filings block.
- EDGAR confirms the filing date and supplies a filing acceptance timestamp. Earnings-calendar timestamps remain primary because an 8-K acceptance time can occur after the press release.

### Google Trends (`pytrends`)

- Weekly US search interest for the ticker string, e.g. `AAPL`, over the five-year window from 2020-01-01 through 2024-12-31.
- The ticker query is deliberate: it targets investor search rather than general product interest. It can still pick up non-equity uses of a short ticker such as `KO`; see the caveats.
- Weekly observations are aligned to the Sunday-start week containing day 0, the first trading day able to react to the announcement.

## Methodology

### 1. Map an announcement to day 0

Let the announcement timestamp be converted to US Eastern time.

- Before 09:30 ET: day 0 is the same calendar day if it is a trading day.
- At or after 09:30 ET, including after the close: day 0 is the next trading day.
- A timestamp with no time of day is treated as after the close unless EDGAR supplies an acceptance time.

This avoids using a price reaction before the news is public and handles after-close releases such as a 16:00 ET earnings call.

### 2. Market-model event study

For each stock i, estimate a market model over trading days `[-250, -31]` relative to day 0:

```
R[i,t] = alpha[i] + beta[i] * R[m,t] + epsilon[i,t]
```

Abnormal returns are `AR[i,t] = R[i,t] - alpha[i] - beta[i] * R[m,t]`.

- Immediate reaction: `CAR[0,1] = sum(AR[t], t=0..1)`
- Post-announcement drift: `CAR[2,60] = sum(AR[t], t=2..60)`
- The daily CAR path in `car_paths.csv` is anchored at day -1, so the path equals zero immediately before the announcement.
- An event is kept only if it has at least 120 estimation-window observations and a complete [-10, +60] return window.

### 3. Earnings surprise

The primary surprise measure is an **EPS surprise yield**:

```
SurpriseYield = 100 * (Reported EPS - Estimated EPS) / Pre-announcement close
```

Scaling the dollar EPS surprise by the pre-event share price avoids unstable percentage surprises when the analyst estimate is near zero. For example, a one-cent estimate can turn a small dollar beat into a several-hundred-percent percentage surprise. The yield is winsorised at the 1st/99th percentiles and standardised to mean zero and unit standard deviation. Yahoo's raw percentage surprise remains in `events.csv` as `surprise_pct` for audit.

### 4. Attention measures

**Primary: abnormal Google search interest.** For event week w:

```
AbnormalSVI[i,w] = ln(1 + SVI[i,w]) - mean(ln(1 + SVI[i,w-k]), k=1..8)
```

- Requires at least five of the previous eight weekly observations.
- `attention_svi_pre` shifts both the event week and the baseline one week earlier and is included in `events.csv` as a predetermined-attention robustness check.

**Alternative: abnormal trading volume.**

```
AbnormalVolume = ln(mean(volume[t=0..1])) - ln(mean(volume[t=-70..-11]))
```

Both measures are winsorised at the 1st/99th percentiles and standardised before entering the regression.

### 5. Cross-sectional regression

The primary specification is:

```
DriftCar[2,60] = a
                 + b1 * Surprise
                 + b2 * Attention
                 + b3 * (Surprise x Attention)
                 + controls
                 + quarter fixed effects
                 + error
```

Controls are the log mean dollar volume over the pre-event baseline, annualised return volatility from the estimation window, and 12-1 momentum. All controls are standardised. Quarter fixed effects absorb market-wide time variation in drift.

The coefficient of interest is **b3**:

- `b3 < 0` means higher attention reduces post-announcement drift after a surprise. This is consistent with attention **speeding up** price discovery.
- `b3 > 0` means higher attention increases drift. This is consistent with attention **delaying** incorporation.
- A stricter speed-up pattern also expects a positive interaction on immediate returns: high attention produces a sharper initial reaction, then less drift.

Standard errors are HC3 heteroskedasticity-robust. Coefficients are stored as decimal CAR in `regression_table.csv`; the Markdown report multiplies them by 100 to show percentage points of CAR.

### Models reported

| Model | Dependent variable | Attention proxy | Controls | Quarter FE |
|---|---|---|---|---|
| M1 | Drift CAR[2,60] | Google SVI | No | No |
| M2 | Drift CAR[2,60] | Google SVI | Yes | Yes |
| M3 | Immediate CAR[0,1] | Google SVI | Yes | Yes |
| M4 | Drift CAR[2,60] | Abnormal volume | Yes | Yes |
| M5 | Immediate CAR[0,1] | Abnormal volume | Yes | Yes |

M2 is the primary test. M1 shows the interaction without controls and quarter fixed effects. M4-M5 use the daily volume proxy, which is available even if Google Trends is throttled.

## Shipped sample run

The `examples/sample_output/` folder contains a complete run on the default sample. Read `examples/sample_output/summary_report.md` for the generated report.

### What the sample shows

| Result | Estimate | Interpretation |
|---|---:|---|
| M2: Surprise x Attention on drift CAR[2,60] | -1.30 pp (SE 0.86), t = -1.51, p = 0.130 | Negative, not significant at 10% |
| M3: Surprise x Attention on immediate CAR[0,1] | +0.87 pp (SE 0.47), t = 1.86, p = 0.063 | Positive, significant at 10% |
| M4: Surprise x Attention on drift, volume proxy | -1.60 pp (SE 1.01), t = -1.58, p = 0.113 | Same negative sign, not significant |
| M5: Surprise x Attention on immediate, volume proxy | +1.46 pp (SE 0.61), t = 2.40, p = 0.016 | Positive, significant at 5% |
| M1: drift interaction without controls or FE | -1.36 pp (SE 0.79), p = 0.084 | Negative, significant at 10% only in the lean specification |
| High-minus-low surprise tercile: immediate CAR | +2.78 pp (t = 2.65) | A visible announcement-day spread |
| High-minus-low surprise tercile: drift CAR | -3.31 pp (t = -1.30) | Direction is PEAD-like, but imprecise |

The point estimates line up with a speed-up story: high-attention surprises react more immediately and drift less afterwards. The evidence is suggestive rather than conclusive because the drift interaction is not significant once controls and quarter fixed effects are included, and the sample is only 12 large-cap firms. The base specification is significant at 10% (p = 0.084), so the result is sensitive to specification. This is exactly the kind of pattern a larger study should test out of sample.

The descriptive tercile spread is also cautious evidence: high-surprise firms outperform low-surprise firms by 2.78 percentage points on announcement days, then give back 3.31 percentage points over the next 60 days, but the drift difference has t = -1.30.

### Shipped figures

- `examples/sample_output/figures/car_by_surprise.png`: average CAR paths by surprise tercile.
- `examples/sample_output/figures/car_by_attention.png`: high- versus low-attention paths within positive and negative surprises.
- `examples/sample_output/figures/drift_vs_surprise_interaction.png`: drift versus surprise, split at median attention.

## Project structure

```text
pead_attention_project/
├── README.md
├── requirements.txt
├── pytest.ini
├── run.py
├── pead_attention/
│   ├── __init__.py
│   ├── cli.py
│   ├── config.py
│   ├── data.py
│   ├── event_study.py
│   ├── events.py
│   ├── pipeline.py
│   ├── plots.py
│   ├── regression.py
│   ├── report.py
│   └── utils.py
├── tests/
│   └── test_core.py
├── data/
│   └── README.md
└── examples/
    └── sample_output/
        ├── summary_report.md
        ├── summary.json
        ├── events.csv
        ├── car_paths.csv
        ├── regression_table.csv
        ├── regression_models.csv
        ├── event_study_by_surprise.csv
        ├── event_study_by_attention.csv
        ├── data_quality.csv
        ├── skipped_events.csv
        └── figures/
            ├── car_by_surprise.png
            ├── car_by_attention.png
            └── drift_vs_surprise_interaction.png
```

## Quick start

Requires Python 3.10 or newer. Tested on Python 3.12 with pandas 3.0.3, numpy 2.4.4, yfinance 1.9.0, pytrends 4.9.2, statsmodels 0.14.6, matplotlib 3.11.0, scipy 1.17.1.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# SEC requires a descriptive User-Agent with contact information.
export SEC_USER_AGENT="Your Name your.email@example.com"

python run.py
```

The default run reads and writes:

- source cache: `data/raw/`
- tables, figures and report: `outputs/`

Use the shipped sample as a reference:

```bash
python run.py --output-dir examples/sample_output
```

The sample run uses cached source data from `data/raw/` when available and downloads anything missing. The shipped zip excludes the raw cache to keep the project small.

### Common options

```bash
python run.py --help

python run.py \
  --tickers AAPL,MSFT,NVDA,GOOGL \
  --start 2021-01-01 \
  --end 2023-12-31 \
  --trends-start 2020-10-01 \
  --output-dir outputs/custom_run

# Use company-name queries instead of ticker strings
python run.py --query-overrides "GOOGL=Google,META=Meta"

# Skip Google Trends and use abnormal trading volume only
python run.py --skip-trends

# Ignore cached downloads and refetch source data
python run.py --refresh

# Show the full traceback if something fails
python run.py --verbose
```

`--start` is the first earnings announcement date included. `--end` is the last announcement date included. `--trends-start` must be on or before `--start` to provide the eight-week pre-period baseline, and the span through `--end` must fit in Google Trends' five-year request limit. Price data automatically start before the first event and extend 110 calendar days after `--end` for the drift window.

## Output files

| File | Contents |
|---|---|
| `events.csv` | One row per usable event: timestamp, event date, surprise, attention, controls, market-model coefficients and CARs |
| `car_paths.csv` | Long event-time panel: abnormal return and anchored CAR path from day -10 to +60 |
| `regression_table.csv` | All regression coefficients, HC3 standard errors, t-statistics, p-values and model metadata |
| `regression_models.csv` | One row per model: N, R-squared, adjusted R-squared, quarter-FE indicator |
| `event_study_by_surprise.csv` | Mean immediate and drift CAR by surprise tercile, plus High minus Low |
| `event_study_by_attention.csv` | Mean CARs by surprise sign and median attention split |
| `data_quality.csv` | Per-ticker counts for earnings events, EDGAR 8-K matches, prices, Trends weeks and final events |
| `summary_report.md` | Generated narrative report with tables and figure links |
| `summary.json` | Machine-readable sample summary, regression coefficients and output paths |
| `figures/*.png` | Three diagnostic charts |
| `skipped_events.csv` | Events dropped from the event study and the reason |

The `.csv` files are the analysis-ready deliverables. `summary.json` is convenient for downstream scripts or a dashboard.

## Tests

```bash
pytest -q
```

The tests use synthetic data only and cover:

- pre-open, after-close and weekend event-day mapping;
- weekly attention alignment and baseline arithmetic;
- recovery of known abnormal returns and market beta from the event study;
- EDGAR fallback timestamp behavior;
- recovery of a known negative interaction (speed-up pattern) from the cross-sectional regression.

## What is deliberately simple

This is a mini-project, not a publication-ready asset-pricing study. The main simplifications are:

1. **Universe.** Twelve large caps selected for data availability. This is not a representative CRSP sample, and retail attention is probably more important in small and attention-grabbing stocks.
2. **Surprise measure.** The EPS surprise yield uses Yahoo Finance estimates and reported EPS. A full study would use an audited / point-in-time I/B/E/S surprise or a Standardized Unexpected Earnings measure built from seasonal random walks.
3. **Attention measure.** Google Trends is a sampled, normalised index, not search counts. Weekly frequency is coarse for a two-day event window. Ticker queries mix investor attention with other uses of the same string.
4. **Timing.** Event-week SVI is concurrent with the price reaction, so attention is a conditioning variable, not an exogenous shock. `attention_svi_pre` is included in `events.csv` for a predetermined-attention sensitivity test, but it is not the primary specification.
5. **Inference.** HC3 standard errors with quarter fixed effects do not fully handle overlapping 60-day windows and common announcement dates. A full study would cluster by calendar date, use Fama-MacBeth regressions, or build calendar-time portfolios.
6. **Endogeneity.** Attention and earnings surprise are jointly determined. The estimates are descriptive associations and should not be read as causal effects.

## Reproducibility and data caveats

- **Source data can change.** Yahoo Finance and Google Trends are live services; the shipped sample run and cache are a snapshot. Rerunning after a service changes its history or rate limits can produce different numbers.
- **SEC User-Agent.** EDGAR requires a descriptive User-Agent with contact information. Set `SEC_USER_AGENT` to your own name and email before running. The built-in placeholder is only a default for the demo.
- **XOM CIK override.** At the time of the sample run, SEC's current ticker file mapped `XOM` to a 2026 holding company whose submissions do not cover 2020-2024. The config maps XOM to the operating company CIK `0000034088` so the historical 8-K filings are found. This is documented in `config.py` and the report.
- **Google Trends throttling.** Requests are spaced and retried. If Trends still fails for a ticker, the run continues; SVI will be missing for those events, M2/M3 will use a smaller sample, and the volume models M4/M5 remain available. Rerun later to fill the cache.
- **EDGAR volume.** A clean run can download several SEC submission archive files for frequent filers such as JPM. This is slower but gives the full historical 8-K record.
- **Earnings timestamps.** Yahoo timestamps are typically reliable to the stated hour, but after-close and pre-open conventions vary by company. The event-day rule is explicit and designed to be conservative.
- **Multiple-testing and specification search.** The main specification is fixed in advance in `regression.py`. M1 and the volume models are reported for transparency; do not select the significant model after looking at the output and call it confirmatory.

## Good extensions

- Expand to the S&P 500 or the whole CRSP universe, with size, book-to-market, analyst coverage and institutional ownership controls.
- Use I/B/E/S or Compustat SUE, and compare the surprise-yield results with a seasonal-random-walk SUE.
- Use higher-frequency search data or alternative attention proxies: Google Trends daily 90-day windows, Wikipedia page views, StockTwits/Reddit activity, retail order flow, or options volume.
- Use exact intraday announcement times and intraday returns.
- Test whether attention changes the shape of the full response path, not just the two-window summary.
- Add calendar-time portfolios and Fama-MacBeth regressions.
- Run subsample tests by retail-attention intensity, market cap and volatility.
- Add pre-trend checks using attention and CARs in the weeks before the announcement.
- Replace Google Trends ticker strings with hand-checked company names for short or ambiguous tickers.

## Suggested citation

If you use this project in coursework, a report or a repository, cite the underlying literature rather than the code alone:

- Bernard, V. L., and J. K. Thomas (1989). Post-earnings-announcement drift: Delayed price response or risk premium? *Journal of Accounting Research*.
- Da, Z., J. Engelberg, and P. Gao (2011). In search of attention. *Journal of Finance*.
- Barber, B. M., and T. Odean (2008). All that glitters: The effect of attention and news on the buying behavior of individual and institutional investors. *Review of Financial Studies*.
- Hirshleifer, D., S. S. Lim, and S. H. Teoh (2009). Driven to distraction: Extraneous events and underreaction to earnings news. *Journal of Finance*.

These references are directional; the implementation here is a teaching prototype, not a replication of any single paper.
