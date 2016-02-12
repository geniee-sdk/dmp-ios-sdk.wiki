# 1 GenieeDMP SDKの概要

GenieeDMP SDKは組み込まれたアプリの操作や端末の情報を収集するライブラリです。

## 1.1 対象OSバージョン

iOS 6以降

## 1.2 iOS版 SDKで計測できるもの
- アプリのインストール
- コンバージョン計測（広告流入によるインストール）
- 任意に設定したイベント
- アプリのフォアグランド状態・バックグラウンド状態
- アプリ内課金イベント
- 端末内のインストール済みアプリ

## 1.3 データ収集の挙動
SDKで収集したデータは集計サーバに送信する前にいったんローカルDBに保存されます。
端末が一時的にネットワークに接続していなかった場合、その後アプリが通信可能な状態になってから保存データをサーバへ送信します。
データは最大1000件まで保持し、これを超えると古いデータから順番に削除されます。
（保存件数の上限は今後変更される可能性があります）

## 1.4 トラッキングIDの取得
Geniee SDKを利用するにあたりトラッキングIDを設定する必要があります。
トラッキングIDの取得については別途ご案内いたします。


# 2 SDK組み込み

下記の説明では開発環境としてXcode 7を使用しています。

## 2.1 プロジェクトの設定

### frameworkの追加

XcodeのBuild Phasesタブの Link Binary With Libraries に以下のframeworkを追加します。

* GenieeDMP.framework
* SystemConfiguration.framework
* AdSupport.framework
* StoreKit.framework
* CoreTelephony.framework
* CoreData.framework

GenieeDMP.framework以外はAppleから提供されているframeworkです。

参考画像
 
![](images/LinkBinary.png)

###  Reachabilityの追加

通信状態を確認するライブラリ、Reachabilityを追加します。

1. Reachabilityが既にプロジェクト、または利用する他ライブラリ内に含まれている場合、追加は必要ありません。追加するとコンパイル競合が発生します。
1. Reachabilityを使用していない場合は、提供SDK内のlibsフォルダ内のファイル(Reachability.hとReachability.m)をプロジェクトに追加します。

### Other Linker Flagsの設定

Build SettingsタブのOther Linker Flagsに **-ObjC** を追加します。
設定が漏れた場合、ビルドエラーとなります。


参考画像

![](images/Other_Linker.png)


## 2.2 初期処理の実装

トラッキングを行う前に初期処理が必要です。

### ヘッダのインポート

AppDelegate.mに以下を記述します。

    #import <GenieeDMP/GenieeDMP.h>


### 初期処理

AppDelegate.m内の applicaiton:application didFinishLaunchingWithOptions:launchOptions メソッド内でGNDTrackerの初期処理を行います。
次のメソッドを用います。

```
+ (void)initialize:(NSString *)trackingId
```
メソッドの引数には**トラッキングID**を指定してください。


実装例
```
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        [GNDTracker initialize:@"12345678"];
        (略)
        return YES;
    }
```

### オプション設定

初期処理の際にトラッキングの各種オプションを指定できます。

実装例(アプリ内課金イベントの自動送信とログレベルを設定)
```
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        [GNDTracker initialize:@"12345678"];
        [GNDTracker setAppUrl:@"sampleapp://jp.co.geniee.sample"];
        [GNDTracker setAutoSubmitForPayment:YES];
        [GNDTracker setLogLevel:GNTLogLevelVerbose];
        (略)
        return YES;
    }
```

以下のようなオプション設定があります。（詳細は別途説明）

| 設定                       | 値          | 概要                                 |
|:-------------------------:|:-----------:|:------------------------------------:|
|setAppUrl | アプリのURLスキーム   |コンバージョン計測後に復帰ためのURLスキーム    |
|enableInstalledAppsCollection   |boolean      |インストール済みアプリの収集機能を有効化する |
|setAutoSubmitForPayment   |boolean      |課金イベントの送信を自動的に行うかどうか |
|setLogLevel   |ログレベル      |SDKのログ出力レベルの設定 |


### ログレベル

ログレベルは次のメソッドで指定します。指定しない場合は、GNDLogLevelNoneがデフォルトになります。

```
[GNDTracker setLogLevel:GNTLogLevelVerbose];
```

ログレベルは以下のものがあります。

| 名称 | 説明 |
|:---------------|:---------------|
| GNDLogLevelNone | ログ出力をしない |
| GNDLogLevelError | エラー発生時用のログ出力をする |
| GNDLogLevelVerbose | 詳細なログ出力をする |

# 3 各種トラッキングについて

## 3.1 アプリのインストール情報の送信

アプリの初回起動時に、GNDTrackerの初期処理が実施されるとインストール情報のデータが送信されます。デベロッパーが明示的にイベント送信の処理を呼び出す必要はありません。
また、アプリが削除され再インストールされた場合はもう一度インストールイが送信されます。


## 3.2 コンバージョン計測

GenieeDMP SDKではWeb広告からのコンバージョン（ユーザがWeb広告をクリックしてインストール）の計測をサポートしています。
コンバージョン計測を実施する条件が整っている場合、以下のような流れで計測されます。

1. アプリがインストールされ起動する
2. SDKが初期処理内でコンバージョン計測の設定を確認する
3. 設定が有効であれば、SDKが自動で端末のブラウザを立ち上げコンバージョン計測URLにアクセスさせる
4. その後、カスタムURLスキーマの仕組みを利用してブラウザから元のアプリ画面に自動的に戻る


コンバージョン計測の中でカスタムURLスキーマを利用しているため、プロジェクトにその設定を行う必要があります。
下記のように設定を行ってください。

### URLスキーマの登録

Infoタブの URL Types という項目で + ボタンを押下しURLスキーマの設定を追加します。

参考画像

![](images/URL_Types.png)


設定後、ブラウザにURLを入力してアプリが立ち上がることを確認してください。
（上の例ではブラウザでURLをsampleapp://jp.co.geniee.sampleに指定するとアプリに遷移）


### SDKにアプリURLを指定
設定したURLスキームをもとに、コンバージョン計測後にブラウザから戻ってくるアプリ画面のURLをSDKの初期処理の際に指定します。

実装例
```
[GNDTracker initialize:@"12345678"];
[GNDTracker setAppUrl:@"sampleapp://jp.co.geniee.sample"];
```

SDKの初期処理でURLを指定しなかった場合、コンバージョン計測が実施されません。


### openURLメソッドの実装
AppDelegate.mを編集し、カスタムURLスキーマを利用したアプリ起動時に、GNDTrackerの処理を呼び出すようにします。
UIApplicationDelegateプロトコルのopenURLメソッド内で
GNDTrackerのhandleUrlSchemeメソッドを実行します。
handleUrlSchemeの引数には、openURLの引数をそのまま渡します。

実装例
```
    - (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation {
        [GNDTracker handleUrlScheme:url sourceApplication:sourceApplication annotation:annotation];
    }
```

### コンバージョン計測のテスト

テストを行うには、DMP管理ツール上で広告キャンペーンを登録しランディングページURLを取得する必要があります。詳細はGenieeよりご案内いたします。


### 制限事項

コンバージョン計測を行うアプリのアプリバージョンは、x.y.z (例:1.0.0) の形式で設定してください。
バージョンがx.y の形式ではコンバージョン計測に対応していません。


## 3.3 任意イベントの送信

アプリの処理内で任意のタイミングでデータ収集を行う場合はpushEventメソッドを利用してください。任意の文字列を送信することができるので、集計レポートで判別できるイベント名を指定してください。

```
 + (void)pushEvent:(NSString *)eventName;
```

またイベント名以外に複数の属性値を送信することも可能です。

```
+ (void)pushEvent:(NSString *)eventName attributes:(NSDictionary *)attributes;
```

## 3.4 アプリ内課金イベントの送信

アプリ内課金が発生した際にイベントを発行します。
課金時に自動的にサーバに送信される自動送信設定と、SDK利用者が手動で行うマニュアル送信設定があります。
両者の設定はSDKの初期化時に行います。
イベントの重複を避けるため自動送信設定時にマニュアル送信は併用しないでください。

* 自動送信の設定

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

* マニュアル送信の実装

以下メソッドを呼ぶ。

```
+ (void)pushPurchase:(NSString *)productId price:(float)price currency:(NSString *)currency
```

使用例

```
[GNDTracker pushPurchase:productId price:@(200.0) currency:@"JPY"];
```

## 3.4 アプリのフォアグラウンド状態・バックグラウンド状態の収集

GNDTrackerの初期化処理を行うと、アプリのフォアグラウンド移行、バックグラウンド移行を監視し自動でイベントを送信します。 デベロッパーが送信処理をアプリ内に実装する必要はありません。

## 3.5 端末内のインストール済みアプリの収集

GNDTrackerの初期化処理の際にオプションを有効にすると自動で端末内のインストール済みアプリの情報を収集します。 
デベロッパーが送信処理を呼び出す実装を行う必要はありません。 
情報の収集はアプリの起動時またはフォアグラウンド移行時に行われます。
前回の収集から最低１日以上経過しないと次の収集は実施しません。

SDKでアプリ収集を有効にするには以下のメソッドを呼び出します。
オプションを設定しない場合は無効のままです。

```
[GNDTracker enableInstalledAppsCollection:YES];
```

### info.plistの設定

当SDKを組み込んだアプリの Info.plist の末尾に以下の設定を追加してください。
arrayタグ内に、下記のようにインストールされていることを調べたいアプリのURLスキームを記載してください。

```
（省略）
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>(URLスキーム1)</string>
    <string>(URLスキーム2)</string>
    <string>(URLスキーム3)</string>
    ・・・(50個まで)・・・ 
</array>
```

上記メソッドで有効にしても、アプリが起動するごとにデフォルト設定である無効に変更されてしまいますので、有効にした場合は値をNSUserDefaultsに保持するなどして、GNDTrackerの初期化時に再度有効に切り替えるよう実装してください。

### 制限事項

iOS9以降では、iOSでの制限により、上記で調査が可能なアプリは50個までとなります。50個目以降に記述されたアプリは、インストールされていないものと判定されます。



