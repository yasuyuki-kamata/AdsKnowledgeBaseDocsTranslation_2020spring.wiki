# 広告出稿統計API

## 概要
**注**：以下のドキュメントは、現行の API バージョンに適用されます。ドメインおよび機能の側面は一般リリースで変更される可能性があります。

統計 API は、広告主が CSV 形式でユーザー獲得統計データを取得するのに使用できる HTTP インターフェースです。

## 認証
Unity Ads 統計 API を使用するには API キートークンが必要です。API キートークンは、[ダッシュボード](https://acquire.dashboard.unity3d.com/)で左のナビゲーションバーの「**Settings**」画面から生成できます。

**注**：この API キーは、特定のユーザー名に対して生成されます。そのユーザー名が組織から削除されると、その API キーは自動的に無効になります。これは、サードパーティー製やその他のビジネスインテリジェンスソリューションとの統合の一環として API キーを使用する場合に注意してください。

キートークンの用途は 2 つあります:

1. GET リクエスト URL の `apikey` パラメーターにキートークンを入れます。例を次に示します:

```
https://stats.unityads.unity3d.com/organizations/:organization_id/reports/acquisitions?apikey=<token>
```

2. GET リクエストの `Authorization` ヘッダーに、プレフィックス `Bearer` を付けてキートークンを入れます。例を次に示します:

```
curl
https://stats.unityads.unity3d.com/organizations/:organization_id/reports/acquisiti
ons -H "Authorization: Bearer <token>"
```

## GET リクエスト
以下の例の URL に対して GET リクエストを行います。

```
https://stats.unityads.unity3d.com/organizations/:organizationId/reports/acquisitions?splitBy=campaignSet,country&fields=timestamp,campaignSet,country,clicks,installs,spend&apikey=<token>
```

### パラメーター
以下のパラメーターは、リクエストされたデータの期間と範囲を定義します。

| **パラメーター** | **説明** | **例** | 
| :---      | :---        |:---     |
| `start` | データを取得する期間の開始日時（必須） | `start={ISO 8601 timestamp}` |
| `end` | データを取得する期間の終了日時（必須） | `end={ISO 8601 timestamp}` |
| `scale` | データの時間単位（デフォルトは `all`） | <ul><li>`scale={all}`</li><li>`scale={hour}`</li><li>`scale={day}`</li><li>`scale={week}`</li><li>`scale={month}`</li><li>`scale={quarter}`</li><li>`scale={year}`</li></ul> |

時間の形式の例: `2017-06-01T00:00:00.000Z`

## フィルター
リクエストに次のリストにあるフィルターを適用できます。

| **Filter** | **説明** | **例** |
| :---   | :---        |:---     |
| `campaignSets` | キャンペーンセットID（複数の場合はカンマ区切りのIDリスト） | `campaignSets=[:campaign_set_id]` |
| `campaigns` | キャンペーンID（複数の場合はカンマ区切りのIDリスト） | `campaigns=[:campaign_id]` |
| `targets` | ターゲットゲームID（複数の場合はカンマ区切りのIDリスト） | `targets=[:target_id]` |
| `adTypes` | 広告タイプ（複数の場合はカンマ区切りのリスト） | `adTypes=[(video)]` |
| `countries` | 国名コード（複数の場合はカンマ区切りのコードリスト、例: `US`, `FI`, `RU` ） | `countries=[:country_code]` |
| `stores` | アプリストア（複数の場合はカンマ区切りのリスト） | `stores=[(apple)]` |
| `platforms` | プラットフォーム（複数の場合はカンマ区切りのリスト） | `platforms=[(ios)]` |
| `osVersions` | OSバージョン（複数の場合はカンマ区切りのリスト、例: `1.0.0`, `2.1.0`） | `osVersions=[:os_version]` |
| `creativePacks` | クリエイティブパック（複数の場合はカンマ区切りのリスト） | `creativePack=[:creativePack_id]` |
| `sourceAppId` | フィルターする配信面アプリ ID のカンマ区切りリスト。この ID は、そのゲームのアプリストアページから派生される識別子です。移行前は、これは `source_id` または `source_game_id` と呼ばれていました。この識別子は、12 文字の大文字と小文字が区別される英数字の文字列です。注を参照してください。  | `sourceAppId=[:source_app_id]` |
| `exchange` | アドエクスチェンジ（複数の場合はカンマ区切りのリスト） | `exchange=[unity]` |
| `reachExtension` | フィルターする外部サプライ配信面アプリを示すカンマ区切りリスト。`unity` または `exchanges` のいずれかの値を設定できます。  | `reachExtension=[exchanges]`|

さらに、次のように、データの分割に使用するディメンションのカンマ区切りリストを指定できます。

```
splitBy=[(campaignSet|creativePack|adType|campaign|target|sourceAppId|store|country|
platform|osVersion|exchange)]
```

次のように記述すると、レポートに表示するカンマ区切りフィールドを指定できます。

```
fields=[(timestamp|campaignSet|creativePack|adType|campaign|target|sourceAppId|store
|country|platform|osVersion|starts|views|clicks|installs|spend)] (default:all)
```

**注**: このフィールドパラメータを省略すると、すべてのフィールドが出力されます。

**注**：識別子 `source_id` と `source_game_id` は非推奨になっています。これらは `SourceAppID`（`source_app_id`）に置き換えられました。非推奨になった source_game_id は整数でしたが、識別子 `SourceAppID`（source_app_id）は大文字と小文字が区別される 12 文字の英数字の文字列です。詳細については、[FAQ](./advertising#migration-to-source-app-id-faqs) を参照してください。

## レスポンス
データは、以下の区切り文字を使用して CSV 形式で返されます。

* カンマ（`,`）はフィールドを区切ります
* ピリオド（`.`）は小数点を示します
* 二重引用符（`" "`）はテキストフィールドを示します
* 改行文字は、フィールド内で行を区切ります。

### データの分割
`campaignSet` は、次の2つのフィールドに分割して出力されます:

* `campaign set id`
* `campaign set name`

`campaign` は、次の2つのフィールドに分割して出力されます:

* `campaign id`
* `campaign name`

`creativePack` は、次の2つのフィールドに分割して出力されます:

* `creative pack id`
* `creative pack name`

`target` は、次の3つのフィールドに分割して出力されます:

* `target id`
* `target store id`
* `target name`

**注**：データの分割に使用するディメンションが多すぎると、API を照会した場合の応答時間に影響する場合があります。遅延やタイムアウトを避けるため、`sourceAppId` と `country` を使用して分割する際は、一度に 1 日分のデータを照会することをおすすめします。

### 応答の例
```
$ curl -L
"https://stats.unityads.unity3d.com/organizations/:organizationId/reports/acquisitions?split
By=campaignSet,country&fields=timestamp,campaignSet,country,clicks,installs,spend&apik
ey=<token>"
timestamp,campaign set id,campaign set name,country,clicks,installs,spend
2013-03-01T00:00:00.000Z,50ed569d57fe1f324a15fbf7,"Campaign set #5",AU,71,30,45
2013-03-01T00:00:00.000Z,50ed569d57fe1f324a15fbf7,"Campaign set #5",CA,129,88,132
CONFIDENTIAL, Unity Technologies 2017
Advertiser Stats API
2013-03-01T00:00:00.000Z,50ed569d57fe1f324a15fbf7,"Campaign set
# 5",US,1745,855,1282.5
2013-03-01T00:00:00.000Z,50eeb7339e10c9d21c0225cb,"Campaign set
# 6",AT,39,19,28.5
2013-03-01T00:00:00.000Z,50eeb7339e10c9d21c0225cb,"Campaign set #6",AU,16,10,15
2013-03-01T00:00:00.000Z,50eeb7339e10c9d21c0225cb,"Campaign set
# 6",BE,209,120,180
```

