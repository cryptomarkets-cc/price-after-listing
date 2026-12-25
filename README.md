# What happens to a coin's price after an exchange lists or delists it?

832 coins in 458 spot listing and delisting notices of Upbit, Binance, Coinbase, Bybit, OKX, Bithumb, KuCoin and Kraken since 2023, each with the coin's price before and after. One open CSV, no key.

- **Upbit listing:** +27.8% at the peak of the first hour, +13.3% after an hour, −5.3% after 7 days (40 coins, since October 2026)
- **Binance listing:** +18.4%, +11.7% and −1.1% (41 coins, since 2023)
- **Binance delisting:** −17.6% after an hour, −27.5% after a day, −41.5% after 7 days (133 coins, since 2023)

- **Counted from 5 minutes after the notice**, when a reader has it: −5.6% after a day at Upbit, −3.4% at Binance, −17.3% after a Binance delisting

All numbers are medians: half of the coins did better, half worse. In nine languages: [cryptomarkets.cc/price-after-listing](https://cryptomarkets.cc/price-after-listing)

![Median price after an exchange notice](chart.svg)

## After a listing notice

| Exchange | Coins | Peak of the first hour | 1 hour | 24 hours | 7 days | 30 days | Higher after 7 days | Notices |
|---|---|---|---|---|---|---|---|---|
| Upbit | 40 | +27.8% | +13.3% | +3.7% | −5.3% | −17.1% | 46% | 2026-10-08 to 2026-12-23 |
| Binance | 41 | +18.4% | +11.7% | +11.3% | −1.1% | −23.0% | 49% | 2023-03-30 to 2026-12-02 |
| Bithumb | 9 | +14.9% | +4.7% | −1.8% | +2.8% |  | 57% | 2026-12-02 to 2026-12-24 |
| Coinbase | 152 | +8.2% | +3.1% | +2.5% | −5.4% | −15.0% | 38% | 2023-01-18 to 2026-11-27 |
| Bybit | 49 | +2.7% | +0.4% | +0.6% | −2.7% | −11.7% | 45% | 2023-01-19 to 2026-12-11 |
| OKX | 23 | +1.6% | −0.2% | +0.3% | +1.8% | −12.7% | 55% | 2024-01-08 to 2026-11-11 |

## After a delisting notice

| Exchange | Coins | 1 hour | 24 hours | 7 days | 30 days | Higher after 7 days | Notices |
|---|---|---|---|---|---|---|---|
| Binance | 133 | −17.6% | −27.5% | −41.5% |  | 9% | 2023-01-19 to 2026-12-15 |
| Upbit | 7 | −10.0% | −6.1% |  |  |  | 2026-10-15 to 2026-12-24 |
| Coinbase | 88 | −0.2% | −1.1% | −8.6% | −17.5% | 27% | 2023-05-22 to 2026-12-23 |
| Bybit | 271 | −0.8% | −6.6% | −17.1% | −15.6% | 27% | 2023-01-25 to 2026-12-18 |
| KuCoin | 11 | −0.1% | −3.4% | −13.2% |  | 0% | 2023-11-03 to 2026-12-12 |

## Counted from 5 minutes after the notice

The numbers above start 10 minutes before the notice, when nobody has read it. From 5 minutes after it, the listing jump is mostly over:

| Exchange, notice | 1 hour | 24 hours | Higher after 24 hours | 7 days |
|---|---|---|---|---|
| Upbit, listing | +1.6% | −5.6% | 25% | −13.4% |
| Binance, listing | +0.8% | −3.4% | 39% | −14.4% |
| Bithumb, listing | −2.2% | −10.9% | 22% | −13.9% |
| Coinbase, listing | −0.6% | −0.9% | 46% | −10.1% |
| Bybit, listing | +0.0% | +0.6% | 51% | −2.3% |
| OKX, listing | −0.1% | +0.2% | 52% | −1.2% |
| Binance, delisting | −6.1% | −17.3% | 19% | −31.8% |
| Upbit, delisting | +2.7% | −2.9% | 43% |  |
| Coinbase, delisting | +0.0% | −0.9% | 34% | −8.2% |
| Bybit, delisting | −0.3% | −4.9% | 20% | −13.4% |
| KuCoin, delisting | −0.4% | −3.5% | 18% | −13.8% |

## The data

[`data/price-after-listing.csv`](data/price-after-listing.csv), one row per exchange, event and coin:

| Column | Meaning |
|---|---|
| `exchange`, `event`, `coin` | who, `listing` or `delisting`, ticker |
| `published_utc`, `time_source` | when the notice came out, and whose clock that is |
| `price_exchange`, `price_10min_before` | where the price was read (USDT), and the price 10 minutes before the notice |
| `pct_5min`, `pct_1h`, `pct_24h`, `pct_7d`, `pct_30d` | change against that price, percent |
| `pct_first_hour_high` | highest price of the first hour, from 5 minutes before the notice |
| `notice` | the exchange's own notice |

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/cryptomarkets-cc/price-after-listing/main/data/price-after-listing.csv")
print(df[df.exchange.eq("upbit") & df.event.eq("listing")]["pct_1h"].median())
```

## How it was measured, and what it does not say

- One-minute candles in USDT from the first of Binance, OKX, Bybit and KuCoin that traded the coin 10 minutes before the notice. For a listing never the listing exchange itself.
- A coin without such a market before the notice is left out. Many coins start trading with the listing, so these are the coins that already had a price.
- Coinbase: the time its markets opened, from its status page. Binance before October 2026: the time of its Telegram post, which can be a little later than the notice.
- The move of the whole market is not subtracted. Coins are matched by ticker. Stablecoins and wrapped coins are left out.
- This is what happened, not a forecast and not advice.

Measured on 2026-12-25 by [CryptoMarkets](https://cryptomarkets.cc). Free to use with a link. Also there: [upcoming Binance listings](https://cryptomarkets.cc/listings/upcoming/binance), [upcoming Upbit listings](https://cryptomarkets.cc/listings/upcoming/upbit), [coins about to be delisted](https://cryptomarkets.cc/delistings), [free alerts](https://cryptomarkets.cc/alerts).
