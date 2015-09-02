##コンバージョン計測の設定

コンバージョン計測を実行する場合、コンバージョン計測を実施後にURLスキームの仕組みを利用してアプリ(SDKを利用し実装しているアプリ)に制御を戻す必要があります。

そのため以下の手順が必要です。

 * アプリにURLスキームの設定
 * SDK初期化時にSDKに上記URLスキームの指定
 * UIApplicationDelegateプロトコルのopenURLメソッドの実装

### アプリにURLスキームの設定
アプリのURLスキームの設定は、導入のドキュメントを参照してください。

### SDK初期化時にアプリURLスキームの指定
SDKへのアプリURLスキームの指定は、SDKの初期化の直後に行います。
前述のSDK初期化メソッドinitializeの直後に、以下のメソッドを利用して指定します。

```
+ (void)setAppUrl(NSString *)appUrl;
```

SDK初期化時の例
```
[GNDTracker initialize:@"12345678"];
[GNDTracker setAppUrl:@"sampleapp://jp.co.geniee.sample"];
```

### openURLメソッドの実装
AppDelegate.mファイルでUIApplicationDelegateプロトコルのopenURLメソッドを実装します。  
openURLメソッドに渡されたパラメータをGNDTrackerのhandleUrlSchemeメソッドに渡しています。

例

    - (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation {
        [GNDTracker handleUrlScheme:url sourceApplication:sourceApplication annotation:annotation];
    }

### その他制限事項

コンバージョン計測を実施するアプリのアプリバージョンは、x.y.z (例:1.0.0) の形式で設定します。

x.y の形式ではコンバージョン計測を実行できません。