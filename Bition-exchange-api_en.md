Bition-exchange-api_en
Welcome to the Bition-exchange-api wiki!
# Bition-exchange-api
## 1.Contents
* [/open/api/all_order —— Get all orders](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#1-openapiall_order--get-all-orders-including-completed-and-cancelled-ordersget)

* [/open/api/all_trade —— Get all trade history](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#2-openapiall_trade-get-all-trade-history-get)

* [/open/api/cancel_order —— Cancel an order](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#3-openapicancel_order-cancel-an-order-post)

* [/open/api/common/symbols —— Get the information and precision of all trading pairs](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#4-openapicommonsymbols-get-the-information-and-precision-of-all-trading-pairs-get)

* [/open/api/create_order —— Place an order](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#5-openapicreate_order-place-an-orderpost)

* [/open/api/get_records —— Get candlestick chart](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#6-openapiget_records-get-candlestick-chartget)

* [/open/api/get_ticker —— Get market price](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#7-openapiget_ticker-get-market-priceget)

* [/open/api/get_trades —— Get the trade history of market](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#8-openapiget_trades-get-the-trade-history-of-marketget)

* [/open/api/market_dept —— Get the depth of market](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#9-openapimarket_dept-get-the-depth-of-marketget)

* [/open/api/market —— Get the newest price of each trading pair](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#10-openapimarket-get-the-newest-price-of-each-trading-pairget)

* [/open/api/new_order —— Get the current order](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#11-openapinew_order-get-the-current-orderincluding-the-completed-and-cancelled-orderget)

* [/open/api/order_info —— Get the information of the order](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#12-openapiorder_info-get-the-information-of-the-orderget)

* [/open/api/user/account —— Get the balance of your account](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api_en#13-openapiuseraccount-get-the-balance-of-your-accountget)

## 2.Address
```https://openapi.bition.pro/exchange-open-api```

## 3.General
Signature：

The request PARMs need to be sorted by initial letters，then link all the PARMs and keyvalues as a string. At the end, add "sign=MD5(string+secretKey)"。Notice: If the value of a PARM is null, then don't add it into the string.

For example, the PARMs are:
```
{
	country = 86;
	mobile = 15882133579;
	password = 654321zz;
	time = 1516007245;
}
```
 
Sort the PARMs by initials and link the values with them：
```
string = country86mobile15882133579password654321zztime1516007278

sign=MD5(string+secretKey)
```
## 4.post (Please submit request PARMs in form format)
```
content-type:application/x-www-form-urlencoded
```

## 5.Error code
|code|description|
|:---|:---|
|0|success|
|5|order failed|
|6|amount is lower than the Minimum|
|7|amount is higher than the maximum|
|8|order cancellation failed|
|9|transaction frozen|
|13|program error|
|19|insufficient balance|
|22|order is not exist|
|23|transaction amount is missing|
|24|transaction price is missing|
|100001|system exception|
|100002|system update|
|100004|the request PARM is invalid|
|100005|the signature of PARM is invalid|
|100007|invalid IP address|
|110002|unknown currency code|

## 6.Symbol of trading pairs (symbol)

|Currency|BTC Trading zone|USDT Trading zone|ETH Trading zone|
|:---|:---|:---|:---|
|btc|-|btcusdt|-|
|eth|ethbtc|ethusdt|-|
|mvp|mvpbtc|mvpusdt|mvpeth|
|ht|htbtc|htusdt|hteth|

## 7.API
### 1) /open/api/all_order —— Get all orders, including completed and cancelled orders.(get)
|PARMs|Type|Description|
|:---|:---|:---|
|symbol|Required|Symbol，For example: ethbtc. See the table "Symbol of trading pairs"|
|pageSize|Optional|size of pages|
|page|Optional|page number|
|api_key|Required|api_key|
|time|Required|timestamp|
|sign|Required|signature|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0 failed|
|data|the example is as below||
```
{
    "count":10,
    "orderList":[
        {
            "side":"BUY",
            "total_price":"0.10000000",
            "created_at":1510993841000,
            "avg_price":"0.10000000",
            "countCoin":"btc",
            "source":1,
            "type":1,
            "side_msg":"买入",
            "volume":"1.000",
            "price":"0.10000000",
            "source_msg":"WEB",
            "status_msg":"完全成交",
            "deal_volume":"1.00000000",
            "id":424,
            "remain_volume":"0.00000000",
            "baseCoin":"eth",
            "tradeList":[
                {
                    "volume":"1.000",
                    "feeCoin":"BTB",
                    "price":"0.10000000",
                    "fee":"0.16431104",
                    "ctime":1510996571195,
                    "deal_price":"0.10000000",
                    "id":306,
                    "type":"买入"
                }
            ],
            "status":2
        },
        {
            "side":"SELL",
            "total_price":"0.09900000",
            "created_at":1510993715000,
            "avg_price":"0.10000000",
            "countCoin":"btc",
            "source":1,
            "type":1,
            "side_msg":"卖出",
            "volume":"1.000",
            "price":"0.09900000",
            "source_msg":"WEB",
            "status_msg":"完全成交",
            "deal_volume":"1.00000000",
            "id":423,
            "remain_volume":"0.00000000",
            "baseCoin":"eth",
            "tradeList":[
                {
                    "volume":"1.000",
                    "feeCoin":"BTB",
                    "price":"0.10000000",
                    "fee":"0.16597075",
                    "ctime":1510993723973,
                    "deal_price":"0.10000000",
                    "id":261,
                    "type":"卖出"
                }
            ],
            "status":2
        }
    ]
}
```
### 2) /open/api/all_trade Get all trade history (get)
|PARMs|Type|Description|
|:---|:---|:---|
|symbol|Required|Symbol，For example: ethbtc. See the table "Symbol of trading pairs"|
|pageSize|Optional|size of pages|
|page|Optional|page number|
|api_key|Required|api_key|
|time|Required|timestamp|
|sign|Required|signature|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|the example is as below||
```
{
    "count":22,
    "resultList":[
            {
                    "volume":"1.000",
                    "side":"BUY",
                    "feeCoin":"BTB",
                    "price":"0.10000000",
                    "fee":"0.16431104",
                    "ctime":1510996571195,
                    "deal_price":"0.10000000",
                    "id":306,
                    "type":"买入"
            },
            {
                "volume":"0.850",
                "side":"BUY",
                "feeCoin":"BTB",
                "price":"0.10000000",
                "fee":"0.13966438",
                "ctime":1510996571190,
                "deal_price":"0.08500000",
                "id":305,
                "type":"买入"
            },
            {
                "volume":"0.010",
                "side":"BUY",
                "feeCoin":"BTB",
                "price":"0.10000000",
                "fee":"0.00164311",
                "ctime":1510995560344,
                "deal_price":"0.00100000",
                "id":291,
                "type":"买入"
            },
            {
                "volume":"0.010",
                "side":"BUY",
                "feeCoin":"BTB",
                "price":"0.10000000",
                "fee":"0.00164311",
                "ctime":1510995560338,
                "deal_price":"0.00100000",
                "id":290,
                "type":"买入"
            },
            {
                "volume":"0.010",
                "side":"BUY",
                "feeCoin":"BTB",
                "price":"0.10000000",
                "fee":"0.00164311",
                "ctime":1510995560331,
                "deal_price":"0.00100000",
                "id":289,
                "type":"买入"
            },
            {
                "volume":"0.010",
                "side":"BUY",
                "feeCoin":"BTB",
                "price":"0.10000000",
                "fee":"0.00164311",
                "ctime":1510995555323,
                "deal_price":"0.00100000",
                "id":288,
                "type":"买入"
            }
	    ...
        ]
}
```
### 3) /open/api/cancel_order Cancel an order (post)
|PARMs|Type|Description|
|:---|:---|:---|
|order_id|Required|Order ID|
|symbol|Required|Symbol，For example: ethbtc. See the table "Symbol of trading pairs"|
|api_key|Required|api_key|
|time|Required|timestamp|
|sign|Required|signature|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|""||

### 4) /open/api/common/symbols Get the information and precision of all trading pairs (get)
|PARMs|Type|Decription|
|:---|:---|:---|
|Null|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|the example is as below||
```
{
	"code": "0",
	"msg": "suc",
	"data": [{
		"symbol": "ethbtc",
		"count_coin": "BTC",
		"amount_precision": 3,
		"base_coin": "ETH",
		"price_precision": 6
	}, {
		"symbol": "btcusdt",
		"count_coin": "USDT",
		"amount_precision": 4,
		"base_coin": "BTC",
		"price_precision": 2
	}, {
		"symbol": "ethusdt",
		"count_coin": "USDT",
		"amount_precision": 4,
		"base_coin": "ETH",
		"price_precision": 2
	}, {
		"symbol": "mvpusdt",
		"count_coin": "USDT",
		"amount_precision": 3,
		"base_coin": "MVP",
		"price_precision": 6
	}, {
		"symbol": "mvpeth",
		"count_coin": "ETH",
		"amount_precision": 3,
		"base_coin": "MVP",
		"price_precision": 8
	}, {
		"symbol": "wicceth",
		"count_coin": "ETH",
		"amount_precision": 2,
		"base_coin": "WICC",
		"price_precision": 8
	}]
}
```
### 5) /open/api/create_order Place an order(post)
|PARMs|Type|Description|
|:---|:---|:---|
|side|Required|BUY or SELL|
|type|Required|Type of order，1:limit order、2:market order|
|volume|Required|Volume（multi-meaning，reused code）;<br>type=1:means total number;<br>type=2:means total price when buying，means total number when selling.|
|price|Optional|price of order：type=2：not required|
|symbol|Required|Symbol，For example: ethbtc. See the table "Symbol of trading pairs"|
|fee_is_user_exchange_coin|Optional|0，when platform coin is listing, this PARM indicates whether to use the platform coin to pay the fee，0.No，1.Yes|
|api_key|Required|api_key|
|time|Required|timestamp|
|sign|Required|signature|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|{“order_id”:123123}|return orderID|

### 6) /open/api/get_records Get candlestick chart(get)
|PARMs|Type|Description|
|:---|:---|:---|
|symbol|Required|Symbol，For example: ethbtc. See the table "Symbol of trading pairs"|
|period|Required|the unit is minutes. 1 minute=1，1 day=1440|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|the example is as below|

```
{
	"code": "0",
	"msg": "suc",
	"data": [
		[1536293520, 6482.23000000, 6485.29000000, 6482.23000000, 6485.29000000, 0.00060000],
		//timestamp,open，high，low，close，Volume
		[1536293580, 6485.73000000, 6486.90000000, 6485.73000000, 6486.90000000, 0.00070000],
		[1536293640, 6483.64000000, 6485.13000000, 6483.64000000, 6485.13000000, 0.00080000],
		[1536293700, 6485.51000000, 6488.20000000, 6485.51000000, 6488.20000000, 0.00110000],
		[1536293760, 6488.52000000, 6488.66000000, 6488.52000000, 6488.66000000, 0.00070000],
		...
		[1536308820, 6442.16000000, 6446.02000000, 6442.16000000, 6443.29000000, 0.00090000],
		[1536308880, 6444.56000000, 6444.56000000, 6443.78000000, 6443.78000000, 0.00050000],
		[1536308940, 6443.36000000, 6443.54000000, 6443.36000000, 6443.54000000, 0.00050000],
		[1536309000, 6446.42000000, 6451.19000000, 6446.42000000, 6450.56000000, 0.00040000],
	]
}
```
### 7) /open/api/get_ticker Get market price(get)
|PARMs|Type|Description|
|:---|:---|:---|
|symbol|Required|Symbol，For example: ethbtc. See the table "Symbol of trading pairs"|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|the example is as below||

```
{
    "high": 1.12,
    "vol": 7232.26315789,//Volume
    "last": 173.60263169,
    "low": 0.01,
    "buy": "0.01000000",//Bid1
    "sell": "1.12345680",//Ask1
    "time": 1514466455542
}
```
### 8) /open/api/get_trades Get the trade history of market(get)
|PARMs|Type|Description|
|:---|:---|:---|
|symbol|Required|Symbol，For example: ethbtc. See the table "Symbol of trading pairs"|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|the example is as below||
```
[
    {
        "amount": 0.55,//Volume
        "price": 0.18519949,//trading price
        "id": 447121,
        "type": "buy"//type, buy or sell
    },
    {
        "amount": 16.45,
        "price": 0.18335468,
        "id": 447120,
        "type": "buy"
    },
    {
        "amount": 2.92,
        "price": 0.183324003,
        "id": 447118,
        "type": "sell"
    }
]
```
### 9) /open/api/market_dept Get the depth of market(get)
|PARMs|Type|Description|
|:---|:---|:---|
|symbol|Required|Symbol，For example: ethbtc. See the table "Symbol of trading pairs"|
|type|Required|Depth type，step0，step1，step2|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|the example is as below||
```
{
    "tick":{
        "asks":[//ask(selling)
            {22112.22,0.9332},
            {22112.21,0.2},
            {22112.21,0.2},
            {22112.21,0.2},
            {22112.21,0.2},
        ],
        "bids":[//bid(buying)
            {22111.22,0.9332},
            {22111.21,0.2},
            {22112.21,0.2},
            {22112.21,0.2},
            {22112.21,0.2},
        ]
    }
}
```

### 10) /open/api/market Get the newest price of each trading pair(get)

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|the example is as below||
```
{
	'btcusdt': 6487.07,
	'mvpeth': 6.878e-05,
	'hteth': 0.00765646,
	'rwcteth': 0.01,
	'miceth': 3.5e-06,
	'htbtc': 0.00027066,
	'bnbbtc': 0.0015624,
	'mvpusdt': 0.015634,
	'wicceth': 0.0008035,
	'ethbtc': 0.035293,
	'bnbeth': 0.044306,
	'micbtc': 3.6e-07,
	'ethusdt': 228.9
}
```
### 11) /open/api/new_order Get the current order，including the completed and cancelled order(get)

|PARMs|Type|Description|
|:---|:---|:---|
|symbol|Required|Symbol，For example: ethbtc. See the table "Symbol of trading pairs"|
|pageSize|Optional|size of pages|
|page|Optional|page number|
|api_key|Required|api_key|
|time|Required|timestamp|
|sign|Required|signature|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|the example is as below||
```
{
    "count": 10,
    "resultList": [
        {
            "side": "BUY",
            "total_price": "0.10000000",
            "created_at": 1510993841000,
            "avg_price": "0.10000000",
            "countCoin": "btc",
            "source": 1,
            "type": 1,
            "side_msg": "买入",
            "volume": "1.000",
            "price": "0.10000000",
            "source_msg": "WEB",
            "status_msg": "完全成交",
            "deal_volume": "1.00000000",
            "id": 424,
            "remain_volume": "0.00000000",
            "baseCoin": "eth",
            "tradeList": [
                {
                    "volume": "1.000",
                    "feeCoin": "BTB",
                    "price": "0.10000000",
                    "fee": "0.16431104",
                    "ctime": 1510996571195,
                    "deal_price": "0.10000000",
                    "id": 306,
                    "type": "买入"
                }
            ],
            "status": 2
        },
        {
            "side": "SELL",
            "total_price": "0.09900000",
            "created_at": 1510993715000,
            "avg_price": "0.10000000",
            "countCoin": "btc",
            "source": 1,
            "type": 1,
            "side_msg": "卖出",
            "volume": "1.000",
            "price": "0.09900000",
            "source_msg": "WEB",
            "status_msg": "完全成交",
            "deal_volume": "1.00000000",
            "id": 423,
            "remain_volume": "0.00000000",
            "baseCoin": "eth",
            "tradeList": [
                {
                    "volume": "1.000",
                    "feeCoin": "BTB",
                    "price": "0.10000000",
                    "fee": "0.16597075",
                    "ctime": 1510993723973,
                    "deal_price": "0.10000000",
                    "id": 261,
                    "type": "卖出"
                }
            ],
            "status": 2
        }
    ]
}
```
### 12) /open/api/order_info Get the information of the order(get)
|PARMs|Type|Description|
|:---|:---|:---|
|order_id|Required|orderID|
|symbol|Required|Symbol，For example: ethbtc. See the table "Symbol of trading pairs"|
|api_key|Required|api_key|
|time|Required|timestamp|
|sign|Required|signature|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|the example is as below||
```
{
    "order_info":{
        "id":343,
        "side":"sell",
        "side_msg":"卖出",
        "created_at":"09-2212:22",
        "price":222.33,
        "volume":222.33,
        "deal_volume":222.33,
        "total_price":222.33,
        "fee":222.33,
        "age_price":222.33
    }，
    "trade_list":[
        {
            "id":343,
            "created_at":"09-22 12:22",
            "price":222.33,
            "volume":222.33,
            "deal_price":222.33,
            "deal_fee":222.33
        },
        {
            "id":345,
            "created_at":"09-22 12:22",
            "price":222.33,
            "volume":222.33,
            "deal_price":222.33,
            "deal_fee":222.33
        }
    ]
}
```

### 13) /open/api/user/account Get the balance of your account(get)
|PARMs|Type|Description|
|:---|:---|:---|
|api_key|Required|api_key|
|time|Required|timestamp|
|sign|Required|signature|

Response:

|Key|Example|Description|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0failed|
|data|the example is as below||
```
{
    "total_asset": 432323.23, //Total assets
    "coin_list": [
        {
            "coin": "btc",
            "normal": 3.233,//Balance
            "locked": 0.233,//Frozen funds
            "btcValuatin": 3.233 //Valuation in BTC
        },
        {
            "coin": "eth",
            "normal": 3.233,
            "locked": 3.233,
            "btcValuatin": 0.312
        }
    ]
}
```


