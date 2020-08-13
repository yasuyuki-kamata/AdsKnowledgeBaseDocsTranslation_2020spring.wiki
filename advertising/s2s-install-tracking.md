# サーバー間（S2S）のインストールトラッキング

## 概要
Unity Ads では、CPI キャンペーンの立ち上げを支援するため、Unity では開発者がサーバー間の統合を通じてインストールトラッキング情報を送信できるようにしています。そのため、宣伝対象のアプリケーションを更新して Unity Ads 専用のインストールトラッキングを組み込む必要がありません。このドキュメントでは、iOS と Android のゲームが新たにインストールされたら Unity Ads に通知するように、サードパーティのインストールトラッキングサービスまたは自前のアプリケーションサーバーを統合する方法について説明します。

## サードパーティのインストールトラッキングサービス
Unity Ads でキャンペーンを正常に実行するには、サードパーティまたは自社のインストールトラッキングサービスが必要です。次のリンクでは、一般的なプロバイダーをいくつか紹介します。

[**Adjust**](https://www.adjust.com/)（[Unity 公認ソリューションパートナー](https://assetstore.unity.com/packages/tools/utilities/adjust-sdk-160890?_ga=2.7705970.1132953650.1586817391-860992937.1518555361)）
* [Unity Ads の組み込み](https://help.adjust.com/dashboard/integrated-partners/unity_ads)
* [Adjust トラッカー生成](https://docs.adjust.com/en/tracker-generation/)

[**AppsFlyer**](https://www.appsflyer.com/)
* [Unity Ads の組み込み](https://support.appsflyer.com/hc/en-us/articles/208005086-How-to-Configure-a-Campaign-with-Unity-Ads)
* [AppsFlyer ヘルプセンター](https://support.appsflyer.com)

[**Branch**](https://branch.io)（2019 年に Tune を買収）
* [Unity インストールトラッキングガイド](https://docs.branch.io/deep-linked-ads/unity-mobile-tracking/)

[**Kochava**](https://www.kochava.com/)
* [インストールキャンペーンの作成](https://support.kochava.com/campaign-management/create-an-install-campaign)
* [Kochava サポート](https://support.kochava.com)

## ウィナーオンリートランスミッション（Winner-only Transmission）でのインストールトラッキング
すでに [Kochava](https://www.kochava.com/unity/)（推奨される Unity [アセットストアパートナー](https://assetstore.unity.com/packages/add-ons/services/analytics/kochava-attribution-analytics-130522)）、[AppsFlyer](https://www.appsflyer.com/)、[Adjust](https://www.adjust.com/)、[Tune 社の Mobile App Tracking](https://www.tune.com/) など、外部のモバイルインストールトラッキングサービスを利用している場合は、そのインストールトラッキングサービスに視聴数（またはクリック数）を通知するように Unity Ads の[トラッキング URL](http://unityads.unity3d.com/help/advertising/configuring-campaigns#attribution-links) を設定し、その後、そのインストールトラッキングサービスに Unity Ads にインストールコンバージョン数を通知するように Unity Ads のポストバック URL を設定できます。

## トラッキング URL
[「Acquire」ダッシュボード](https://acquire.dashboard.unity3d.com/)を使用すると、キャンペーン用のカスタムトラッキング URL を定義できます。この URL はキャンペーンからインプレッション（またはクリック）時にユーザーの識別情報をインストールトラッキングサービスにレポートします。サービスはこの情報を使用して、その後のインストールを適切な広告ネットワークに帰属させ、そのネットワークに当該ユーザーの詳細をコールバックします。

### URL の要件
すべてのトラッキング URL が以下の要件に準拠していることを確認してください。準拠していない場合、トラッキングが正しく機能しません。

* URL とすべてのリダイレクトで [HTTPS](https://en.wikipedia.org/wiki/HTTPS) が使用されていること。
* URL に `{ifa}` の動的カスタムトークンが含まれていること（以下を参照）。
* HTTP リダイレクトが、HTML でも Javascript でもなく、[HTTP 3XX コード](https://www.w3.org/Protocols/HTTP/HTRESP.html)を使用して実行されていること。
* URL が Apple Store にも Google Play にもリダイレクトしないこと。
 
HTTPS をサポートしていないトラッキングプロバイダーを使用する場合は、[お問い合わせ](mailto:adops-support@unity3d.com)のうえサポートを依頼してください。

### 動的カスタムトラッキング URL トークン
トラッキング URL では、以下の動的置換トークンを利用できます。

| **トークン** | **説明** | **例** |
| --------- | --------------- | ----------- |
| `{ifa}`（iOS の場合） | 平文でオリジナルの大文字の形式で表される iOS の[広告識別子（IDFA）](https://developer.apple.com/library/ios/#documentation/AdSupport/Reference/ASIdentifierManager_Ref/ASIdentifierManager.html)。 |`1234ABCD-1234-5678-ABCD-1A2B3C4D5E6F` |
| `{ifa}`（Android の場合） | オリジナルの小文字の形式で表される [Google Advertising ID](https://developer.android.com/google/play-services/id.html)。これは将来、Android ID に置き換わり、Android における主要な識別手段となります。移行期間中は、両方の識別子を併用する必要があります。 | `1234ABCD-1234-5678-ABCD-1A2B3C4D5E6F` |
| `{ifa_md5}`（iOS の場合） | オリジナルの大文字の形式から MD5 ハッシュされた iOS の[広告識別子（IDFA）](https://developer.apple.com/library/ios/#documentation/AdSupport/Reference/ASIdentifierManager_Ref/ASIdentifierManager.html)。 | `1234567890ABCDEFGHIJK123456ABCDEF` |
| `{ifa_md5}`（Android の場合） | オリジナルの小文字の形式から MD5 ハッシュされた [Google Advertising ID](https://developer.android.com/google/play-services/id.html)。 | `1234567890ABCDEFGHIJK123456ABCDEF` |
| `{android_id_md5}` | Android デバイスの MD5 ハッシュされた [Android ID](https://developer.android.com/reference/android/provider/Settings.Secure.html#ANDROID_ID)。これは、Google Advertising ID `{ifa}` が使用できない場合、たとえば、Google Play サービスが Android デバイスにインストールされていない場合などにのみ使用してください。 | MD5 `12345678ABCDEFGH` = `123ABC456DEF789GHI012JKL345MNO67890` |
| `{ip}` | ユーザーの IP アドレス。これは情報提供の目的でのみ提供されるもので、インストールトラッキングにおけるユーザー識別には適していません。 | `123.123.123.123` |
| `{country_code}` | 小文字で表される、ユーザーの ISO 3166-1 alpha-2 国コード。<br><br>**注**：`"GB"` は、英国（グレートブリテンおよび北アイルランド連合王国）を表します。 | `GB` |
| `{campaign_id}` | Unity Ads キャンペーン ID。 | `12345678abcdefgh9012ijkl` |
| `{campaign_name}` | Unity Ads キャンペーン名。 | `my_ad_campaign` |
| `{game_id}` | 宣伝対象のゲームの Unity Ads ゲーム ID。 | `1234567` |
| `{source_app_id}` | 広告を表示しているアプリのユニバーサル配信面アプリ識別子。これは、大文字と小文字が区別される英数字の文字列です。2020 年 5 月の移行前は、これは `source_game_id` で表されていました。 | `9g74cAw7WM1L`|
| `{source_game_id}` | 2020 年 5 月 11 日をもって非推奨になりました。これは広告を表示しているゲームの Unity Ads ゲーム ID です。これは `source_app_id` に置き換わりました。 |`7654321`|
| `{os}` | デバイスのオペレーティングシステム。 | <ul><li>`9.2.1` (iOS)</li><li>`4.4.0` (Android)</li></ul> |
| `{device_type}` | デバイスのタイプ。 | <ul><li>`iPad4,1`</li><li>`motorola XT1254`</li><li>`samsung SM-G900F`</li></ul> |
| `{creative_pack}` | 広告で使用されているクリエイティブパックの名前。 | `Video Creatives Pack - EN - 15s` |
| `{creative_pack_id}` | 広告で使用されているクリエイティブパックの一意識別子。 | `5beafbce74ed83001acb258c` |
| `{language}` | デバイスの言語。 | `en-GB` |
| `{user_agent}` | デバイスのユーザーエージェント。 | <ul><li>`Mozilla/5.0` (iPhone; CPU iPhone OS 9_3_5 like Mac OS X)</li><li>`AppleWebKit/601.1.46` (KHTML, like Gecko)</li><li>`Mobile/13G36` (iOS)</li><li> `Mozilla/5.0` (Linux; Android 6.0.1; SM-G920V Build/MMB29K)</li><li>`AppleWebKit/537.36` (KHTML, like Gecko)</li><li>`Chrome/52.0.2743.98 Mobile Safari/537.36` (Android)</li></ul> |
| `{device_make}` | デバイスのメーカー。 | <ul><li>`Apple` (iOS)</li><li>`samsung` (Android)</li></ul> |
| `{device_model}` | デバイスのモデル。 | <ul><li>`iPhone7,2` (iOS)</li><li>`SM-G900F` (Android)</li></ul> |
| `{cpi}` | インストールあたりのコスト（米ドル）。 | `2.85` |
| `{video_orientation}` | 広告に表示されているクリエイティブの向き。 | <ul><li>`portrait`</li><li>`landscape`</li></ul> |
| `{screen_size}` | [「Acquire」ダッシュボード](https://acquire.dashboard.unity3d.com/)で利用できるターゲットに基づくスクリーンのサイズ。<br><br>**注**：スクリーンのサイズは Android デバイスでのみ利用できます。 | <ul><li>`small`</li><li>`normal`</li><li>`large`</li><li>`xlarge`</li></ul> |
| `{screen_density}` | Android デバイスでのみ利用可。[「Acquire」ダッシュボード](https://acquire.dashboard.unity3d.com/)で利用できるターゲットに基づくスクリーンの密度。<br><br>**注**：スクリーンのサイズは Android デバイスでのみ利用できます。 | <ul><li>`ldpi`</li><li>`mdpi`</li><li>`hdpi`</li><li>`xhdpi`</li><li>`xxhdpi`</li><li>`xxxhdpi`</li></ul> |

例として、次の AppsFlyer のトラッキング URL を見てみましょう。

```
https://app.appsflyer.com/id1234567890?idfa={ifa}&c={campaign_name}&af_sub2={source_app_id}&redirect=false
```

これは次のように表される可能性があります。

```
https://app.appsflyer.com/id1234567890?idfa=1234ABCD-1234-5678-ABCD-1A2B3C4D5E6F&c=Unity_Android_USA_Target&af_sub2=9g74cAw7WM1L&redirect=false
```

**注**：識別子 `Source`（`source_id`）は非推奨になりました。これは `SourceAppID`（`source_App_Id`）に置き換えられました。対応するトークンも、上のテーブルに示すように置き換えられています。

## インプレッションまたはクリックに対するサーバーの応答
トラッキング URL は、インプレッション（ユーザーが広告を視聴したとき）またはクリック（ユーザーが広告からダウンロードリンクをクリックしたとき）のどちらの時点でも起動させることができます。いずれの場合でも、この URL は Apple App Store にも Google Play にもリダイレクトされることはなく、サーバーは `HTTP 200 OK` メッセージで応答を返します。Unity Ads は、それぞれのストアページをアプリシートにロードして、プレイヤーをゲームの外部に移動させないようにします。

## ポストバック URL リクエスト
キャンペーンの結果、広告されていたゲームをインストールすることでコンバージョンしたユーザーは、ポストバック URL を介して報告されます。このレポートは、HTTP GET リクエストを使用して取得できます。

iOS の場合は、次の URL を使用します。

```
https://postback.unityads.unity3d.com/games/[GAME_ID]/install?advertisingTrackingId=[YOUR_MACRO_FOR_IDFA]
```

Android の場合は、次の URL を使用します。

```
https://postback.unityads.unity3d.com/games/[GAME_ID]/install?advertisingTrackingId=[YOUR_MACRO_FOR_GOOGLE_AD_ID]
```

`GAME_ID` のパラメーターは、Unity Ads [ゲーム ID](http://unityads.unity3d.com/help/resources/dashboard-guide#game-ids) です。この ID は、[「Acquire」ダッシュボード](https://acquire.dashboard.unity3d.com/)にログインし、「**Campaigns**」を選択すると見つかります。

**注**：既存のユーザーの場合、従来の [impact.applifier.com](impact.applifier.com) ドメインは引き続き、新しい [postback.unityads.unity3d.com](postback.unityads.unity3d.com) ドメインと並行して機能します。ただし、Unity では新しいドメインに移行することが推奨されます。

#### ポストバック URL のパラメーター
ポストバック URL リクエストでは、次の識別パラメーターを引き渡す必要があります。

| **パラメーター** | **説明** | **例** |
| ------------- | --------------- | ----------- |
| `advertisingTrackingId` (iOS) | 大文字の形式で表される[広告識別子（IDFA）](https://developer.apple.com/library/ios/#documentation/AdSupport/Reference/ASIdentifierManager_Ref/ASIdentifierManager.html)。これは、すべてのインストールに必須です（raw 形式または MD5 ハッシュされた形式のいずれの場合でも）。 | `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX` |
| `advertisingTrackingIdMD5` (iOS) | MD5 ハッシュされた小文字の形式で表される[広告識別子（IDFA）](https://developer.apple.com/library/ios/#documentation/AdSupport/Reference/ASIdentifierManager_Ref/ASIdentifierManager.html)。これは、すべてのインストールに必須です（raw 形式または MD5 ハッシュされた形式のいずれの場合でも）。 | |
| `advertisingTrackingId` (Android) | 小文字の形式で表される [Google Advertising ID](https://developer.android.com/google/play-services/id.html)。これは、すべてのインストールに必須です（raw 形式または MD5 ハッシュされた形式のいずれの場合でも）。 | `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX` |
| `advertisingTrackingIdMD5` (Android)| MD5 ハッシュされた小文字の形式で表される [Google Advertising ID](https://developer.android.com/google/play-services/id.html)。これは、すべてのインストールに必須です（raw 形式または MD5 ハッシュされた形式のいずれの場合でも）。 | |
| `gamerId` | 追跡型広告制限（LAT）がオンになっているユーザーをトラッキングするのに使用される一意の Unity Ads 識別子。この場合、広告識別子の値は `00000000-0000-0000-0000-000000000000` になります。これは、iOS のフィンガープリントに基づくユーザーをトラッキングするときは必須です。 | `58c116080dbe250047a2a398` |
| `rawAndroidId` | オリジナルの小文字の形式で表される [Android ID](https://developer.android.com/reference/android/provider/Settings.Secure.html#ANDROID_ID)。<br><br>**注**：このパラメーターは、Android デバイスに正しく Google Play サービスが統合され、Google Play がインストールされている場合は不要であるため、非推奨です。ただし、Google Advertising ID を持たないすべての Android インストールでは必須です。 | |
| `androidId` | MD5 ハッシュされた形式で表される [Android ID](https://developer.android.com/reference/android/provider/Settings.Secure.html#ANDROID_ID)。<br><br>**注**：このパラメーターは、Android デバイスに正しく Google Play サービスが統合され、Google Play がインストールされている場合は不要であるため、非推奨です。ただし、Google Advertising ID を持たないすべての Android インストールでは必須です。 | |
| `attributed` | このインストールが Unity Ads に帰属していて、課金対象になるかどうかを示すフラグ。デフォルト値（`attributed=1`）は、この条件が true であることを示します。条件が false（`attributed=0`）の場合、インストールはプレイヤーに対してのみマークされ、課金対象になりません。<br><br>**注**：このパラメーターはブランケットトランスミッション方式（帰属するものだけでなく、すべてのインストールを送信する）ときにのみ使用してください。 | <ul><li>`attributed=1`</li><li>`attributed=0`</li></ul> |

#### ポストバック URL レスポンスのフォーマット
Unity Ads のインストールトラッキングサーバーからのレスポンスは JSON ファイルとして出力されます。メッセージを正常に受信した場合、このサーバーは `status` フィールドに `ok` の値を入れて応答します。また、このサーバーは常に HTTP レスポンスコードを出力します。

ポストバックによって課金対象となるインストールというコンバージョンが成功した場合、レスポンスにはパラメーター `"install":true` が含まれます。これが有効なコンバージョンではなかった場合（たとえば、ユーザーがすでにそのゲームをインストール済みの場合や遡及期間が経過していた場合）、レスポンスは `"install":false` となります。

`status` フィールドが存在しない場合は、エラーが発生すると `error` フィールドに表示されます。

** 注**：このステータスコードは、当該ポストバック呼び出しが課金対象のインストールとして実際に記録されたのかどうか、その如何を示すものではありません。あくまでメッセージの受信と処理に成功したことで示すだけです。課金対象のインストールについては、代わりに `"install":true` フィールドを使用してください。
