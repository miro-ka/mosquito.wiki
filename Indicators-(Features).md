# Indicators / Features
Below is a code sample of implementation Financial Indicators which can be used directly or as an input feature for your ML strategy. Indicators, should be placed and used under the **calculate** function in your strategy.

## Initial Tips & Tricks

### Getting dataset for your pair

Get dataset for your desired pair
```
df = look_back.loc[look_back['pair'] == pair].sort_values('date')
```

### Get desired values from dataset
```
close = df['close'].values
volume = df['volume'].values
```



## Indicators



