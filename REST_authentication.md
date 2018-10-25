## 安全认证

目前关于apikey申请和修改，请在“账户 - API管理”页面进行相关操作。其中AccessKey为API 访问密钥，SecretKey为用户对请求进行签名的密钥（仅申请时可见）。

## 重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。

## 合法请求结构
基于安全考虑，除行情API 外的 API 请求都必须进行签名运算。一个合法的请求由以下几部分组成：

* 方法请求地址 即访问服务器地址：https://898.io后面跟上方法名，比如https://898.io/api/order。
* API 访问密钥（AccessKeyId） 您申请的 APIKEY 中的AccessKey。
* 签名方法（SignatureMethod） 用户计算签名的基于哈希的协议，此处使用 HmacSHA256。
* 签名 签名计算得出的值，用于确保签名有效和未被篡改。
* 必选和可选参数 每个方法都有一组用于定义 API 调用的必需参数和可选参数。可以在每个方法的说明中查看这些参数及其含义。 请一定注意：对于GET请求，每个方法自带的参数都需要进行签名运算

## 签名方式

```
签名方式： 先用sha加密secretkey，然后根据加密过的secretkey把请求的参数签名，请求参数按照ASCII值排序加密，通过hmac MD5加密

```
例：

```

        //SECRETKEY加密前:asdfsafasdfasdfasdfasdfa
 	//SECRETKEY加密后:c02824f6f81a8d0cc5bc927af9468421fcd2ebef
	//参数排序后(按字母顺序):accesskey=asdfasdfasdfas&method=getOrderList&pageNo=1&reqTime=1540447653888&symbol=BTC_ETH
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