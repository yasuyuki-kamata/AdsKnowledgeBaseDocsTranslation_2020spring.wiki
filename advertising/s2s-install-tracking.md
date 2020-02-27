# サーバー間（S2S）のインストールトラッキング

**注：**
Unity Ads でキャンペーンを正常に実行するには、サードパーティまたは自社のアトリビューションサービスのプロバイダーが必要です。

Unity Ads では、CPI キャンペーンの立ち上げを支援するため、開発者がサーバー間の統合を通じてインストールトラッキング情報を送信できるようにしています。そのため、宣伝対象のアプリケーションを更新して Unity Ads 専用のインストールトラッキングを組み込む必要がありません。このドキュメントでは、サードパーティのインストールトラッキングサービスまたは自前のアプリケーションサーバーを統合して、iOS と Android ゲームが新たにインストールされたら Unity Ads に通知する方法を説明します。

### ウィナーオンリートランスミッション（Winner-only Transmission）でのインストールトラッキング
すでに、[Kochava][4]（推奨される Unity [アセットストアパートナー](https://assetstore.unity.com/packages/add-ons/services/analytics/kochava-attribution-analytics-130522)）、[AppsFlyer][10]、[Adjust][11]、[Tune 社の Mobile App Tracking][5] など、外部のモバイルインストールトラッキングサービスを利用している場合は Unity Ads のトラッキング URL で簡単に通知設定をすることができます。通知については、インストールトラッキングサービスのビュー（もしくはインストールトラッキングサービスのクリック）の通知を行うように、インストールコンバージョンについて Unity Ads へ通知するようにご利用のインストールトラッキングサービスで、Unity Ads ポストバック URLを設定すれば可能です。

### トラッキング URL
[Unity Ads 管理パネル][2]を使ってキャンペーン用のカスタムトラッキング URL を定義できます。この URL はキャンペーンのインプレッション（またはクリック）時にユーザーの識別情報をインストールトラッキングサービスにレポートします。サービスはこの情報を使用して、その後のインストールを適切な広告ネットワークに帰属させ、そのネットワークに当該ユーザーの詳細をコールバックします。

#### 動的カスタムトラッキング URL トークン
トラッキング URL では、以下の動的置換トークンを利用できます。

|トークン|説明|
|-----|-----------|
|`{ifa}`（iOS の場合）|iOS の[広告識別子（IDFA）][6]。平文では、"33EB7AE0-2950-4A69-B290-88038EB4324D" のように、オリジナルの（大文字）形式で表されます。|
|`{ifa}`（Android の場合）|[Google Advertising ID][7]。"b7cd3f27-8064-44b6-b9f6-a7657a5f399d4" のように、オリジナルの（小文字の）形式で表されます。これは将来、Android ID に置き換わり、Android における主要な識別手段となります。移行期間中は、両方の識別子を併用する必要があります。|
|`{ifa_md5}`（iOS の場合）|iOS の[広告識別子（IDFA）][6]の md5 ハッシュ形式。"DE7A778EA2B8D2BCA909A860EC705090\ のように、大文字形式からハッシュされます。|
|`{ifa_md5}`（Android の場合）|[Google Advertising ID][7] の md5 ハッシュ形式。"53E2A8B25482634D1EE14245330AF063" のように、小文字形式からハッシュされます。|
|`{android_id_md5}`|Android デバイスの MD5 ハッシュされた [Android ID][8]。これは、Google Advertising ID {ifa} が使用できない場合（Google Play サービスが Android デバイスにインストールされていない場合）にのみ使用してください。MD5 ハッシュされた状態でのみ渡すことができます。例：MD5 ("dc57ba135d7521d8") = "5e0572516f9657268ae0a7ef4f7a5bd1"|
|`{ip}`|「123.123.123.123」という形式のユーザーの IP アドレス。これは情報提供の目的でのみ提供されるものです。インストールトラッキングにおけるユーザー識別には適していません。|
|`{country_code}`|ユーザーの ISO 3166-1 alpha-2 国コードで、小文字で表します（注：英国（グレートブリテンおよび北アイルランド連合王国）は gb で表します）。|
|`{campaign_id}`|Unity Ads キャンペーン ID。例："546b9257365339e0031572bd"|
|`{campaign_name}`|Unity Ads キャンペーン名|
|`{game_id}`|宣伝対象のゲームの Unity Ads ゲーム ID。例："11004"|
|`{source_game_id}`|パブリッシャーがユーザーに広告を見せるゲームの Unity Ads ゲーム ID。例："11017"|
|`{os}`| デバイスのオペレーティングシステム。例："9.2.1"（iOS）、"4.4.0"（Android）|
|`{device_type}`| デバイスタイプ。例："iPad4,1"、"motorola XT1254"、"samsung SM-G900F"|
|`{creative_pack}`| クリエイティブパックの名前。例："Video Creatives Pack - EN - 15s"|
|`{creative_pack_id}`| クリエイティブパックの一意識別子。例：“5beafbce74ed83001acb258c”|
|`{language}`| デバイスの言語。例："en-GB"|
|`{user_agent}`| デバイスユーザーのエージェント。例："Mozilla/5.0 (iPhone; CPU iPhone OS 9_3_5 like Mac OS X) AppleWebKit/601.1.46 (KHTML, like Gecko) Mobile/13G36"（iOS）、"Mozilla/5.0 (Linux; Android 6.0.1; SM-G920V Build/MMB29K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/52.0.2743.98 Mobile Safari/537.36"（Android） |
|`{device_make}`| デバイスのメーカー。例："Apple"（iOS）、"samsung"（Android）|
|`{device_model}`| デバイスモデル。例："iPhone7,2"（iOS）、"SM-G900F"（Android） |
|`{cpi}`| Cost per install in $US for example: 2.85  |
|`{video_orientation}`| 表示されたクリエイティブの向き（"portrait" または "landscape）を返します。注：Unity Ads SDK 2.0 以降でのみ利用可  |
|`{screen_size}`| Android デバイスでのみ利用可。広告ダッシュボードで利用できるターゲットを基にスクリーンのサイズ（small、normal、large、または xlarge）を返します。  |
|`{screen_density}`| Android デバイスでのみ利用可。広告ダッシュボードで利用できるターゲットを基にスクリーンの密度（ldpi、mdpi、hdpi、xhdpi、xxhdpi、xxxhdpi）を返します。  |



> **重要**
>
> **すべて**のトラッキング URL が以下の要件に準拠していることを確認してください。**準拠していない場合、アトリビューションが正しく機能しません**。
>
> * URL とすべてのリダイレクトで **HTTPS** が使用されていること
> * URL に少なくとも **{ifa}** の動的カスタムトークンが含まれていること
> * HTTP リダイレクトが、HTML/Javascript ではなく <a href="https://www.w3.org/Protocols/HTTP/HTRESP.html" target="_blank">HTTP 3XX コード</a>を使用して行われていること
> * URL が App Store または Google Play にリダイレクトしないこと
> 
> HTTPS をサポートしていないトラッキングプロバイダーを使用している場合は、adops-support@unity3d.com までご連絡ください。サポートいたします。

たとえば、次の AppsFlyer のトラッキング URL を見てみましょう。

```
https://app.appsflyer.com/id1063631875?idfa={ifa}&c={campaign_name}&af_sub2={source_game_id}&redirect=false
```
これは次のように表されます。

```
https://app.appsflyer.com/id1063631875?idfa=9C528B70-E96D-4590-8766-2A40ED2B3573&c=Unity_Android_USA_Target&af_sub2=33333&redirect=false
```

#### サーバーがインプレッションまたはクリックに反応する
トラッキング URL は、インプレッション（ユーザーがキャンペーンを見たとき）またはクリック（ユーザーが動画再生終了時に表示されるダウンロードリンクをクリックしたとき）のどちらの時点でも起動させることができます。**いずれの場合でも、この URL が Apple App Store または Google Play にリダイレクトされることはなく、サーバーは HTTP 200 OK で応答を返します。**UnityAds SDK は、それぞれのストアページをアプリシートにロードして、現在プレイ中のゲームの妨げにならないようにします。

### ポストバック URL リクエスト
ユーザーのコンバージョン、つまりキャンペンで新しいインストールがあったことのレポートは、ポストバック URL を通して行われます。インストールは HTTP GET リクエストでレポートできます。この URL は、iOS の場合、次のようになります。
```
https://postback.unityads.unity3d.com/games/[GAME_ID]/install?advertisingTrackingId=[YOUR_MACRO_FOR_IDFA]
```
Android の場合は次のようになります。
```
https://postback.unityads.unity3d.com/games/[GAME_ID]/install?advertisingTrackingId=[YOUR_MACRO_FOR_GOOGLE_AD_ID]
```
ここでは、`GAME_ID` に実際の Unity Ads ゲーム ID が入ります。この ID を調べるには、[Unity Ads 管理パネル][2]にログインし、「ACQUIRE」メニューの下でキャンペーンを選択し、ページのゲームリストを参照します。**現時点では、Unity Ads ゲーム ID の代わりに自作のゲームの iTunes ID または Google Play ID を使うことはできない**ことにご注意ください。

> 注：既存ユーザーの場合、引き続き旧 **impact.applifier.com** ドメインを新しい **postback.unityads.unity3d.com** ドメインと並行してご利用いただけますが、新しいドメインに移行することをおすすめします。

#### ポストバック URL パラメーター
ポストバック URL リクエストでは、以下の識別パラメーターを引き渡す必要があります。サポートされているパラメーターは以下のとおりです。

|キー|説明|
|---|-----------|
|`advertisingTrackingId`（iOS の場合）|[広告識別子（IDFA）][6]。大文字の "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX" 形式で表されます。すべてのインストールに必須です（raw 形式または md5 を使用してください）。|
|`advertisingTrackingIdMD5`（iOS の場合）|[広告識別子（IDFA）][6]の md5 ハッシュ形式。小文字形式からハッシュされます。すべてのインストールに必須です（raw 形式または md5 を使用してください）。|
|`advertisingTrackingId`（Android の場合）|[Google Advertising ID][7]。小文字の "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxx" 形式で表されます。利用できる場合は、すべてのインストールに必須です（raw 形式または md5 を使用してください）。|
|`advertisingTrackingIdMD5`（Android の場合）|[Google Advertising ID][7] の md5 ハッシュ形式。小文字形式からハッシュされます。利用できる場合は、すべてのインストールに必須です（raw 形式または md5 を使用してください）。|
| `gamerId`| Limited Ad Tracking（LAT）がオンになっているユーザーをアトリビュートするのに使用される一意の Unity Ads 識別子。この場合、広告識別子の値は 00000000-0000-0000-0000-000000000000 になります。GamerId 形式：58c116080dbe250047a2a398。**iOS のフィンガープリントに基づくユーザーをアトリビュートする場合は必須** |
|`rawAndroidId`| [Android ID][8]（元の小文字形式）。**非推奨**です。このパラメーターは、Android デバイスに正しく Google Play サービスが統合され、Google Play がインストールされている場合は不要です。Google Advertising ID を持たない Android インストール（Google Play サービスや関連項目が統合されていないデバイス）では必須です。|
|`androidId`| [Android ID][8]（元の形式からの MD5 ハッシュ）。**非推奨**です。このパラメーターは、Android デバイスに正しく Google Play サービスが統合され、Google Play がインストールされている場合は不要です。Google Advertising ID を持たない Android インストール（Google Play サービスや関連項目が統合されていないデバイス）では必須です。|
|`attributed`|このインストールが Unity Ads に帰属していて、課金対象になるかどうかを示すフラグ（1 または 0）。デフォルトでは attributed =1 です。attributed=0 の場合、インストールはプレイヤーにのみマークされますが、課金対象にはなりません。注：このパラメーターはブランケットトランスミッション方式（帰属するものだけでなく、すべてのインストールを送信する）場合のみ使用してください。|

### ポストバック URL 応答フォーマット
Unity Ads のインストールトラッキングサーバーからの応答は JSON として出力されます。メッセージを正常に受信した場合、このサーバーは *status* フィールドに「*ok*」の値を入れて返します。また、このサーバーは常に HTTP レスポンスコードを出力します。

ポストバックによってコンバージョンが成功した場合、つまり課金対象となるインストールが生じた場合、レスポンスにはパラメーター `"install":true` が含まれます。これが有効なコンバージョンではなかった場合（たとえば、ユーザーがすでにそのゲームをインストール済みの場合や遡及期間が経過していた場合）、レスポンスは `"install":false` となります。

さらに、コンバージョンが成功した場合には、ソースゲーム ID が sourceGame パラメーターに表示されます。広告主はこのパラメーターを使用して、特定のソースゲームやパブリッシャーを、生成するトラフィックの質に基づいてブロックできます。コンバージョンが成功しなかった場合は、sourceGame パラメーターが省略されます。

例：
```
{"install":true,"sourceGame":"11007","responseCode":200,"status":"ok"}
```
*status* フィールドが存在しない場合は、エラーが発生するとエラーフィールドに表示されます。

> 注：このステータスコードは、当該ポストバック呼び出しが課金対象のインストールとして Unity Ads に実際に記録されたのかどうか、その如何を示すものではありません。あくまでメッセージの受信と処理に成功したことで示すだけです。課金対象のインストールについては、代わりに "install":true を使用するようにしてください。

### サードパーティのインストールトラッキングサービス向けインストラクション


#### AppsFlyer
[AppsFlyer][10] に関するドキュメント：
- <a href="https://support.appsflyer.com" target="_blank">AppsFlyer ヘルプセンター</a>
- <a href="https://support.appsflyer.com/hc/en-us/sections/201695093-AppsFlyer-Ad-Network-Integration" target="_blank">UnityAds（旧 Applifier）統合</a>


#### Adjust
[Adjust][11] に関するドキュメント：
- <a href="https://docs.adjust.com/en/tracker-generation/" target="_blank">Adjust トラッカーの生成</a>
- <a href="https://docs.adjust.com/en/special-partners/unity-ads/" target="_blank">Unity Ads の組み込み</a>


#### Tune（旧 HasOffers）提供の MobileAppTracking
[MAT][5] に関するドキュメント：
- <a href="https://help.tune.com/marketing-console/setting-up-an-integrated-advertising-partner/" target="_blank">統合広告パートナーの設定</a>
- <a href="https://help.tune.com/marketing-console/attribution-analytics-getting-started-guide/" target="_blank">TUNE スターティングガイド</a>


#### Kochava
[Kochava][12] に関するドキュメント：
- <a href="https://support.kochava.com" target="_blank">Kochava サポート</a>
- <a href="https://support.kochava.com/campaign-management/create-an-install-campaign" target="_blank">インストールキャンペーンの作成</a>


[1]: https://zencoder.com/en/formats
[2]: https://unityads.unity3d.com/admin
[3]: https://www.hasoffers.com/
[4]: https://www.kochava.com/unity/
[5]: https://www.tune.com/
[6]: https://developer.apple.com/library/ios/#documentation/AdSupport/Reference/ASIdentifierManager_Ref/ASIdentifierManager.html
[7]: https://developer.android.com/google/play-services/id.html
[8]: https://developer.android.com/reference/android/provider/Settings.Secure.html#ANDROID_ID
[9]: https://unityads.unity3d.com/help/advertising/s2s-install-tracking#postback-url-request
[10]: https://www.appsflyer.com/
[11]: https://www.adjust.com/
[12]: https://www.kochava.com/
[13]: https://support.kochava.com/
