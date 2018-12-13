# REST_API_Reference

 1、ticker  
 2、the market price  
 3、the market depth    
 4、the latest transaction record     
 5、K-line   
 6、the transaction to the information   


## 1、ticker
### Request
GET https://www.purcow.io/api/v1/tickers  
### Response 
``` 
{
"timestamp":"1514736000000", "ticker":[{
"symbol": "ltc_btc",
"buy":"33.15",
"high":"34.15",
"last":"33.15",
"low":"32.05",
"sell":"33.16", "vol":"10532696.39199642"
},
{
"symbol": "btc_usdt", "high": "7740.0000",
"vol": "26564.4641",
"last": "7731.6521",
"low": "7342.0000",
"buy": "7731.6521",
"sell": "7740.2934"
}]
}
```

### Return value description

timestamp: server time when returning data  
symbol: transaction pair  
buy: buy one price  
high: the highest price in the last 24 hours  
last: Latest transaction price  
low: the lowest price in the last 24 hours  
sell: sell one price  
vol: Last 24 hours volume  


## 2、the market price
###  Request
GET https://www.purcow.io/api/v1/tickers?symbol=ltc_btc  

 **parm：**  

| name | description |
|---|--|
| symbol   | symbol name |

###  Response 
``` 
{
"timestamp":"1514736000000", "ticker":{
"buy":"33.15",
"high":"34.15",
"last":"33.15",
"low":"32.05",
"sell":"33.16", "vol":"10532696.39199642"
}
}

```

### Return value description

timestamp: server time when returning data  
buy: buy one price    
high: the highest price in the last 24 hours    
last: Latest transaction price    
low: the lowest price in the last 24 hours    
sell: sell one price    
vol: Last 24 hours volume    

## 3、the depth api   
###  Request
GET https://www.purcow.io/api/v1/depth?symbol=ltc_btc&size=20  
 **parm：**  

| name | description |
|---|--|
| symbol   | symbol name |
| size   | list amount |

### Response 
Response data: 
1)Buyer depth (price + quantity) (sorted by price in descending order, the first one is to buy one)  
2)Seller depth (price + quantity) (sorted by price in ascending order, the first is to sell one)  

```
{
"asks": [
[787.27, 0.02],
[788.43, 0.036],
[788.99, 0.042],
[789.68, 0.018],
[792, 5]
],
"bids": [
[787.1, 0.35],
[787, 12.071],
[786.5, 0.014],
[786.2, 0.38],
[786, 3.217],
[785.3, 5.322],
[785.04, 5.04]
]
}
```

### Return value description

Asks : seller depth [[price, quantity], ···]  
Bids : buyer depth [[price, quantity], ···]  


## 4、the latest transaction record  

###  Request
GET https://www.purcow.io/api/v1/trades?symbol=ltc_btc&size=50 
  
 **parm：**  

| name | description |
|---|--|
| symbol   | symbol name |
| size   | list amount |

###  Response

```
[
{
"timestamp": "1532345862000",
"price": 787.71,
"amount": 0.003,
"side": "sell"
},
{
"timestamp": "1532345852000",
"price": 787.65,
"amount": 0.001,
"side": "sell"
},
{
"timestamp": "1532345752000",
"price": 787.5,
"amount": 0.091,
"side": "buy"
}
]
```

### Return value description    
timestamp: trading time  
price: transaction price  
amount: number of transactions  
side: buy/sell (transaction direction)  

## 5、the K line   
 the period is one minute, returning the latest K line data in descending order of time

### Request
GET https://www.purcow.io/api/v1/kline?symbol=ltc_btc&type=1min&size=100  
 **parm：**  

| name | description |
|---|--|
| symbol   | symbol name |
| size   | list amount |
| type   | kline type |

### Response
```
[
 [
 1532655360000,
 2339.11,
 2383.15,
 2322,
 2369.85,
 83850.06
 ],
 [
 1532655300000,
 2370.16,
 2380,
 2352,
 2367.37,
 17259.83
 ]
]
```

### Return value description
```
[
1532655300000, timestamp
2370.16, open
2380, high
2352, low
2367.37, closed
17259.83 trading volume
]
```

## 6、transaction to information  


### Request
GET https://www.purcow.io/api/v1/exchangeInfo
### Response
```
[
{
"symbol": "eth_btc",
"status": "trading",
"baseAsset": "eth",
"baseAssetPrecision": 8,
"quoteAsset": "btc",
"quoteAssetPrecision": 8,
},
{
 "symbol": "btc_usdt",
"status": "trading",
"baseAsset": "btc",
"baseAssetPrecision": 8,
"quoteAsset": "usdt",
"quoteAssetPrecision": 8,
}
]
```

### Return value description
symbol: transaction pair  
status: transaction pair status  
baseAsset: base currency  
baseAssetPrecision: base currency precision  
quoteAsset: quoted currency  
quoteAssetPrecision: Pricing Currency Accuracy  