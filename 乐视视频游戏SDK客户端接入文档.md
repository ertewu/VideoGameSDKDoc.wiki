# 乐视视频游戏SDK接入文档

## 概括:
   乐视视频游戏SDK功能要主要是两部分：
1. 提供使用乐视账号登录游戏的功能，以及登出乐视账号的功能.
2. 可以使用此SDK开展游戏业务的付费功能.

其SDK也分为服务器与客户端两部分．本文是客户端SDK集成文档。客户端主要由一个Android Library Module组成.



## 一，申请平台应用参数
   集成SDK之前，首先需要游戏CP在乐视视频游戏的开放平台系统上进行App注册（或者联系运营人员进行内部申请），从而获得应用的AppId与AppKey。 每个应用都对应了唯一的AppId与AppKey，这两个值将会通过游戏程序作为参数传入到游戏SDK中，放到App的AndroidManifest.xml的meta_data中．字段名必须为 lepay_appid与lepay_appkey ,示例如下：

![meta_data](https://github.com/ertewu/VideoGameSDKDoc/blob/master/img/meta_data.png?raw=true)
 



## 二，引入游戏SDK Ｍodule
  用户下载到的LeGameSDK工程，是一个展示SDK功能的Demo。它是用Gradle构造的AndroidStudio工程，由两个Ｍodule组成：
1. App Module：是游戏SDK的Demo App工程，用于展示SDK的使用方法，以及登录，登出，支付的功能实现。
2. LetvGameSDKWrapper　Module :即游戏SDK。这是一个Ａndroid Library Module,包含两个aar文件，分别是：aars/LetvGameSDK.aar与aars/LeAccountLib.aar。它还有两个maven依赖．具体的依赖在build.gradle中如下：

```
dependencies {
    compile("com.le.legamesdk:LetvGameSDK@aar")
    compile("com.levideo.account:LeAccountLib@aar")
    compile 'com.google.code.gson:gson:2.3.1'
    compile 'com.android.support:appcompat-v7:22.2.1'
}
```

游戏接入乐视游戏SDK的工作，首先就是把LetvGameSDKWrapper这个工程引入游戏工程目录中，引入方法如下：

1. 在AndroidStudio中打开游戏Project，点击File->New->Import Module ，选择LeGameSDK中的LetvGameSDKWrapper文件夹,点击确定，则引入了LetvGameSDKWrapper Module.

2. 把LetvGameSDKWrapper文件夹直接复制到游戏工程目录下，在settings.gradle中加入':LetvGameSDKWrapper'　如图:

![setting_gradle](https://github.com/ertewu/VideoGameSDKDoc/blob/master/img/setting_gradle.png?raw=true)
  
   然后进行sync gradle，就把Module加入到工程目录了．

**此外，我们必须要扩展主工程的build.gradle文件的Repositories闭包**：LetvGameWrapper使用了两个本地的AAR文件，为了能使用两个AAR依赖．需要在工程的顶层gradle文件中扩展Repositories闭包中添加　
```
    flatDir {
            dirs project(':LetvGameSDKWrapper').file('aars')
        }
```

效果如下：

![flat_dir_conf](https://github.com/ertewu/VideoGameSDKDoc/blob/master/img/flat_dir_config.png)

如果不加入这个上边的代码，可能会产生如下图的错误：

![lib_module_fail](https://raw.githubusercontent.com/ertewu/VideoGameSDKDoc/master/img/library_module_fail.png)



## 三，游戏SDK接口对接

集成游戏SDK,主要是三方面的工作：
* SDK初始化工作
* 在游戏的主Ａctivity的生命周期回调函数onCreate()和onPause()中，加入SDK实例的回调
* 进行登录，登出，支付接口的对接．


   而所有操作，com.le.legamesdk.LeGamesdk类的对象是SDK的对外实例，也是一个单例 ，所有对SDK的调用都通过这个对象来进行。下边的函数都是这个类的Public函数。


具体如下：

### 1.初始化接口（必接）
```
void LeGameSDK init(Activity activity, InitCallback back)
```
|参数|描述
|:---:|:----:|
|Activity | 生命周期最长的那个Activity，一般而言MainActivity，生命与Application一样长
|InitCallback | 初始化成功回调

|使用的Classs  | 类简介 
|:------------:|:----:|
| InitCallback | InitCallback类是在LeGameSDK.java中的一个接口，只有一个回调函数 onSDKInitResult(String status,string msg),当成功时，status值为success; 否则为失败。msg是附加信息


使用范例：
```
public class MainActivity extends Activity  {
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
                leGameSDK = LeGameSDK.init(this, initCallback);
		setContentView(R.layout.activity_game);
}
		
```
[comment]:<> (
注意：如果因特殊原因不能自定义子类去继承Application,初始化方法可以在MainActivity中的onCreate()方法中调用,但是参数必须传getApplicationContext()。)

### 2.登录账户接口（必接）
#### 授权流程:
1. 客户端调用手游SDK进行登录；
2. 乐视手游SDK与乐视账号系统服务端通信，校验用户信息，返回登录结果（包含登录状态，或用户信息等）；
3. 乐视手游SDK将结果返给游戏客户端，登录完成。

#### 接口描述:
```
void login(Activity   activity , LoginCallback callback)
```

参数|描述
|:------------------:|:------------------:
Activity          | 当前所在Activity实例
LoginCallback     | 账号登录回调接口
isSwitchAccounts  | 默认为false,本版本目前不支持切换账号功能

功能：

调起账户登录页面，授权成功后回调登录结果。

使用范例：
```
mLeGameSDK.login(this , loginCallback);
```
登录结果回调接口LoginCallback：

接口示例：
```
    //登录及切换账号回调
	private LoginCallback loginCallback = new LoginCallback() {

		@Override
		public void onLoginResult(HashMap<String, Object> userInfo) {
			Log.i(TAG, "===onLoginResult is called===");
			if (userInfo != null) {
				// 获取access_token
				access_token = (String) userInfo.get("access_token");
				// 获取letv_uid
				letv_uid = (String) userInfo.get("letv_uid");
				// 获取nickname
				String nickname = (String) userInfo.get("nickname");
			} else {
				Log.e(TAG, "===Login Failed===");
			}
		}

        //登录中途退出
		@Override
		public void onLoginQuit() {
			Log.i(TAG, "==onLoginQuit is called==");
		}
	};
```

返回授权的用户信息（HashMap<String, Object>类型存储，具体HashMap中的字段请参照下表）：

授权失败，玩家取消授权或者取消超级手机账号登录：返回null

userInfo具体用户信息如下表：

返回字段 | 说明 | 样例
|:--------:|:-----:|:------:
letv_uid | 授权账户的乐视id | 59200145
nickname | 授权账户的乐视账号昵称 | 会飞的鱼
access_token | 授权access token | Ce80jkjkjldsfeweokokmmsdfhj#$%
file_300*300 | 授权账户的300*300头像 | http://i1.letvimg.com/user/201410/30/592014791414635024.jpg;
file_200*200 | 授权账户的200*200头像 | http://i3.letvimg.com/user/201410/30/592014791414635029.L.jpg
file_70*70 | 授权账户的70*70头像 |  http://i1.letvimg.com/user/201410/30/592014791414635029.M.jpg;
file_50*50  | 授权账户的50*50头像 | http://i3.letvimg.com/user/201410/30/592014791414635029.S.jpg;


### 3.登出账户接口（必接）
接口描述:
```
 public void logout(Context context)
```
功能描述：
　登出账户函数调用后，乐视账户信息将被清除，回归无账户状态



### 4.支付接口（必接）
支付流程图:

![pay_process](https://raw.githubusercontent.com/ertewu/VideoGameSDKDoc/master/img/pay_process.png)

流程说明：
1. 构造订单数据：<br/>
客户端根据乐视手游SDK支付模块的接口规则，通过程序生成要传输给乐视手游SDK的数据集合。
<br/><br/>
2. 发送请求数据：<br/>
把构造完成的数据集合传递给乐视手游SDK。
<br/><br/>
3. 乐视手游SDK对请求数据进行处理：<br/>
乐视手游SDK将请求数据，根据业务规则包装后传递给乐视手游SDK支付服务端，服务端得到这些集合后，会先进行安全校验等验证，验证通过后便会处理完成这次发送过来的数据请求。
<br/><br/>
4. 返回处理的结果数据：<br/>
对于处理完成的交易，乐视会以两种方式把数据分别反馈给商户应用和商户服务器;在客户端，SDK客户端直接把处理的数据结果同步给商户客户端；
<br/><br/>
5. 对获取的返回结果数据进行处理：<br/>
商户在收到SDK客户端的同步回调，及服务端异步通知回调，获得支付结果数据后，可以结合商户自身业务逻辑进行数据处理（如：订单更新、自动充值到会员账号中等）；
<br/><br/>
6. 同步通知结果需结合服务端异步通知回调，来确定支付最终的支付结果。


#### 接口描述：
```
void pay(Activity activity , LePayInfo   tradeinfo, PayCallback callback)
```
注意：此接口必须主线程调用

参数:

参数 | 描述
|:----------:|:---------------------:
Activity    | 当前所在的Activity实例
LePayInfo   | 支付Bean参数
PayCallback | 支付回调接口

LePayInfo参数：

|                 参数名 |含义                  | 是否必填 | 类型/最大长度 | 说明
|:---------------------:|-------------------|-----------------|---------------|------------------ |
letv_user_id           | 乐视集团用户id | 是  | String 40  | 乐视集团用户id
letv_user_access_token | 用户授权token  | 是 | String 32 | 用户授权token ，账号登录成功，并授权后，返回授权token。
notify_url             | 接收支付结果异步通知的地址 | 是 | String 200 | 支付成功后，支付平台服务端通过此url，异步通知cp支付结果。
cooperator_trade_no    | 交易流水号 | 是 | String 64 | cp自定义订单号，每次调用接口传递流水号，在商户系统业务线或应用下唯一。
price                  | 交易金额 | 单位：元 | 币种：RMB | 是 | String 9 | 正有理数，不允许传递负数。精确到分。 不超过8位的数字。非整数时用小数点分割。小数点前最大6位，小数点后最大2位
pay_expire             | 交易自动关闭时间 | 是 | String 10 | 交易自动关闭时间，单位为分钟。默认值21600。
product_id             | 产品id | 是 | String 30 | 游戏方自己定义
product_name           | 商品名称 | 是 | String 100 | 商品名称
product_desc           | 商品描述 | 是 | String 100 不能为null和“” | 商品描述，当前版本SDK没有商品数量接口，所以可以在这里定义商品数量的逻辑，由CP自己决定，具体可参见demo工程
currency               | 货币类型 | 是 | String 5 | 填入“RMB” 
extra_info             | cp自定义参数 | 否 | String 160 | cp自定义参数，会在异步回调参数里原样返回

#### 请求支付填充范例：
```

LePayInfo payInfo = new LePayInfo();
payInfo.setLetv_user_access_token(access_token);
payInfo.setLetv_user_id(letv_uid);// 乐视集团用户id
payInfo.setNotify_url(notify_url_edt.getText().toString());// 支付结果回调地址
payInfo.setCooperator_order_no(RandomUtil.getRandom());// 商户订单号,生成随机数，由cp定义，唯一；
payInfo.setPrice(product_price_edt.getText().toString());// 产品价格
payInfo.setProduct_name(product_name_edt.getText().toString());// 商品名称
payInfo.setProduct_desc(product_desc_edt.getText().toString());// 商品描述
payInfo.setPay_expire(pay_expire_edt.getText().toString());// 支付结束期限
payInfo.setProduct_id(product_id_edt.getText().toString());// 商品id
payInfo.setCurrency(currency_edt.getText().toString());// 货币种类
payInfo.setExtro_info(extra_info_edt.getText().toString());//cp自定义参数
mLeGameSDK.pay(GameActivity.this, payInfo, payCallback);//发起支付
```

#### 支付回调范例：
```
private PayCallback payCallback = new PayCallback() {
       @Override
       public void onPayResult(String status, String errorMessage) {
              if (status.equals("SUCCESS")) {
                            displayToast(getApplicationContext(), "支付成功，订单信息如下：\n" + errorMessage);
                     } else if (status.equals("FAILT")) {
                            displayToast(getApplicationContext(), "支付失败，失败原因>>>" + errorMessage);
                     } else if (status.equals("PAYED")) {
                            displayToast(getApplicationContext(), "已经支付，订单信息如下：\n" + errorMessage);
                     } else if (status.equals("WAITTING")) {
                            displayToast(getApplicationContext(), "支付等待中，具体信息如下>>>" + errorMessage);
                     } else if (status.equals("NONETWORK")) {
                            displayToast(getApplicationContext(), "无法支付，请检查网络>>>" + errorMessage);
                     } else if (status.equals("NONE")) {
                            displayToast(getApplicationContext(), "支付失败，原因未知：\n" + errorMessage);
                     } else if (status.equals("CANCEL")) {
                            displayToast(getApplicationContext(), "取消支付，具体信息>>>" + errorMessage);
                     } else if (status.equals("COINLOCKUSER")) {
                            displayToast(getApplicationContext(), "用户游戏币支付受限>>>" + errorMessage);
                     } else {
                            displayToast(getApplicationContext(), "出现未知情况");
                     }     
}

};
```

#### 同步回调参数：

|参数名称 | 含义 | 是否必填 | 类型 | 说明
|-------|------|--------|------|------
app_id | 应用AppId | Y | String | 开放平台上申请的app_id
out_trade_no | 乐视平台流水号 |  Y | String
lepay_order_no |支付平台流水号 | Y | String
cooperator_order_no | cp自定义订单号 | Y | String
userid | 用户id | Y | String | 乐视用户唯一标识
price | 交易金额 | Y | String | 单位：元
product_id | 商品id | Y | String | 商品id，原样返回
product_name | 商品名称 | Y | String | 商品名称

#### 支付结果status定义

 |    返回值 | 描述  
|-------|------|
| SUCCESS | 支付成功
|       FAIL | 支付失败
|    WAITTING | 等待支付
|      CANCEL | 取消支付
|   NONETWORK | 网络异常
|   UNDEFINED |  未定义
|     PAYED   | 已经完成支付
|COINLOCKUSER | 支付账号异常
|        NONE | 未知情况


结果信息errorMessage（部分，以实际情况为准）如下：

|                       返回值 | 描述           |
|----------------------------|-----------------|
TRADE_NOT_ALLOWED_PAY        | 不允许支付
ILLEGAL_SIGN                 | 签名不正确
ILLEGAL_ENCRYPT              | 加密不正确
ILLEGAL_USER                 | 用户ID不正确
ILLEGAL_EXTERFACE            | 接口配置不正确
PARTNER_PROTOCOL_INVALID     | 商户协议无效
ILLEGAL_ARGUMENT             | 输入参数有错误，非空参数为空 等
EXCEED_LIMIT                 | 支付超限
RETRY_LIMIT                  | 重试次数超限
CUSTOMER_BALANCE_NOT_ENOUGH  | 用户余额不足
ILLEGAL_CUSTOMER             | 验证用户信息无效
CUSTOMER_NOT_AVAILABLE       | 用户账户暂时不可用
CUSTOMER_NOT_EXIST           | 用户不存在
SYSTEM_ERROR                 | 系统错误（其他情况可以认为系统错误）
ILLEGAL_TIMESTAMP            | 请求参数时间戳已过期
TRADE_PARAM_NOT_MATCH        | 该笔交易信息与原先不一致
ILLEGAL_TOKEN                | Access_token无效或者过期

### 5.退出程序接口（必接）
####　接口描述：
在游戏退出时需要调用此接口，弹出退出游戏对话框，并有回调以便游戏可以在退出回调中做游戏资源的回收等操作。
```
void exit(Activity activity , ExitCallback callback)
```
#### 参数描述：
|       　       参数 | 描述
----------------------|----------------
Activity              | 当前所在Activity实例
ExitCallback          | 退出回调对象

#### 使用范例：
```

public void onBackPressed() {
              Log.i(TAG, "===onBackPressed is called");
              mLeGameSDK.exit(this , new ExitCallback() {
                     @Override
                     public void onSdkExitConfirmed() {
                            Log.i(TAG, "===onSdkExitConfirmed is called===");
                            //确认退出游戏，在此作游戏退出的逻辑，如游戏资源回收等。
                     }
                     @Override
                     public void onSdkExitCanceled() {
                            Log.i(TAG, "===onSdkExitCanceled is called===");
                            // 取消退出游戏
                     }
              });
       }
```

### 6.生命周期接口（必接）

#### 接口描述：　

这个接口比较简单，只要在主Activity的onResume与onPause中调用LeGameSDK实例的resume(Context context)与　pause(Context context)函数即可．

#### 使用范例：
```
	@Override
	protected void onResume() {
		super.onResume();
		Log.i(TAG, "===onResume is called===");
		leGameSDK.resume(this);
	}

	@Override
	protected void onPause() {
		super.onPause();
		Log.i(TAG, "===onPause is called===");
		leGameSDK.pause(this);
	}
```

