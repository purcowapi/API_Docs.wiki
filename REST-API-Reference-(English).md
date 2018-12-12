# REST_API_Reference

 1、the market interface  
 2、the depth interface   
 3、the latest transaction record interface   
 4、K-line interface  
 5、the transaction to the information interface 


## 1、the market interface
### # Request
GET https://www.purcow.io/api/v1/tickers  
### # Response 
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