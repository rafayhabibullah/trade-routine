# Bull: final report

**Status: shut down on 25 December 2026.** All five cloud jobs are switched off. They were not deleted, so they can be switched back on.

## Result
| | Bull | SPY (S&P 500 fund, dividends included) |
|---|---|---|
| Start (15 May 2026 close, first trades 18 May) | $100,000 | $733.06 |
| End (24 Dec 2026) | $100,631.74 | $740.23 |
| Return | **+0.63%** | **+0.98%** |
| Worst drop | -1.4% | -11.6% |

**Bull did not reach its goal of beating the S&P 500.** It finished 0.35 points behind, with much smaller drops, because on average only about 8% of the account was invested. The rest sat in cash.

## Where the $631.74 came from
| Source | Amount |
|---|---|
| 9 closed trades (2 winners, 7 losers) | -$511.29 |
| 2 open positions, not yet sold | +$1,143.48 |
| Fees | -$0.45 |

## Closed trades
| Stock | Bought | Sold | Profit or loss | Return |
|---|---|---|---|---|
| GOOGL | 18 May | 2 Jun | -$361.19 | -9.1% |
| META | 18 May | 10 Jun | -$168.84 | -4.6% |
| LLY | 18 May | 31 Jul | +$524.24 | +13.2% |
| AMZN | 26 May | 5 Jun | -$370.80 | -7.7% |
| ISRG | 29 May | 14 Jul | -$292.50 | -7.6% |
| CRWD | 1 Oct | 14 Oct | -$248.04 | -5.2% |
| AVGO | 5 Oct | 15 Oct | -$145.42 | -5.8% |
| LLY | 5 Oct | 16 Dec | +$650.64 | +14.0% |
| NVDA | 8 Oct | 15 Oct | -$99.38 | -8.5% |

Every one of these was closed by its 10% trailing stop.

## Open at shutdown
| Stock | Shares | Average cost | Last price | Unrealised profit |
|---|---|---|---|---|
| V | 10 | $354.10 | $448.07 | +$939.72 |
| MSFT | 5 | $424.45 | $465.20 | +$203.76 |

Each still had a 10% trailing-stop sell order open. Resetting the account removes both positions and orders without selling them, so these gains stay on paper.

## What to take from it
- **Too little was invested to matter.** Eleven buys in seven months, at about 1-5% of the account each, could not move the result much either way.
- **The trailing stops sold most trades at a loss** (7 of 9). The two winners were both LLY.
- **The sample is small.** Eleven trades cannot show whether the stock picking had any skill.
- **The small drop came from holding cash,** not from good timing.

## How this was calculated
From Alpaca's own records, not from the bot's notes in `memory/`. Closed trades plus open positions minus fees equals the account's equity gain to the cent. Raw data: `fills.csv`, `orders.csv`, `equity.csv` in this folder.
