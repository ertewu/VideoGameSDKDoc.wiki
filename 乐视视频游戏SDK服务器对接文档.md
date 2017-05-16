乐视视频服务器SDK服务器对接文档

## 发货通知接口(必须接入)
* 接口地址:在 SDK 端发起支付时将 notify_url 作为内部支付 Bean 参数传递
* 接口说明:CP 配置的用于接收支付成功信息和发货通知的回调接口
* HTTP请求方式:GET

<br/>
注:商户需要提供一个http协议的接口,包含在支付请求参数里,即notify_url。乐视服务器在支付成功后,会以
GET方式调用notify_url,以key,value数据格式传输支付结果(示例:a=1&b=2),**具体收到的参数和结果以实际收到的为准**。

|参数名称 | 参数描述 |参数类型 | 是否可以为空 | 说明
|:------:|:-----------:|:-----:|:----------:|:-------:|
 app_id  |   应用所属AppId | String | N | 乐视平台分配的应用参数
lepay_order_no | 乐视支付平台流水号 | String | N  | 由乐视支付平台生成
letv_user_id | 乐视用户id | String | N  | user_id
out_trade_no | 支付SDK订单号  | String | N  | 与 cp 订单号对应
pay_time | 支付时间 | String | N  |
price | 金额  |float  | N | 支付金额
product_id | 商品id   | String | N | cp方商品id
sign       | 签名     |String  | N |  注意null要转换为" ",并确保无乱码
sign_type  | 签名类型  |String | N | 默认 MD5
trade_result | 交易结果 | String | N | 取值“TRADE_SUCCESS”
version    |    版本号 |  String | N  | 版本号:2.0
cooperator_order_no | CP订单号 | String | N  | cp 方支付订单号
extra_info | CP自定义信息 | String | Y | cp 自定义参数
original_price | 商品原始价格 | String | N | price 的值,如果相同则表示未使用卡券,如果原金额大,则表示使用了卡券。

响应参数说明：

| 返回结果  | 含义 |
|:------:|:-------:|
 success | 处理成功，支付平台系统收到此结果后不再进行后续通知
fail或其它字符 | 处理不成功，支付平台会不断重发通知，一直达到上限

支付回调回告参数,请严格按照上述要求返回,不要更改!!!

## 附录:
### 1. 商户签名规则:

**备注:签名为动态签名,即签名字段可能不固定,只需按要求拼接签名串,然后验签即可,请知悉!**

   HTTP 请求中传递的所有参数(sign 除外,这个参数不参与验签,参数值不做 encode),按照参数名称字符升序
的顺序串联起来,然后加上商户通信密钥的内容,进行 MD5 32 位运算,摘要结果统一转为小写字符,形成的摘要
字符串即为签名结果。MD5签名计算公式为: sign = Md5(原字符串&key=商户密钥),如:

<br/>

收到的回调请求报文先做 decode,然后去除 url: <br/>
app_id=229700&lepay_order_no=1532016041313376959361064961&letv_user_id=122648700&out_trad
e_no=20160413192132122648700&pay_time=2016-04-13  <br/>
19:21:53&price=0.01&product_id=8888&sign=e159f0627f6e4d56b134c08b04449333&sign_type=MD5
&trade_result=TRADE_SUCCESS&version=2.0&cooperator_order_no=96557439&extra_info=测试自定义参数&original_price=0.01

<br/>

去除 sign 后,按照规则拼接原串,然后验证签名:  <br/>
app_id=229700&cooperator_order_no=96557439&extra_info=测试自定义参数 <br/>
&lepay_order_no=1532016041313376959361064961&letv_user_id=122648700&original_price=0.01&ou
t_trade_no=20160413192132122648700&pay_time=2016-04-13 19:21:53&price=0.01&product_id=8888&sign_type=MD5&trade_result=TRADE_SUCCESS&version=2.0&key=09f22d9240d446faaee01279d21b4b01

<br/>
签名的结果为:e159f0627f6e4d56b134c08b04449333

### 2. 回调服务端 IP:

36.110.219.8  <br/>
36.110.219.9  <br/>
111.206.212.57    <br/>
111.206.212.155  <br/>

