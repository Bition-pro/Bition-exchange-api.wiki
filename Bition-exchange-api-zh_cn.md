# Bition币选中文API文档
## 1.目录
* [/open/api/all_order](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#1-openapiall_order--%E8%8E%B7%E5%8F%96%E5%85%A8%E9%83%A8%E5%A7%94%E6%89%98%E5%8C%85%E6%8B%AC%E5%B7%B2%E6%88%90%E4%BA%A4%E5%92%8C%E5%B7%B2%E5%8F%96%E6%B6%88get) —— 获取全部委托

* [/open/api/all_trade](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#2-openapiall_trade-%E8%8E%B7%E5%8F%96%E5%85%A8%E9%83%A8%E6%88%90%E4%BA%A4%E8%AE%B0%E5%BD%95-get) —— 获取全部成交记录

* [/open/api/cancel_order](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#3-openapicancel_order-%E5%8F%96%E6%B6%88%E5%A7%94%E6%89%98%E5%8D%95-post) —— 取消挂单

* [/open/api/common/symbols](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#4-openapicommonsymbols-%E6%9F%A5%E8%AF%A2%E7%B3%BB%E7%BB%9F%E6%94%AF%E6%8C%81%E7%9A%84%E6%89%80%E6%9C%89%E4%BA%A4%E6%98%93%E5%AF%B9%E5%8F%8A%E7%B2%BE%E5%BA%A6get) —— 查询系统支持的所有交易对及精度

* [/open/api/create_order](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#5-openapicreate_order-%E5%88%9B%E5%BB%BA%E8%AE%A2%E5%8D%95post) —— 下单

* [/open/api/get_records](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#6-openapiget_records-%E8%8E%B7%E5%8F%96k%E7%BA%BF%E6%95%B0%E6%8D%AEget) —— 获取K线

* [/open/api/get_ticker](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#7-openapiget_ticker-%E8%8E%B7%E5%8F%96%E5%BD%93%E5%89%8D%E8%A1%8C%E6%83%85get) —— 获取当前行情

* [/open/api/get_trades](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#8-openapiget_trades-%E8%8E%B7%E5%8F%96%E5%B8%82%E5%9C%BA%E6%88%90%E4%BA%A4%E8%AE%B0%E5%BD%95get) —— 获取市场成交记录

* [/open/api/market_dept](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#9-openapimarket_dept-%E6%9F%A5%E8%AF%A2%E4%B9%B0%E5%8D%96%E7%9B%98%E6%B7%B1%E5%BA%A6get) —— 查询买卖盘深度

* [/open/api/market](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#10-openapimarket-%E8%8E%B7%E5%8F%96%E5%90%84%E4%B8%AA%E5%B8%81%E5%AF%B9%E7%9A%84%E6%9C%80%E6%96%B0%E6%88%90%E4%BA%A4%E4%BB%B7get) —— 获取各个交易对的最新成交价

* [/open/api/new_order](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#11-openapinew_order-%E8%8E%B7%E5%8F%96%E5%BD%93%E5%89%8D%E5%A7%94%E6%89%98%E5%8C%85%E6%8B%AC%E6%9C%AA%E6%88%90%E4%BA%A4%E5%92%8C%E6%AD%A3%E5%9C%A8%E6%88%90%E4%BA%A4%E7%9A%84%E5%A7%94%E6%89%98get) —— 获取当前委托

* [/open/api/order_info](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#12-openapiorder_info-%E8%8E%B7%E5%8F%96%E8%AE%A2%E5%8D%95%E8%AF%A6%E6%83%85get) —— 获取订单详情

* [/open/api/user/account](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#13-openapiuseraccount-%E8%B5%84%E4%BA%A7%E4%BD%99%E9%A2%9Dget) —— 获取资产信息

* [/open/api/get_allticker](https://github.com/Bition-pro/Bition-exchange-api/wiki/Bition-exchange-api-zh_cn#14-openapiget_allticker-%E8%8E%B7%E5%8F%96%E6%89%80%E6%9C%89%E8%A1%8C%E6%83%85%E4%BF%A1%E6%81%AFget) —— 获取所有行情信息

## 2.地址
```https://openapi.bition.pro/exchange-open-api```

## 3.通用规则
签名：

请求参数按照首字母排序，然后以keyvalue的形式拼接成字符串string，最后sign=MD5(string+secretKey)。注意：如果请求参数中value为NULL的情况，则在拼接字符串时不计入签名字符串。

例如：参数如下：
```
{
	country = 86;
	mobile = 15882133579;
	password = 654321zz;
	time = 1516007245;
}
```
 
按照参数首字母排序拼接后：
```
string = country86mobile15882133579password654321zztime1516007278

sign=MD5(string+secretKey)
```
## 4.post请求参数采用表单格式提交数据
```
content-type:application/x-www-form-urlencoded
```

## 5.错误码
|错误码|说明|
|:---|:---|
|0|成功|
|5|下单失败|
|6|数量小于最小值|
|7|数量大于最小值|
|8|订单取消失败|
|9|交易被冻结|
|13|程序错误|
|19|余额不足|
|22|订单不存在|
|23|缺少交易数量参数|
|24|缺少交易价格参数|
|100001|系统异常|
|100002|系统升级|
|100004|请求参数不合法|
|100005|参数签名错误|
|100007|非法IP|
|110002|未知币种代号|

## 市场标记(symbol)

|虚拟币|BTC交易区|USDT交易区|ETH交易区|
|:---|:---|:---|:---|
|btc|-|btcusdt|-|
|eth|ethbtc|ethusdt|-|
|mvp|mvpbtc|mvpusdt|mvpeth|
|ht|htbtc|htusdt|hteth|

## 6.API
### 1) /open/api/all_order —— 获取全部委托，包括已成交和已取消(get)
|参数|填写类型|说明|
|:---|:---|:---|
|symbol|必填|市场标记，例如：ethbtc。见文档最后表一|
|pageSize|选填|页面大小|
|page|选填|页码|
|api_key|必填|api_key|
|time|必填|时间戳|
|sign|必填|签名|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下||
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
### 2) /open/api/all_trade 获取全部成交记录 (get)
|参数|填写类型|说明|
|:---|:---|:---|
|symbol|必填|市场标记，例如：ethbtc。见文档最后表一|
|pageSize|选填|页面大小|
|page|选填|页码|
|api_key|必填|api_key|
|time|必填|时间戳|
|sign|必填|签名|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下||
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
### 3) /open/api/cancel_order 取消委托单 (post)
|参数|填写类型|说明|
|:---|:---|:---|
|order_id|必填|订单ID|
|symbol|必填|市场标记，例如：ethbtc。见文档最后表一|
|api_key|必填|api_key|
|time|必填|时间戳|
|sign|必填|签名|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|""||

### 4) /open/api/common/symbols 查询系统支持的所有交易对及精度(get)
|参数|填写类型|说明|
|:---|:---|:---|
|无|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下||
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
### 5) /open/api/create_order 创建订单(post)
|参数|填写类型|说明|
|:---|:---|:---|
|side|必填|买卖方向BUY、SELL|
|type|必填|挂单类型，1:限价委托、2:市价委托|
|volume|必填|购买数量（多义，复用字段）;<br>type=1:表示买卖数量;<br>type=2:买则表示总价格，卖表示总个数。|
|price|选填|委托单价：type=2：不需要此参数|
|symbol|必填|市场标记，例如：ethbtc。见文档最后表一|
|fee_is_user_exchange_coin|选填|0，当开放平台币时，此参数表示是否使用用平台币支付手续费，0否，1是|
|api_key|必填|api_key|
|time|必填|时间戳|
|sign|必填|签名|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|{“order_id”:123123}|成功返回交易ID|

### 6) /open/api/get_records 获取K线数据(get)
|参数|填写类型|说明|
|:---|:---|:---|
|symbol|必填|市场标记，例如：ethbtc。见文档最后表一|
|period|必填|单位为分钟，比如1分钟则为1，一天则为1440|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下|

```
{
	"code": "0",
	"msg": "suc",
	"data": [
		[1536293520, 6482.23000000, 6485.29000000, 6482.23000000, 6485.29000000, 0.00060000],
		//时间戳,开盘价，最高价，最低价，收盘价，成交量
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
### 7) /open/api/get_ticker 获取当前行情(get)
|参数|填写类型|说明|
|:---|:---|:---|
|symbol|必填|市场标记，例如：ethbtc。见文档最后表一|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下||

```
{
    "high": 1.12,//最高值
    "vol": 7232.26315789,//交易量
    "last": 173.60263169,//最新成交价
    "low": 0.01,//最低值
    "buy": "0.01000000",//买一价
    "sell": "1.12345680",//卖一价
    "time": 1514466455542
}
```
### 8) /open/api/get_trades 获取市场成交记录(get)
|参数|填写类型|说明|
|:---|:---|:---|
|symbol|必填|市场标记，例如：ethbtc。见文档最后表一|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下||
```
[
    {
        "amount": 0.55,//成交量
        "price": 0.18519949,//成交价
        "id": 447121,
        "type": "buy"//买卖type，买为buy，买sell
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
### 9) /open/api/market_dept 查询买卖盘深度(get)
|参数|填写类型|说明|
|:---|:---|:---|
|symbol|必填|市场标记，例如：ethbtc。见文档最后表一|
|type|必填|深度类型，step0，step1，step2|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下||
```
{
    "tick":{
        "asks":[//卖盘
            {22112.22,0.9332},
            {22112.21,0.2},
            {22112.21,0.2},
            {22112.21,0.2},
            {22112.21,0.2},
        ],
        "bids":[//买盘
            {22111.22,0.9332},
            {22111.21,0.2},
            {22112.21,0.2},
            {22112.21,0.2},
            {22112.21,0.2},
        ]
    }
}
```

### 10) /open/api/market 获取各个币对的最新成交价(get)

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下||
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
### 11) /open/api/new_order 获取当前委托，包括未成交和正在成交的委托(get)

|参数|填写类型|说明|
|:---|:---|:---|
|symbol|必填|市场标记，例如：ethbtc。见文档最后表一|
|pageSize|选填|页面大小|
|page|选填|页码|
|api_key|必填|api_key|
|time|必填|时间戳|
|sign|必填|签名|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下||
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
### 12) /open/api/order_info 获取订单详情(get)
|参数|填写类型|说明|
|:---|:---|:---|
|order_id|必填|订单ID|
|symbol|必填|市场标记，例如：ethbtc。见文档最后表一|
|api_key|必填|api_key|
|time|必填|时间戳|
|sign|必填|签名|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下||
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

### 13) /open/api/user/account 资产余额(get)
|参数|填写类型|说明|
|:---|:---|:---|
|api_key|必填|api_key|
|time|必填|时间戳|
|sign|必填|签名|

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下||
```
{
    "total_asset": 432323.23, //总资产
    "coin_list": [
        {
            "coin": "btc",
            "normal": 3.233,//余额账户
            "locked": 0.233,//冻结账户
            "btcValuatin": 3.233 //BTC估值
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

### 14) /open/api/get_allticker 获取所有行情信息(get)

返回

|字段|实例|说明|
|:---|:---|:---|
|code|0||
|msg|"suc"|code>0失败|
|data|如下||
```
{
	"code": "0",
	"msg": "suc",
	"data": {
		"date": 1539848798439,
		"ticker": [{
			"symbol": "ethbtc",
			"high": 0.03181600,
			"vol": 53.72000000,
			"last": 0.0316510000000000,
			"low": 0.03150100,
			"buy": "0.031621",
			"sell": "0.031694",
			"rose": -0.00267834
		}, {
			"symbol": "btcusdt",
			"high": 6783.15000000,
			"vol": 0.67600000,
			"last": 6738.4000000000000000,
			"low": 6683.88000000,
			"buy": "6734.57",
			"sell": "6742.63",
			"rose": -0.00313922
		}, {
			"symbol": "ethusdt",
			"high": 215.46000000,
			"vol": 37.88920000,
			"last": 213.2700000000000000,
			"low": 210.51000000,
			"buy": "213.09",
			"sell": "213.54",
			"rose": -0.00513131
		}, {
			"symbol": "mvpusdt",
			"high": 0.01511800,
			"vol": 45937.80700000,
			"last": 0.0148530000000000,
			"low": 0.01348200,
			"buy": "0.014768",
			"sell": "0.014939",
			"rose": 0.06771619
		}, {
			"symbol": "mvpeth",
			"high": 0.00007075,
			"vol": 10643184.93700000,
			"last": 0.0000696200000000,
			"low": 0.00006395,
			"buy": "0.00006960",
			"sell": "0.00006965",
			"rose": 0.07289258
		}, {
			"symbol": "wicceth",
			"high": 0.00131997,
			"vol": 76457.64000000,
			"last": 0.0010813200000000,
			"low": 0.00086779,
			"buy": "0.00065761",
			"sell": "0.00149498",
			"rose": -0.02639042
		}, {
			"symbol": "hteth",
			"high": 0.00783640,
			"vol": 10036.06000000,
			"last": 0.0077406700000000,
			"low": 0.00772429,
			"buy": "0.00772027",
			"sell": "0.00776762",
			"rose": 0.00060367
		}, {
			"symbol": "htbtc",
			"high": 0.00024769,
			"vol": 10051.78000000,
			"last": 0.0002451600000000,
			"low": 0.00024423,
			"buy": "0.00024452",
			"sell": "0.00024546",
			"rose": -0.00179153
		}, {
			"symbol": "bnbeth",
			"high": 0.04838100,
			"vol": 1667.71000000,
			"last": 0.0478350000000000,
			"low": 0.04738300,
			"buy": "0.047683",
			"sell": "0.048034",
			"rose": 0.00297737
		}, {
			"symbol": "bnbbtc",
			"high": 0.00153380,
			"vol": 1662.48000000,
			"last": 0.0015152000000000,
			"low": 0.00150480,
			"buy": "0.0015135",
			"sell": "0.0015178",
			"rose": -0.00105485
		}, {
			"symbol": "vcceth",
			"high": 0.00011680,
			"vol": 276115.00000000,
			"last": 0.0001168000000000,
			"low": 0.00011138,
			"buy": "0.00011391",
			"sell": "0.00011680",
			"rose": 0.01186866
		}, {
			"symbol": "rwcteth",
			"high": 0.01000000,
			"vol": 0.30000000,
			"last": 0.0100000000000000,
			"low": 0.01000000,
			"buy": "0.00200000",
			"sell": "0.01500000",
			"rose": 0E-8
		}]
	}
}
```

