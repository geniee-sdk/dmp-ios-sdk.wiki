#初期化

###ヘッダのインポート

AppDelegate.mに以下を記述します。

    #import <GenieeDMP/GenieeDMP.h>


###初期化

AppDelegate.m内の applicaiton:application didFinishLaunchingWithOptions:launchOptions メソッド内にSDK利用時の初期化のコードを記載します。初期化メソッドは以下です。

1. + (void)initialize:(NSString *)trackingId
  
上記initializeメソッドの第一引数は**トラッキングID**です。

例

    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        [GNDTracker initialize:@"12345678"];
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
