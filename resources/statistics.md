# 収益化の統計

## 概要
Unity Ads は、収益化の指標を分析するための堅牢なレポートツールを提供しています。概して、レポートへは以下のように 3 つのアプローチがあります。

* Developer Dashboard の「Statistics」セクションから [raw CSV データ](#downloading-raw-csv-data)をダウンロードする。
* Developer Dashboard の「Statistics」セクションで[自動レポート](#configuring-an-automated-report)を設定する。
* 収益化の[統計 API](#using-the-monetization-stats-api) を使用する。

## raw CSV データのダウンロード
組織の CSV レポートを生成するには、次の手順に従います。

1.Developer Dashboard の[「**Operate**」タブ](https://operate.dashboard.unity3d.com)で、左のナビゲーションバーから「**Statistics**」を選択します。
2.「**DOWNLOAD RAW DATA IN CSV FORMAT**」セクションの下で、レポートのパラメーターを設定します。日付範囲、データ分割（プラットフォーム別、国別、プレースメント別）、レポートする統計の粒度を指定します。
3.「**DOWNLOAD**」ボタンをクリックします。

![raw CSV ファイルのダウンロード](https://github.com/Applifier/unity-ads/wiki/resources/DownloadRawCSV.png)

特定のプロジェクトの CSV レポートを生成するには、「**Operate**」タブでプロジェクトを選択してから、同じ手順で行います。

## 自動レポートの設定
指定した頻度で自動レポートを作成するには、次の手順に従います。

1.Developer Dashboard の[「**Operate**」タブ](https://operate.dashboard.unity3d.com)で、左のナビゲーションバーから「**Statistics**」を選択します。
2.「**CONFIGURE AUTOMATED REPORTING**」セクションの下で、「**ADD NEW REPORT**」ボタンをクリックします。

![自動レポートの作成](https://github.com/Applifier/unity-ads/wiki/resources/AutomatedReport.png)

3.設定のプロンプトで、レポートに名前を付けてから、データ分割方法（国別、プレースメント別、プラットフォーム別）とレポートを生成する頻度を設定します。最後に、レポートの送信先となるメールアドレスを（複数指定する場合はカンマ区切りで）入力します。

![広告コンテンツフィルター](https://github.com/Applifier/unity-ads/wiki/resources/ConfigureAutomatedReport.png)

## 収益化の統計 API の使用
### 概要
開発者の多くの方々においては、**収益化の統計 API** のカスタマイズをお望みなのではないでしょうか。このようにカスタマイズすると、収益化データを CSV 形式で直接取得できます。この収益化 API は、Developer Dashboard に存在するものと同じ統計情報を取得しますが、これを使用することで独自の用途に合わせたプログラムでデータを取得することができるようになります。

統計 API の動作には次の 2 つの段階があります。

1.ユーザーが認証サーバーに対して [```GET``` リクエスト](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)を実行します。認証に成功すると、サーバーは 302 HTTP リダイレクトメッセージで応答します。この応答には統計サーバーの最終的な URL が含まれています。
2.ユーザーが署名付き URL に対して ```GET``` リクエストを実行すると、サーバーは、リクエストされたデータを CSV 形式でメッセージの本文に入れて返します。

### 認証
この API は Developer Dashboard のキーを使用します。このキーを見つける手順は次のとおりです。

1.Developer Dashboard の[「**Operate**」タブ](https://operate.dashboard.unity3d.com)で、自分の組織のダッシュボードが表示されていること（つまり、特定のプロジェクトが選択されていないこと）を確認します。
2.左のナビゲーションバーから「**Ad Data Export**」を選択してそのオプションを展開し、「**API Access**」を選択します。

![Developer Dashboard で API キーを確認する](https://github.com/Applifier/unity-ads/wiki/resources/APIkey.png)
 
この API キーを認証の GET リクエストに ```apikey``` パラメーターとして含める必要があります。

認証に成功すると、サーバーは 302 HTTP リダイレクトメッセージで応答します。```Location``` HTTP ヘッダーからリダイレクト URL を取得します。
 
このリダイレクト URL はデータを取得します。これは、すべての HTTP クライアントでサポートされている標準的な HTTP の動作です。たとえば、次のリクエストはファイルを直接コンソールに出力します。
 
```
curl -L 
"https://gameads-admin.applifier.com/stats/monetization-api?apikey=APIKEY"
``` 

統計サーバーからデータを取得するには、有効な URL 署名を使用する必要があります。認証に失敗した場合、認証サーバーからは、HTTP/1.1 200 OK ヘッダーと次のようなエラーメッセージを含む本文で応答します。
 
```
{"error":"Authentication error","responseCode":500,"status":"error"}
```

### リクエストフォーマット
収益化の統計 API は以下のリクエストフォーマットをサポートしています。

```
https://gameads-admin.applifier.com/stats/monetization-api?apikey=<apikey>&fields=<fields>[&splitBy=<splitbyfields>][&scale=<scale>][&start=<startDate>][&end=<endDate>][&sourceIds=<sourceIds>]
```

例を次に示します。

```
curl -L 
"https://gameads-admin.applifier.com/stats/monetization-api?apikey=a0db664ac99b65cb4h1825e878e06472477dd067752dbeec828cb3b14vb723ee&splitBy=zone,country&fields=adrequests,available,views,revenue&start=2016-01-01&end=2016-10-01&scale=day&sourceIds=1003843" > ~/Desktop/UnityAdsMonetization.csv
```

### データの分割
データを分割するには、以下のパラメーターを指定します。

| パラメーター  | 説明 |
| :---       | :---        |
|```<apikey>```|Developer Dashboard から取得した API 認証キー。|
|```<fields>```|以下の利用できるフィールドの列を定義するカンマ区切りのリスト。<br><br><ul><li>```adrequests```</li> <li>```available```</li> <li>```started```</li> <li>```views```</li> <li>```revenue```</li> <li>```platform```</li> <li>```all```</li></ul><br>**注**：値を空のままにすると、パラメーターの初期値は ```all``` となります。各メトリックの詳細な説明については、「[Unity Ads のメトリックについて](#understanding-unity-ads-metrics)」セクションを参照してください。 |
|```<splitbyfields>```|行を拡張し、以下のフィールドでデータを分割するカンマ区切りのリスト。<br><br><ul><li>```source```</li> <li>```zone```</li>	<li>```country```</li></ul><br>**注**：zone はプレースメントを指します。この値を空のままにすると、パラメーターの初期値は ```country``` になります。データを分割したくない場合は、```splitBy=none``` を使用してください。|
|```<scale>```|時間単位でデータを分割する値。1 日の区切りは 00:00 UTC となります。<br><br><ul><li>```hour```</li><li>```day```</li> <li>```week```</li> <li>```month```</li> <li>```quarter```</li> <li>```year```</li> <li>```all```</li></ul><br>**注**：```all``` を指定すると、時間単位での分割が解除され、指定された期間内の合計値が返されます。この値を空のままにすると、パラメーターの初期値は ```day``` になります。| 
|```<start>``` & ```<end>```|The start and end times of each data set.<br><br>**Note**: Negative numbers indicate days relative to the current date (for example, ```“start=-7”``` denotes 7 days ago). The date string uses [ISO format](https://en.wikipedia.org/wiki/ISO_8601) (for example, ```2017-12-17T14:00:00.000Z```). Start and end dates round to the next full hour (for example, ```14:00:05.000Z``` rounds to ```15:00:00.000Z```).|
|```<sourceIds>```|結果のフィルタリングに使用されるゲーム ID のカンマ区切りのリスト。<br><br>**注**：デフォルトでは、このパラメーターは関連する ID をすべて返します。たとえば、```sourceIds=1003843``` を指定すると、このゲーム ID に関連付けられたデータのみが表示されるよう結果がフィルタリングされます。| 

**注**：データを複数のディメンションに分割すると、CSV が飛躍的に増大するため、大きいデータセットはタイムアウトする場合もあります。サーバーによるリクエストの処理時間が 60 秒を超えると、リクエストはタイムアウトします。

収益化の統計 API に関してその他不明な点がある場合は、[サポートにお問い合わせ](mailto:ads-support@unity3d.co.jp)ください。

## Unity Ads のメトリックについて
### 用語
#### 広告リクエスト
ゲームクライアントは、SDK の初期化中に Unity Ads ネットワークに対して**_広告リクエスト_**を発行します。広告が**利用可能**である場合、この広告はキャッシュされ、サーバーは受信したリクエストを記録します。このキャッシュされた広告をプレイヤーが視聴すると、ゲームクライアントは新しいリクエストを送信します。

#### 広告開始（「インプレッション」も参照）
**_広告開始_**は、動画の再生が開始されたときにカウントされます。これは、**_インプレッション_**という呼び方の方が一般的です。ゲームによって生成されたインプレッションの質によって、獲得できる収益が決まります。

#### 利用可能
**_利用可能_**な広告とは、広告リクエストに対して成功したレスポンスを指します。

#### eCPM（Effective Cost per Mile）
**_eCPM_** とは、**_インプレッション_** 1000 回あたりにゲームが獲得する平均収益のことです。この値は、ゲーム内に表示される広告の入札額とその全体的なパフォーマンスによって決まります。つまり、広告スペースが広告主にとってどれだけ価値があるかを一般的に表現したものと考えることができます。

#### フィルレート
**_フィルレート_**とは、配信された**_利用可能_**な広告数を**_広告リクエスト_**数で割ったものです。Unity Ads のフィルレートは一般に 95% 以上を保持していますが、リージョンやプレイヤー人数の規模などのいくつかの要因によってフィルレートが下がる可能性があります。

Unity Ads の全世界でのフィルレートは 95% 以上ですが、広告プールがより小さい可能性がある、米国およびヨーロッパ以外のリージョンでは、必ずしも広告が利用可能であるとは限りません。重要なのは、ユーザーに広告を表示する前に、広告が利用可能であるかどうかをチェックすることです。

インプレッションを最大化するためのヒントについては、「[**ベストプラクティスガイド**](https://unityads.unity3d.com/help/resources/best-practices)」を参照してください。ユーザーが閲覧できる広告の最大数をさらに制限したい場合は、Unity Ads サポートにご連絡ください。

#### インプレッション（「広告開始」も参照）
**_インプレッション_**とは、サーバーから広告が取得された回数を示し、動画の再生が開始されるたびにカウントされます。インプレッションによって収益が生まれます。しかし、インプレッションの質は一様ではありません（下の「**_データの解釈_**」セクションを参照）。

#### 視聴数
**_視聴数_**は、プレイヤーが動画広告を最後まで視聴したときにカウントされます。

### データの解釈
次のセクションでは、考慮すべきデータポイント間の便利な関係性について説明します。

#### 広告開始のない広告リクエスト
テストモードの場合にこの問題が発生する可能性があります。テストモードが無効になっていることを確認してください。

#### eCPM が低い
この数値には、ゲームが提供するインプレッションの量と質の両方が影響します。そのため、組み込みデザインやマーケティング戦略の見直しを検討してください。以下のユーザーインタラクションタイプは、予想される質と収益が小さい順に記載されています。
 
1.広告開始（プレイヤーが広告をトリガーする）
2.完全視聴（プレイヤーが広告を最後まで視聴する）
3.クリック（プレイヤーが広告をクリックすると、外部の製品リンクに移動する）
4.インストール（プレイヤーがクリックすると、外部の製品ページに移動し、その製品がインストールされる）

収益化戦略を検討する際は上記の内容を念頭に置いてください。組み込みのヒントについては、「[**ベストプラクティスガイド**](https://unityads.unity3d.com/help/resources/best-practices)」を参照してください。

#### 広告リクエストに対するインプレッションの比率が低い
広告リクエスト率が低い場合、ユーザーがゲーム内の広告を視聴するよりも頻繁に Ads SDK が初期化していることを示す場合があります。広告リクエストは、SDK がゲーム ID の使用を初期化し、ネットワークに広告をリクエストしたときにカウントされ、これにより、広告はキャッシュ用に返されます。これらの広告が一切視聴されない場合は、組み込みデザインに以下の調整を加えることを検討してください。

* プレイヤーが広告を視聴する機会を増やすか、より目に付きやすくする。
* プレイヤーがリワード型広告の表示を選んだことに対するインセンティブを強化する。

その他の組み込みのヒントについては、「ベストプラクティスガイド」を参照してください。

#### 広告リクエスト、開始、視聴がない（レポートが空白）
広告配信サービスがオンになっていることと、Ads の初期化時に正しい**ゲーム ID** を呼び出していることを再確認してください。