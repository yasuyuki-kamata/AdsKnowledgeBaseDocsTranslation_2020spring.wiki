# プレースメント

## 概要
__プレースメント__は、ゲーム内でトリガーされる、収益化コンテンツを表示するイベントです。このガイドでは、プレースメントを設定、実装、パーソナライズする方法を説明します。

## プレースメントの管理
Developer Dashboard でプレースメントを管理する手順は次のとおりです。

1.[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで、プロジェクトを選択します。
2.左のナビゲーションバーから「**Monetization**」を選択し、プロジェクトの収益化オプションのリストを表示します。
3.広告プレースメントを管理および作成するために「__Placements__」を選択します。

## 新しいプレースメントの作成
新しい__プレースメント__を作成するには、「**ADD PLACEMENT**」をクリックして「**Add new placement**」設定ウィンドウを開きます。

指定した**プレースメント名**から自動的に__プレースメント ID__が生成されます。この ID をコード実装で呼び出します。プレースメント名は後で変更できますが、一度プレースメントを作成すると、対応する ID は変更できません。

### プレースメントタイプ
新しいプレースメントの作成時には、そのタイプを定義する必要があります。

* 「__Personalized Placements__」は、広告とアプリ内課金プロモーションの両方を表示する場合に選択します。このタイプでは、各プレイヤーの好みや予測 __LTV__ に基づいて広告の内容を決定する際に機械学習が使用されます。
* 「**Non-rewarded**」は、基本の__インタースティシャル__広告またはプロモーションコンテンツを表示する場合に選択します。非リワード型プレースメントを使用すると、プレイヤーは指定された時間が経過した後、広告をスキップできます。
* 「**Rewarded**」は、プレイヤーがインセンティブを受け取る代わりに広告またはプロモーションを表示することを選べるようにする場合に選択します。リワード型プレースメントを使用すると、プレイヤーは広告をスキップできません。
* 「__Banner__」は、専用のバナー広告プレースメントを作成する場合に選択します。

![新しいプレースメントの作成](https://github.com/Applifier/unity-ads/wiki/monetization/AddNewPlacement.png)

**注**：各 Unity Ads 適用プロジェクトには、便宜上、デフォルトで以下の 2 つの__プレースメント__が含まれています。

* ```video```：__動画広告__および__プレイアブル広告__形式に使用できる非リワード型プレースメントです。これにより、ユーザーは 5 秒後に広告をスキップできます。
* ```rewardedVideo```：__動画広告__および__プレイアブル広告__形式に使用できるリワード型プレースメントです。この場合、スキップはできません。

Unity の「[ベストプラクティスガイド](https://unityads.unity3d.com/help/resources/best-practices)」では、広告プレースメントの効果的な実装例を紹介しています。

プレースメントを設定するには、「**CREATE NEW PLACEMENT**」をクリックします。

### プレースメントの設定
プレースメントの設定は、ダッシュボードの「**Placements**」メニューから目的のプレースメントを選択するといつでも編集できます。

![プレースメント設定メニュー](https://github.com/Applifier/unity-ads/wiki/monetization/PlacementSettings.png)

利用可能な設定については、以下のように定められています。

#### 1.プラットフォーム固有の設定
各プラットフォーム（iOS や Android）固有の設定を行うには、設定メニューの右上隅にあるオプションアイコンをクリックし、「**Platform specific settings**」をクリックします。

![プラットフォーム固有の設定のプロンプト](https://github.com/Applifier/unity-ads/wiki/monetization/PlatformSettings.png)

プラットフォーム固有の設定を有効にしたら、プラットフォームごとに個別の設定を行う必要があります。

#### 2.Allow Skip
編集アイコンをクリックして、このプレースメントの広告をスキップできるようになるまでの秒数を指定します。

**ヒント**：プレースメントで[__リワード型広告__](https://unityads.unity3d.com/help/resources/best-practices#rewarded-ads)を実行するには、このオプションを「**No**」に設定すると、動画がスキップ不可になります。

#### 3.Content Types
「**Ads**」、「**IAP Promo**」、または両方を選択します。

「**Ads**」を有効にした場合は、以下の表示形式を選択できます。

* 「__Video ads__」はフルスクリーンの動画広告です。
* 「__Display ads__」はフルスクリーンの静止画像です。
* 「__Playable ads__」はフルスクリーンのインタラクティブ広告です。

「__IAP Promo__」が有効になっている場合は、プロモーションをプレースメントにリンクするか、「**Create IAP Promo**」をクリックすることができます（詳細については、[IAP Promo の組み込み](https://docs.unity3d.com/2019.1/Documentation/Manual/IAPPromo.html)に関するドキュメントを参照してください）。Personalized Placements をアクティブにするには、IAP Promo を有効にしてリンクする必要があります。

#### 4.Placement ID
__プレースメント ID__は、コード実装で参照する一意の識別子です。プレースメントの作成後は、それに対応する ID を変更することはできません。

#### 5.Status
デフォルトでは、新しいプレースメントのステータスは「**Live**」です。編集アイコンをクリックし、「**Enable Placement**」をオフにして「**SAVE**」をクリックすると、そのステータスが「**Disabled**」に変更されます。無効なプレースメントでは、収益化コンテンツが表示されません。

#### 6.Placement Name
編集アイコンをクリックしてプレースメント名を変更します。この設定を変更しても、__プレースメント ID__には影響しません。

**注**：Developer Dashboard は、現在、プレースメントでのセルフサービス式の __AR 広告__または__クロスプロモーション広告__をサポートしていません。いずれかのコンテンツタイプを提供したい場合は、以下のドキュメントを参照してください。

* [AR 広告の実装](https://unityads.unity3d.com/help/monetization/content-types#ar-ads-integration)
* [クロスプロモーションガイド](https://unityads.unity3d.com/help/monetization/content-types#cross-promotion-guide)

#### 7.音声のミュート（Muting）
デフォルトでは、新しいプレースメントの広告はミュートされていません。このプレースメントの広告のオーディオをデフォルトでミュートしたい場合は、編集アイコンをクリックして「**Mute audio**」をオンにします。

## ゲームへのプレースメントの実装
ゲームにプレースメントを実装するには、以下の 3 段階の手順があります。

1.Unity Ads SDK を、ゲームのランタイムライフサイクルの早い段階（できればローンチ段階）に初期化します。Unity では、最新の SDK（3.0 以降）の使用をおすすめします。
2.コード内で、指定したプレースメントを通じてプレースメントコンテンツを表示する準備ができているかどうかを確認します。
3.利用可能なコンテンツを取得して表示します。

コードの組み込みの包括的な手順については、各開発プラットフォームのドキュメントを参照してください。

* [Unity 開発者（C#）](https://unityads.unity3d.com/help/unity/integration-guide-unity)
* [iOS 開発者（Objective-C）](https://unityads.unity3d.com/help/ios/integration-guide-ios)
* [Android 開発者（Java）](https://unityads.unity3d.com/help/android/integration-guide-android)

## Personalized Placements
__Personalized Placements__ は、個々のプレイヤーの体験と顧客生涯価値を最適化するうえで役立つものです。各プレイヤーは最も有意義なエンゲージメントを受けて、プレイヤーのリテンションと収益を最大化します。リワード型または非リワード型の__プレースメント__に価値の高いゲーム内 __IAP__ プロモーションを追加することで、収益化のパフォーマンスを非常に大きくなります。Unity の機械学習アルゴリズムにより、予測されるプレイヤーの最大 __LTV__ に基づき、IAP オファーまたは動画広告のいずれかが表示されます。

リワード型 Personalized Placements を紹介する[サンプル動画をご覧ください](https://www.youtube.com/watch?v=6FfwECid9Yg)。

効果的に Personalized Placements を実装するための包括的なガイドについては、以下のご利用の開発プラットフォームに合わせた個別の組み込みガイドをご参照ください。

* [Unity 製ゲーム（C#）向けの Personalized Placements)](https://unityads.unity3d.com/help/unity/personalized-placements-unity)
* [iOS 開発者（Objective-C）向けの Personalized Placements](https://unityads.unity3d.com/help/ios/personalized-placements-ios)
* [Android 開発者（Java）向けの Personalized Placements](https://unityads.unity3d.com/help/android/personalized-placements-android)