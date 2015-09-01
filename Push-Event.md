##任意イベント送信

任意のタイミングでイベントを発行するためのAPIは以下の二つです。

 * + (void)pushEvent:(NSString *)eventName;
 * + (void)pushEvent:(NSString *)eventName attributes:(NSDictionary *)attributes;

eventName: イベント名 : ev
attributes: 任意の属性データ (JSON文字列化して送信される)

##購入イベント送信

アプリ内課金での課金時にイベントを発行します。
課金時に自動的にサーバーに送信される自動送信設定と、SDK利用者が手動で行うマニュアル送信設定があります。
両者の設定はSDKの初期化時に行います。
(イベントの重複を避けるため自動送信設定時にマニュアル送信は併用しない。)

* 自動送信

AppDelegate.m 内の didFinishLaunchingWithOptions 内で、SDKの初期化メソッド initialize の後で、

```
 + (void)setAutoSubmitForPayment:(BOOL)
```
を呼び出す。

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    
    [GNDTracker initialize:@"12345678" conversionTracking:YES appUrl:@"sampleapp://jp.co.geniee.sample"];
    [GNDTracker setAutoSubmitForPayment:YES];
    (略)
    return YES;
}
```

* マニュアル送信

以下メソッドを呼ぶ。

```
+ (void)pushPurchase:(NSString *)eventname productId:(NSString *)productId price:(float)price currency:(NSString *)currency
```

使用例

```
[GNDTracker pushPurchase:@"buyItem" productId:productId price:@(200.0) currency:@"JPY"];
```
