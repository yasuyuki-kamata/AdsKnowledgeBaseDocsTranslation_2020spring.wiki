# 収益化スタートガイド

主要なモバイルゲームエンジンによって作成されている Unity Ads SDK では、Unity、xCode、Android Studio で開発したゲーム向けに網羅した収益化フレームワークが用意されています。この SDK は、広告、アプリ内課金、分析を合理化し、最先端の機械学習を使用して収益を最大化すると同時に優れたプレイヤー体験を維持します。始め方は簡単です。

このページでは、Unity Ads を使用して収益の最大化を実現するまでの道程をたどっていきます。手順に則して 1 つずつ進めるか、各自の開発段階に一番適していると思われる組み込み手順から始めてください。

## 準備
Unity Ads を初めて使用する場合は、実装の前に以下の基本的な手順を行ってください。

1.最新の Unity Ads アセットパッケージまたは SDK（[Unity（C#）](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123) | [iOS（Objective-C）](https://github.com/Unity-Technologies/unity-ads-ios) | [Android（Java）](https://github.com/Unity-Technologies/unity-ads-android/releases)）をダウンロードしてインポートします。
2.Developer Dashboard で Unity Developer（UDN）アカウントを[登録](https://id.unity.com/)します。
3.[Developer Dashboard](https://operate.dashboard.unity3d.com) を使用して収益化コンテンツ用の[プレースメントを設定](https://unityads.unity3d.com/help/monetization/placements)します。
4.[ベストプラクティスガイド](https://unityads.unity3d.com/help/resources/best-practices)を参照し、着手する前に収益化戦略への理解を深めるためにケーススタディを完了します。

## 実装
組み込みは、開発プラットフォームによって異なる場合があります。

1.Monetization API を使用して Unity Ads を組み込みます。[Unity（C#）](https://unityads.unity3d.com/help/unity/integration-guide-unity#basic-implementation) | [iOS（Objective-C）](https://unityads.unity3d.com/help/ios/integration-guide-ios#basic-implementation) | [Android（Java）](https://unityads.unity3d.com/help/android/integration-guide-android#basic-implementation)
2.基本的な広告の組み込みを展開します。
  * Reward players for watching ads: [Unity (C#)](https://unityads.unity3d.com/help/unity/integration-guide-unity#implementing-rewarded-ads) | [iOS (Objective-C)](https://unityads.unity3d.com/help/ios/integration-guide-ios#implementing-rewarded-ads) | [Android (Java)](https://unityads.unity3d.com/help/android/integration-guide-android#implementing-rewarded-ads)
  * Incorporate banner ads: [Unity (C#)](https://unityads.unity3d.com/help/unity/integration-guide-unity#implementing-banner-ads) | [iOS (Objective-C)](https://unityads.unity3d.com/help/ios/integration-guide-ios#implementing-banner-ads) | [Android (Java)](https://unityads.unity3d.com/help/android/integration-guide-android#implementing-banner-ads)
  * [拡張現実](https://unityads.unity3d.com/help/beta/ar-ads)（AR）広告を導入します。
3.ゲームでアプリ内課金を使用している場合は、[IAP Promo](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromo.html) を組み込みます。
  * Unity IAP を使用する場合：[Unity（C#）](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromoIntegration.html)
  * カスタム IAP 実装を使用する場合：[Unity（C#）](https://unityads.unity3d.com/help/unity/purchasing-integration-unity) | [iOS（Objective-C）](https://unityads.unity3d.com/help/ios/purchasing-integration-ios) | [Android（Java）](https://unityads.unity3d.com/help/android/purchasing-integration-android)
  * （オプション）[Native Promo](https://unityads.unity3d.com/help/beta/native-promo) アセットを使ってプロモーションをカスタマイズします。
4.広告およびプロモーションプレースメントを [Personalized Placements](https://unityads.unity3d.com/help/monetization/placements#personalized-placements) に変換して、Unity の収益最適化機能を利用します。

![収益最適化のフローチャート](https://github.com/Applifier/unity-ads/wiki/monetization/OptimizingRevenue.png)

## 管理、分析、最適化
Unity では、実装を超えた戦略の調整が可能です。

* [Unity Developer Dashboard](https://operate.dashboard.unity3d.com/) では、[広告の実装を管理](https://unityads.unity3d.com/help/resources/dashboard-guide)できます。このダッシュボードの[堅牢な指標ツール](https://unityads.unity3d.com/help/resources/statistics)を使用すると、データ駆動型のアプローチを採用し、収益化戦略を微調整できます。
* [広告をフィルターする](https://unityads.unity3d.com/help/resources/dashboard-guide#ad-content-filters)方法を学習し、ターゲットとなるオーディエンスを決定できます。
* 収益を見逃さないよう、ゲームがライブになったら必ず[ストアの詳細を追加](https://unityads.unity3d.com/help/resources/dashboard-guide#platforms)します。
* 標準イベントを実装すると、Unity の機械学習モデルがゲームの経済を基に収益化を最適化するのに役立ちます。[Unity（C#）](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityAnalyticsStandardEvents.html) | [iOS（Objective-C）](https://unityads.unity3d.com/help/ios/purchasing-integration-ios#unityanalytics) | [Android（Java）](https://unityads.unity3d.com/help/android/purchasing-integration-android#unityanalytics)
* [自動支払](https://unityads.unity3d.com/help/resources/revenue-and-payment#automated-payouts)にサインアップします。

## サポート
不明な点がある場合は、Unity がサポートいたします。問題の解決には、以下のリソースが役立つ場合があります。

* Unity Ads [コミュニティフォーラム](https://forum.unity.com/forums/unity-ads.67/)を閲覧する。
* Unity Ads [収益化のナレッジベース](https://support.unity3d.com/hc/en-us/sections/201163835-Ads-Publishers)を検索する。
* 質問がある場合は [Unity Ads サポートに問い合わせる](mailto:ads-support@unity3d.co.jp)。