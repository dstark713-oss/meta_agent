# Crypto Market History and Portfolio Risk

**Assets in scope:** Bitcoin (BTC), Ethereum (ETH), Solana (SOL), TRON (TRX) and XRP.

## Shared market properties

Crypto markets trade continuously, have heterogeneous venues and custody arrangements, and exhibit heavy tails, volatility clustering, regime shifts and episodic liquidity failures. Correlations among tokens can rise sharply during stress. A portfolio of five tokens is not automatically diversified: they share market beta, stablecoin liquidity, exchange access, leverage, funding and risk appetite.

A key empirical literature result is that crypto assets can show strong within-crypto tail dependence even when their relation to traditional assets appears weaker in ordinary periods. Other studies find spillovers between crypto and conventional assets under extreme conditions. Both can be true: dependence is conditional and changes with horizon and market state.

## Historical episodes

### 2013–2015 and early Bitcoin cycles
Bitcoin experienced repeated deep drawdowns and multi-year recoveries. A Glassnode/GSR historical table reproduced in a 2023 GSR report records earlier BTC peak-to-trough declines around -93%, -85% and -83% across major cycles. These figures are vendor-researched historical estimates, not an official index series.

### 2017–2018 bubble and crash
The OECD's 2022 review reports that BTC fell roughly 85% peak-to-trough after the December 2017 peak and took almost three years to regain the previous high after bottoming in December 2018. It also notes that the 2022 crypto downturn was amplified by failures of crypto-asset firms and broader risk-off conditions.

### 2021–2022 cycle
BTC's November 2021 peak was followed by a prolonged drawdown through the 2022 crypto winter. Terra/Luna, Celsius/Three Arrows Capital and FTX exposed interconnected leverage, collateral, counterparty and liquidity channels. For portfolio risk, these were not merely token-price shocks: failures of intermediaries amplified market stress and impaired access to assets.

### Solana
SOL has a shorter and structurally different history from BTC and ETH. Its 2022 stress coincided with the Terra/Luna contagion and the FTX/Alameda failure, creating both market-price and ecosystem/venue concentration risks. A SOL return series should not be treated as a long, stable sample. The current reviewed literature does not justify a standalone universal SOL allocation weight.

### XRP
XRP appears in several empirical studies of crypto tail risk and volatility connectedness. Some studies identify it as a net receiver of volatility spillovers or as a useful diversifier relative to BTC in particular samples. Those findings are sample-, frequency- and model-dependent; they do not imply that XRP is a hedge in every crisis.

### TRON
TRX is in scope, but the reviewed peer-reviewed sources did not provide sufficiently direct, asset-specific evidence to establish its long-run tail dependence, crisis beta or portfolio contribution relative to BTC/ETH/SOL/XRP. This is an explicit evidence gap, not a reason to infer that TRX behaves like another token.

## Research findings on crypto dependence

- Borri (2019), using CoVaR for BTC, ETH, Ripple and Litecoin, finds strong exposure to tail risk within crypto markets. The paper also reports that portfolios of cryptocurrencies can improve risk-adjusted and conditional returns relative to individual tokens in its sample.
- Nguyen, Chevapatrakul & Yao (2020) map tail-risk dependence among 21 cryptocurrencies. They find pronounced tail spillovers and report that naive equal weighting can diversify within their sample.
- Mensi et al. (2021) find dynamic volatility spillovers among eight major coins, intensified after 2017. BTC and ETH are important risk transmitters in their sample; direction and magnitude vary by frequency.
- Jiang, Xu & Zhang (2022) find tail-event spillovers between crypto and conventional assets, challenging the idea that BTC is always detached from traditional markets.
- A 2025 quantile time-frequency study of 12 cryptocurrencies reports that extreme connectedness varies with market conditions and horizon, and increased during COVID-era and Russia-Ukraine conflict windows.
- A 2026 paper using BTC, ETH, SOL, XRP and BNB illustrates a serious data-synchronization hazard: a one-day timestamp offset made SOL/XRP correlations with BTC appear close to zero, while synchronization materially increased the estimates. Its sample begins in 2022 and should not be treated as long-history proof.

## Asset-specific knowledge boundaries

| Asset | What can be said from reviewed evidence | What remains unproven here |
|---|---|---|
| BTC | Longest history among the five; repeated extreme drawdowns; central crypto-market risk transmitter in several studies | Stable hedge against equities; reliable tail probability |
| ETH | High connectedness; often an important volatility/tail transmitter; distinct smart-contract/platform exposure | Stable diversification from BTC in crises |
| SOL | Shorter history; 2022 ecosystem/venue contagion exposure; high market beta is plausible but must be measured | Long-run risk premium, stable tail behavior, optimal portfolio weight |
| XRP | Included in several spillover and tail-risk studies; sometimes a net receiver / relative diversifier in specific samples | Persistent safe-haven behavior or a reliable hedge |
| TRX | Asset is in scope | Sufficient independent evidence for a robust asset-specific risk model |

## Data requirements before portfolio use

1. Synchronize timestamps and daily cutoffs across assets and venues. Crypto trades 24/7; a one-day offset can manufacture diversification.
2. Use survivorship-aware token universes when studying historical crypto portfolios.
3. Separate spot returns from perpetual-futures returns; include funding, basis, liquidation and collateral effects where relevant.
4. Include venue concentration, custody, stablecoin, bridge, protocol and smart-contract risks as separate operational risk dimensions.
5. Use rolling and crisis-conditional correlation / tail dependence, not one full-sample correlation matrix.
6. Measure liquidity at the portfolio's actual size and at stress, not only average reported volume.
7. Treat delistings, token migrations, forks and chain outages explicitly.
8. Evaluate portfolio rules out of sample and net of fees, spread, slippage, funding and custody costs.

## Sources

- [OECD, Lessons from the Crypto Winter (2022)](https://www.oecd.org/content/dam/oecd/en/publications/reports/2022/12/lessons-from-the-crypto-winter_37bf4b9e/199edf4f-en.pdf)
- [Borri (2019), Conditional tail-risk in cryptocurrency markets](https://www.sciencedirect.com/science/article/pii/S0927539818300781)
- [Nguyen, Chevapatrakul & Yao (2020), Tail-risk dependence in cryptocurrency markets](https://www.sciencedirect.com/science/article/abs/pii/S0927539820300372)
- [Mensi et al. (2021), Volatility connectedness across major cryptocurrencies](https://www.sciencedirect.com/science/article/pii/S1059056021001179)
- [Jiang, Xu & Zhang (2022), Tail-event driven network of cryptocurrencies and conventional assets](https://www.sciencedirect.com/science/article/pii/S154461232100413X)
- [Bhattacherjee, Mishra & Kang (2025), Extreme frequency connectedness](https://www.sciencedirect.com/science/article/abs/pii/S1062976925000158)
- [2026 crypto portfolio study using BTC, ETH, SOL, XRP and BNB](https://www.mdpi.com/2227-9091/14/11/256)
- [GSR (2023), Bitcoin historical price movements](https://s3.coinmarketcap.com/uploads/gsr-2023-02-23-believe.pdf)
