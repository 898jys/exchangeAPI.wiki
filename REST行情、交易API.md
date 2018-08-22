适用于 898.ioPro站
* REST API 简介
* 签名认证(重要，请仔细阅读)
* 请求说明(一定要看)
* API Reference

symbol 规则： 计价币种+基础币种+。如BTC/USDT，symbol为USDT_BTC；ETH/BTC， symbol为BTC_ETH。以此类推。

sign 规则：每个接口请求都要加上sign签名，[sign说明](#sign-introduce)
## 接口列表
接口数据类型 | 请求方法 | 类型 | 描述 |是否需要验证
------------ | ------------- |-------------| ------------- |-------------
交易	 | GET /api/order |GET |[委托下单](#get-order)|Y
交易	 | GET /api/cancelOrder |GET |按orderNo取消委托|Y
用户订单信息 | GET /api/queryOrderDetail |GET |按orderNo查询委托详情|Y
用户订单信息 | GET /api/getOrderList|GET |获取当前委托列表|Y
用户订单信息 | GET /api/getHisOrderList|GET |获取历史委托列表|Y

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
tradeCoinType|true |String | 交易类型 | | BUY:市价买，SELL：市价卖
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

## <a id="sign-introduce" class="anchor" href="#sign-introduce" aria-hidden="true"></a>sign说明

```

签名方式： 先用sha加密secretkey，然后根据加密过的secretkey把请求的参数签名，请求参数按照ASCII值排序加密，通过hmac MD5加密

```

```

        //SECRETKEY加密前:48939bbc-8d49-402b-b731-adadf2ea9628
 	//SECRETKEY加密后:6186ec9223b8f8e3fe28b5f5c831427ed99950a6
	//参数排序后(按字母顺序):accesskey=6d8f62fd-3086-46e3-a0ba-c66a929c24e2&method=getAccountInfo
	//加密后得到的sign:fa5d8d4e37caa86551b9ac740df2b14c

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