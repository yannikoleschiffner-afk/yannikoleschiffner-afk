<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Yannik Schiffner. Game theory and empirical finance. Each point is one of the 256 Lean modules behind the two papers; each line is an import. The two highlighted points are the modules that hold the main theorems." src="assets/banner-light.svg" width="100%">
</picture>
</p>

I am studying for an MSc in Finance at the National University of Singapore, after a BSc in Business Administration at LMU Munich. In game theory I have written two sole-author papers on the existence of equilibria in stochastic games; their main theorems are formally verified in Lean 4. In finance I work with market data: retail execution quality, ESG disclosure and volatility.

## Research

<p>
<a href="https://github.com/yannikoleschiffner-afk/quitting-games-lean"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-quitting-games-lean-dark.svg">
  <img alt="Existence of ε-equilibria in quitting games with any number of players. Every quitting game with n ≥ 2 players has a Nash ε-equilibrium for every ε &gt; 0. The main theorem is checked in Lean 4. Lean 4, 14 files, 4,092 lines, only Lean's 3 standard axioms. Figure: Hasse diagram of the 15 quitting sets of the four-player example of Solan and Vieille (2002), joined by their 28 inclusions; the six sets marked in colour are those that can end play in the period-2 equilibrium checked by sv_example_check.py, where only players 1 and 3 quit in odd stages and only players 2 and 4 in even stages." src="assets/card-quitting-games-lean-light.svg" width="100%">
</picture></a>
</p>

Preprint under review at SSRN, to appear at [ssrn.com/abstract=7807698](https://ssrn.com/abstract=7807698); submitted for publication in December 2026. Solan and Vieille (2002) described the question as open. Lean code and checks: [quitting-games-lean](https://github.com/yannikoleschiffner-afk/quitting-games-lean), archived on Zenodo, DOI [10.5281/zenodo.25012846](https://doi.org/10.5281/zenodo.25012846).

<p>
<a href="https://github.com/yannikoleschiffner-afk/uniform-equilibrium-lean"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-uniform-equilibrium-lean-dark.svg">
  <img alt="Uniform equilibrium in finite stochastic games. Every finite stochastic game with public states and actions has a uniform equilibrium payoff from every initial state. The main theorem is checked in Lean 4. Lean 4 + Mathlib, 241 modules, 30,197 lines. Figure: The 30,197 lines of the 241 UniformEquilibrium modules as one ribbon cut by section of the paper in the order the proof builds them (§1, §2, §7, §3, §5, §4, §13, §6, §7, §9, §11, §12, §8, §10, §14), after the 836 lines of the four reused QuittingGames modules and ending with Section 14, which proves UE.main; Section 9 is the longest with 7,131 lines." src="assets/card-uniform-equilibrium-lean-light.svg" width="100%">
</picture></a>
</p>

Preprint under review at SSRN, to appear at [ssrn.com/abstract=7816902](https://ssrn.com/abstract=7816902). Vieille (2000) settled the two-player case. Lean code and checks: [uniform-equilibrium-lean](https://github.com/yannikoleschiffner-afk/uniform-equilibrium-lean), archived on Zenodo, DOI [10.5281/zenodo.25130585](https://doi.org/10.5281/zenodo.25130585).

## Finance and markets

<p>
<a href="https://github.com/yannikoleschiffner-afk/us-equity-execution-quality"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-us-equity-execution-quality-dark.svg">
  <img alt="Retail execution quality at U.S. wholesalers. SEC Rule 605 data for 2022–23: G1X Susquehanna gave the most price improvement of the five largest wholesalers in all 24 months. SEC Rule 605, 1.09 trn shares, 24 months. Figure: Bump chart of the monthly rank of the five wholesalers by effective spread quotient, January 2022 to December 2023: G1X Susquehanna ranks first in all 24 months, Jane Street second in 23, Two Sigma fifth in all 24, and Citadel and Virtu change order 10 times, with Citadel ahead in 10 months." src="assets/card-us-equity-execution-quality-light.svg" width="49%">
</picture></a>
<a href="https://github.com/yannikoleschiffner-afk/greenwashing-esg-stock-returns"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-greenwashing-esg-stock-returns-dark.svg">
  <img alt="Greenwashing, ESG ratings and stock returns. FinBERT and Loughran–McDonald scoring of S&amp;P 500 10-Ks. Greenwashing shows no reliable return penalty. Python, 7,529 firm-years, 65 offline tests. Figure: Ridgeline of the share of environmental sentences in the 10-Ks of S&amp;P 500 companies, one curve per fiscal year from 2010 to 2024 (7,451 firm-years, log scale): the median, marked on each curve, rises from 0.52% to 1.69%, and the bar for filings without a single environmental sentence shrinks from 74 filings to 6." src="assets/card-greenwashing-esg-stock-returns-light.svg" width="49%">
</picture></a>
</p>

<p>
<a href="https://github.com/yannikoleschiffner-afk/prediction-market-insider-detection"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-prediction-market-insider-detection-dark.svg">
  <img alt="Informed-trading detection on Polymarket. Flags large trades that fit an informed-trading pattern, from the trading history of the wallet behind them. Dry run by default. Python, 21 modules, 4,885 lines, 52 offline tests. Figure: A bar of the 6 signal points the scoring code can give a wallet that passes the filters (fewer than 10 trades, fewer than 5 markets, first trade less than 7 days ago): wallet age under 24 h 1 point and under 6 h 1 more, at most 2 markets 1 point and only 1 market 1 more, a trade above 30% of the wallet's volume 1 point, at most 2 trades in its history 1 point; a trade is flagged as fitting an informed-trading pattern from 3 points (score min(100, 30 + 15 × points))." src="assets/card-prediction-market-insider-detection-light.svg" width="49%">
</picture></a>
<a href="https://github.com/yannikoleschiffner-afk/kaggle-market-simulation-agent"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-kaggle-market-simulation-agent-dark.svg">
  <img alt="Rule-based agent for a market simulation. Kaggriculture, a two-player farming and market game: daily planner, tiered task dispatch and paced market selling. Python, 2,393 lines, 70/70 local ladder games won. Figure: The agent's 10 by 10 farm after the last turn in one local game (seed 42, against the Kaggle starter agent), which it ended with 137,537 in money to 3,421: 14 crop tiles (10 wheat, 4 strawberry), 11 animals (8 cows, 2 geese, 1 sheep), 3 empty pens, 9 weeds, 38 empty tiles and 25 locked tiles." src="assets/card-kaggle-market-simulation-agent-light.svg" width="49%">
</picture></a>
</p>

<p>
<a href="https://github.com/yannikoleschiffner-afk/macro-volatility-screener"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-macro-volatility-screener-dark.svg">
  <img alt="Macro volatility screener. Screens option implied volatility against a 22-day HAR forecast, gated by a Fed net-liquidity regime. Python, 6 modules, 30 offline tests. Figure: A 44-day axis with three nested brackets for the HAR-RV regressors the code builds from daily realised variance (daily 1 day, weekly 5-day mean, monthly 22-day mean) ending today, a bracket for the forecast target, the mean daily variance over the next 22 trading days, and the net-liquidity identity NL = WALCL − TGA − RRP with FRED series WALCL, WTREGEN and RRPONTSYD." src="assets/card-macro-volatility-screener-light.svg" width="49%">
</picture></a>
</p>

<sub>Tools: Python (pandas, statsmodels, Hugging Face), R, Excel/VBA, Lean 4</sub>
