# 広告の統計 API

# 概要
**注**：以下のドキュメントは、現行の API バージョンに適用されます。ドメインおよび機能の側面は一般リリースで変更される可能性があります。

統計 API は、広告主が CSV 形式でユーザー獲得統計データを取得するのに使用できる HTTP インターフェースです。

# 認証
Unity Ads 統計 API を使用するには API キートークンが必要です。API キートークンは、[ダッシュボード](https://acquire.dashboard.unity3d.com/)で左のナビゲーションバーから「**Settings**」を選択することで生成できます。

**注**：この API キーは、特定のユーザー名に対して生成されます。そのユーザー名が組織から削除されると、その API キーは自動的に無効になります。これは、サードパーティー製やその他のビジネスインテリジェンスソリューションとの統合の一環として API キーを使用する場合に注意してください。

キートークンの用途は 2 つあります。

1.GET リクエスト URL の ```apikey``` パラメーターにキートークンを配置する。例を次に示します。

```
https://stats.unityads.unity3d.com/organizations/:organization_id/reports/acquisitions?apikey=<token>
```

2.GET リクエストの ```Authorization``` ヘッダーに、プレフィックス
```Bearer``` を付けてキートークンを配置する。例を次に示します。

```
curl
https://stats.unityads.unity3d.com/organizations/:organization_id/reports/acquisiti
ons -H "Authorization: Bearer <token>"
```

# GET リクエスト
以下の例の URL に対して GET リクエストを行います。

```
https://stats.unityads.unity3d.com/organizations/:organizationId/reports/acquisitions?splitBy=campaignSet,country&fields=timestamp,campaignSet,country,clicks,installs,spend&apikey=<token>
```

## パラメーター
以下のパラメーターは、リクエストされたデータの期間と範囲を定義します。

| パラメーター | 説明 | 例 | 
| :---      | :---        |:---     |
| **Start** | データの開始時刻。必須 | ```start={ISO 8601 timestamp}``` |
| **End** | データの修了時刻。必須 | ```end={ISO 8601 timestamp}``` |
| **スケール** | データの時間単位（初期値は ```all```） | ```scale={all}```<br>```scale={hour}```<br>```scale={day}```<br>```scale={week}```<br>```scale={month}```<br>```scale={quarter}```<br>```scale={year}``` |

時刻の形式の例：```2017-06-01T00:00:00.000Z```

## フィルター
リクエストに次のリストにあるフィルターを適用できます。

| フィルター | 説明 | 例 |
| :---   | :---        |:---     |
| **キャンペーンセット** | フィルターするキャンペーンセット ID のカンマ区切りリスト | ```campaignSets=[:campaign_set_id]``` |
| **キャンペーン** | フィルターするキャンペーン ID のカンマ区切りリスト | ```campaigns=[:campaign_id]``` |
| **ターゲットゲーム** | フィルターするターゲットゲーム ID のカンマ区切りリスト | ```targets=[:target_id]``` |
| **ソースゲーム** | フィルターするソースゲーム ID のカンマ区切りリスト | ```sources=[:source_id]``` |
| **広告タイプ** | フィルターする広告タイプ ID のカンマ区切りリスト | ```adTypes=[(video)]```<br>```adTypes=[(playable)]```<br>```adTypes=[(graphic)]``` |
| **国** | フィルターする国 ID のカンマ区切りリスト（例：US, FI, RU） | ```countries=[:country_code]``` |
| **ストア** | フィルターするストアのカンマ区切りリスト | ```stores=[(apple)]```<br>```stores=[(google)]```<br>```stores=[(xiaomi)]``` |
| **プラットフォーム** | フィルターするプラットフォームのカンマ区切りリスト | ```platforms=[(ios)]```<br>```platforms=[(android)]``` |
| **OS バージョン** | フィルターするオペレーティングシステムバージョンのカンマ区切りリスト（例：```1.0.0```, ```2.1.0```） | ```osVersions=[:os_version]``` |
| **クリエイティブパック** | フィルターするクリエイティブパックのカンマ区切りリスト | ```creativePack=[:creativePack_id]``` |

さらに、次のように、データの分割に使用するディメンションのカンマ区切りリストを指定できます。

```
splitBy=[(campaignSet|creativePack|adType|campaign|target|source|store|country|
platform|osVersion)]
```

次のように記述すると、レポートに表示するカンマ区切りフィールドを指定できます。

```
fields=[(timestamp|campaignSet|creativePack|adType|campaign|target|source|store
|country|platform|osVersion|starts|views|clicks|installs|spend)] (default:all)
```

**注**：fields パラメーターを省略すると、すべてのフィールドが出力されます。

# 応答
データは、以下の区切り文字を使用して CSV 形式で返されます。

* カンマ（```,```）はフィールドを区切ります。
* ピリオド（```.```）は小数点を示します。
* 二重引用符（```" " ```）はテキストフィールドを示します。
* 改行文字は、フィールド内で行を区切ります。

### データの分割
```campaignSet``` データを分割すると、次の 2 つのフィールドが作成されます。

* ```campaign set id```
* ```campaign set name```

```campaign``` データを分割すると、次の 2 つのフィールドが作成されます。

* ```campaign id```
* ```campaign name```

```creativePack``` データを分割すると、次の 2 つのフィールドが作成されます。

* ```creative pack id```
* ```creative pack name```

```target``` データを分割すると、次の 3 つのフィールドが作成されます。

* ```target id```
* ```target store id```
* ```target name```

**注**：データの分割に使用するディメンションが多すぎると、API を照会した場合の応答時間に影響する場合があります。遅延やタイムアウトを避けるため、```source``` と ```country``` を使用して分割する際は、一度に 1 日分のデータを照会することをおすすめします。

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