****
### websocket 接口协议
**url:** `wss://www.purcow.io/wss`
#### K线

**参数**：

|字段名|含义|
|---|--|
|from |业务类型(purcow_kline k线, purcow_trade 交易数据)|
|symbol|交易对（大写，交易币+下划线+基础币）
|resolution|K线类型（1,5,15,30...,分钟数）
|start|开始时间戳（历史k线接口最后一条时间戳）


**返回**

***注意***：可能一次返回两条k线

    [
      [
        1533116100000,    #k线时间戳
        567.362,          #交易量
        425.51,           #收盘价
        425.69,           #最高
        424.67,           #最低
        425.08            #开盘价
        ],
    ]


#### 交易相关数据（深度，最新成交，交易对信息）

**参数**：

|字段名|含义|
|---|--|
|from |业务类型(purcow_kline k线, purcow_trade 交易数据)|
|symbol|交易对（大写，交易币+下划线+基础币）

**返回**

    {
      "currencyList":[$currencyInfo,],
      "depth":[$depthData,],
      "trade":[$trade],
    }

    currencyInfo:
    {
      "currency_mark": "BQT",               #币种名称
      "tradeinfo": {                        #当前币种对应基础币的信息
          "ETH": {                          #基础币种名称
              "new_price": "0.00024940",    #最新价格
              "shift2rmb": "0.67",          #对人民币的价格
              "24H_change_rate": "0.16",    #一天变化率
              "max_price": "0.00024940",    #最高价
              "min_price": "0.00024900",    #最低价
              "24H_done_num": "1916095.32", #最高价
          }
      }
    }

### 公用对象

    depthData：
    {
      "buy": [
              {
                "surplus": "0.009",         #交易量
                "price": "423.11",          #价格
                "money": "3.80799000",      #交易总金额
                "rate": "0.000214"          #占比（深度图，比例条）
              },
          ],
      "sell": [
                {
                  "surplus": "0.100",
                  "price": "416.84",
                  "money": "41.68400000",
                  "rate": "0.657087"
                },
              ]
    }

    trade：
    {
      "trade_time": 1533204104,           #交易时间戳
      "num": "9.303",                     #交易数量
      "price": "421.14",                  #交易价格
      "type": "buy"                       #交易类型（buy,sell)
    }

    userOrder:
    {
      "price": "463.18000000",
      "num": "11.00000000",               #委托数量
      "trade_num": "0.00000000",          #成交数量
      "type": "buy",                      #委托类型：buy,sell
      "add_time": "1532337513",
      "status": "-1",                     #'0是挂单，1是部分成交,2成交， -1撤销，-2挂单处理中，-3撤单处理中',
      "jobid": "e8fa6d90b0418b60e117c8a107e7d42f",
      "surplus": "11.00000000",         #剩余数量
      "tradepair": "ETH/USDT"
    }
    