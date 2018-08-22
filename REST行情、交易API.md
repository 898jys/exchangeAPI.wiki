适用于 898.ioPro站
* REST API 简介
* 签名认证(重要，请仔细阅读)
* 请求说明(一定要看)
* API Reference

symbol 规则： 计价币种+基础币种+。如BTC/USDT，symbol为USDT_BTC；ETH/BTC， symbol为BTC_ETH。以此类推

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
}```