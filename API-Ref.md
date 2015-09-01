## APIによるアクセス

SDKを利用せず Web API を利用することで DMP による分析が可能です。

### 概要

<dl>
<dt>メソッド</dt>
<dd>POST</dd>
<dt>エンドポイント</dt>
<dd>https://genieedmp.com/api/v1/store</dd>
<dt>フォーマット</dt>
<dd>x-www-url-form-encoded(QueryString)</dd>
<dt>その他</dt>
<dd>値が空のフィールドもkey=のみ送信する</dd>
<dt>レンスポンス</dt>
<dd>成功 200</dd>
</dl>

### リクエストヘッダ

| 項目 | ヘッダ名 | 必須 | フォーマット | ログ上の項目名 |
|:----------:|:-----------:|:------------:|:------------:|:------------:|
| トラッキングID | X-Tracking-ID | ○ | 文字列 | tid |

### リクエストボディ

| 項目 | キー | 必須 | フォーマット | サンプル | ログ上の項目名 | 説明 |
|:----------:|:-----------:|:------------:|:------------:|:------------:|:------------:|:------------:|
| イベントタイプ | type | ○ | 文字列 | install/purchase/event/active/inactive | et | インストール、通常イベント、課金イベントなどのイベント種別を識別 |
| イベントの発生時刻 | time | ○ | タイムスタンプ | 1429855067 | ets | イベントが発生した時のタインプスタンプ |
| イベント名 | event |  | 文字列 | tutorial | ev | 「チュートリアル完了」、「レベル10に達成」、などのイベント
開発者が任意文字列を指定可能 |
| 起動時間 | active-time |  | 整数 | 20 | act | 秒数 |
| アイテムID | product-id |  | 文字列 | jp.co.geniee.sampleapp.item1 | itm |  |
| 課金額 | product-price |  | float | 100 | prc |  |
| 通貨 | product-currency |  | 文字列(ISO4217) | JPY | cur |  |
| 広告ターゲティングID(IDFA/AAID) | target |  | 文字列 |  | atid |  |
| トラッキング拒否フラグ | lat |  | 真偽値 | 0 | lat | 端末側でトラッキング拒否しているかどうか |
| SDKバージョン | sdk-version |  | 文字列 | 1.0.0 | sv | GenieeDMP SDKのバージョン |
| OS | os | ○ | 文字列 | 1 | os | iOS:0 Android:1 |
| OSバージョン | os-version |  | 文字列 | 6.0 | osv | iOS/Androidのバージョン |
| アプリID | app-id | ○ | 文字列 | jp.co.geniee.sampleapp | app | iOS:アプリのアプリID Android:パッケージ名 |
| アプリバージョン | app-version |  | 文字列 | 1.0.0 | apv | アプリのバージョン |
| 端末名 | device |  | 文字列 | iOS:iPhone Android:LGL22 | dvc | 端末の型番 |
| 任意の属性データ | attributes |  | JSON文字列 | {"gamecoin":"100"} | atr | アプリ開発者が任意に設定できる情報 |
| 言語 | lang |  | 文字列 | ja | lang | 端末設定言語 |
| キャリア | carrier |  | 整数 | 44010 | car | SIMから取れる情報（docomo：44010、SoftBank：44020、AU：44050） |
| 通信種別 | network |  | 文字列 | wifi | nw |  |
| インストールアプリ一覧 | other-apps |  | 文字列(コンマ区切り) |  | oap |  |