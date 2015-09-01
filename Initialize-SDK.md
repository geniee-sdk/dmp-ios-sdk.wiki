#初期化

###ヘッダのインポート

AppDelegate.mに以下を記述します。

    #import <GenieeDMP/GenieeDMP.h>


###初期化

AppDelegate.m内の applicaiton:application didFinishLaunchingWithOptions:launchOptions メソッド内にSDK利用時の初期化のコードを記載します。初期化メソッドは以下の二つです。

1. + (void)initialize:(NSString *)trackingId
1. + (void)initialize:(NSString *)trackingId conversionTracking:(BOOL)conversionTracking appUrl:(NSString *)appUrl
  
上記initializeメソッドで共通の第一引数は**トラッキングID**です。  

2番目のメソッドの第二引数は、コンバージョン計測を行うかどうかのフラグです。
第三引数はコンバージョン計測実行後にWebブラウザからアプリに遷移するために必要なアプリのURLスキームです。第二引数でNOを指定している場合は利用されません。

例

    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        [GNDTracker initialize:@"12345678" sourceTracking:YES appUrl:@"sampleapp://jp.co.geniee.sample"];
        (略)
        return YES;
    }

SDK初期化以外にもSDKへの設定をここで行います。  
例としてアプリ内課金の課金情報の送信設定とログ出力レベルの設定です。

例

    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        [GNDTracker initialize:@"12345678" sourceTracking:YES appUrl:@"sampleapp://jp.co.geniee.sample"];
        [GNDTracker setAutoSubmitForPayment:YES];
        [GNDTracker setLogLevel:GNTLogLevelVerbose];
        (略)
        return YES;
    }

###コンバージョン計測の設定

コンバージョン計測を実行する場合、コンバージョン計測を実施後にURLスキームの仕組みを利用してアプリ(SDKを利用し実装しているアプリ)に制御を戻す必要があります。

そのため以下の手順が必要です。

 * アプリのURLスキームの設定
 * UIApplicationDelegateプロトコルのopenURLメソッドの実装

アプリのURLスキームの設定は、導入のドキュメントを参照してください。

AppDelegate.mファイルでUIApplicationDelegateプロトコルのopenURLメソッドを実装します。  
openURLメソッドに渡されたパラメータをGNDTrackerのhandleUrlSchemeメソッドに渡しています。

例

    - (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation {
        [GNDTracker handleUrlScheme:url sourceApplication:sourceApplication annotation:annotation];
    }
