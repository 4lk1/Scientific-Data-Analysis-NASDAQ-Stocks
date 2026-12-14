# Do large stock market moves cluster in time?

**Scientific Data Analysis · Alki Leka · MSc Mathematical and Computer Engineering**  
Research proposal and implementation plan | Python | Historical daily returns

> If we keep every daily return but shuffle the dates, what evidence of market behaviour disappears?

A market can have many extreme days without those days occurring close together. This project tests whether the size of one day's price movement is associated with the size of the next day's movement. It also examines whether the same pattern appears in signed returns.

The central experiment is simple. Plot the original returns beside a random permutation of them. Both series have exactly the same histogram, mean, standard deviation and extreme values. Only their order changes. Repeating the shuffle thousands of times makes it possible to measure how unusual the observed clustering is under random ordering.

## Why this project fits the course

| Course block | Guiding question | Evidence to produce |
|---|---|---|
| Mathematical foundations | What does an independent, identically distributed (IID) return model imply? | Derive the lag-one correlation under independence and distinguish signed returns from magnitudes. |
| Statistics | How strong is the observed association, and could random ordering explain it? | Estimate an effect size, construct a permutation reference distribution and quantify uncertainty. |
| Data practice | Can the method recover a known pattern and then work on real observations? | Validate the Python code on simulations, audit the CSVs and reproduce the results from a clean run. |

The study has a useful outcome even if the data show little clustering. The goal is to establish which features of the observations the model can explain and where the evidence is inconclusive.

## 1. Define the study before looking at results

**Source** — Jackson Crow, [Stock Market Dataset](https://www.kaggle.com/datasets/jacksoncrow/stock-market-dataset). The author used a Nasdaq Trader ticker list and retrieved daily Yahoo Finance histories through yfinance. The published snapshot extends through **1 April 2020** at the latest. Record the actual first and last observation for each file.

| Role | Proposed sample | Purpose |
|---|---|---|
| Primary test | SPY, a broad equity ETF | Study market-level movements with one prespecified test. |
| Descriptive comparisons | AAPL, MSFT and JPM | Check whether individual stocks show similar patterns. |
| Main period | January 2010 through December 2019 | Use ten complete calendar years. |
| Sensitivity analysis | Extend the main period through the last common date up to 1 April 2020 | Measure how much the estimate changes when early 2020 is included. |

Confirm ticker availability and coverage before computing statistics. Document any necessary changes and the reasons. Treat the extended sample as an overlapping sensitivity check. Avoid claims about the entire market because these are selected examples and a snapshot of active tickers can omit previously delisted firms.

### Data preparation

1. Download and extract the original snapshot under `data/raw/`. Record its version, download date and file hashes. Keep raw files unchanged and out of Git.
2. Check `symbols_valid_meta.csv` for names and instrument types. Look for `etfs/SPY.csv` and the three ticker files in `stocks/`. Verify the extracted folder names.
3. Parse `Date`, sort oldest first and check for duplicate dates, missing values and nonpositive prices. Investigate conflicting rows. Record all exclusions.
4. Use `Adj Close` because the provider adjusts it for splits and dividends. Keep `Close` for checking unusual jumps. Retain verified extreme observations.
5. Check dates against a US exchange trading calendar. Skip returns spanning missing sessions and exclude lag pairs crossing gaps. Weekends and market holidays are normal closures. Never fill gaps with invented prices.
6. Include the last available trading close of 2009 to compute the first 2010 return if possible. Assign each return to its ending date. Report the valid return and adjacent-pair counts separately.

## 2. Build the mathematical model

For adjusted closing price $P_t$, define the daily log return in percentage units and its magnitude as

$$
r_t = 100 \log(P_t/P_{t-1}), \qquad a_t = |r_t|.
$$

A move of +3% and a move of −3% have equal magnitude. Absolute return is an observable proxy for volatility. Volatility itself is unobserved.

Start with $r_t = \mu + \sigma Z_t$, where the $Z_t$ are IID standard normal variables and $\sigma>0$ is constant. Independence carries over to functions of different days' returns. Consequently,

$$
E[a_t a_{t-1}] = E[a_t]E[a_{t-1}]
\quad\Rightarrow\quad
\mathrm{Corr}(a_t,a_{t-1})=0.
$$

The same argument gives zero lag-one correlation for signed returns. The reverse implication fails. Zero correlation alone cannot establish independence.

**Primary statistic** — Compute the Pearson correlation $T=\mathrm{Corr}_{\mathrm{sample}}(a_t,a_{t-1})$ over valid adjacent trading days for SPY. Report the signed-return correlation alongside it as a descriptive comparison.

## 3. Test the order of the returns

- **Null hypothesis** — The observed returns are exchangeable across valid dates. Under this model, all orderings are equally plausible.
- **Alternative of interest** — Adjacent absolute returns have unusually strong positive correlation.
- **Decision rule** — Use a one-sided test at $\alpha=0.05$ for SPY in the main period. Keep all other comparisons exploratory.

### Monte Carlo permutation test

1. Compute the observed statistic $T_{obs}$.
2. Set the NumPy random seed to 42. Shuffle the observed returns without replacement across valid dates, keeping the missing-date mask fixed.
3. Recompute the statistic using the same adjacent-pair rule. Repeat independently 9,999 times.
4. Count simulated statistics at least as large as the observed value and compute

$$
p = \frac{1 + \#\{b:T_b \ge T_{obs}\}}{9999+1}.
$$

5. Plot the simulated distribution and mark the observed statistic. Report the effect size even when the p-value is small.

The shuffle preserves heavy tails, so the test does not require Gaussian returns. Rejection challenges exchangeability. A gradual change in volatility can also produce clustering, so the test alone cannot identify its cause.

**Uncertainty extension** — Estimate a 95% confidence interval for $T$ using 2,000 moving-block bootstrap samples of consecutive returns. Start with 20-session blocks, repeat with 10 and 40, and report the 2.5th and 97.5th percentiles. Sample blocks with replacement from uninterrupted runs and trim to the original length. Discuss sensitivity to block length and the assumption of approximate stationarity. The permutation distribution describes the null model and serves a different purpose from this interval.

## 4. Validate the method in Python

Before interpreting the real data, run two controlled experiments of the same length as the SPY sample.

| Experiment | How to generate returns | Expected behaviour to check |
|---|---|---|
| Independent benchmark | Draw independent standard normal returns. | Across repeated trials, about 5% should reject at the 5% level. |
| Persistent volatility | Alternate 50-day blocks of standard deviations 1 and 3. Multiply each day's scale by an independent standard normal draw. | Absolute returns should tend to cluster even when signed correlations are small. |

Run 200 trials per scenario with 499 shuffles per trial for a quick validation. Use one seeded generator throughout, with fresh draws for each trial. Report rejection counts and fractions. Investigate unexpected results before running the main test. The second scenario demonstrates one possible mechanism, without claiming it generated the historical data.

## 5. Monte Carlo experiment — how does clustering affect cumulative losses?

**Guiding question** — When two models draw from the same historical daily returns, does preserving short runs of consecutive days change how often a simulated market falls 10% from a previous peak?

The permutation test asks whether the ordering is unusual. This second experiment explores what that ordering could mean over a 63-trading-day horizon. Use SPY only and fix the design before examining the results.

### Generate 10,000 paths per model

Use the audited 2010–2019 SPY returns. Start each path at an index value of 100. Use separate reproducible random streams for each model, for example with NumPy’s `SeedSequence(2026).spawn(2)`.

| Model | How to simulate a path | What it preserves |
|---|---|---|
| A · Independent resampling | Draw 63 daily log returns individually with replacement. | The empirical daily return distribution. |
| B · Block resampling | Draw seven 10-session blocks with replacement, concatenate them and keep the first 63 returns. | Short sequences of large or small movements, including their signs. |

For a complete series, choose block starts uniformly and wrap the end back to the beginning. This circular bootstrap gives each observation equal sampling weight. Disclose the artificial boundary. If there are unresolved gaps, use the longest uninterrupted stretch for both models and report its dates. Repeat Model B with 5- and 20-session blocks, drawing enough blocks to cover 63 days.

### Calculate and compare outcomes

Convert the simulated percentage log returns back to index levels. At each step, compare the current value with the highest value reached so far, including the starting value.

$$
S_0=100, \qquad S_t=100\exp\left(\frac{1}{100}\sum_{i=1}^{t}r_i\right)
$$

$$
D_{max}=\max_{1\le t\le 63}\left(1-\frac{S_t}{\max_{0\le j\le t}S_j}\right)
$$

A path moving from 100 to 120 to 108 has a 10% maximum drawdown even though it ends above 100. Use this example to test the implementation.

1. **Primary outcome** — Estimate the fraction of paths with maximum drawdown of at least 10%. Report Model B minus Model A in percentage points.
2. **Secondary outcomes** — Report median maximum drawdown and the 5th, 50th and 95th percentiles of the final index value.
3. **Simulation precision** — For each estimated probability $p$ from $N$ paths, calculate $SE=\sqrt{p(1-p)/N}$. For independent runs, the standard error of the difference is $\sqrt{SE_A^2+SE_B^2}$. Compare results after 1,000, 5,000 and 10,000 paths. These errors measure simulation noise conditional on the historical sample.
4. **Historical comparison** — Calculate the same drawdown statistic for non-overlapping 63-session windows starting at the first return in the simulation sample. Discard the incomplete final window. Report the event count and denominator. These observations also supplied the simulation inputs, so this is an in-sample check.

| Source | Paths or windows | Drawdowns ≥ 10% | Median drawdown | Final index P5 / P50 / P95 |
|---|---:|---:|---:|---:|
| Historical SPY | TBD | TBD | TBD | TBD |
| Independent | 10,000 | TBD | TBD | TBD |
| 10-session blocks | 10,000 | TBD | TBD | TBD |

Interpret the difference in either direction. Blocks retain several forms of dependence, so the gap cannot be attributed solely to volatility clustering. Neither model includes daily returns beyond those observed in the sample.

## 6. Project checklist

- [ ] **Audit the data.** Save a coverage table and freeze the research questions, sample and thresholds.
- [ ] **Derive the model.** Explain independence and test the return, lag and drawdown calculations.
- [ ] **Validate the test.** Compare rejection rates in the two controlled simulations.
- [ ] **Analyse the observations.** Run the SPY permutation test, stock comparisons and early-2020 sensitivity check.
- [ ] **Simulate market paths.** Complete the outcome table, check convergence and vary the block length.
- [ ] **Communicate the findings.** Rerun the notebook, export the figures and write a conclusion answering both questions.

## 7. Present the evidence

1. **Original versus shuffled returns** — Use identical axes and the same observations. Start the presentation by asking which series is historical and why.
2. **Signed versus absolute returns** — Plot autocorrelations for lags 1–20 side by side. Highlight the prespecified first lag. Treat the remaining lags as exploratory.
3. **Permutation distribution** — Mark the observed SPY statistic and shade the upper tail used to compute the p-value.
4. **Drawdown comparison** — Plot the fraction of paths exceeding each drawdown threshold for both models. Mark 10% and add the historical fraction at that threshold.

| Sample | Valid pairs | Signed lag 1 | Absolute lag 1 | Change from main SPY | Primary p-value |
|---|---:|---:|---:|---:|---:|
| SPY, 2010–2019 | TBD | TBD | TBD | — | TBD |
| SPY, extended | TBD | TBD | TBD | TBD | — |
| AAPL, 2010–2019 | TBD | TBD | TBD | — | — |
| MSFT, 2010–2019 | TBD | TBD | TBD | — | — |
| JPM, 2010–2019 | TBD | TBD | TBD | — | — |

### Conclusion template

> From 2010 to 2019, the lag-one correlation of absolute SPY returns was **[estimate]**, compared with **[estimate]** for signed returns. Under random ordering, **[count]** of 9,999 permutations produced a statistic at least as large, giving **[p-value]**. At the 5% level, we **[reject / fail to reject]** exchangeability. Including early 2020 changed the estimate by **[difference]**. The principal limitation is **[limitation and its consequence]**.

> Over 63 sessions, **[A]%** of independent paths and **[B]%** of block paths experienced a drawdown of at least 10%. The difference was **[B − A] percentage points**, with a Monte Carlo standard error of **[SE in percentage points]**. Changing the block length **[describe sensitivity]**. The historical frequency was **[events/windows]**.

Explain the size of the association in plain language. A small p-value can accompany a weak effect. Failure to reject leaves independence unresolved. Clustering in magnitudes alone does not establish that tomorrow's price direction is predictable.

## Reproducibility checklist

- [ ] Use Python with NumPy, pandas, SciPy, Matplotlib, statsmodels, pandas-market-calendars and Jupyter. Save tested versions in `requirements.txt`.
- [ ] Keep preparation and statistical functions in `src/`. Use `notebooks/analysis.ipynb` to explain the decisions and call those functions.
- [ ] Verify that a constant price gives zero returns, constant magnitudes flag undefined correlation, and shuffling preserves sorted values.
- [ ] Save figures and tables under `results/`. Include sample dates, units and observation counts in captions.
- [ ] Restart the kernel and run all cells in order. Confirm that the reported numbers match the generated files.
- [ ] Replace every placeholder with measured results and cite the data version, methods and relevant course notes.

## Reading guide

- [Kaggle dataset](https://www.kaggle.com/datasets/jacksoncrow/stock-market-dataset) and [collection script](https://www.kaggle.com/jacksoncrow/download-nasdaq-historical-data) — document the source and sampling limitations.
- [Cont (2001), Empirical properties of asset returns](https://doi.org/10.1080/713665670) — study the distinction between heavy tails and volatility clustering.
- [Phipson and Smyth (2010), Permutation P-values Should Never Be Zero](https://doi.org/10.2202/1544-6115.1585) — explain the correction used for randomly sampled permutations.
- [Künsch (1989), The Jackknife and the Bootstrap for General Stationary Observations](https://doi.org/10.1214/aos/1176347265) — understand why resampling consecutive observations can matter.
