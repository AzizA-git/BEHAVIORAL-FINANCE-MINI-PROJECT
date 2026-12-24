# BEHAVIORAL-FINANCE-MINI-PROJECT
Investor Attention and Post-Earnings Announcement Drift Does retail attention speed up or delay the market’s reaction to earnings news?
# Investor Attention and Post-Earnings Announcement Drift

### A behavioral finance mini project using Python

**Research question:** Does retail investor attention speed up or delay the
market’s reaction to earnings news?

This project combines an event study with regression analysis to explore
whether investor attention is associated with how quickly stock prices
respond to earnings surprises.

> **Main finding:** The results suggest a stronger immediate reaction to
> earnings surprises when attention is high. The estimated relationship
> with subsequent drift is negative but not statistically significant at
> the 10% level. The evidence is exploratory and does not establish causation.

## Project at a glance

| Item | Details |
|---|---|
| Earnings events | 228 |
| Companies | 12 US large-cap firms |
| Sample period | April 2020 to November 2024 |
| Data sources | Yahoo Finance, SEC EDGAR, Google Trends |
| Benchmark | SPY |
| Main methods | Event study and interaction regression |
| Programming language | Python |

## Background

**Post-earnings announcement drift (PEAD)** refers to the tendency for
stock prices to continue moving in the direction of an earnings surprise
after the initial announcement.

This project explores two competing ideas:

- **Speed-up:** Higher attention is associated with a stronger immediate
  response and less subsequent drift.
- **Delay:** Higher attention is associated with a weaker immediate
  response and more subsequent drift.

Google search interest and abnormal trading volume are used as proxies
for attention. Neither measure is a direct measure of retail investor
behavior.

## Data sources

1. **Yahoo Finance:** Daily stock prices, trading volume, earnings
   announcement timestamps, and earnings-per-share estimates and results.
2. **SEC EDGAR:** Item 2.02 earnings-related 8-K filings used to confirm
   announcements and provide fallback timestamps.
3. **Google Trends:** Weekly US search interest for company ticker symbols.

The sample run contains 228 usable events across 12 firms. All 228 events
in that run have an EDGAR match and Google Trends observation.

## Methodology

### Event study

The project estimates a market model for each earnings event using SPY
as the market benchmark:

```text
Stock return = alpha + beta × market return + abnormal return
```

Abnormal returns are summed to calculate cumulative abnormal returns
(CARs):

| Window | Purpose |
|---|---|
| Trading days −250 to −31 | Estimate the market model |
| Trading days 0 to 1 | Measure the immediate reaction |
| Trading days 2 to 60 | Measure subsequent drift |

Day 0 is determined using the announcement timestamp and the project’s
trading-day rules. An event requires at least 120 valid estimation days
and a complete event window from day −10 to day 60.

### Earnings surprise

The main surprise measure is:

```text
EPS surprise yield =
100 × (reported EPS − estimated EPS) / pre-announcement share price
```

Scaling by the share price avoids some of the instability that can occur
when an analyst’s EPS estimate is close to zero.

### Attention and regression

The primary attention measure compares Google Trends search interest in
the event week with the preceding eight weeks. An alternative measure
compares announcement-period trading volume with its pre-event baseline.

The regression tests whether the relationship between earnings surprise
and CAR varies with attention:

```text
CAR = constant
    + surprise
    + attention
    + surprise × attention
    + controls
    + quarter fixed effects
    + error
```

The main controlled models include pre-event liquidity, volatility and
momentum controls. Standard errors are HC3 heteroskedasticity-robust.

## Visualizations

### 1. Returns by earnings surprise

Average cumulative abnormal return paths for low-, middle- and
high-surprise events.

![Cumulative abnormal returns by earnings surprise](examples/sample_output/figures/car_by_surprise.png)

### 2. Returns by investor attention

Return paths for high- and low-attention events, separated by the sign
of the earnings surprise.

![Cumulative abnormal returns by attention](examples/sample_output/figures/car_by_attention.png)

### 3. Earnings surprise and subsequent drift

The relationship between earnings surprise and drift, split by attention
level. The fitted lines are descriptive rather than regression-adjusted.

![Drift versus earnings surprise by attention](examples/sample_output/figures/drift_vs_surprise_interaction.png)

## Key results

### Interaction regressions

| Outcome and attention measure | Surprise × attention coefficient | p-value |
|---|---:|---:|
| Drift CAR, Google Trends — primary model | −1.30 percentage points | 0.130 |
| Immediate CAR, Google Trends | +0.87 percentage points | 0.063 |
| Drift CAR, abnormal volume | −1.60 percentage points | 0.113 |
| Immediate CAR, abnormal volume | +1.46 percentage points | 0.016 |

The coefficients describe how the **surprise–return relationship changes
with attention**. For example, in the primary model, a one-standard-deviation
increase in attention is associated with a 1.30-percentage-point decrease
in the estimated drift response to a one-standard-deviation increase in
surprise.

The signs are consistent with a speed-up interpretation, but the
primary drift interaction is not statistically significant at the 10%
level. The sample is small and the analysis is observational.

### Descriptive event-study results

| Surprise group | Events | Immediate CAR [0,1] | Drift CAR [2,60] |
|---|---:|---:|---:|
| Low | 76 | −1.85% | +1.68% |
| Middle | 76 | +1.92% | −2.30% |
| High | 76 | +0.93% | −1.63% |
| High minus low | — | +2.78 pp | −3.31 pp |

The negative high-minus-low drift is a **reversal**, not the positive
high-minus-low drift associated with a classic PEAD pattern. The
difference is imprecisely estimated: *t* = −1.30.

## Reports

- [Read the visual research brief (PDF)](PEAD_Attention_Visual_Report.pdf)
- [Read the generated sample report](examples/sample_output/summary_report.md)

## Project structure

```text
.
├── README.md
├── PEAD_Attention_Visual_Report.pdf
├── requirements.txt
├── run.py
├── pead_attention/           # Python project code
├── tests/                    # Synthetic tests
├── data/                     # Data documentation and optional cache
└── examples/
    └── sample_output/
        ├── summary_report.md
        ├── events.csv
        ├── regression_table.csv
        └── figures/          # Charts displayed above
```

## Getting started

### Requirements

- Python 3.10 or newer
- Internet access for downloading source data

### Installation and run: Windows PowerShell

Open PowerShell in the project folder and run:

```powershell
# Create a virtual environment
python -m venv .venv

# Install the required packages
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# SEC EDGAR requires a descriptive User-Agent with contact information.
# Replace these details with your own.
$env:SEC_USER_AGENT = "Your Name your.email@example.com"

# Run the project
.\.venv\Scripts\python.exe run.py
```

By default, generated tables, charts, and reports are saved in `outputs/`.
Downloaded source data may be cached in `data/raw/`.

To see the available options:

```powershell
.\.venv\Scripts\python.exe run.py --help
```

To run the synthetic tests:

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

**Reproducibility note:** Yahoo Finance and Google Trends are live services.
Data availability, revisions, and rate limits can cause a new run to
differ from the shipped sample.

## Limitations

- The sample includes only 12 large-cap firms and is not representative
  of the broader stock market.
- Google Trends is a sampled, normalized search index; ticker searches
  can include activity unrelated to investing.
- Event-week attention is measured alongside the price reaction and is
  not an exogenous attention shock.
- The earnings surprise measure relies on Yahoo Finance data rather than
  an audited, point-in-time analyst database.
- Overlapping return windows and common announcement dates can create
  dependence that HC3 standard errors do not fully address.
- The results describe associations, not causal effects.

## Possible extensions

- Expand the sample to a larger universe of firms.
- Use point-in-time analyst forecasts or an alternative earnings-surprise
  measure.
- Examine daily or intraday attention and returns.
- Explore alternative inference methods and calendar-time portfolios.
- Test the main specification on an out-of-sample dataset.

## Selected references

- Bernard, V. L., & Thomas, J.
