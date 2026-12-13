# EMA Pullback (Practice Example)

> This is an **untested** example for learning. Backtest and demo trade it before judging it.

## Buy rules
1. On H1, price is above a rising 50 EMA
2. On M5, price pulls back to the 20 EMA
3. A bullish candle closes back above the 20 EMA
4. Stop loss goes below the pullback low
5. Target is twice the stop distance

## Sell rules
Use the opposite conditions.

## Skip when
- The 50 EMA is flat
- Major news is close
- Your daily loss limit is reached
