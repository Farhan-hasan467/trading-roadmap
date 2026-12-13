# 📉 EMA Guide

The Exponential Moving Average (EMA) is an average of price that gives more weight to recent candles.

**Formula:** EMA = (Close − previous EMA) × k + previous EMA, where k = 2 ÷ (period + 1)

## Common periods

| EMA | Often used for |
|---|---|
| 20 | Short-term momentum |
| 50 | Medium-term trend |
| 200 | Long-term trend |

## Ways to read it

- Price above a rising EMA suggests an uptrend
- Price below a falling EMA suggests a downtrend
- A flat EMA with price crossing it often means a ranging market

## Limits

EMA is built from past prices, so it lags. It can give many false signals in a range. Test your rules on a demo account before using them.
