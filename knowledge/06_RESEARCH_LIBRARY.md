# Research Library: Selected Sources

A curated reading list with the result worth remembering and the boundary of that result.

## Portfolio allocation and risk

### DeMiguel, Garlappi & Uppal (2009) — Optimal Versus Naive Diversification
[Review of Financial Studies / SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1376199)
- Compared 14 sample-based allocation models across seven datasets.
- None consistently outperformed 1/N out of sample on Sharpe, certainty-equivalent return or turnover.
- Central lesson: estimation error can overwhelm optimizer sophistication.
- Boundary: not proof that equal weight is always optimal; results depend on datasets, models and constraints.

### Moreira & Muir (2017) — Volatility-Managed Portfolios
[NBER Working Paper](https://www.nber.org/papers/w22208) · [Journal of Finance](https://onlinelibrary.wiley.com/doi/full/10.1111/jofi.12513)
- Scaling exposure down when recent variance is high improved risk-adjusted results in several factor and currency strategies in their sample.
- Boundary: not a guarantee for every market, selector or volatility estimator; our own RU sizing tests show trade-offs.

### Moskowitz, Ooi & Pedersen (2012) — Time Series Momentum
[Journal of Financial Economics](https://www.sciencedirect.com/science/article/pii/S0304405X11002613)
- Evidence of 1–12 month time-series momentum across equity index, currency, commodity and bond futures, with partial longer-term reversal.
- Boundary: futures universe, costs and implementation differ from spot stocks and crypto tokens.

### Daniel & Moskowitz (2016) — Momentum Crashes
[Journal of Financial Economics / RePEc](https://ideas.repec.org/a/eee/jfinec/v122y2016i2p221-247.html)
- Momentum crashes are associated with panic states, prior market declines, high volatility and sharp market rebounds.
- Boundary: strategy-specific result, not a universal market timing signal.

## Crypto risk and diversification

### Borri (2019) — Conditional Tail-Risk in Cryptocurrency Markets
[Journal of Empirical Finance](https://www.sciencedirect.com/science/article/pii/S0927539818300781)
- BTC, ETH, Ripple and Litecoin show strong within-crypto tail exposure; crypto baskets can reduce idiosyncratic risk in the sample.
- Boundary: older coin universe and historical market structure; cannot directly set current weights for SOL or TRX.

### Nguyen, Chevapatrakul & Yao (2020) — Tail-Risk Dependence
[Journal of Empirical Finance](https://www.sciencedirect.com/science/article/abs/pii/S0927539820300372)
- Maps tail spillovers among 21 coins; finds tail dependence and diversification from equal weighting in its sample.
- Boundary: a historical sample of coins does not represent today's survivorship-aware investable universe.

### Mensi et al. (2021) — Volatility Connectedness
[International Review of Economics & Finance](https://www.sciencedirect.com/science/article/pii/S1059056021001179)
- Finds dynamic and frequency-dependent volatility spillovers; BTC and ETH are important transmitters in the studied set.
- Boundary: directional roles vary with horizon and sample; not permanent labels.

### Jiang, Xu & Zhang (2022) — Tail-Event Network
[Finance Research Letters](https://www.sciencedirect.com/science/article/pii/S154461232100413X)
- Finds crypto/conventional-asset tail spillovers and contagion under extreme conditions.
- Boundary: do not infer BTC is always a safe haven or always correlated with equities.

### Bhattacherjee, Mishra & Kang (2025) — Extreme Frequency Connectedness
[Quarterly Review of Economics and Finance](https://www.sciencedirect.com/science/article/abs/pii/S1062976925000158)
- Studies 12 cryptocurrencies over 2018–2024; reports changing connectedness across frequency and extreme market states.
- Boundary: portfolio optimization conclusions require independent replication and current costs.

## Market history and official sources

- [S&P Dow Jones Indices — S&P 500 characteristics and live history](https://www.spglobal.com/spdji/en/documents/additional-material/sp-500-brochure.pdf)
- [CME Group — Nasdaq-100 return and drawdown comparison with S&P 500](https://www.cmegroup.com/insights/economic-research/2024/nasdaqs-stellar-returns-potential-risks-ahead.html)
- [Nasdaq Global Indexes — Nasdaq-100 extended presentation](https://indexes.nasdaq.com/docs/NDX%20Extended%20Presentation.pdf)
- [Bank of Russia — Annual Report 2022](https://www.cbr.ru/Collection/Collection/File/46299/ar_2022_e.pdf)
- [Institute of Economics — Monitoring of Russia's Economic Outlook, 2022](https://www.vedi.ru/macro_r/IEP_Monitor_2022_1-145_January_eng.pdf)
- [OECD — Lessons from the Crypto Winter (2022)](https://www.oecd.org/content/dam/oecd/en/publications/reports/2022/12/lessons-from-the-crypto-winter_37bf4b9e/199edf4f-en.pdf)

## Reading discipline

For every paper, record:
- asset universe and survivorship treatment;
- sample start/end and frequency;
- return definition and currency;
- in-sample / out-of-sample split;
- rebalancing and cost assumptions;
- benchmark;
- statistical uncertainty and multiple-testing controls;
- whether the claim is predictive or only descriptive;
- whether the strategy is investable at our scale.
