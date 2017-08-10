Welcome to the mosquito wiki!

## Q&A
**Q: Backtest simulation takes too long time. Is there anything I can do to speed it up?**

A: Try to create following index in your mongodb (mosquito)

```
db.ticker.createIndex({ date: 1, exchange: 1, pair:1 })
```

## References

### ai

* [Deep Learning the Stock Market by Tal Perry](https://medium.com/@TalPerry/deep-learning-the-stock-market-df853d139e02)