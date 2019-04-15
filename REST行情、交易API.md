适用于 898.io站


###   symbol 规则： 计价币种+基础币种。如BTC/USDT，symbol为USDT_BTC；ETH/BTC， symbol为BTC_ETH。以此类推。

###  sign 规则：每个接口请求都要加上sign签名，[sign说明](#sign-introduce)


## 接口列表
接口数据类型 | 请求方法 | 类型 | 描述 |是否需要验证
------------ | ------------- |-------------| ------------- |-------------
交易	 | GET /exchangeApi/api/order |GET |[委托下单](#get-order)|Y
交易	 | GET /exchangeApi/api/cancelOrder |GET |[取消委托](#get-cancelOrder)|Y
交易	 | GET /exchangeApi/api/cancelAll|GET |[取消所有委托](#cancelAll)|Y
用户订单信息 | GET /exchangeApi/api/queryOrderDetail |GET |[查询委托详情](#get-queryOrderDetail)|Y
用户订单信息 | GET /exchangeApi/api/getOrderList|GET |[获取当前委托列表](#get-getOrderList)|Y
用户订单信息 | GET /exchangeApi/api/getHisOrderList|GET |[获取历史委托列表](#get-getHisOrderList)|Y
用户订单信息 | GET /exchangeApi/api/finance |GET |[用户持仓](#get-finance)|Y
行情 | GET /trade/kline|GET |[K线](#get-kline)|N
行情 | GET /trade/trade|GET |[市场深度](#get-trade)|N
行情 | GET /trade/info |GET |[最新成交价](#get-tradeNewInfo)|N
行情 | GET /exchangeApi/api/getAllInfo |GET |[所有交易对最新行情](#get-getAllInfo)|N

## 交易
### <a id="get-order" class="anchor" href="#get-order" aria-hidden="true"></a> /api/order 委托下单
例：

```https://898.io/exchangeApi/api/order?accesskey=youraccesskey&price=0.08512158&amount=1.502&tradeCoinType=BUY&symbol=BTC_ETH&method=order&sign=请求加密签名串```

请求参数：

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
accesskey| true | String | accesskey |  |
price |true | BigDecimal | 下单价格| |
amount|true |BigDecimal | 下单数量 | |
tradeCoinType|true |String | 交易类型 | | BUY:限价买，SELL：限价卖
symbol|true |String| 交易对 | | BTC_ETH,USDT_BTC,USDT_ETH
method|true |String| 请求方法名 | |
sign|true |String| 请求加密签名串 | |

响应数据:

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
orderNo|true |String| 订单编号 | |


请求响应示例:

```
//# Request
GET 
https://898.io/exchangeApi/api/order?accesskey=youraccesskey&price=0.08512158&amount=1.502&tradeCoinType=BUY&symbol=BTC_ETH&method=order&sign=请求加密签名串

//# Response
{
  "code": "100200",
  "data": {
    "orderNo": "1031802725777063942" 
  },
  "msg": "成功"
}

```

### <a id="get-cancelOrder" class="anchor" href="#get-cancelOrder" aria-hidden="true"></a> /api/cancelOrder 取消委托
例：

```
https://898.io/exchangeApi/api/cancelOrder?accesskey=youraccesskey&orderNo
=1031802725777063942&method=cancelOrder&symbol=BTC_ETH&sign=请求加密签名串
```

请求参数：

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
accesskey| true | String | accesskey |  |
orderNo|true |String | 订单编号 | | 
symbol|true |String| 交易对 | | BTC_ETH,USDT_BTC,USDT_ETH
method|true |String| 请求方法名 | |
sign|true |String| 请求加密签名串 | |

响应数据:

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------


请求响应示例:

```
//# Request
GET 
https://898.io/exchangeApi/api/cancelOrder?accesskey=youraccesskey&orderNo
=1031802725777063942&method=cancelOrder&symbol=BTC_ETH&sign=请求加密签名串

//# Response
{
  "code": "100200",
  "msg": "成功"
}
```

### <a id="cancelAll" class="anchor" href="#cancelAll" aria-hidden="true"></a> /api/cancelAll 取消所有委托
例：

```
https://898.io/exchangeApi/api/cancelAll?accesskey=youraccesskey&method=cancelOrder&symbol=BTC_ETH&sign=请求加密签名串
```

请求参数：

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
accesskey| true | String | accesskey |  |
symbol|true |String| 交易对 | | BTC_ETH,USDT_BTC,USDT_ETH
method|true |String| 请求方法名 | |
sign|true |String| 请求加密签名串 | |

响应数据:

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------


请求响应示例:

```
//# Request
GET 
https://898.io/exchangeApi/api/cancelAll?accesskey=youraccesskey&method=cancelAll&symbol=BTC_ETH&sign=请求加密签名串

//# Response
{"code":"100200","data":[{"orderNo":"1054293638162817030","code":"100200"},{"orderNo":"1054293617505869831","code":"100200"},{"orderNo":"1054293617417789447","code":"100200"},{"orderNo":"1054293617325514754","code":"100200"},{"orderNo":"1054293617216462855","code":"100200"},{"orderNo":"1054293001433915398","code":"100200"},{"orderNo":"1054293001312280579","code":"100200"}],"msg":"成功"}
```

### <a id="get-queryOrderDetail" class="anchor" href="#get-queryOrderDetail" aria-hidden="true"></a> /api/queryOrderDetail 获取委托详情

例：

```
https://898.io/exchangeApi/api/queryOrderDetail?accesskey=youraccesskey&symbol=BTC_ETH&orderNo=queryOrderNo&method=queryOrderDetail&sign=请求加密签名串
```

请求参数：

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
accesskey| true | String | accesskey |  |
orderNo|true |String | 订单编号 | | 
symbol|true |String | 交易对 | | 
method|true |String| 请求方法名 | |
sign|true |String| 请求加密签名串 | |

响应数据:

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
createDate|true |Date| 委托时间 | |
number|true |BigDecimal| 下单数量 | |
orderNo|true |String| 订单编号 | |
orderType|true |String | 交易类型 | | BUY:限价买，SELL：限价卖
price|true |BigDecimal| 下单价格 | |
status|true |String | 状态 | |
symbol|true |String| 交易对 | | BTC_ETH,USDT_BTC,USDT_ETH
tradedMoney|true |BigDecimal| 已撮合金额 | |
tradedNumber|true |BigDecimal| 已撮合数量 | |

请求响应示例:

```
//# Request
https://898.io/exchangeApi/api/queryOrderDetail?accesskey=youraccesskey&symbol=BTC_ETH&orderNo=queryOrderNo&method=queryOrderDetail&sign=请求加密签名串
//# Response
{
  "code": "100200",
  "data": {
    "createDate": 1534840237000,
    "number": 1.502,
    "orderNo": "1031820853915430913",
    "orderType": "BUY",
    "price": 0.02512158,
    "status": "CANCEL",
    "symbol": "BTC_ETH",
    "tradedMoney": 0,
    "tradedNumber": 0
  },
  "msg": "成功"
}
```

### <a id="get-getOrderList" class="anchor" href="#get-getOrderList" aria-hidden="true"></a> /api/getOrderList 获取当前委托列表（一页10条数据）

例：

```
https://898.io/exchangeApi/api/getOrderList?accesskey=youraccesskey&symbol=BTC_ETH&pageNo=1&method=getOrderList&sign=请求加密签名串
```

请求参数：

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
accesskey| true | String | accesskey |  |
symbol|true|String|交易对| |
pageNo|true |int | 页数 | | 
method|true |String| 请求方法名 | |
sign|true |String| 请求加密签名串 | |

响应数据:

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
createDate|true |Date| 委托时间 | |
number|true |BigDecimal| 下单数量 | |
orderNo|true |String| 订单编号 | |
orderType|true |String | 交易类型 | | BUY:买，SELL：卖
price|true |BigDecimal| 下单价格 | |
status|true |String | 状态 | |
symbol|true |String| 交易对 | | BTC_ETH,USDT_BTC,USDT_ETH
tradedMoney|true |BigDecimal| 已撮合金额 | |
tradedNumber|true |BigDecimal| 已撮合数量 | |

请求响应示例:

```
//# Request
https://898.io/exchangeApi/api/getOrderList?accesskey=youraccesskey&symbol=BTC_ETH&pageNo=1&method=getOrderList&sign=请求加密签名串

//# Response

{
  "code": "100200",
  "data": {
    "list": [
      {
        "createDate": 1534487753000,
        "number": 200,
        "orderNo": "1030342429790093313",
        "orderType": "SELL",
        "price": 0.080155,
        "status": "PROCESSING",
        "symbol": "BTC_ETH",
        "tradedMoney": 11.26225843,
        "tradedNumber": 140.506
      },
      {
        "createDate": 1534402115000,
        "number": 19.4339,
        "orderNo": "1029983239914655747",
        "orderType": "BUY",
        "price": 0.045014,
        "status": "PROCESSING",
        "symbol": "BTC_ETH",
        "tradedMoney": 0,
        "tradedNumber": 0
      }···
    ],
    "pageNo": 1,
    "pageNum": 2,
    "pageSize": 10,
    "total": 20
  },
  "msg": "成功"
}
```

### <a id="get-getHisOrderList" class="anchor" href="#get-getHisOrderList" aria-hidden="true"></a> /api/getHisOrderList 获取历史委托列表（一页10条数据）

例：

```
https://898.io/exchangeApi/api/getHisOrderList?accesskey=youraccesskey&symbol=BTC_ETH&pageNo=1&method=getHisOrderList&sign=请求加密签名串
```

请求参数：

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
accesskey| true | String | accesskey |  |
symbol|true|String|交易对| |
pageNo|true |int | 页数 | | 
method|true |String| 请求方法名 | |
sign|true |String| 请求加密签名串 | |

响应数据:

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
createDate|true |Date| 委托时间 | |
number|true |BigDecimal| 下单数量 | |
orderNo|true |String| 订单编号 | |
orderType|true |String | 交易类型 | | BUY:买，SELL：卖
price|true |BigDecimal| 下单价格 | |
status|true |String | 状态 | |
symbol|true |String| 交易对 | | BTC_ETH,USDT_BTC,USDT_ETH
tradedMoney|true |BigDecimal| 已撮合金额 | |
tradedNumber|true |BigDecimal| 已撮合数量 | |

请求响应示例:

```
//# Request
https://898.io/exchangeApi/api/getOrderList?accesskey=youraccesskey&symbol=BTC_ETH&pageNo=1&method=getOrderList&sign=请求加密签名串

//# Response

//# Request
GET
https://898.io/exchangeApi/api/getHisOrderList?accesskey=youraccesskey&symbol=BTC_ETH&pageNo=1&method=getHisOrderList&sign=请求加密签名串

{
  "code": "100200",
  "data": {
    "list": [
      {
        "createDate": 1534840237000,
        "number": 1.502,
        "orderNo": "1031820853915430913",
        "orderType": "BUY",
        "price": 0.02512158,
        "status": "CANCEL",
        "symbol": "BTC_ETH",
        "tradedMoney": 0,
        "tradedNumber": 0
      },
      {
        "createDate": 1534840143000,
        "number": 1.502,
        "orderNo": "1031820461945139201",
        "orderType": "BUY",
        "price": 2.08512158,
        "status": "SUCCESS",
        "symbol": "BTC_ETH",
        "tradedMoney": 0.12039281,
        "tradedNumber": 1.502
      }····
    ],
    "pageNo": 1,
    "pageNum": 4,
    "pageSize": 10,
    "total": 40
  },
  "msg": "成功"
}


```

### <a id="get-finance" class="anchor" href="#get-finance" aria-hidden="true"></a> /api/finance 用户持仓
例：

```
https://898.io/exchangeApi/api/finance?accesskey=youraccesskey&method=finance&sign=请求加密签名串
```

请求参数：

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
accesskey| true | String | accesskey |  |
method|true |String| 请求方法名 | |
sign|true |String| 请求加密签名串 | |

响应数据:

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
accountKind|true |String| 账户类型| |
accountNo|true |String| 账户编号 | |
amountAvailable|true |BigDecimal| 可用金额 | |
amountLoan|true |BigDecimal| 借贷金额 | | 
amountLock|true |BigDecimal| 冻结金额 | |
assetCode|true |String | 资产代码| |
uid|true |int| 用户id | | 
updateDate|true |long|更新时间| | 
version|true |int|版本号| |

请求响应示例:

```
//# Request
https://898.io/exchangeApi/api/finance?accesskey=youraccesskey&method=finance&sign=请求加密签名串

//# Response

//# Request
GET
https://898.io/exchangeApi/api/finance?accesskey=youraccesskey&method=finance&sign=请求加密签名串

{
    "code": "100200",
    "data": [
        {
            "accountKind": "MASTER",
            "accountNo": "1052745859401654272",
            "amountAvailable": 999979110.916033829284317,
            "amountLoan": 0,
            "amountLock": 690.4799518313,
            "assetCode": "BTC",
            "brokerId": 10003,
            "id": 3437,
            "uid": 100042,
            "updateDate": 1539829325000,
            "version": 25177
        },
        {
            "accountKind": "MASTER",
            "accountNo": "1052745859355516929",
            "amountAvailable": 952377369.7145838844,
            "amountLoan": 0,
            "amountLock": 47603065.6264138,
            "assetCode": "ETH",
            "brokerId": 10003,
            "id": 3436,
            "uid": 100042,
            "updateDate": 1539829321000,
            "version": 24818
        }
    ],
    "msg": "Success"
}

```

## 行情
### <a id="get-kline" class="anchor" href="#get-kline" aria-hidden="true"></a> /trade/kline K线
例：

```
https://898.io/trade/kline?symbol=USDT_BTC&kline=1m
```
请求参数：


参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
symbol|true |String| 交易对 | | 
kline|true |String| K线周期 | |1m,5m,15m,30m,1h,1d

响应数据:

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
amount|true |String| 交易量 | |
open|true |String| 开盘价 | |
close|true |String| 收盘价 | |
lowPrice|true |String| 最低价 | |
maxPrice|true |String| 最高价 | |
klineType|true |String| K线周期	| |1m,5m,15m,30m,1h,1d
symbol|true |String| 交易对 | |
time|true |String| 时间戳 | |


请求响应示例:

```
//# Request
GET 
https://898.io/trade/kline?symbol=USDT_BTC&kline=5m
//# Response
[{"amount":126.65481050000000000000,"close":6575.57000000000000000000,"dateTime":"2018-10-24 11:35:00","klineType":"MIN5","lowPrice":6575.57000000000000000000,"maxPrice":6578.05000000000000000000,"open":6576.86000000000000000000,"symbol":"USDT_BTC","time":1540352100},{"amount":11.33250000000000000000,"close":6573.17000000000000000000,"dateTime":"2018-10-24 04:10:00","klineType":"MIN5","lowPrice":6572.44000000000000000000,"maxPrice":6574.61000000000000000000,"open":6574.61000000000000000000,"symbol":"USDT_BTC","time":1540325400}]

```

## 市场深度
### <a id="get-trade" class="anchor" href="#get-trade" aria-hidden="true"></a> /trade/trade 市场深度
例：

```
https://898.io/trade/trade?symbol=USDT_ENE
```
请求参数：


参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
symbol|true |String| 交易对 | | 

响应数据:

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
sell|true |String| 卖盘[价格,数量] | |
buy|true |String| 买盘[价格,数量] | |



请求响应示例:

```
//# Request
GET 
https://898.io/trade/trade?symbol=USDT_ENE
//# Response

{"sell":[[1,1],[1.1,4],[1.3,5]],"buy":[[0.922,2],[0.91,3]]}

```

## 成交价
### <a id="get-tradeNewInfo" class="anchor" href="#get-tradeNewInfo" aria-hidden="true"></a> /trade/info 成交价
例：

```
https://898.io/trade/info?symbol=USDT_BTC
```
请求参数：


参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
symbol|true |String| 交易对 | | 

响应数据:

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
24high|true |String| 24小时内最高价 | |
24low|true |String| 24小时内最低价 | |
24Total|true |String| 24小时成交量 | |
order|true |List| 最新成交列表 | |
  time|true |Date| 时间戳 | |
  type|true |String| 类型 | |
  num|true |Double| 成交数量 | |
  price|true |Double| 成交价 | |
请求响应示例:

```
//# Request
GET 
https://898.io/trade/info?symbol=USDT_BTC
//# Response

{
  "24high": "3432.17000000000000000000",
  "24low": "3251.04000000000000000000",
  "24Total": "102.71282306000000000000",
  "order": [
    {
      "time": "1544757426",
      "type": "BUY",
      "num": 0.448,
      "price": 3285.81
    },
    {
      "time": "1544757371",
      "type": "SELL",
      "num": 0.009,
      "price": 3284.31
    },
    {
      "time": "1544757246",
      "type": "SELL",
      "num": 0.1047,
      "price": 3282.2
    }
   ]
}

```

## 所有交易对最新行情
### <a id="get-getAllInfo" class="anchor" href="#get-tradeNewInfo" aria-hidden="true"></a> /getAllInfo 所有交易对最新行情
例：

```
https://898.io/exchangeApi/api/getAllInfo
```
请求参数：


参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------


响应数据:

参数名称 | 是否必须 | 类型 | 描述 | 默认值 | 取值范围
------------ | ------------- |-------------| ------------- |------------- |-------------
24high|true |String| 24小时内最高价 | |
24low|true |String| 24小时内最低价 | |
24Total|true |String| 24小时成交量 | |
order|true |List| 最新成交列表 | |
  time|true |Date| 时间戳 | |
  type|true |String| 类型 | |
  num|true |Double| 成交数量 | |
  price|true |Double| 成交价 | |

请求响应示例:

```
//# Request
GET 
https://898.io/exchangeApi/api/getAllInfo
//# Response

{
  "code": "100200",
  "data": [
    {
      "symbol": "BTC_ETH",
      "24Total": "0.10000000000000000000",
      "price": 0.03367,
      "24Price": "0.03367000000000000000",
      "num": 0.1,
      "24high": "0.03367000000000000000",
      "24low": "0.03367000000000000000",
      "time": "1550627370",
      "type": "BUY"
    },
    {
      "symbol": "USDT_BTC",
      "24Total": "3122.63062909000000000000",
      "price": 3601.12,
      "24Price": "3883.92000000000000000000",
      "num": 0.965,
      "24high": "4000.00000000000000000000",
      "24low": "3870.83000000000000000000",
      "time": "1550475816",
      "type": "SELL"
    }
   ],
  "msg": "成功"
}

```

## <a id="sign-introduce" class="anchor" href="#sign-introduce" aria-hidden="true"></a>sign说明

```

签名方式： 先用sha加密secretkey，然后根据加密过的secretkey把请求的参数签名，请求参数按照ASCII值排序加密，通过hmac MD5加密

```

```

        //SECRETKEY加密前:asdfsafasdfasdfasdfasdfa
 	//SECRETKEY加密后:c02824f6f81a8d0cc5bc927af9468421fcd2ebef
	//参数排序前:accesskey=asdfasdfasdfas&symbol=BTC_ETH&pageNo=1&method=getOrderList
        //参数排序后(按照ASCII值排序):accesskey=asdfasdfasdfas&method=getOrderList&pageNo=1&symbol=BTC_ETH
	//加密后得到的sign:2601292c1d1af9980621a20bd67edbb3

	String ACCESS_KEY = "your_access_key";
	String SECRET_KEY = "your_secret_key";
	params.put("accesskey", ACCESS_KEY);// 这个需要加入签名,放前面
	String digest = EncryDigestUtil.digest(SECRET_KEY);

	// 参数按照ASCII值排序
	// (首先比较参数名的第一个字母，按abcdefg顺序排列，若遇到相同首字母，则看第二个字母，以此类推)
	String sign = EncryDigestUtil.hmacSign(MapSort.toStringMap(params), digest);
	String method = params.get("method");

	// 加入验证
	params.put("sign", sign);
	params.put("reqTime", System.currentTimeMillis() + "");
	String url = "请求地址:" + URL_PREFIX + method + " 参数:" + params;
	String json = "";
	try {
		json = HttpUtilManager.getInstance().requestHttpPost(URL_PREFIX, method, params);
	} catch (HttpException | IOException e) {
		log.error("获取交易json异常", e);
	}
```
### 访问限制

```
1.单个IP限制每分钟1000次访问，超过1000次将被锁定1小时，一小时后自动解锁。

2.单个用户限制每秒钟30次访问，一秒钟内30次以上的请求，将会视作无效。
```