#導入手順

##必須項目

###frameworkの追加

Build Phasesタブの Link Binary With Libraries に以下のframeworkを追加します。

* GenieeDMP.framework
* SystemConfiguration.framework
* AdSupport.framework
* StoreKit.framework
* CoreTelephony.framework
* CoreData.framework

GenieeDMP.frameworkが今回提供するframeworkです。

それ以外のframeworkはApple提供のものです。

AdSupport.framework、StoreKit.frameworkの対象OSはiOS6以降となります。当SDKの対象OSはiOS6以降です。

参考画像  
![参考画像](wiki/images/LinkBinary.png)

###その他設定

Build SettingsタブのOther Linker Flagsに **-ObjC** を追加します。

参考画像  
![参考画像](wiki/images/Other_Linker.png)

###トラッキング IDの取得

事前にDMPの管理画面から**トラッキングID**(文字列)を発行します。  
SDKの初期化時にトラッキング IDが必要になります。

###URLスキームの設定

コンバージョン計測の実現のために、SDK利用アプリにてURLスキームの仕組みを利用します。コンバージョン計測を利用しない場合は以下を無視してください。

Infoタブの URL Types という項目で + ボタンを押下しURLスキームの設定を追加します。

参考画像  
![参考画像](wiki/images/URL_Types.png)
