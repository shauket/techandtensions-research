# SPY December and Santa rally backtest, 2010–2025

Tech & Tensions Research Lab · 16 completed Decembers. Each row is labeled by its December year; the seven-session window ends in January of the following year.

| Window | Average return | Positive years |
|---|---:|---:|
| Full December | +0.71% | 11 of 16 |
| Final five December sessions | +0.21% | 9 of 16 |
| Classic seven-session Santa rally | +0.35% | 11 of 16 |

## Year-by-year returns

| December | Full month | Last five sessions | Classic Santa window |
|---:|---:|---:|---:|
| 2010 | +6.685% | +0.119% | +1.099% |
| 2011 | +1.045% | +0.184% | +1.940% |
| 2012 | +0.893% | -0.266% | +2.059% |
| 2013 | +2.593% | +1.183% | +0.197% |
| 2014 | -0.254% | -1.064% | -2.903% |
| 2015 | -1.728% | -1.044% | -2.262% |
| 2016 | +2.027% | -0.821% | +0.532% |
| 2017 | +1.213% | -0.269% | +1.080% |
| 2018 | -8.805% | +3.831% | +1.458% |
| 2019 | +2.906% | +0.199% | +0.370% |
| 2020 | +3.705% | +1.717% | +1.023% |
| 2021 | +4.625% | +0.926% | +1.477% |
| 2022 | -5.763% | +0.449% | +0.798% |
| 2023 | +4.566% | +0.552% | -0.827% |
| 2024 | -2.406% | -1.448% | -0.461% |
| 2025 | +0.080% | -0.878% | -0.035% |

## Source dates and adjusted closes

| December | A: Nov. close | B: Close before final five | C: Dec. close | D: Second Jan. close |
|---:|---|---|---|---|
| 2010 | 2010-11-30: 89.693642 | 2010-12-23: 95.575722 | 2010-12-31: 95.689873 | 2011-01-04: 96.625839 |
| 2011 | 2011-11-30: 96.494965 | 2011-12-22: 97.324486 | 2011-12-30: 97.503197 | 2012-01-04: 99.212402 |
| 2012 | 2012-11-30: 112.092758 | 2012-12-21: 113.396019 | 2012-12-31: 113.094269 | 2013-01-03: 115.730812 |
| 2013 | 2013-11-29: 145.851089 | 2013-12-23: 147.882446 | 2013-12-31: 149.632462 | 2014-01-03: 148.174164 |
| 2014 | 2014-11-28: 170.210480 | 2014-12-23: 171.604202 | 2014-12-31: 169.778687 | 2015-01-05: 166.623306 |
| 2015 | 2015-11-30: 174.896912 | 2015-12-23: 173.686859 | 2015-12-31: 171.874237 | 2016-01-05: 169.758179 |
| 2016 | 2016-11-30: 188.670853 | 2016-12-22: 194.088715 | 2016-12-30: 192.495560 | 2017-01-04: 195.122086 |
| 2017 | 2017-11-30: 231.470261 | 2017-12-21: 234.909668 | 2017-12-29: 234.277557 | 2018-01-03: 237.446793 |
| 2018 | 2018-11-30: 245.159363 | 2018-12-21: 215.325348 | 2018-12-31: 223.573395 | 2019-01-03: 218.465347 |
| 2019 | 2019-11-29: 285.098022 | 2019-12-23: 292.798248 | 2019-12-31: 293.381653 | 2020-01-03: 293.882935 |
| 2020 | 2020-11-30: 334.760834 | 2020-12-23: 341.304138 | 2020-12-31: 347.163177 | 2021-01-05: 344.795441 |
| 2021 | 2021-11-30: 427.144409 | 2021-12-23: 442.796509 | 2021-12-31: 446.898926 | 2022-01-04: 449.335907 |
| 2022 | 2022-11-30: 388.035217 | 2022-12-22: 364.038330 | 2022-12-30: 365.673431 | 2023-01-04: 366.945160 |
| 2023 | 2023-11-30: 441.246094 | 2023-12-21: 458.857758 | 2023-12-29: 461.391327 | 2024-01-03: 455.062286 |
| 2024 | 2024-11-29: 590.420837 | 2024-12-23: 584.680420 | 2024-12-31: 576.215271 | 2025-01-03: 581.986450 |
| 2025 | 2025-11-28: 677.774719 | 2025-12-23: 684.323303 | 2025-12-31: 678.315247 | 2026-01-05: 684.084534 |

## How to reproduce it

With the prices above, calculate **full December = (C/A − 1) × 100**; **last five = (C/B − 1) × 100**; **classic Santa window = (D/B − 1) × 100**. The averages are arithmetic means of the 16 unrounded yearly returns, and a year counts as positive only if the return is greater than zero. Prices are dividend-adjusted USD closes; trading costs and taxes are not included. Historical results are not a forecast.

Sources: [SPY daily adjusted closes](https://github.com/Setooooo/etf-insight/blob/master/data/raw/SPY.csv), checked against [a second adjusted-close dataset](https://github.com/manisahni/marketdata/blob/main/daily_adjclose.csv). The [Stock Trader’s Almanac](https://stocktradersalmanac.com/Newsletter/0226.aspx) defines the seven-session window; this test uses SPY as a proxy for the S&P 500. [Research Lab homepage](https://shauket.github.io/techandtensions-research/).
