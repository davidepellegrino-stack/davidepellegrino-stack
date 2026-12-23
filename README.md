# Davide Pellegrino

**Financial markets, risk and investments, with code.** M2 Financial Economics student at Université Paris 1 Panthéon-Sorbonne, based in Paris.

I build small, reproducible research projects in Python: market risk models and their backtests, event studies, and credit scoring. Everything below is open, runs end to end, and states its limits.

**Looking for:** a six-month internship from June 2027, or a graduate role from mid-2027, in markets, investments, wealth management or risk. Paris or elsewhere in Europe.

[![Website](https://img.shields.io/badge/Website-davide--pellegrino.github.io-1238D6?style=flat)](https://davide-pellegrino.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-pellegrino--davide-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pellegrino-davide/)

---

## Projects

| Project | What it does |
|---|---|
| [**portfolio-risk-analyzer**](https://github.com/davidepellegrino-stack/portfolio-risk-analyzer) | Market risk engine. Five models forecast one-day 99% VaR and 97.5% Expected Shortfall for an 8-stock EU/US portfolio in EUR, backtested out of sample over 2,028 days (Kupiec, Christoffersen, Basel traffic light). Normal models are rejected: 44 exceedances against 20 expected. GARCH-t and filtered historical simulation get the count right (24 and 20), but their exceedances still cluster, and the dynamic quantile test rejects all five (simulated p-values, since the chi-squared test over-rejects). |
| [**sanctions-privacy-coins**](https://github.com/davidepellegrino-stack/sanctions-privacy-coins) | My M1 thesis. Do sanctions announcements move privacy coins? Event study (BMP, Corrado tests) and difference-in-differences on 37 hand-collected sanctions events, 2014 to 2026. Privacy-coin volumes fall after the EU 6th package and the North Korea UNSC failure (DiD beta about -1.0, wild cluster bootstrap p about 0.03); with only 5 clusters (3 treated, 2 control) that inference is approximate, so read it with caution. The events dataset is in the repository. |
| [**credit-scoring-model**](https://github.com/davidepellegrino-stack/credit-scoring-model) | Credit risk, end to end. A PD model on 307,511 real Home Credit loans (gradient boosting, test AUC 0.773, Gini 0.546, calibrated PDs, WoE scorecard), then IFRS 9 expected credit loss under three macro scenarios built on FRED data: satellite model, scenario PDs, SICR staging and a sensitivity table. Weighted ECL is 4.99% of EAD, and the README lists which inputs (LGD, EAD) are my assumptions. |
| [**event-window**](https://github.com/davidepellegrino-stack/event-window) | One market event, measured. Each issue asks what prices reflected beyond the normal market move. Market-model event studies (abnormal returns, t-statistics) where the event fits, other tools where it does not: IPO returns against an index, spread regressions, CDS-implied default probabilities. Topics range from crypto and equities to IPOs, euro rates and credit. Every issue has its own folder with code, data and caveats, and the repository README lists all of them with their results. Read them with interactive charts on [my website](https://davide-pellegrino.github.io/). |

## Toolkit

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white)

- **Methods:** VaR and Expected Shortfall, backtesting, GARCH volatility models, event studies, difference-in-differences, credit scoring
- **Tools:** Python (pandas, NumPy, statsmodels, scikit-learn, arch, pytest), Git, R, Stata, SQL, Excel, Power BI, Bloomberg (Market Concepts and ESG certified)
- **Languages:** Italian, English, French

## Background

- **M2 Financial Economics**, Université Paris 1 Panthéon-Sorbonne (2026 to 2027)
- **M1**, Université Paris 1 Panthéon-Sorbonne: thesis "Sanctions and Privacy Coins"
- **BSc Economics & Management**, University of Bologna (2025)

## Get in touch

The best way to reach me is [LinkedIn](https://www.linkedin.com/in/pellegrino-davide/).
