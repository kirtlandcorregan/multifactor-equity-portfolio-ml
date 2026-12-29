# Data access statement

This repository is a condensed public version of our University of Michigan
Master of Applied Data Science (MADS) Capstone project. It contains selected
notebooks and documentation demonstrating the research methodology, feature
engineering, machine learning, and portfolio backtesting.

Licensed data and security-level derived datasets are excluded. The data
sources and access requirements described below apply to the full research
pipeline. Some referenced notebooks and intermediate files are available
only in the private project repository.

## Licensed data via WRDS (not redistributed)

| Source | Used for | Owner |
|---|---|---|
| CRSP US Stock (CIZ format): daily and monthly stock files, security information, delistings, daily market index | Universe, prices, returns, beta, delisting returns, six-month alpha target | Center for Research in Security Prices (CRSP), University of Chicago Booth School of Business |
| CRSP/Compustat Merged (CCM) link history | Linking CRSP securities to Compustat companies point-in-time | CRSP |
| Compustat North America: company file, quarterly and annual fundamentals, filing dates, GICS history | Earnings quality, valuation and credit scores; industry classification | S&P Global Market Intelligence |
| I/B/E/S: identifiers, summary statistics, analyst-level detail estimates and stopped estimates (US EPS) | Analyst EPS revisions, forward earnings | LSEG (London Stock Exchange Group) |
| WRDS CRSP–I/B/E/S link table | Linking I/B/E/S tickers to CRSP securities | WRDS |
| Fama-French daily factors (risk-free rate) as distributed on WRDS | Risk-free return for excess returns and alpha | Kenneth R. French Data Library |

These sources are licensed to the University of Michigan through Wharton Research Data Services (WRDS). Access requires a WRDS account under a subscribing institution. FIN_01 pulls market data from January 2001, which gives pre-formation history for beta and liquidity before the first formation month (December 2005). Annual and quarterly financial statements have their own download windows, set in FIN_01.

Under the WRDS terms of use, the raw data and every file derived from it at the stock level are not published in this repository. That includes the WRDS caches, `financial_panel_top2000.parquet`, `financial_features.parquet`, the Form 4 files linked to CRSP, and the merged `capstone_model_panel.parquet`. These files stay in WRDS or on team members' machines. The report and the repository show only aggregated results: monthly counts, coverage rates, model statistics and portfolio returns.

Rebuilding these files requires WRDS access for the following notebooks, run as described in the README (in WRDS JupyterHub or locally with WRDS credentials):

| Notebook | Access needed |
|---|---|
| FIN_01 (`fin_01_wrds_pull.ipynb`) | WRDS account (pulls CRSP, Compustat, I/B/E/S) |
| FIN_02 (`fin_02_build_universe_and_forward_targets.ipynb`) | The WRDS-derived cache written by FIN_01 |
| Consolidated StarMine features (`consolidated_starmine_financial_features.ipynb`) | WRDS account (I/B/E/S analyst detail) plus the FIN_01 cache |
| Insider Notebooks 03 and 04 | WRDS credentials (both query CRSP) |
| Insider Notebook 05 | No WRDS credentials when its inputs are available: it uses the WRDS-derived outputs of Notebooks 03 and 04 and the FIN_02 panel |

The full pipeline was verified by Kirtland Corregan (reference run) and Krystian Barlozewski (independent rerun from scratch on Windows). The Windows rerun matched the reference run on row counts: the FIN_01 cache files matched the counts recorded in `pull_meta.json`, and the FIN_02 panel had 483,239 stock-months over 247 formation months. The merge manifest (`data_merge/capstone_merge_manifest.json`) records SHA-256 fingerprints and row counts of the inputs and the output, so a rebuilt panel can be checked against the reference run.

## Public data

| Source | Used for | Terms |
|---|---|---|
| SEC Insider Transactions Data Sets (Forms 3, 4 and 5), quarterly ZIP files on sec.gov | Insider purchases and sales, insider roles, filing dates | Public US government data. The SEC asks automated users to identify themselves in the User-Agent header and to respect its fair-access rate limits. Insider Notebook 01 downloads one quarterly file at a time and reads the contact name and email from the `SEC_USER_NAME` and `SEC_USER_EMAIL` environment variables, or asks for them at run time. |

## Team-maintained copy of the Form 4 staging file

The Form 4 staging file produced by Insider Notebook 01 is stored in a private Hugging Face dataset maintained by Kirtland Corregan, so teammates and graders need not repeat the SEC download. It contains only public SEC data. Access is by invitation and needs a Hugging Face token (`HF_TOKEN`), read from Colab Secrets or an environment variable and never stored in the code. The dataset is a convenience copy: if it is unavailable, Insider Notebook 01 rebuilds the same file from sec.gov.

Insider Notebook 02 needs neither a WRDS account nor WRDS-derived data. It uses the SEC staging file from Notebook 01 when it is in the expected location. The optional download requires an invitation to the private Hugging Face dataset and `HF_TOKEN` from Colab Secrets or an environment variable.

## Personal information

Form 4 filings name the reporting insiders. Our features aggregate insiders to the stock-month level, and neither the repository nor the report publishes named insiders or insider-level rankings.
