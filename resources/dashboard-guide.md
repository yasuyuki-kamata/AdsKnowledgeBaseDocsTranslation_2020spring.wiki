# ダッシュボードガイド

[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブには、Unity プロジェクト全体の収益化を管理するためのツールが用意されています。このダッシュボードから[プレースメント](https://unityads.unity3d.com/help/monetization/placements)、フィルター、テストデバイス、IAP プロモーション、収益レポートを設定して予想収益を最大化できます。

# 組織レベルの操作
デフォルトでは、ダッシュボードへの入力は組織レベルで行います（詳細については、「[Unity Organizations](https://docs.unity3d.com/2018.1/Documentation/Manual/OrgsUnityOrganizations.html)」を参照してください）。「**Operate**」ランディングページ上の情報は、特定のプロジェクトではなく、組織全体に適用されます。

![ダッシュボードの「Operate」タブの組織レベルの操作](https://github.com/Applifier/unity-ads/wiki/resources/OperateNav.png)

左のナビゲーションバーを使用して目的のオプションを選択します。

## Dashboard
左のナビゲーションバーから「**Dashboard**」を選択すると、組織の収益化レポートが一目で分かる形で表示されます。組織の全プロジェクトの「**Total Revenue**」（合計収益）、「**Total [DAU](https://en.wikipedia.org/wiki/Daily_active_users)**」（合計 DAU）、「**Total New Users**」（合計新規ユーザー）に関する統計情報を参照できます。また、プラットフォームまたは日付範囲でデータをフィルタリングできます。

![組織の収益化の概要](https://github.com/Applifier/unity-ads/wiki/resources/OrgOverview.png)

## Projects
左のナビゲーションバーから「**Projects**」を選択すると、組織のプロジェクトのリストが表示されます。このリスト表示には、各プロジェクトの「**Total Revenue**」（合計収益）、「**Ad Revenue**」（広告収益）、「**New Users**」（新規ユーザー）、「**DAU**」（1 日あたりアクティブユーザー）、および「**ARPDAU**」（1 日あたりアクティブユーザーごとの平均収益）に関する情報が一目で分かるよう示されます。

![組織のプロジェクトのリスト表示](https://github.com/Applifier/unity-ads/wiki/resources/ProjectsList.png)

リストからプロジェクトを選択し、そのプロジェクトの操作設定を管理します（「[**プロジェクトレベルの操作**](#project-level-navigation)」セクションを参照）。

詳細については、「[**プロジェクトの管理**](#managing-projects)」セクションも参照してください。

## Ads Data Export
### Email & CSV
左のナビゲーションバーから「**Ads Data Export**」>「**Email & CSV**」を選択すると、組織の収益化レポートがエクスポートされます。

![組織の収益化データのエクスポート](https://github.com/Applifier/unity-ads/wiki/resources/ExportCSV.png)

レポートの設定の詳細については、「[**収益化の統計**](https://unityads.unity3d.com/help/resources/statistics)」のドキュメントを参照してください。

### Test Devices
左のナビゲーションバーから「**Ads Data Export**」 > 「**Test Devices**」を選択すると、iOS または Android デバイスを、デバイスを収益化せずに Unity Ads または IAP 組み込みのテスト用に登録できます。未公開のゲームで詐欺としてフラグが設定されないように組み込みをテストするために、これは重要です。

![テストデバイスの登録](https://github.com/Applifier/unity-ads/wiki/resources/RegisterDevice.png)

最初の入力フィールドにデバイスの名前を入力し、2 番目の入力フィールドに IDFA（広告用の識別子）を入力します。デバイスの IDFA を特定する方法の詳細については、[モバイルデバイス識別子を見つける方法](http://blog.mparticle.com/how-to-find-your-mobile-device-identifiers/)に関するドキュメントを参照してください。

### API Access
左のナビゲーションバーから「**Ads Data Export**」 > 「**API Access**」を選択すると、組織の API キーがあります。このキーは[収益化の統計 API](https://unityads.unity3d.com/help/resources/statistics#using-the-monetization-stats-api) を通じてレポートを生成するのに必要です。

## Invoicing
左のナビゲーションバーの「**Invoicing**」を選択して、[自動支払](https://unityads.unity3d.com/help/resources/revenue-and-payment#automated-payouts)を設定します。詳細については、「[**収益と支払**](https://unityads.unity3d.com/help/resources/revenue-and-payment)」のドキュメントを参照してください。

# プロジェクトレベルの操作
プロジェクトを選択すると、そのプロジェクトのダッシュボード設定が詳細に表示されます。

![ダッシュボードの「Operate」タブでのプロジェクトレベルの操作](https://github.com/Applifier/unity-ads/wiki/resources/ProjectNav.png)

左のナビゲーションバーを使用して目的のオプションを選択します。

## 概要
左のナビゲーションバーから「**Overview**」を選択すると、プロジェクトの収益レポートが一目で分かる形で表示されます。組織の全プロジェクトの「**Total Revenue**」（合計収益）、「**Average [DAU](https://en.wikipedia.org/wiki/Daily_active_users)**」（平均 DAU）、「**Day 1 Retention**」（Day 1 のリテンション）を参照できます。また、プラットフォームまたは日付範囲でデータをフィルタリングできます。

## Reporting
### Ad Revenue Report
左のナビゲーションバーから「**Reporting**」 > 「**Ad Revenue**」を選択すると、プロジェクトの広告収益の詳細が表示されます。

![個々のプロジェクトの収益レポート](https://github.com/Applifier/unity-ads/wiki/resources/ProjectRevenueReport.png)

レポートの調整方法は、次のとおりいくつかあります。

1.プラットフォームまたは日付範囲でデータをフィルタリングします。
2.目的のメトリックを選択してデータをチャートとして視覚化します。
3.比較フィールドを変更して、様々なカテゴリでデータを分割し、分割されたデータどうしを比較します。
    * 「**Compare Date**」：選択された日付範囲の各日付ごとに広告収益をプロットします。
    * 「**Compare Platform**」：プラットフォームごとに広告収益をプロットします（「**Google Play Store**」、「**Apple App Store**」、「**Others**」）。
    * 「**Compare Country**」：国（**オーストラリア**、**カナダ**、**中国**、**ドイツ**、**フランス**、**英国**、**日本**、**韓国**、**ロシア**、**台湾**、**米国**、**その他**）ごとに広告収益をプロットします。
    * 「**Compare to previous period**」：現在の日付範囲の広告収入を、その前の同等の日付範囲の広告収入に比較してプロットします。
    * 「**Compare Placements**」：[プレースメント](https://unityads.unity3d.com/help/monetization/placements)ごとの広告収益をプロットします。
    * 「**Compare All Projects**」：現在のプロジェクトの広告収益を、組織の他の Unity Ads 適用プロジェクトと比較できるようプロットします。
4.データをスプライングラフまたは棒グラフとして表示するか、もしくは CSV ファイルとしてエクスポートするかを選択します。

### IAP Purchases
左のナビゲーションバーから「**Reporting**」 > 「**IAP Purchases**」を選択すると、プロジェクトのアプリ内課金（[IAP](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityIAP.html)）の収益の詳細が表示されます。

![個々のプロジェクトの IAP 収益レポート](https://github.com/Applifier/unity-ads/wiki/resources/IAPRevenue.png)

日付範囲でデータをフィルタリングし、これをスプライングラフ、棒グラフ、積み上げグラフとして表示できます。

### IAP Promotions
左のナビゲーションバーから「**Reporting**」 > 「**IAP Promotions**」を選択すると、プロジェクトの [IAP Promo](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromo.html) のパフォーマンスの分析情報を表示できます。プロモーション設定の詳細については、「[**IAP Promo のインテグレーション**](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromoIntegration.html)」のドキュメントを参照してください。

![個々のプロジェクトの IAP Promo 収益](https://github.com/Applifier/unity-ads/wiki/resources/PromoRevenue.png)

以下のメトリックをプロモーションおよび日付範囲でフィルタリングできます。

* **IAP Revenue**：プロモーションオファーから生成された累計収益。
* **Users**：プロモーションオファーが露出されたユーザーの数。
* **ARPPU**：[課金ユーザーあたりの平均収益](https://en.wikipedia.org/wiki/Average_revenue_per_user)。
* **Conversions**：オファーを購入した露出ユーザーの割合。
* **Return Rate (7 days)**：プロモーションオファーが表示された後の 7 日間のユーザーのリテンション。

タイムラインでメトリック分析の上にカーソルを乗せると、その日のデータ全体が表示されます。

## Monetization
### Placements
左のナビゲーションバーから「**Monetization**」 > 「**Placements**」を選択すると、プロジェクトのプレースメントの作成および管理を行うことができます。詳細については、「[**プレースメント**](https://unityads.unity3d.com/help/monetization/placements)」のドキュメントを参照してください。

### 広告フィルター
「**Monetization**」 > 「**Ad Filters**」を選択すると、特定のデモグラフィックを対象として特定のコンテンツを表示することで、広告戦略を調整することができます。

**注**：広告フィルターは通常は効果的ですが、コンテンツカテゴリのブロックや年齢制限の適用によって、入札者プールが小さくなり、収益にマイナスの影響を及ぼす可能性があります。このバランスの詳細については、「[ベストプラクティスガイド](https://unityads.unity3d.com/help/resources/best-practices)」を参照してください。

![広告コンテンツフィルター](https://github.com/Applifier/unity-ads/wiki/resources/ContentFilters.png)

#### Category filtering
編集アイコンをクリックして、各プラットフォームで除外するカテゴリを編集します。追加するカテゴリをオンにして、「**Save**」をクリックして設定を確定します。

#### Age limits
編集アイコンをクリックして、各プラットフォームでゲームに適用する年齢制限を指定します。この制限を超えた年齢のオーディエンスを対象とする広告は、インプレッションに対する入札が禁止されます。「**Save**」をクリックして設定を確定します。

広告のフィルタリングに関してその他不明な点や独自のリクエストがある場合は、[Unity Ads サポートにご連絡](mailto:unityads-support@unity3d.com)ください。

### In-App Purchases
左のナビゲーションバーから「**Monetization**」 > 「**In-App Purchases**」を選択すると、プロジェクトの IAP プロダクトカタログのインポートおよび管理を行うことができます。完全なガイドについては、[**プロダクトカタログ**](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromoProducts.html)に関するドキュメントを参照してください。

### IAP Promotions
左のナビゲーションバーから「**Monetization**」 > 「**IAP Promotions**」を選択すると、プロジェクトの IAP Promo の作成および管理を行うことができます。完全なガイドについては、[**プロモーション**](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromoPromotions.html)に関するドキュメントを参照してください。

## 最適化
[Unity Analytics](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalytics.html) の独自の機能を使用して、ゲームを微調整しましょう。

### Tutorial Manager（ベータ）
Tutorial Manager は、ゲームのチュートリアルを個々のプレイヤーに適応させます。プレイヤーが経験豊富であっても初心者であっても、Unity はそのプレイヤーにぴったりの体験を提供します。これは、ゲームのリテンションの向上につながります。

Tutorial Manager の使用の詳細については、「**CONTACT US TO LEARN MORE**」をクリックして Web フォームに入力してください。

### LiveTune（ベータ）
LiveTune を使用すると、コンテンツの複雑さが動的に調整されるため、どのデバイスでも最適な品質とフレームレートパフォーマンスを実現できます。LiveTune では、パフォーマンスと品質の設定をスケーラブルな層にグループ化すると、デバイスごとに最適な品質レベルが自動的に判断され、数千規模のデバイスでパフォーマンスと品質の最適化が可能になります。

詳細については、[LiveTune](https://unitytech.github.io/livetune-plugin/)に関するベータドキュメントを参照してください。

### A/B テスト（ベータ）
A/B テストを実施することでゲームを改良できます。データに基づいて最適な設定を選択します。より良い意思決定に必要な洞察を得ることができます。

詳細については、[**A/B テスト**](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalyticsABTesting.html)に関するドキュメントを参照してください。

### Remote Settings
ダッシュボードからゲームのプロパティを制御するには、Remote Settings を使用します。アプリケーションアップデートをリリースする必要なく、ゲームの外観や動作を変更できます。

詳細については、「[**Remote Settings**](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalyticsRemoteSettings.html)」のドキュメントを参照してください。

## Analytics
データを利用してゲームを評価および改良するには、[Unity Analytics](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalytics.html) を使用します。

詳細な分析については、[Analytics ダッシュボード](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalyticsDashboard.html)に関するドキュメントを参照してください。

## 設定
### プロジェクト設定
左のナビゲーションバーから「**Settings**」 > 「**Project Settings**」を選択すると、プロジェクトの動作設定を表示および設定できます。

#### Game IDs
コード内で [Unity Ads](https://unityads.unity3d.com/help/unity/integration-guide-unity#initializing-the-sdk) SDK および [Unity IAP](https://docs.unity3d.com/2019.1/Documentation/Manual/UnityIAPInitialization.html) SDK を初期化するには、各プラットフォームの__ゲーム ID__ が必要です。これらの ID は編集できません。

![プラットフォーム固有のゲーム ID の確認](https://github.com/Applifier/unity-ads/wiki/resources/GameID.png)

#### Project info
プロジェクトの次のプロパティーは、ここにあります。

- 「**Project name**」：プロジェクトの名前。この設定をここで編集することはできませんが、組織の__オーナー__は[ダッシュボードの「Develop」タブ](https://developer.cloud.unity3d.com/)に移動し、「**Settings**」 > 「**General**」を選択してプロンプトに従うことでプロジェクトの名前を変更できます。
- 「__Project ID__」：プロジェクトの一意の識別子。
- 「**Age designation**」：米国において 13歳未満の子供を対象としたプロジェクトかどうかを示します（[COPPA](https://www.ftc.gov/enforcement/rules/rulemaking-regulatory-reform-proceedings/childrens-online-privacy-protection-rule) 準拠に必要です）。COPPA への準拠の方法を変更する必要がある場合は、[Unity Ads サポートにご連絡](mailto:unityads-support@unity3d.com)ください。

![プロジェクト固有の情報の確認](https://github.com/Applifier/unity-ads/wiki/resources/ProjectInfo.png)

#### Store IDs
必要に応じて、プロジェクトをゲームの Apple または Google Play アプリページの実際のストア ID にリンクします。この手順をスキップしても広告は表示されますが、Unity の広告パートナーからこの情報を求められる場合があります。収益の機会を最大にするため、ゲームがライブになっているときは必ずこの情報を含めるようにしてください。

![プロジェクトを実際のストア ID にリンクする](https://github.com/Applifier/unity-ads/wiki/resources/StoreIDs.png)

以下の URL のハイライト部分に示されているように、ゲームの URL から **Apple アプリストア ID** を抽出します。

![ゲームの Apple ストア ID を見つける](https://github.com/Applifier/unity-ads/wiki/resources/AppleStoreID.png)

以下の URL のハイライト部分に示されているように、ゲームの URL から **Google Play ストア ID** を抽出します。

![ゲームの Google ストア ID を見つける](https://github.com/Applifier/unity-ads/wiki/resources/GoogleStoreID.png)

**注**：最近公開したばかりのアプリについては、その ID を Unity が検出できない可能性があります。このエラーが発生した場合は、公開日から 5 ～ 7 日後にもう一度試してください。

#### Test mode
テストモードでは、実際の広告を表示することなく、組み込みをテストできます。「**Override client test mode**」を切り替え、「**Force test mode ON (i.e. use test ads) for all devices**」をオンにすることで、テストモードを使用してデバイス上のプログラム設定をオーバーライドできます。詐欺としてフラグが設定されないよう、組み込みをテストする前にテストモードを有効にすることが重要です。

![ゲームのテストモードのオーバーライド](https://github.com/Applifier/unity-ads/wiki/resources/TestMode.png)

#### Ad delivery status
「**Enable ad delivery**」トグルを使用すると、アプリケーションへの広告の配信を一時的に停止できます。

![ゲームへのライブ広告を一時的に中断する](https://github.com/Applifier/unity-ads/wiki/resources/AdDeliveryStatus.png)

### Analytics の設定
Unity Analytics データの管理に固有の設定にアクセスします。

詳細については、[Analytics の設定](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalyticsDashboardConfigure.html)に関するドキュメントを参照してください。

# プロジェクトの管理
プロジェクトを管理するには、[Developer Dashboard](https://operate.dashboard.unity3d.com/organizations) の「**Operate**」タブに移動し、いずれのプロジェクトも選択されていないことを確認します。左のナビゲーションバーから「**Projects**」を選択すると、組織のプロジェクトのリストが表示されます。

## プロジェクトの追加
「**NEW PROJECT**」をクリックすると、選択している組織の下にプロジェクトが作成されます。

![ダッシュボードで新しいプロジェクトを作成する](https://github.com/Applifier/unity-ads/wiki/resources/NewProject.png)

「**Add new project**」プロンプトに以下の情報を入力します。

![新規プロジェクト設定メニュー](https://github.com/Applifier/unity-ads/wiki/resources/AddNewProject.png)

1.「**Project name**」は、ダッシュボード UI でプロジェクトを識別するタイトルとして機能します。
2.「**Apple App Store ID**」はオプションですが、公開したゲームでは、サードパーティの広告パートナーへのアクセスを最大化するため推奨されます。
3.「**Google Play Store ID**」はオプションですが、公開したゲームでは、サードパーティの広告パートナーへのアクセスを最大化するため推奨されます。<br><br>**注**：ストア ID は後からいつでも追加できます。それには、プロジェクトを選択し、「**Monetization**」 > 「**Platforms**」 > 「**ADD STORE DETAILS**」を順に選択します。関連するストア ID を調べる方法の詳細については、ストア詳細の追加に関するセクションを参照してください。<br><br>
4.ゲームの対象を米国の 13 歳未満のオーディエンスにする場合は、COPPA への準拠を指定していることを確認します。

「**ADD PROJECT**」をクリックしてプロジェクトを作成します。Developer Dashboard に作成されたプロジェクトでは、自動的に Operate サービスが有効になります。

## 既存のプロジェクトの有効化
Unity エディターで作成されたプロジェクトは、デフォルトでは Operate サービスが有効ではありません。プロジェクトの Operate サービスが有効になっていない場合は、ダッシュボードのプロジェクトリストでこれらのサービスを選択すると、有効にするよう求められます。

![既存プロジェクトの Operate サービスを有効にする](https://github.com/Applifier/unity-ads/wiki/resources/EnableServices.png)

「**TURN ON OPERATE**」をクリックし、アプリストア ID と COPPA 準拠指定を適切に設定してサービスを有効化します。

## プロジェクトの編集
プロジェクト名を編集したり、[プロジェクト名を別の組織に転送](https://support.unity3d.com/hc/en-us/articles/213524303-How-do-I-transfer-my-Project-to-a-different-Unity-Organization-)したりするには、[Developer Dashboard](https://developer.cloud.unity3d.com/) の「**Develop**」タブに移動し、左のナビゲーションバーから「**Settings**」 > 「**General**」を選択します。

## プロジェクトのアーカイブ
この[ヘルプ記事](https://support.unity3d.com/hc/en-us/articles/115000075126-How-do-I-archive-a-Project-)でハ、ダッシュボードで邪魔になった古いプロジェクトをアーカイブする方法およびアーカイブされたプロジェクトのステータスを表示または変更する方法について詳しく説明しています。
