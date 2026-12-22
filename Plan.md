# Research Execution Blueprint: Do Large Stock Market Moves Cluster in Time?

## 1. Project Overview

This MSc project has two related but distinct investigations:

1. **Time dependence:** Test whether consecutive SPY absolute daily returns are more positively correlated than expected if the observed returns were randomly ordered.
2. **Risk implications:** Compare simulated 63-session maximum drawdowns when historical returns are sampled independently versus in consecutive blocks.

The primary instrument is SPY and the primary sample is January 2010 through December 2019. AAPL, MSFT, and JPM are exploratory comparisons. Extending SPY through the last common date available in the dataset, up to 1 April 2020, is a sensitivity analysis.

Use [Readme.md](Readme.md) as the detailed specification for the dataset, equations, simulation settings, tables, and planned figures. This document turns that proposal into a logical sequence of milestones, learning requirements, validation gates, and final deliverables. It is a roadmap, not a report of results.

### Fixed design decisions

- Calculate percentage log returns from adjusted closing prices: $r_t=100\log(P_t/P_{t-1})$.
- Define absolute returns as $a_t=|r_t|$. Treat them as an observable proxy for volatility, not volatility itself.
- Use the Pearson correlation between adjacent absolute returns, $T=\mathrm{Corr}(a_t,a_{t-1})$, as the primary statistic.
- Use a one-sided Monte Carlo permutation test for unusually high positive correlation, with 9,999 shuffles, seed 42, and $\alpha=0.05$.
- Estimate uncertainty using 2,000 moving-block bootstrap samples at block lengths 10, 20, and 40.
- Validate the test using two controlled scenarios, 200 trials per scenario and 499 shuffles per trial.
- Compare 63-session drawdowns using independent resampling and circular block resampling, with 10,000 paths per model and block-length sensitivity at 5, 10, and 20 sessions.

### Project-wide rules

1. Check the course rubric, supervisor expectations, report format, citation style, and submission rules before finalizing scope.
2. Freeze the primary question, sample, statistic, test direction, alpha, and exclusion rules before examining the primary result.
3. Keep confirmatory, exploratory, and sensitivity analyses clearly separated.
4. Document every sample change, exclusion, random seed, and resampling convention.
5. Keep raw data unchanged. Record source, version or snapshot, retrieval date, and file hashes; do not commit data or credentials unless explicitly permitted.
6. Preserve the separation between inference and the risk simulation: the permutation test evaluates ordering under exchangeability; the path simulation compares outcomes under two resampling models.
7. Do not claim that magnitude clustering predicts return direction or establishes a causal mechanism.

## 2. Research Objectives and Hypotheses

### Objective A: Test adjacent magnitude dependence

Estimate the lag-one correlation of SPY absolute returns for 2010–2019.

- **Null:** Observed returns are exchangeable across valid dates, so orderings are equally plausible under the null model.
- **Alternative of interest:** Adjacent absolute returns have unusually strong positive correlation.
- **Decision rule:** One-sided permutation test at $\alpha=0.05$.
- **Descriptive comparison:** Report signed-return lag-one correlation. Treat it as descriptive, not an additional confirmatory test.

### Objective B: Quantify uncertainty

Estimate a 95% confidence interval for the absolute-return lag-one correlation using a moving-block bootstrap. Compare block lengths 10, 20, and 40 and discuss the approximate-stationarity assumption.

### Objective C: Validate the method

Check whether the procedure behaves plausibly for independent returns and for returns with persistent high- and low-volatility periods.

### Objective D: Explore drawdown consequences

Compare simulated maximum drawdowns under independent and block resampling. Interpret differences as conditional consequences of the chosen models, not forecasts or proof of historical causation.

## 3. Complete Phase-by-Phase Roadmap

For each milestone, complete the tasks in order and meet its completion criteria before treating the work as ready for the next dependent milestone.

### Phase 1 — Research Preparation

#### Milestone 1.1: Freeze the research design

**Objective:** Convert the proposal into a written analysis protocol before looking at primary results.

**Why it matters:** Prespecification makes the primary test interpretable and prevents outcome-driven selection of statistics, samples, or comparisons.

**Prerequisites:** Read the full proposal and understand its primary test, descriptive comparisons, sensitivity analysis, and drawdown experiment.

**Theory to study:** Research questions and estimands; confirmatory versus exploratory analysis; hypotheses; significance versus effect size.

**Practical tasks, in order:**
1. Rewrite each research question as a question answerable from the planned data.
2. Define the primary sample, return definition, statistic, test direction, alpha, and number of permutations.
3. List secondary analyses explicitly: signed returns, selected-stock comparisons, extended SPY period, bootstrap block-length sensitivity, and drawdown simulation.
4. Label each analysis as confirmatory, exploratory, or sensitivity analysis.
5. Record intended exclusions, gap-handling rules, random seeds, and planned tables and figures.
6. Check the course rubric, report requirements, citation style, and submission format.

**Tools and libraries:** Written protocol in Markdown or the project’s required documentation format; Git for versioning the protocol.

**Expected output:** A concise protocol fixing the main analytical decisions before outcomes are examined.

**Validation:** A reader can identify the primary test and reproduce its planned decisions without inferring them from results or code.

**Common mistakes:** Changing the primary period or test after seeing results; silently promoting exploratory findings to confirmatory ones; confusing a statistical test with a causal explanation.

**Completion criteria:** Questions, estimand, sample, hypotheses, test, decision rule, secondary analyses, and exclusion rules are written down and reviewed against the course requirements.

### Phase 2 — Dataset Acquisition and Auditing

#### Milestone 2.1: Establish provenance and audit the files

**Objective:** Determine whether the cited dataset contains usable observations for all planned instruments and periods.

**Why it matters:** Coverage, data errors, instrument selection, and missing trading sessions can alter the returns and valid lag pairs.

**Prerequisites:** Frozen instrument list and sample periods; basic understanding of adjusted prices and exchange trading dates.

**Theory to study:** Data provenance; adjusted versus unadjusted prices; trading sessions; missing-data handling; survivorship and sample-selection bias.

**Practical tasks, in order:**
1. Obtain the cited Jackson Crow dataset snapshot and record the source, version or snapshot date, retrieval date, and hashes of the relevant files.
2. Keep the downloaded snapshot immutable and separate from any prepared data.
3. Inspect the ticker metadata and locate SPY, AAPL, MSFT, and JPM in the expected folders.
4. Record actual first and last dates and row counts for each relevant file; do not assume coverage is identical.
5. Check date parsing, date ordering, duplicate dates, missing values, nonpositive prices, repeated prices, and suspicious jumps.
6. Compare observed dates with a US exchange trading calendar. Distinguish weekends and market holidays from missing sessions.
7. Compare `Adj Close` and `Close` around unusual changes. Investigate and retain verified extremes; record any data-quality exclusions with reasons.
8. Use `Adj Close` as the planned return input. Confirm that it is available and document how its corporate-action adjustments affect interpretation.
9. Include the last available 2009 close to compute the first 2010 return if available.
10. Define the usable sample for each ticker, including how returns that span missing sessions and lag pairs crossing gaps are excluded.
11. Create a coverage table with price rows, return counts, valid adjacent-pair counts, first and last usable dates, and exclusions.

**Tools and libraries:** Python, pandas, `pandas-market-calendars`, CSV inspection tools, and a file-hashing utility.

**Expected output:** Immutable raw snapshot; provenance record; coverage and exclusion table; written data-quality and gap rules.

**Validation:** Every selected file and instrument is verified; usable dates and counts are explainable; no unexplained duplicate, invalid price, or silently bridged gap remains.

**Common mistakes:** Treating weekends as missing sessions; filling missing prices; deleting verified crashes; assuming all ticker files share the same coverage; treating a current-ticker snapshot as free of survivorship bias.

**Completion criteria:** Exact observations, dates, and exclusions for the primary and secondary samples are known and documented.

### Phase 3 — Mathematical Foundations

#### Milestone 3.1: Derive and interpret the return and dependence measures

**Objective:** Understand the quantities that will be calculated before they are implemented.

**Why it matters:** Correct calculations can still be interpreted incorrectly. This project depends on distinguishing return direction, return magnitude, correlation, dependence, and volatility.

**Prerequisites:** Basic probability, expectation, variance, covariance, and logarithms.

**Theory to study:** Log returns; absolute returns; Pearson correlation; autocorrelation; IID assumptions; exchangeability; volatility clustering.

**Practical tasks, in order:**
1. Derive why $r_t=100\log(P_t/P_{t-1})$ is additive over time and explain its percentage scaling.
2. Explain why adjusted prices are used and identify assumptions inherited from the data provider.
3. Define $a_t=|r_t|$ and explain why it measures movement magnitude but is not latent volatility itself.
4. Starting from $r_t=\mu+\sigma Z_t$, with IID standard normal $Z_t$, show that distinct returns are independent.
5. Use independence to derive zero lag-one correlation for signed returns and absolute returns under this IID model.
6. Explain that zero correlation does not establish independence.
7. Distinguish the IID benchmark from the permutation test’s exchangeability null.
8. Explain why persistent volatility can produce dependence in absolute returns while signed-return correlation remains small.

**Tools and libraries:** Probability and statistics notes; a written derivation; standard financial time-series references.

**Expected output:** A correct derivation and a concise explanation of each measure, its assumptions, and its limitations.

**Validation:** You can explain the derivation without relying on code and can state why correlation alone is not a test of all forms of dependence.

**Common mistakes:** Calling absolute return “volatility”; claiming zero signed-return correlation proves independence; inferring direction predictability from magnitude dependence.

**Completion criteria:** The derivation and interpretation are clear enough to include in a methods section and defend orally.

### Phase 4 — Exploratory Data Analysis

#### Milestone 4.1: Describe prices, returns, and temporal patterns

**Objective:** Characterize the audited series and expose issues before inferential analysis.

**Why it matters:** Exploratory analysis checks data behavior and gives context, but must not be used to redefine the primary test after results are seen.

**Prerequisites:** Completed data audit; agreed return calculation, date convention, and gap-handling rules.

**Theory to study:** Return distributions; heavy tails; sample correlation; autocorrelation functions; descriptive versus inferential analysis.

**Practical tasks, in order:**
1. Plot adjusted-price histories for each selected instrument over its actual available dates.
2. Calculate daily log returns and assign each return to its ending date.
3. Verify sample rows manually and report count, mean, standard deviation, minimum, and maximum for each return series.
4. Plot return series and signed-return distributions; separately plot absolute returns.
5. Identify extreme observations and verify them against source prices and dates. Retain valid extremes.
6. Calculate signed and absolute-return autocorrelations for lags 1–20 as descriptive exploration.
7. Compare the descriptive patterns for SPY and the exploratory instruments, respecting each sample’s coverage.
8. Record observations and any data issue without changing the frozen primary hypothesis or statistic.

**Tools and libraries:** pandas, NumPy, Matplotlib, and optionally `statsmodels` for descriptive autocorrelation calculations.

**Expected output:** Exploratory figures and descriptive-statistics table with dates, units, and counts.

**Validation:** Hand-checked returns agree with calculations; dates follow the ending-date convention; plots show gaps and extremes accurately.

**Common mistakes:** Removing extremes to make the distribution look cleaner; reporting only interesting lags; using exploration to select a new primary sample; ignoring differences in ticker coverage.

**Completion criteria:** The series are visually and numerically characterized, and all data issues discovered in exploration are resolved or documented before inference.

### Phase 5 — Permutation Testing

#### Milestone 5.1: Specify and run the primary permutation test

**Objective:** Assess whether observed SPY magnitude association is unusually large under random ordering.

**Why it matters:** The permutation distribution provides a reference under exchangeability and does not require Gaussian returns, although its null assumption must be defended.

**Prerequisites:** Frozen protocol; audited returns; tested statistic and lag-pair construction; understanding of exchangeability.

**Theory to study:** Permutation tests; exchangeability; Monte Carlo p-values; one-sided tests; finite simulation resolution.

**Practical tasks, in order:**
1. Write $H_0$ as exchangeable ordering and $H_1$ as unusually high positive correlation of adjacent absolute returns.
2. Fix the valid-date mask and adjacent-pair rule based on the audited trading calendar.
3. Calculate $T_{obs}=\mathrm{Corr}(a_t,a_{t-1})$ for valid adjacent trading days.
4. Set the NumPy random seed to 42 and generate 9,999 random shuffles without replacement.
5. Shuffle observed returns across valid date slots while keeping the missing-date mask fixed.
6. Recompute the statistic using exactly the same adjacent-pair rule for every shuffle.
7. Count simulated statistics at least as large as $T_{obs}$ and calculate $p=(1+\#\{T_b\geq T_{obs}\})/(9999+1)$.
8. Plot the permutation distribution, mark the observed statistic, and identify the upper-tail region used for the p-value.
9. Report the effect size, p-value, valid-pair count, sample dates, and test settings together.
10. Calculate signed-return lag-one correlation as the planned descriptive comparison.

**Tools and libraries:** NumPy random generator, pandas, SciPy if useful for correlation primitives, Matplotlib.

**Expected output:** Observed statistic; reproducible permutation results; corrected p-value; labeled null-distribution plot; recorded valid-pair count.

**Validation:** A fixed seed reproduces the result; each shuffle preserves the observed return values; the statistic uses the same pair rules; the p-value is nonzero and has resolution $1/10{,}000$.

**Common mistakes:** Using a two-sided test for a one-sided alternative; changing pair construction between the observed and shuffled series; treating a p-value as the probability the null is true; interpreting rejection as proof of a specific volatility mechanism.

**Completion criteria:** The primary result can be regenerated from documented inputs and frozen settings, with exchangeability stated as the null assumption.

### Phase 6 — Bootstrap Confidence Intervals

#### Milestone 6.1: Quantify uncertainty while preserving local sequences

**Objective:** Estimate a 95% interval for lag-one absolute-return correlation using moving blocks.

**Why it matters:** IID resampling would destroy the local dependence being studied. Block resampling retains some sequential structure, but its assumptions and block-length sensitivity matter.

**Prerequisites:** Correctly aligned returns; documented uninterrupted runs; understanding that bootstrap uncertainty and permutation inference answer different questions.

**Theory to study:** Bootstrap; moving-block bootstrap; percentile intervals; approximate stationarity; block-length bias and variance.

**Practical tasks, in order:**
1. Define the statistic to recompute in each bootstrap sample and preserve the return/lag alignment.
2. Identify uninterrupted runs from the audited observations.
3. Decide and document how block joins are treated when calculating lag pairs. Do not silently include artificial transitions; confirm the convention with the supervisor if it materially changes the proposal’s method.
4. Generate 2,000 bootstrap samples at block lengths 10, 20, and 40, sampling consecutive blocks with replacement and trimming to the required length.
5. Calculate the statistic for each bootstrap replicate under the fixed join convention.
6. Take the 2.5th and 97.5th percentiles for each block length.
7. Compare interval endpoints and widths, and describe sensitivity to block length.
8. Explain approximate stationarity and distinguish these intervals from the permutation null distribution.

**Tools and libraries:** NumPy, pandas, SciPy or direct percentile calculations, Matplotlib if comparing intervals visually.

**Expected output:** Three 95% intervals, bootstrap settings, documented block-join convention, and sensitivity interpretation.

**Validation:** Blocks are consecutive in their source runs; replicate lengths are correct; fixed seeds reproduce results; invalid or degenerate correlations are handled explicitly.

**Common mistakes:** Using an IID bootstrap; treating the interval as the permutation result; failing to disclose artificial joins; claiming the data are stationary because a bootstrap was performed.

**Completion criteria:** The sampling procedure, join convention, assumptions, intervals, and block-length sensitivity are reproducible and reported.

### Phase 7 — Simulation Validation

#### Milestone 7.1: Validate the test using controlled scenarios

**Objective:** Check that the permutation procedure behaves plausibly on data with known generating mechanisms.

**Why it matters:** A sophisticated test can still be implemented incorrectly. Controlled simulations provide a diagnostic before interpreting financial observations.

**Prerequisites:** Tested return-statistic and permutation functions; understanding of false-positive rates and Monte Carlo variability.

**Theory to study:** Type I error; power; simulation design; binomial variation in rejection counts; random-number management.

**Practical tasks, in order:**
1. Match the simulated series length to the SPY primary sample.
2. Define the independent benchmark using independent standard normal returns.
3. Define persistent volatility using alternating 50-day blocks of standard deviations 1 and 3, multiplied by independent standard normal draws.
4. Run 200 trials per scenario and 499 shuffles per trial.
5. Use one seeded generator with fresh draws for each trial, and record the random-number procedure.
6. Record statistics and p-values, then report rejection counts and fractions at 0.05.
7. Check whether the independent scenario’s rejection fraction is broadly plausible around 5%; do not expect exactly 5% in only 200 trials.
8. Check whether the persistent-volatility scenario tends to show magnitude clustering without requiring large signed-return correlations.
9. Investigate unexpected behavior before running and interpreting the historical primary test.

**Tools and libraries:** NumPy, pandas, SciPy if used for statistical primitives, and Matplotlib for optional diagnostics.

**Expected output:** Validation table with trial counts, rejection counts/fractions, scenario definitions, and seed strategy.

**Validation:** The independent scenario does not show systematic excess rejection; the persistent-volatility scenario shows the intended qualitative behavior; results reproduce from the recorded random-number setup.

**Common mistakes:** Expecting an exact 5% observed rejection rate; tuning scenarios after seeing outcomes without documenting the change; treating the simulation as evidence about the historical cause.

**Completion criteria:** Both scenarios behave plausibly, discrepancies are investigated, and the test implementation is considered validated before primary inference.

### Phase 8 — Monte Carlo Financial Risk Experiment

#### Milestone 8.1: Compare drawdowns under independent and block resampling

**Objective:** Quantify how preserving short return sequences changes simulated 63-session maximum drawdown outcomes.

**Why it matters:** This gives an interpretable risk comparison while remaining conditional on observed historical returns and the specified resampling models.

**Prerequisites:** Audited 2010–2019 SPY returns; validated return and drawdown calculations; documented gap policy.

**Theory to study:** Empirical resampling; circular block bootstrap; maximum drawdown; Monte Carlo standard error; convergence; conditional simulation.

**Practical tasks, in order:**
1. Fix the return sample used by both models. If unresolved gaps remain, use the longest uninterrupted stretch for both and report its dates.
2. Specify Model A: sample 63 daily log returns individually with replacement.
3. Specify Model B: draw seven circular 10-session blocks with replacement, concatenate, and retain the first 63 returns.
4. Use separate reproducible streams, for example `SeedSequence(2026).spawn(2)`, and record them.
5. Generate 10,000 paths per model, starting each index at 100.
6. Convert percentage log returns to index levels using the cumulative log-return formula.
7. At each step compare the index with its running maximum, including the initial value; calculate the path’s maximum drawdown.
8. Verify the 100 → 120 → 108 example produces a 10% maximum drawdown.
9. Report the fraction of paths with maximum drawdown at least 10%, median maximum drawdown, and final-index P5, P50, and P95.
10. For each estimated probability, calculate $SE=\sqrt{p(1-p)/N}$. For independent model runs, calculate the difference SE as $\sqrt{SE_A^2+SE_B^2}$.
11. Compare results at 1,000, 5,000, and 10,000 paths; state whether these are independent runs or nested prefixes.
12. Repeat Model B with block lengths 5 and 20, drawing enough blocks to cover 63 sessions.
13. Calculate the same drawdown statistic for non-overlapping historical 63-session windows, beginning at the first return and discarding the incomplete final window.
14. Report historical event count and denominator, and label this comparison in-sample because these returns also supplied the simulation.
15. Explain that blocks preserve signs and other local return structure as well as magnitudes; do not attribute any outcome difference solely to volatility clustering.

**Tools and libraries:** NumPy, pandas, Matplotlib, and separate seeded random streams.

**Expected output:** Completed drawdown comparison table; drawdown-threshold plot; Monte Carlo precision and convergence comparison; block-length sensitivity; historical-window comparison.

**Validation:** Each path has 63 returns and begins at 100; drawdowns use running peaks including the initial level; event denominators are correct; results reproduce from documented seeds.

**Common mistakes:** Measuring only end-to-start loss; omitting the initial peak; using different source samples across models; describing simulations as forecasts; attributing a block effect solely to volatility clustering.

**Completion criteria:** Model definitions, sample, seeds, denominators, outcomes, uncertainty, sensitivity, and in-sample caveat are documented and reproducible.

### Phase 9 — Statistical Interpretation

#### Milestone 9.1: Translate results into justified claims

**Objective:** Interpret findings without claiming more than the design supports.

**Why it matters:** A master’s-level result requires reasoning from assumptions and uncertainty, including when evidence is weak or inconclusive.

**Prerequisites:** Final primary test, bootstrap intervals, validation, exploratory comparisons, and drawdown experiment.

**Theory to study:** Effect sizes; p-values; confidence intervals; multiple comparisons; exchangeability; nonstationarity; inference versus prediction.

**Practical tasks, in order:**
1. State the estimate, valid-pair count, p-value, and bootstrap interval together.
2. Explain the effect size in plain language and compare it with signed-return correlation.
3. If rejecting, state that the ordering is unusual under the exchangeability null; do not claim a cause without additional evidence.
4. If failing to reject, state that evidence was insufficient to reject exchangeability; do not conclude the series is independent.
5. Discuss heavy tails, changing market regimes, and possible nonstationarity.
6. Describe selected-instrument and dataset-snapshot limitations, including possible survivorship bias.
7. Label ticker comparisons and other non-primary analyses as exploratory; do not call them independent replications.
8. Interpret drawdown differences conditionally on the historical sample and explain that blocks preserve more than volatility magnitude dependence.

**Tools and libraries:** Results tables; analysis protocol; cited literature; a claim-to-evidence checklist.

**Expected output:** Results and discussion text in which each claim is linked to evidence and assumptions.

**Validation:** Every statement about significance, magnitude, cause, or prediction is supported by the method and data.

**Common mistakes:** Saying “volatility predicts returns” from magnitude autocorrelation; treating p-values as effect sizes; inferring causality from permutation results; generalizing four selected instruments to the entire market.

**Completion criteria:** Both significant and nonsignificant outcomes can be explained accurately, with explicit limitations on inference and generalization.

### Phase 10 — Visualization and Reporting

#### Milestone 10.1: Present the evidence and methods transparently

**Objective:** Produce figures, tables, and a report that answer both questions and make assumptions and uncertainty inspectable.

**Why it matters:** Transparent presentation lets readers evaluate sample sizes, evidence, uncertainty, and the analytical choices that produced the findings.

**Prerequisites:** Validated analysis outputs, final counts and sample dates, and course reporting requirements.

**Theory to study:** Scientific writing; statistical graphics; reproducible reporting; citation practice.

**Practical tasks, in order:**
1. Prepare the required figures:
	- Original and shuffled return series on identical axes.
	- Signed and absolute-return autocorrelations for lags 1–20, highlighting lag one.
	- Permutation distribution with observed statistic and upper-tail region.
	- Drawdown-threshold comparison for both models, with the historical value at 10%.
2. Prepare the required tables:
	- Data coverage and exclusions.
	- Simulation-validation rejection counts.
	- Main and comparison statistics, valid pairs, sensitivity change, and primary p-value.
	- Drawdown probabilities, standard errors, medians, final-index percentiles, and historical windows.
3. Add units, sample dates, sample sizes, denominators, and explanatory captions to all figures and tables.
4. Structure the report: research question; mathematical model; data and audit; methods; validation; results; limitations; conclusion; references.
5. Replace all `TBD` placeholders in [Readme.md](Readme.md) with measured results and ensure its conclusion agrees with the final analysis.
6. Write a conclusion that answers both research questions, reports effect size and uncertainty, and states the principal limitation.
7. Prepare a presentation that prioritizes the research question, method, main result, uncertainty, and limitations.

**Tools and libraries:** Matplotlib, Jupyter, Markdown or the course-required document and slide software, and a citation manager if useful.

**Expected output:** Report, figures, tables, presentation, and completed project summary.

**Validation:** Values in text, notebook, tables, and plots agree; all visuals have labels and counts; no placeholder or unsupported claim remains.

**Common mistakes:** Hiding a small effect behind a small p-value; omitting denominators; using unlabeled plots; introducing new analyses in the conclusion; citing sources without connecting them to claims.

**Completion criteria:** A reader can understand the question, reproduce the method, inspect evidence, and identify limitations without verbal explanation.

### Phase 11 — Reproducibility and Final Review

#### Milestone 11.1: Verify the project from a clean execution

**Objective:** Ensure another person can reproduce reported outputs from documented inputs.

**Why it matters:** Reproducibility is part of the scientific result, not a final cosmetic task.

**Prerequisites:** Completed analysis functions, notebook, outputs, data provenance, and report draft.

**Theory to study:** Random-number reproducibility; software environments; unit and integration testing; data lineage.

**Practical tasks, in order:**
1. Record Python and package versions in `requirements.txt` or the project’s chosen environment specification.
2. Confirm raw data remain unchanged and are excluded from Git where required.
3. Test core edge cases: constant prices; undefined correlation for constant magnitudes; value preservation after shuffling; fixed-seed reproducibility; nonzero corrected p-value; known drawdown example.
4. Restart the notebook kernel and run all cells in order.
5. Confirm all tables and figures regenerate and match the report.
6. Confirm no result depends on hidden notebook state, manual value edits, or undocumented external files.
7. Review source citations, data citation, limitations, and course formatting requirements.
8. Check repository contents for accidental raw data, credentials, temporary files, or unresolved placeholders.

**Tools and libraries:** Jupyter; Python environment management; pytest or equivalent; Git; project documentation.

**Expected output:** Reproducible analysis package, source, environment record, and final academic deliverables.

**Validation:** A clean environment and fresh-kernel run reproduce reported outputs using documented data and seeds.

**Common mistakes:** Relying on prior notebook execution state; failing to record package versions; committing restricted data; reporting values that were copied manually but not regenerated.

**Completion criteria:** The workflow runs end to end, reported values are traceable, and repository contents meet course requirements.

## 4. Mathematical and Statistical Learning Roadmap

Study each topic before implementing its corresponding method.

| Topic | Concept and project relevance | Required background | After studying, be able to explain | Suggested sources |
|---|---|---|---|---|
| Adjusted prices and data provenance | Corporate-action adjustment, provider data, and source limitations affect returns. | Basic financial markets and time-series data. | Why adjusted prices are used and what assumptions are inherited from the provider. | Dataset documentation; course material on market data. |
| Log returns | Additivity over time and relation to simple percentage returns. | Algebra and logarithms; calculus is helpful. | How the return formula is obtained and what percentage scaling means. | Ruey S. Tsay, *Analysis of Financial Time Series*. |
| Absolute returns and volatility | Absolute return is a movement-size proxy; volatility is an unobserved, potentially time-varying quantity. | Mean, variance, absolute value. | Why magnitudes can cluster while signed returns have weak autocorrelation. | Rama Cont (2001), “Empirical properties of asset returns,” DOI: 10.1080/713665670. |
| Covariance, correlation, autocorrelation | Sample correlation, lag alignment, and dependence. | Expectation, variance, covariance. | What lag-one correlation measures and why zero correlation does not establish independence. | Brockwell and Davis, *Introduction to Time Series and Forecasting*; Tsay. |
| IID and exchangeability | IID assumptions and why independence implies exchangeability; distinguish from zero correlation. | Probability distributions, joint distributions, independence. | Why IID implies zero cross-day correlation of returns and magnitudes, and what the permutation null requires. | Probability course notes or standard probability text. |
| Permutation tests and Monte Carlo p-values | Randomization reference distribution, one-sided tests, finite simulation resolution. | Correlation and hypothesis testing. | Why shuffling is valid under exchangeability, how the corrected p-value works, and what it does not mean. | Phipson and Smyth (2010), “Permutation P-values Should Never Be Zero,” DOI: 10.2202/1544-6115.1585; SciPy statistics documentation. |
| Moving-block bootstrap | Consecutive resampling retains local dependence; block length affects results. | Sampling distributions and percentiles. | Why IID bootstrap is unsuitable and why intervals may vary by block length. | Künsch (1989), “The Jackknife and the Bootstrap for General Stationary Observations,” DOI: 10.1214/aos/1176347265; Davison and Hinkley, *Bootstrap Methods and Their Application*. |
| Simulation validation | Known scenarios, rejection rates, and finite-trial variation. | Binomial distribution and hypothesis tests. | Why 200 trials need not produce exactly 5% rejections and how to diagnose implementation errors. | Efron and Tibshirani, *An Introduction to the Bootstrap*; NumPy random-generator documentation. |
| Historical resampling | Empirical distribution resampling versus block resampling; circular boundary convention. | Sampling with replacement; time series. | What each model retains or destroys and why simulated conclusions are conditional on observed history. | Künsch (1989); Tsay. |
| Drawdowns and Monte Carlo precision | Running peaks, maximum drawdown, Bernoulli event estimates, simulation error. | Cumulative returns; variance of a proportion. | Why end-to-start loss is not maximum drawdown and what the simulation SE measures. | Tsay; NumPy documentation. |
| Nonstationarity and financial inference | Regime changes, sample limitations, and generalization constraints. | Time-series basics and statistical inference. | Why rejection of exchangeability does not identify a cause or guarantee future behavior. | Cont (2001); course notes on time series. |

## 5. Recommended Software and Tools

- **Python:** analysis language; record its version.
- **NumPy:** random generators, permutations, and simulation.
- **pandas:** tabular data, dates, joins, and result tables.
- **SciPy:** statistical utilities where suitable; ensure the implemented statistic and pair rules match the study design.
- **Matplotlib:** figures.
- **statsmodels:** descriptive autocorrelation tools.
- **pandas-market-calendars:** exchange-session checks.
- **Jupyter:** narrative and reproducible analysis workflow.
- **pytest or equivalent:** focused tests for calculations and edge cases.
- **Git:** track source and documentation, not raw dataset files.

Record tested package versions. Keep reusable calculations in `src/`; use the notebook to explain and run the workflow rather than hiding undocumented logic in scattered cells.

## 6. Expected Deliverables

| Deliverable | Required contents |
|---|---|
| Research protocol | Questions, hypotheses, primary statistic, sample, test direction, alpha, simulation counts, seeds, exclusions, and confirmatory/exploratory distinction. |
| Data provenance record | Dataset source and snapshot/version, retrieval date, file hashes, instrument metadata, and software versions. |
| Audited data summary | Ticker coverage, dates, price rows, return counts, valid adjacent-pair counts, gaps, invalid values, and exclusions. |
| Mathematical derivation | Return definition, independence argument, implications for signed and absolute returns, and why zero correlation does not prove independence. |
| Data preparation and tests | Deterministic return calculation, date alignment, gap handling, edge cases, and documented conventions. |
| Exploratory analysis | Price and return plots, distribution summaries, verified extremes, autocorrelation summaries, and exploratory labels. |
| Primary permutation analysis | Observed SPY statistic, 9,999-shuffle settings, corrected p-value, seed, valid-pair count, null-distribution figure, and exchangeability caveat. |
| Bootstrap intervals | 2,000 replicates at block lengths 10, 20, and 40; percentile intervals; block/join conventions; stationarity discussion. |
| Simulation validation | Both scenarios, 200 trials each, 499 shuffles per trial, seeds, rejection counts, and Monte Carlo variability interpretation. |
| Monte Carlo risk experiment | Model definitions, 63-session paths, 10,000 paths per model, random streams, drawdown method, outcome table, SEs, convergence, and block-length sensitivity. |
| Historical drawdown comparison | Non-overlapping windows, event count, denominator, date convention, and in-sample caveat. |
| Figures and tables | Required visualizations and completed results tables with units, dates, counts, denominators, and captions. |
| Results interpretation | Effect sizes, p-values, intervals, simulation precision, sensitivity, limitations, and claims proportional to evidence. |
| Final conclusion | Direct answers to both questions, principal findings, uncertainty, and most important limitation. |
| Reproducibility documentation | Environment/package versions, seed strategy, clean-run instructions, data provenance, and notebook execution confirmation. |
| Final repository | Organized source, notebook, results, documentation, tests, and no raw data or credentials unless explicitly permitted. |

## 7. Dependencies, Critical Path, and Priorities

### Critical path

1. Check course requirements and freeze the research protocol.
2. Obtain and document the dataset.
3. Audit coverage, prices, dates, and gaps.
4. Finalize return, date-alignment, and adjacent-pair rules.
5. Study and document the mathematical model.
6. Implement and test calculations.
7. Validate the permutation procedure on controlled simulations.
8. Run the primary SPY test and bootstrap interval.
9. Complete secondary comparisons and drawdown simulations.
10. Interpret, report, and reproduce the project from a clean run.

### Work that can proceed in parallel

- Review theoretical literature while the dataset is being obtained.
- Review course formatting and citation requirements while setting up project documentation.
- Draft report headings and figure/table templates before results exist.
- Prepare the provenance-record format while checking dataset structure.

Parallel work must not become interpretation of primary outcomes before the data and analysis method pass validation.

### Work that must wait for validation

- Return analysis waits for the audited price series and defined gap rules.
- Permutation testing waits for tested statistic and pair construction.
- Historical inference waits for plausible simulation validation.
- Bootstrap interpretation waits for a documented resampling and block-join convention.
- Drawdown comparison waits for verified path and maximum-drawdown calculations.
- Final reporting waits for a clean run and reconciled tables and figures.

### Highest methodological risks

1. **Data gaps and pair alignment:** A missed session or accidental gap bridge changes which observations count as adjacent.
2. **Exchangeability:** Rejection may reflect nonstationarity or regime changes, not solely volatility clustering.
3. **Bootstrap boundary handling:** Artificial joins and block length can affect uncertainty estimates.
4. **Post hoc choices:** Selecting samples, statistics, or comparisons after seeing results weakens confirmatory claims.
5. **Overinterpretation:** Magnitude clustering does not show directional predictability or identify a cause.
6. **Resampling interpretation:** Blocks retain signs and other local return structure, not only magnitude dependence.
7. **Dataset selection:** A snapshot of active tickers may omit delisted securities and cannot represent every stock or the entire market.

## 8. Academic Risks and Recommendations

- State that the permutation test evaluates exchangeable ordering; do not describe it as a universal test of independence.
- Report effect size and uncertainty alongside the p-value. Statistical significance alone does not establish practical importance.
- Treat failure to reject as insufficient evidence against the null, not proof of independence.
- Keep the permutation test and drawdown experiment conceptually separate: one concerns ordering under a null model; the other compares outcomes under specified resampling models.
- Treat the early-2020 extension as an overlapping sensitivity analysis, not an independent replication.
- Label ticker and multi-lag comparisons exploratory; do not present only favorable comparisons.
- Discuss nonstationarity, block-length dependence, sample selection, possible survivorship bias, and limits to generalization.
- Do not claim causation, future forecasting ability, or directional predictability from these analyses.
- A careful null or inconclusive finding can be academically strong if the method, uncertainty, and limitations are explained.
- The course rubric and supervisor’s requirements take precedence over this proposed scope.

## 9. Final Project Completion Checklist

- [ ] Research questions, primary estimand, hypotheses, and decision rule were fixed before examining primary results.
- [ ] Dataset source, snapshot, retrieval date, hashes, ticker coverage, and exclusions are documented.
- [ ] Trading-session gaps and invalid prices are handled explicitly; no prices were invented to fill gaps.
- [ ] Return calculations, date alignment, lag pairs, and maximum drawdown passed known-case checks.
- [ ] Mathematical derivation and assumptions are explained in the report.
- [ ] Simulation validation was completed before interpreting the historical primary test.
- [ ] Primary permutation test uses the prescribed direction, seed, count, pair rule, and corrected p-value.
- [ ] Bootstrap intervals report all required block lengths and disclose resampling conventions.
- [ ] Drawdown outcomes include Monte Carlo precision, block-length sensitivity, and the in-sample historical comparison.
- [ ] Exploratory analyses are labeled; there are no unsupported claims of direction predictability or causality.
- [ ] Every figure and table has units, sample dates, counts, denominators, and captions.
- [ ] Notebook, tables, figures, and report contain matching results.
- [ ] A fresh-kernel run reproduces outputs from documented inputs.
- [ ] References, limitations, course requirements, and repository contents have been reviewed.
- [ ] No placeholders, undocumented exclusions, accidental raw-data inclusion, or unsupported claims remain.