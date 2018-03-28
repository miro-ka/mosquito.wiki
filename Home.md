Welcome to the mosquito wiki!

## Q&A
**Q: Backtest simulation takes too long time. Is there anything I can do to speed it up?**

A: Try to create following index in your mongodb (mosquito)

```
# 1) Login to mongo
mongo

# 2) Select mosquito collection
use mosquito

# 3) Create indexes for ticker and trades tables
db.ticker.createIndex({ date: 1, exchange: 1, pair:1 })
db.trades.createIndex({ date: 1, exchange: 1, pair:1 })

```

## References

### Strategies
* [Heikin Ashi Trading Strategy](http://www.humbletraders.com/wp-content/uploads/2016/11/heikin-ashi-trading-strategy.pdf)
* [9 profitable intra-day forex trading strategies](http://www.humbletraders.com/day-trading-strategies/)
* [RSI](http://www.humbletraders.com/rsi-indicator-trading-strategy/)


### AI

* [Deep Learning the Stock Market by Tal Perry](https://medium.com/@TalPerry/deep-learning-the-stock-market-df853d139e02)