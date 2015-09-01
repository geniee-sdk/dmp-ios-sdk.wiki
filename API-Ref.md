## APIによるアクセス

SDKを利用せず Web API を利用することで DMP による分析が可能です。

### 概要

<dl>
<dt>メソッド</dt>
<dd>POST</dd>
<dt>エンドポイント</dt>
<dd>genieedmp.com/api/v1/store</dd>
<dt>フォーマット</dt>
<dd>x-www-url-form-encoded(QueryString)</dd>
<dt>その他</dt>
<dd>値が空のフィールドもkey=のみ送信する</dd>
<dt>レンスポンス</dt>
<dd>成功 200</dd>
</dl>

### リクエストヘッダ

| 項目名 | ヘッダ名 | 必須 | フォーマット | ログ上の項目名 |
|:-----------|------------:|:------------:|:------------:|:------------:|
| トラッキングID | X-Tracking-ID | ○ | 文字列 | td|

