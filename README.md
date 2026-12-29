# Machine Learning for Multifactor Equity Portfolio Construction: Evaluating Corporate Insider Trading Signals

**University of Michigan · Master of Applied Data Science · SIADS 699 Capstone · Fall 2026**

Kirtland Corregan, Krystian Barlozewski, and Nikhil Jain

**About this repository**

This repository presents a condensed public version of our University of Michigan Master of Applied Data Science (MADS) Capstone project. It includes the complete final research report and six of the original 16 notebooks. The selected notebooks illustrate the research methodology, data engineering, feature development, machine learning, and portfolio backtesting. The full implementation remains in a private repository. Additional project details are available upon request, subject to data licensing restrictions.

[**Read the full research report (PDF)**](Capstone_Report.pdf) · [Selected notebooks](#selected-notebooks) · [Team contributions](#team-contributions)

## Research Objective

Evaluate whether corporate insider trading signals derived from SEC Form 4 filings improve portfolio alpha when integrated into multifactor equity models based on financial features.

We tested whether financial models could learn from two types of information in SEC Form 4 filings — **who was buying or selling** and **how well that insider’s earlier trades had performed**. We also tested explicit trading rules to see how the same signals performed when used directly to select stocks.

## Key findings

Adding insider signals to the financial models **did not produce a statistically significant improvement in annualized net CAPM alpha**. Two findings help explain why the way a portfolio uses these signals deserves further study.

- **The financial screening criteria excluded half the buy signals.** Requiring all five financial scores eliminated 354 of 688 qualifying stock-months (51.5%). LightGBM selected neither the buy nor the sell rule in any of its 220 monthly fits.
- **The standalone buy rule performed better in the broader universe.** With a six-month holding period, annualized net alpha rose from 0.44% to 1.31% when we removed the five-score requirement. That still fell just short of the cash-matched CRSP benchmark’s 1.33% gross alpha.

The [report](Capstone_Report.pdf) presents all five research phases, including the effect of adding short positions, and discusses the limits of these comparisons.

## From filings to portfolio decisions

We combined **1.13 million Form 4 filings** with security and financial data from CRSP, Compustat, and I/B/E/S. The insider pipeline produced **774,255 validated trade events**. The merged research panel covered **483,239 stock-months** from December 2005 through June 2026.

A central challenge was deciding what an investor could have known at each month-end. A purchase entered the model only after the insider filed the disclosure. The insider’s historical score could include that purchase only once its six-month risk-adjusted outcome was known. We also distinguished months with no qualifying trades from months outside filing coverage.

| Research decision | Implementation |
| --- | --- |
| Investable universe | Up to 2,000 of the largest eligible U.S. common stocks each month, with a minimum price of $3 and at least $2 million in median daily dollar volume over 60 trading days |
| Financial baseline | Analyst EPS revisions, earnings quality, relative valuation, intrinsic valuation, and credit risk |
| Insider features | Separate purchase and sale counts, distinct insiders, dollar amounts, and historical trading scores for officers and directors |
| Stock ranking | Equal-weight composite, ordinary least squares, Ridge regression, and LightGBM. The supervised models targeted six-month forward stock CAPM alpha. |
| Portfolio construction | In Phases 1–4, select the top 75 stocks monthly, weight by market capitalization, and cap each issuer at 5% at formation. Charge 10 basis points per dollar bought or sold. |
| Evaluation | Expanding-window walk-forward tests with common portfolio holding months from January 2008 through April 2026. Paired Newey–West confidence intervals assessed differences in performance. |

Earlier historical analysis informed the feature and portfolio choices. The walk-forward results are exploratory and do not constitute an independent holdout test.

## Selected notebooks

For a direct comparison, start with **Phase 1** and **Phase 3**. To trace how individual transactions became model inputs, start with **Form 4 · 02**.

| Notebook | What to look for |
| --- | --- |
| [FIN 02 · Universe and forward targets](financial_data_pipeline/fin_02_build_universe_and_forward_targets.ipynb) | Monthly eligibility screens and forward return calculations |
| [Form 4 · 02 · Data cleaning](insider_pipeline/form4_notebook_02_data_cleaning.ipynb) | Ownership filters and grouping transaction lots into insider trade events |
| [Form 4 · 04 · Returns and alpha](insider_pipeline/form4_notebook_04_returns_and_alpha.ipynb) | Measuring six-month risk-adjusted outcomes for historical trades |
| [Form 4 · 05 · Insider features](insider_pipeline/form4_notebook_05_insider_features.ipynb) | Building monthly activity measures and individual insider scores from available outcomes |
| [Phase 1 · Financial models](modeling_and_backtesting/phase_1_financial_only_models.ipynb) | Establishing the financial baseline and backtesting ranked portfolios |
| [Phase 3 · Financial models with insider skill](modeling_and_backtesting/phase_3_financial_plus_insider_skill.ipynb) | Testing buyer skill, buyer and seller skill, and the combination of skill and activity |

## Team contributions

**Kirtland Corregan** developed the project concept, coordinated the research, and designed the SEC Form 4 pipeline and insider features. He also contributed to financial features, modeling, backtesting, visualization, results interpretation, and report writing.

**Krystian Barlozewski** and **Nikhil Jain** contributed to data acquisition and integration, financial feature engineering, modeling, backtesting, and technical documentation. Krystian also contributed visualization, code validation, and reproducibility checks. Appendix C of the report details each author’s work.

## Data access and reproducibility

The SEC filings are public. Rebuilding the research panel requires authorized access to licensed datasets through WRDS. This repository omits licensed data, security-level outputs, and several upstream processing steps. The notebooks illustrate the implementation and require inputs from the full pipeline to run end to end.

See the [data access statement](data_access_statement.md) and [Python dependencies](requirements.txt) for the original research environment.
