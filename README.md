# **Statistical Arbitrage - Pairs Trading with PCA**
   Note: Full code files available upon request

## **Overview**
A market-neutral mean-reversion strategy that builds “spreads” (linear combinations of assets) that are orthogonal to common risk factors and are statistically mean-reverting. Spreads are then traded when they deviate from equilibrium.
- The core idea is to separate common factor risk (market, sector, macro) from idiosyncratic residuals using principal component analysis (PCA), then bet on the reversion of those         residuals to their long-run mean.
- PCA is applied to returns of a cross section of related instruments to extract principal components (systematic factors) and residual “eigen portfolios” - statistically mean-reverting   residual spreads are traded via offsetting long/short positions in the underlying assets.
​
## **Mechanics**
1.	**Universe & data** - select a homogeneous universe (e.g., sector ETFs, energy futures, base metals, commodity) and build a returns matrix over a formation window (eg: daily data).
2.	**PCA and residual construction**
    - Run PCA on standardized returns to obtain principal components explaining most variance (market/sector factors). Keep the first kk PCs (e.g., explaining 80–95% of variance), and         project returns onto the orthogonal complement to obtain residual returns or “idiosyncratic” components.
    - Alternatively, form eigen portfolios (weights given by PC loadings) and identify those whose portfolio P&L behaves as a stationary, mean-reverting process.
3.	**From PCA spreads to tradable pairs**
    - For pair style implementations, use PCA distances or loadings to cluster/select securities that are close in factor space. Only within such clusters run cointegration tests              (Engle–Granger, Johansen) to find actual tradable pairs.
    - Once a cointegrated pair is identified, estimate the hedge ratio (e.g., via regression) - the residual is the spread to monitor and trade.
4.	**Signal generation and execution**
    - Compute a standardized score (z score or s score) of the spread; open positions when the score exceeds entry thresholds and close when it reverts towards zero or a tighter band.
    - Positioning: if spread = is high (A rich vs B), short A and long ββ units of B; if low, do the opposite, keeping the overall portfolio near market neutral.
5.	**Risk management and maintenance** - caps on gross and net exposure, per name exposure, and sector or factor risk; monitor realized spread half-life, slippage, and execution costs,       and periodically refit PCA and cointegration over rolling windows to adapt to structural changes.

## **Factors to consider**
- **Liquidity and execution quality** – a) Tight spreads and depth, b) Shorting and financing feasibility - ensure funding is consistently available and not expensive on the short leg.
- **Long-term and stable relationships**
  - Common economic driver - select assets from the same sector, industry, or clear fundamental linkage (e.g., share class pairs, gold ETFs, similar business models), which increases       the chance of persistent equilibrium relationships.
  - Statistical strength (correlation/cointegration) – a) cointegration tests (Engle–Granger, Johansen) to confirm that the price spread is I(0)I(0). b) pairs satisfy several conditions     simultaneously (e.g., minimum correlation, cointegration significance, bounded spread volatility, reasonable half-life) before trading.
- **Persistence and robustness of mean reversion**
  - Half-life and OU parameters – a) estimate mean reversion speed and spread volatility (e.g., under an OU model) and favor pairs with shorter half-life and sufficient volatility,          since these offer more frequent, tradable oscillations with bounded risk. b) OU parameters (high mean reversion velocity, moderate variance) in addition to basic cointegration.
  - Stability over time (rolling tests) - 
    a) rolling window cointegration or dynamic models (Kalman filter, time varying beta) to check whether the relationship’s parameters remain stable across regimes; drop pairs whose p-        values or betas drift significantly.
    b) Dynamic cointegration and state space approaches - updating parameters improves robustness and extends the profitable trading horizon compared with static coefficients.
- **Profitability, risk, and capacity filters**
  - Transaction cost-adjusted performance – a) ranking by net Sharpe, Calmar, drawdown profile, and hit ratio. b)  remove pairs that violate risk constraints - maximum open duration,        maximum drawdown on the spread, or frequent stop outs.
  - Volatility and correlation regime – a) Pairs trading profits are sensitive to the volatility/correlation regime - sorting on volatility and correlation jointly can identify more         profitable pairs. b) Very low volatility spreads may not generate enough signal after costs, whereas extremely high volatility spreads may be too noisy or structurally unstable.

## **Key Risks**
  - **Structural breaks and regime shifts** - PCA loadings and cointegration relationships are not stable - corporate events, regime changes in volatility, or macro shocks can destroy       historical relationships, leading to persistent spread drift rather than mean reversion.
  - **Model and estimation risk** - Mis-specifying the number of principal components, over-fitting formation windows, or using in-sample optimized thresholds can generate attractive        back tests that fail out of sample, especially in high-dimensional universes with noisy data.
  - **Liquidity, costs, and execution** - High turnover and two-sided trading make P&L very sensitive to bid–ask spreads, impact, borrow costs, and short sale constraints; in stressed       markets, the assumed liquidity and borrow availability for one leg can disappear.
  - **Crowding and capacity** - Stat arb is widely implemented by HFT's; crowding can compress spreads and increase crash risk when many players unwind similar positions simultaneously.

## **Key Aspects**
  - Market neutral, factor neutral - The PCA step strips out dominant common factors, so residual spreads are largely orthogonal to market and sector moves, giving a purer mean              reversion signal than naive correlation-based pairs.
  - Systematic, scalable selection - PCA and clustering can rank thousands of instruments, systematically identifying candidate pairs or small groups, rather than relying on ad hoc          relationships.
  - Better statistical properties of spreads - Residual/eigen portfolio spreads are often closer to stationary OU-like processes, which improves the reliability of entry/exit rules and      parameter estimation (half-life, volatility, drawdown statistics).
  - Key implementation aspects - Choice of universe and sampling (e.g., daily vs intraday), number of PCs retained, formation vs trading windows, cointegration tests and thresholds, and     transaction cost-aware back testing are all critical levers determining performance.

## **Files**
- ipynb shows full interactive notebook with code, outputs and visualizations.
- PDF shows static version for quick review.
- README.md shows project documentation.

## **Author**

**Viren Ghaghada**  
[LinkedIn](https://www.linkedin.com/in/virenghaghada/) | [Email](mailto:vireng9@yahoo.com) | [GitHub](https://www.github.com/vireng9/) | [My Portfolio](https://vireng9.github.io/)  

## **Disclaimer**
This project is for educational and research purpose only. It should not be considered as a financial advice or a production-ready trading system.

