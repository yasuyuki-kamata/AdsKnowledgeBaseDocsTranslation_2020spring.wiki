# インストール後のイベントを Unity に渡す


## 2 次コンバージョンのエンドポイント統合
イベントパラメーターは、Unity の機械学習アルゴリズムの調整やキャンペーンのパフォーマンス向上に役立ちます。[Audience Pinpointer のキャンペーン](./audience-pinpointer)は、リテンション最適化キャンペーンの場合にはセッションイベントデータを、収益最適化キャンペーンの場合には購入イベントデータが必要となります（詳細は、以下の「**必須となる Audience Pinpointer イベントパラメーター**」セクションをご参照ください）。こういったインストール後におけるイベントコールバックについては、サードパーティーのアトリビューションパートナーを通じて実装します。

### 必須となる Audience Pinpointer イベントパラメーターについて
Audience Pinpointer キャンペーンのイベントクエリには、必ず以下のコンポーネントを含めなければなりません。

| **コンポーネント** | **パラメーター** |
| ------------- | ------------- |
| ベース URL | `https://ads-secondary-conversion.unityads.unity3d.com/v1/events` |
| ユーザー ID | 以下のうち、いずれか一つ： <br><br> <ul><li>`ifa={iOS Identifier for advertising in iOS}`（iOS の場合は必須。IDFA も可）</li> <li>`aid={Google Play Advertising Identifier}`（Android の場合は必須）</li> <li>`android_id_md5={md5 hash of lowercase android id}`</li> <li>`gamer_id={Unity Ads gamer id}`（使用可能な場合）</li></ul> **注**：iOS と Android のどちらも大文字または小文字に関係なく広告 ID を使用できますが、iOS では大文字に、Android では小文字に変換されます。 |
| 広告トラッキングの設定 | <code>tracking_enabled={1&#124;0}</code> または <code>tracking_limited={1&#124;0}</code> |
| キャンペーンID |`campaign_id={Unity Ads campaign ID}`  |
| ゲーム ID | `game_id={Unity Ads ゲーム ID}`（必須。[広告ダッシュボード](https://acquire.dashboard.unity3d.com)のメインページでゲームのタイトルの下に掲載されます）<br><br> さらに、以下のいずれか：<br><br> <ul><li><code>platform={ios&amp;#124;android}&amp;store_id={itunes id&amp;#124;googleplay id}</code></li> <li><code>platform={ios&amp;#124;android}&amp;bundle_id={bundle id}</code></li> <li><code>platform={ios&amp;#124;android}&amp;project_id={Unity プロジェクト ID}</code></li></ul> iOS での許容値：`ios`, `itunes`、`iOS`、`iTunes`。<br><br>Android での許容値：`android`、`google`、`Android`、`Google`、`gplay`、`GooglePlay`。 |
| 最初のインストールのタイムスタンプ | `install_ts={unix time in seconds or milliseconds}` |
| イベント ID | ユーザーによってトリガーされたイベントを特定します。<br><br> `event={event name}`。この場合、イベント名は次のいずれかになります。<ul><li>`session`（ユーザーがゲームプレイセッションを開始したことを意味します。リテンション最適化キャンペーンの場合は**必須**）</li> <li>`purchase`（ユーザーが IAP を利用して何かを購入したことを意味します）および `value={amount}&currency={currency}`（収益最適化キャンペーンの場合、いずれも**必須**。金額は `1.23` のように小数点で指定します）</li></ul> |
| 元のコンバージョンがアトリビュートされるか | このユーザーの元のコンバージョンがこのネットワークにアトリビュートされているかどうかを示します。<br><br> `was_conversion_attributed=1` |

### 任意のイベントパラメーター
イベントクエリに以下のオプションコンポーネントを含めると、キャンペーンのパフォーマンスの改善に役立ちます。

| **コンポーネント** | **パラメーター** |
| ------------- | ------------- |
| タイムスタンプ | `ts={unix time in seconds or milliseconds}` <br><br> イベントが発生した時刻。デフォルトでは、イベントはエンドポイントに送信された時刻（またはそれに近い時刻）に発生します。 |
| イベント ID | イベントがセッションイベントまたは購入イベントではない場合：<br><br> `event={event name}`。この場合、イベント名は次のいずれかになります。<ul><li>`registration`（ユーザーがアプリに登録されたことを意味します）</li> <li>`spent_credits`（ユーザーがゲーム内通貨を使用してゲーム内アイテムを購入したことを意味します）および `value={how many credits}`（オプション）と `type={what type credits}`（オプション）</li> <li>`invite`（ユーザーがゲームに友達を招待したことを意味します）</li> <li>`share`（ユーザーがゲームを友達と共有したことを意味します）</li> <li>`level_complete`（ユーザーがステージを完了したことを意味します）および `value={level name}`（オプション）</li> <li>`tutorial_complete`（ユーザーがチュートリアルを完了したことを意味します）</li> <li>`achievement_unlocked`（ユーザーが実績を解除したことを意味します）</li> <li>`custom`（カスタムイベント）および `custom_event={custom_event_name}` と `value={value}&type={type}`（オプション）</li></ul> |
| テストモード | `test=1` <br><br> これはサービスに送信されるテストイベントです。エンドユーザーからの実際のイベントとはみなされません。 |
| トラッキングパートナー | `tracking_partner={tracking service name or other string to identify attribution provider}` |
| アプリ名 | `app_name=Game+Name` |
| 広告主名 | `advertiser_name=Advertiser+Name+In+Here` |
| 最初のインプレッションのタイムスタンプ | `impression_ts=1234567890` <br><br> Unix タイムスタンプ形式です。 |
| 最初のクリックのタイムスタンプ | `click_ts=1234567890` <br><br> Unix タイムスタンプ形式です。 |
| IP アドレス | `ip=123.456.78.90` |
| 広告ネットワーク | `ad_network=UnityAds` |
| 国 | `country=GB` |
| アプリバージョン | `app_version=1.2.3` |
| デバイスタイプ | デバイスモデルを表す文字列：<br><br> `device_type=iPhone6,2` <br><br> または <br><br> `device_type=samsung+GT-S7582` | 
| OS バージョン | `os_version=9.3.4` |
| 言語 | `language=en_US`  または `language=en` |

#### セッションイベントの例
`https://ads-secondary-conversion.unityads.unity3d.com/v1/events?ifa=AE06DF78-CA5A-46C3-BD44-1D3B6AA4D6E9&tracking_enabled=1&campaign_id=546b9257365339e0031572bd&game_id=UNITY_ADS_GAME_ID&platform=ios&store_id=123456789&event=session&ts=1466637860812&install_ts=1466637800175&was_conversion_attributed=1`

#### 購入イベントの例
`https://ads-secondary-conversion.unityads.unity3d.com/v1/events?ifa=AE06DF78-CA5A-46C3-BD44-1D3B6AA4D6E9&tracking_enabled=1&campaign_id=546b9257365339e0031572bd&game_id=UNITY_ADS_GAME_ID&platform=ios&store_id=123456789&event=purchase&value=1.0&currency=USD&ts=1466637860812&install_ts=1466637800175&was_conversion_attributed=1`