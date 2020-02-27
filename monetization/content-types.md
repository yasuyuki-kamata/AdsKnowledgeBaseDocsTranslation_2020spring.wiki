# 収益化のコンテンツタイプ

## 概要
Unity の [Personalized Placements](https://unityads.unity3d.com/help/monetization/placements#personalized-placements) は、適切なタイミングでしかるべきプレイヤーに臨機応変に魅力的なコンテンツの組み合わせを提供することで収益を最も適合するようにいたします。ここでは、さまざまなコンテンツタイプを理解し、収益化戦略でこれらを活用する方法について学習しましょう。

### 拡張現実（AR）広告
AR 広告は、デジタルコンテンツを現実世界の中に直接組み込むことにより、完全没入型のインタラクティブ体験をプレイヤーに提供します。自身の物語を作り出すことにより、プレイヤーは主体性を持って、みずみずしく記憶に残るような体験をすることができます。

![AR 広告の例](https://github.com/Applifier/unity-ads/wiki/monetization/ARexample.png)

AR 広告をゲームに実装するには、下の[組み込みガイド](#ar-ads-integration)を参照してください。

### バナー広告
バナーは、依然としてモバイル広告費の中では軸となる広告収入源です。ゲームへのバナー広告の組み込みを検討しているすべてのパブリッシャーの方々に向けて Unity Ads は現在、バナープレースメントをサポートしております。

* [バナー広告の実装（Unity 開発者向け）](https://unityads.unity3d.com/help/unity/integration-guide-unity#implementing-banner-ads)
* [バナー広告の実装（ネイティブ iOS 開発者向け）](https://unityads.unity3d.com/help/ios/integration-guide-ios#implementing-banner-ads)
* [バナー広告の実装（ネイティブ Android 開発者向け）](https://unityads.unity3d.com/help/android/integration-guide-android#implementing-banner-ads)

![バナー広告の例](https://github.com/Applifier/unity-ads/wiki/monetization/BannerExample.png)

### ディスプレイ広告
ディスプレイ広告は、基本的な全画面のインタースティシャル広告で、プレイヤーが広告を閉じるまで表示されたままになります。これらの広告は、ロード中やステージの変わり目など、ゲームプレイ中の自然なポーズ(中断)や休憩時に戦略的に最も効果的に実装されます。

* [Unity Ads の実装（Unity 開発者向け）](https://unityads.unity3d.com/help/unity/integration-guide-unity)
* [Unity Ads の実装（ネイティブ iOS 開発者向け）](https://unityads.unity3d.com/help/ios/integration-guide-ios)
* [Unity Ads の実装（ネイティブ Android 開発者向け）](https://unityads.unity3d.com/help/android/integration-guide-android)
* [広告実装のベストプラクティスについてお読みください](https://unityads.unity3d.com/help/resources/best-practices)

![ディスプレイ広告の例](https://github.com/Applifier/unity-ads/wiki/monetization/DisplayAd.png)

### IAP Promo
IAP Promo はゲームを通してアプリ内課金の機会を提供することができるように、プロモーションアセットを提示します。これは、ゲーム内のストアへのトラフィックを促進して、魅力あるオファーへ注視させることにより収益を生み出します。プレースメントを設定して Product Catalog を設定するだけで、Unity の機械学習データモデルでは、適切なオファーを適切なプレイヤーに適切なタイミングで配信するという手間のかかる作業を実行できます。

* [Promo の概要](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromo.html)
* [Promo の組み込み（Unity IAP 開発者向け）](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromoIntegration.html)
* [Promo の組み込み（カスタム IAP ソリューションを使用する Unity 開発者向け）](https://unityads.unity3d.com/help/unity/purchasing-integration-unity)
* [Promo の組み込み（ネイティブ iOS 開発者向け）](https://unityads.unity3d.com/help/ios/purchasing-integration-ios)
* [Promo の組み込み（ネイティブ Android 開発者向け）](https://unityads.unity3d.com/help/android/purchasing-integration-android)
* [Promo のヒントとコツ](https://unityads.unity3d.com/help/resources/iapPromo)

![ゲーム内の IAP Promo 広告の例](https://github.com/Applifier/unity-ads/wiki/monetization/SeasonalPromo.png)

### プレイアブル広告
プレイアブル広告は、プレイヤーがインタラクションを通じて広告コンテンツと触れ合えるようにする広告ユニットです。プレイアブル広告の実装には、リワード型プレースメントと非リワード型プレースメントの両方を使用できます。

* [Unity Ads の実装（Unity 開発者向け）](https://unityads.unity3d.com/help/unity/integration-guide-unity)
* [Unity Ads の実装（ネイティブ iOS 開発者向け）](https://unityads.unity3d.com/help/ios/integration-guide-ios)
* [Unity Ads の実装（ネイティブ Android 開発者向け）](https://unityads.unity3d.com/help/android/integration-guide-android)
* [プレースメントの概要](https://unityads.unity3d.com/help/monetization/placements)

![プレイアブル広告の例](https://github.com/Applifier/unity-ads/wiki/monetization/PlayableAd.png)

### 動画広告
動画広告は最も一般的な形式の広告であり、Unity のベストプラクティスガイドで推奨されています。これは、プレイヤーが広告を最後まで視聴する対価としてインセンティブを受け取る、リワード型広告を実装する機会を作り出します。

* [Unity Ads の実装（Unity 開発者向け）](https://unityads.unity3d.com/help/unity/integration-guide-unity#implementing-rewarded-ads)
* [Unity Ads の実装（ネイティブ iOS 開発者向け）](https://unityads.unity3d.com/help/ios/integration-guide-ios#implementing-rewarded-ads)
* [Unity Ads の実装（ネイティブ Android 開発者向け）](https://unityads.unity3d.com/help/android/integration-guide-android#implementing-rewarded-ads)
* [動画リワード広告戦略を最適化する方法](https://unityads.unity3d.com/help/resources/best-practices)

[![動画広告の例を見る](https://github.com/Applifier/unity-ads/wiki/monetization/VideoAdCapture.png)](https://www.youtube.com/embed/6KUos_LjcbY?autoplay=1&disablekb=1&html5=1&iv_load_policy=3&modestbranding=1&showinfo=0)

### クロスプロモーション（ベータ）
クロスプロモーションはオープンベータ版の機能で、パブリッシャーはこの機能を使用して、自社のゲームのプロモーションを広告プレースメントのバックフィルとして表示できます。クロスプロモーションは通常の広告と同じように動作しますが、トラフィックを自分のアプリに誘導します。クロスプロモーションを使用するメリットとして次のことが挙げられます。

- ユーザーに他のアプリを紹介できます。
- 広告の機会損失にはなりません。クロスプロモーションは、他に表示できる広告がない場合のみに表示されるからです。
- インプレッションと広告リクエストの数を増やすことで、追加のインストールにつなげることができます。

詳細については、下の[クロスプロモーションのセットアップガイド](#cross-promotion-guide)を参照してください。

## セットアップガイド
### AR 広告の組み込み
AR（拡張現実）広告は、デジタルコンテンツを現実世界の中に直接組み込むことにより、完全没入型のインタラクティブ体験をプレイヤーに提供します。プレイヤーは斬新かつ記憶に残る体験をする機会を持つと同時に、自身の物語を作り上げることで当事者意識を感じることができます。AR 広告をプロジェクトに組み込むするには、以下で詳しく説明する手順に従ってください。

1.最新の SDK（[Unity](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123) | [iOS](https://github.com/Unity-Technologies/unity-ads-ios) | [Android](https://github.com/Unity-Technologies/unity-ads-android/releases)）をダウンロードしてインストールします。
2.端末のカメラのパーミッション設定にアクセスできるように[プロジェクトを設定](#configuring-a-unity-project)します。
3.AR コンテンツを受け取って表示するための[プレースメント](#implementing-a-dedicated-placement)と関連するスクリプトを作成します。
4.プロジェクトの AR 広告を有効にするために [Unity Ads チームに連絡](#enabling-ar-content-through-unity)します。

#### 要件
Unity プロジェクトに AR 広告を実装する前に、以下の要件を満たしている必要があります。

* iOS バージョン 11 以降、iPhone バージョン 6s 以降、および Android バージョン 7 以降（[ARCore 対応デバイス](https://developers.google.com/ar/discover/supported-devices)）
* Unity Ads Monetization SDK バージョン 3.0.1 以降（[Unity](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123) | [iOS](https://github.com/Unity-Technologies/unity-ads-ios) | [Android](https://github.com/Unity-Technologies/unity-ads-android/releases)）

**警告**：現時点では、13 歳未満の子供を対象としたゲームで AR 広告を有効にすることは非推奨となっております。

#### Unity プロジェクトの設定
このセクションでは、Unity で広告を組み込む際のプロジェクトの設定について詳しく説明します。ゲームですでに AR 機能を使用している場合は、「[**実装**](#implementation)」セクションに進んでください。

##### カメラのパーミッションの設定
AR 広告は端末のカメラへのアクセスが要求されます。設定後、Unity Ads SDK はこのパーミッションの要求を処理できます。

**iOS**
1.Unity エディターで、「**Edit**」 > 「**Project Settings**」 > 「**Player**」を選択します。
2.プラットフォームタブメニューの iOS アイコンを選択し、「**Other Settings**」セクションまでスクロールします。****
3.「**Camera Usage Description**」フィールドを探し、ゲームが端末のカメラへのアクセスを必要とする理由の説明を入力します。「AR 広告表示のため」のように入力することをおすすめします。この設定の詳細については、「[iOS Player Settings](https://docs.unity3d.com/2018.2/Documentation/Manual/class-PlayerSettingsiOS.html)」のドキュメントを参照してください。

**Android**
1.Google AR コアライブラリをダウンロードします。

    * [こちら](https://mvnrepository.com/artifact/com.google.ar/core)から Maven リポジトリにアクセスします。
    * 最新バージョンをクリックします。
    * 「**Files**」の下に表示される「**.aar**」ボタンを選択します。

2.プロジェクトの *Assets/Plugins/Android* ディレクトリに *.aar* ファイルを置きます。
3.プロジェクトで AR 広告が機能するために必要な変更を加えたカスタム [Android マニフェスト](https://developer.android.com/guide/topics/manifest/manifest-intro)（*AndroidManifest.xml*）と、Android マニフェストをロードできるようにする *project.properties* ファイルをリクエストを Unity に連絡します。
4.提供された *UnityAdsARConfigManifest.zip* ファイルを解凍し、生成されたフォルダーをプロジェクトの *Assets/Plugins/Android* ディレクトリ内に置きます。

**重要**：Google 社の場合は、エンドユーザーは明示的にカメラパーミッションを付与するよう要求されます。Android 上の Unity AR 広告に対応しているゲームは、デフォルトで、ゲームの開始時にこのパーミッションを要求します。このパーミッションを要求するタイミングを後ろにずらす場合は、Android マニフェスト内の **unityplayer.SkipPermissionsDialog** 値を true に変更します。ただし、この設定はカメラだけではなく、そのゲームのすべてのパーミッション要求に影響します。Unity Ads がカメラへの要求を処理しますが、関連するコンポーネントにアクセスする前に、他のパーミッションのリクエスト（マイクへのアクセスなど）が必ず発生するようにしてください。プロジェクトのプラグインのいずれもこれをサポートしていない場合は、クラッシュが発生する可能性があります。このオプションを有効にする場合は、しっかりとテストすることをおすすめします。

#### Unity製ではないゲームの設定
このセクションでは、iOS または Android で組み込む際のゲームの設定について詳しく説明します。ゲームですでに AR 機能を使用している場合は、「[**実装**](#implementation)」セクションに進んでください。

##### カメラのパーミッションの設定
AR 広告は端末のカメラへのアクセスが要求されます。一度設定が完了すれば、Unity Ads SDK はこのパーミッションの要求を処理できるようになります。

**iOS**
ゲームの[プロパティリスト](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/AboutInformationPropertyListFiles.html)（*Info.plist*）に「**Privacy - Camera Usage Description**」キーを追加します。たとえば、この文字列値を「AR 広告がカメラへのアクセスを必要としています」のように設定できます。

![プロパティリストの Camera Usage Description キーの設定](https://github.com/Applifier/unity-ads/wiki/monetization/PropertiesList.png)

**Android**
1.ゲームの [Android マニフェスト](https://developer.android.com/guide/topics/manifest/manifest-intro)に以下の行を追加します（参考として *UnityAdsARConfigManifest.zip* に含まれている *AndroidManifest.xml* ファイルを参照してください）。

```
// マニフェストレベル
<uses-permission android:name="android.permission.CAMERA" />
// アプリケーションレベル
<meta-data android:name="com.google.ar.core" android:value="optional" />
```

2.ゲームの[ビルド設定ファイル](https://developer.android.com/studio/build/)（*build.gradle*）に依存ライブラリとして ARCore ライブラリを追加します。

```
dependencies {
    ...
    implementation 'com.google.ar:core:1.4.0'
}
```

ビルド時にエラーが発生する場合は、プロジェクトのビルド設定ファイルが次のように Google の Maven リポジトリを参照していることを確認してください。

```
allprojects {
    repositories {
        google ()
        …
    }
}
```

#### 実装
##### 専用プレースメントの実装
AR コンテンツ専用のプレースメントを実装します。現在、ダッシュボードは、AR コンテンツの有効化をサポートしていません。その代わり、容易に識別できるプレースメント ID（Unity のおすすめは「arPlacement」）を使用して、他のコンテンツには使用しない[プレースメントを設定](https://unityads.unity3d.com/help/monetization/placements)します。最後のセットアップ手順で、そのプレースメントの [AR コンテンツを有効化するために Unity にしてください](#enabling-ar-content-through-unity)。

##### プレースメントスクリプトの変更
専用の AR プレースメントのスクリプトで、プレースメントのロジックを次のように設定します。

* 利用可能な AR コンテンツが専用の AR プレースメントに適合するかどうかをチェックします。
    * 適合する場合は、AR プレースメントのコンテンツを表示します。
    * 適合しない場合は、別のプレースメントの広告またはプロモーションコンテンツが表示されます。

以下のコード例を参照してください。

**Unity 開発者（C#）**
次の例では、[```Monetization``` API](https://unityads.unity3d.com/help/unity/integration-guide-unity#monetization)（推奨）を使用して ```PlacementContent``` オブジェクトを取得し、AR 広告を表示しています。

```
using UnityEngine;
using UnityEngine.Monetization;

public class ARTest : MonoBehaviour {
    private PlacementContent MyPlacementContent;

    void Start () {
        Monetization.Initialize ("1234567", false);
        Monetization.onPlacementContentReady += PlacementContentReady;
    }

    public void ShowAd () {
        if (MyPlacementContent != null) {
            ShowAdPlacementContent ad = MyPlacementContent as ShowAdPlacementContent;
            ad.Show (myAdCallbackHandler); //  以下にあるコールバックハンドラに関する注意事項を確認してください
        }
    }

    public void PlacementContentReady (object sender, PlacementContentReadyEventArgs e) {
        Debug.LogFormat ("PlacementID: {0}, Object: {1}", e.placementId, e.placementContent.GetType ());
        if (e.placementId == "arPlacement") {
            MyPlacementContent = e.placementContent;
        }
    }
}
```

**注**：コールバックハンドラの実装の詳細については、C# での広告の組み込みに関する[ドキュメント](https://unityads.unity3d.com/help/unity/integration-guide-unity#adding-a-callback-method-to-your-script)を参照してください。

また、次の例では、代わりに [```Advertisement```](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/Advertisements.Advertisement.html) API を使用して AR 広告を表示しています。

```
if (Advertisement.IsReady ("arPlacement")) {
   ShowOptions so = new ShowOptions ();
   so.resultCallback = MyARAdCallbackHandler;
   Advertisement.Show ("arPlacement", so);
} else if (Advertisement.IsReady ()) {
   ShowOptions so = new ShowOptions ();
   so.resultCallback = MyAdCallbackHandler; 
   //  MyAdCallbackHandler を、すでに使用しているものに置き換えます
   Advertisement.Show (so);
}
```

**注**：スクリプトですでに複数のプレースメントから選択している場合は、専用の AR プレースメントの処理が最初に実行されるようにしてください。

ゲームをリビルドします。これで、ゲームは、[AR コンテンツを有効化](#enabling-ar-content-through-unity)すると受け取れるようになります。

**iOS 開発者（Objective-C）**
次の例では、[```UnityMonetization``` API](https://unityads.unity3d.com/help/ios/integration-guide-ios#unitymonetization)（推奨）を使用して ```UMONPlacementContent``` オブジェクトを取得し、AR 広告を表示しています。このコードは、[```UMONShowAdDelegate```](https://unityads.unity3d.com/help/ios/integration-guide-ios#umonshowaddelegate) デリゲートのデリゲートクラスとして実装してください。

```
-(void) showAdIfReady: {
    UMONShowAdPlacementContent * arPlacement = (UMONShowAdPlacementContent *) [UnityMonetization getPlacementContent: @"arPlacement"];
    if ([arPlacement isReady]) {
        [arPlacement show: self withDelegate: self];
    } else {
        UMONShowAdPlacementContent * interstitialPlacement = (UMONShowAdPlacementContent *) [UnityMonetization getPlacementContent: @"video"];
        if ([interstitialPlacement isReady]) {
            [interstitialPlacement show: self withDelegate: self];
        }
    }
}
```

また、次の例では、代わりに [```UnityAds```](https://unityads.unity3d.com/help/ios/legacy-integration-ios) API を使用して AR 広告を表示しています。

```
if ([UnityAds isReady: @"arPlacement"]) {
    [UnityAds show: self placementId: @"arPlacement"];
} else if ([UnityAds isReady: @"video"]) {
    [UnityAds show: self placementId: @"video"];
}
```

**注**：スクリプトですでに複数のプレースメントから選択している場合は、専用の AR プレースメントの処理が最初に実行されるようにしてください。

ゲームをリビルドします。これで、ゲームは、[AR コンテンツを有効化](#enabling-ar-content-through-unity)すると受け取れるようになります。

**Android 開発者（Java）**
次の例では、[```UnityMonetization``` API](https://unityads.unity3d.com/help/android/integration-guide-android#unitymonetization)（推奨）を使用して ```PlacementContent``` オブジェクトを取得し、AR 広告を表示しています。

```
protected void showAdIfReady() {
    PlacementContent arPlacement = UnityMonetization.getPlacementContent ("arPlacement");

    if (arPlacement instanceof ShowAdPlacementContent && arPlacement.isReady ()) {
        ((ShowAdPlacementContent) arPlacement).show (thisActivity, new ShowAdListenerAdapter () {
            @Override
            public void onAdStarted (String placementId) {
                Log.d ("UnityAds", "Starting AR ad!");
            }

            @Override
            public void onAdFinished (String placementId, UnityAds.FinishState withState) {
                Log.d ("UnityAds", "Finished an AR ad with state - " + withState);
            }
        });
    } else {
        PlacementContent interstitialPlacement = UnityMonetization.getPlacementContent ("video");


        if (interstitialPlacement instanceof ShowAdPlacementContent && interstitialPlacement.isReady ()) {
            ((ShowAdPlacementContent) interstitialPlacement).show (thisActivity, new ShowAdListenerAdapter () {
                @Override
                public void onAdStarted (String placementId) {
                    Log.d ("UnityAds", "Starting an interstitial ad!");
                }

                @Override
                public void onAdFinished (String placementId, UnityAds.FinishState withState) {
                    Log.d ("UnityAds", "Finished an interstitial ad with state - " + withState);
                }
            });
        }
    }
}
```

また、次の例では、代わりに [```UnityAds```](https://unityads.unity3d.com/help/android/legacy-integration-android) API を使用して AR 広告を表示しています。

```
String arPlacementId = "arPlacement";
String interstitialPlacementId = "video";

if (UnityAds.isReady (arPlacementId)) {
    UnityAds.show (self, arPlacementId);
} else if (UnityAds.isReady (interstitialPlacementId)) { 
    UnityAds.show (self, interstitialPlacementId);
}
```

**注**：スクリプトですでに複数のプレースメントから選択している場合は、専用の AR プレースメントの処理が最初に実行されるようにしてください。

ゲームをリビルドします。これで、ゲームは、[AR コンテンツを有効化](#enabling-ar-content-through-unity)すると受け取れるようになります。

**（オプション）サーフェストラッキングの調整**
AR 広告コンテンツにエンゲージしているユーザーの行動によっては、ゲームのサーフェストラッキングがオフになることがあります。これにより、オブジェクトが空中やその表面を浮遊する場合があります。このため、AR 広告用にカスタムハンドラを追加することをおすすめします。例を次に示します（C#）。

```
void MyARAdCallbackHandler (ShowResult result) {
   Debug.Log ("AR ad successfully finished with result " + result.ToString ());
   //  AR 広告からの戻りに関連したすべてのカスタムロジックを実装します。
}
```

##### Unity を通じた AR コンテンツの有効化
AR コンテンツを有効化するには Unity Ads に[連絡](mailto:ads-ar-support@unity3d.com)し、以下の情報を提供してください。

* プロジェクト ID
* AR コンテンツを表示するための専用プレースメントの ID

#### テスト
AR コンテンツは Unity のサーバーから直接ロードされるため、AR 広告はプロダクションモードでのみ動作し、テストモードでは動作しません。組み込みテスト用の AR キャンペーンは、AR コンテンツの最終品質を反映していない可能性があります。

テストを目的とした場合は、以下のゲーム ID とプレースメント ID の組み合わせを使用してください。

| プラットフォーム  | ゲーム ID | プレースメント ID |
| ------------- | ------------- | ------------- |
| **iOS**  | 1767349  | ```arPlacement``` |
| **Android**  | 2085042  | ```arPlacement``` |

ゲームを公開する前に、テスト用のゲーム ID とプレースメント ID はを実際のプロダクション用の ID に戻すことを忘れないでください。

### クロスプロモーションガイド
クロスプロモーションはオープンベータ版の機能で、パブリッシャーはこの機能を使用して、自社のゲームのプロモーションを広告プレースメントのバックフィルとして表示できます。クロスプロモーションは通常の広告と同じように動作しますが、トラフィックを自分のアプリに誘導します。クロスプロモーションを使用するメリットとして次のことが挙げられます。

- ユーザーに他のアプリを紹介できます。
- 広告の機会損失にはなりません。クロスプロモーションは、他に表示できる広告がない場合のみに表示されるからです。
- インプレッションと広告リクエストの数を増やすことで、追加のインストールにつなげることができます。

#### 実装
まず、[Developer Dashboard](https://acquire.dashboard.unity3d.com/) の「**Acquire**」セクションにログインし、プロモーションしたいアプリのプロジェクトを所有している組織を選択します。

**注**：クロスプロモーションの使用を希望するものの、ユーザー獲得および収益化に複数の組織を使用している場合は、[Ads サポートにお問い合わせください](mailto:ads-support@unity3d.com)。

##### キャンペーンの開始
組織ごとに最大 2 つのキャンペーンを作成できます。

##### クロスプロモーションするアプリの選択
左のナビゲーションバーから「**Cross promotion**」を選択し、「**CROSS PROMOTE APP**」をクリックしてターゲットプロジェクトを選択します。

![ダッシュボードで「Cross-Promotions」に移動。。](https://github.com/Applifier/unity-ads/wiki/monetization/xPromoHome.png)

ストアの URL 検索を使用して、プロモーションするターゲットアプリを選択します。ユーザーが広告をクリックしてアプリをインストールできるよう、ターゲットプロジェクトはアプリストアに公開されている必要があります。

![クロスプロモーションするターゲットプロジェクトを選択。](https://github.com/Applifier/unity-ads/wiki/monetization/SelectTarget.png)

「**CROSS PROMOTE APP**」をクリックして選択内容を確認します。

##### プロモーションキャンペーンの追加
これで、選択したアプリが「**Cross promotion**」ページに表示されるようになりました。「**ADD PROMOTION**」をクリックして、新しいクロスプロモーションキャンペーンを設定します。

![クロスプロモーションキャンペーンを作成。](https://github.com/Applifier/unity-ads/wiki/monetization/AddPromotion.png)

キャンペーンに名前を付け（命名規則のガイドラインについては、「[**キャンペーンの設定**](https://unityads.unity3d.com/help/advertising/getting-started#creating-campaigns)」ドキュメントの「**キャンペーンの作成**」セクションを参照）、「**CREATE**」をクリックしてキャンペーンを作成します。

![新しいキャンペーンを作成。](https://github.com/Applifier/unity-ads/wiki/monetization/NewCampaign.png)

##### クロスプロモーションキャンペーンの設定
クロスプロモーションキャンペーンの設定プロセスは、[通常の広告キャンペーンの設定](https://unityads.unity3d.com/help/advertising/configuring-campaigns)と同じです。ただし、クロスプロモーションは自身の広告で埋め合わせる広告スペースを使用するため、[入札](https://unityads.unity3d.com/help/advertising/configuring-campaigns#bids)を入力したり、広告[予算](https://unityads.unity3d.com/help/advertising/configuring-campaigns#budgets)から広告費が差し引かれたりすることはありません。

クロスプロモーションを稼働させるには、次の 4 つの要素が必要です。

- 広告が実装された 1 つ以上の[**プロジェクト**](#adding-projects)
- 1 つ以上の[**クリエイティブパック**](#adding-creative-packs)
- 宣伝が行われる 1 つ以上の[**国**](#adding-countries)
- [**トラッキングリンク**](#tracking-links)の導入

**プロジェクトの追加**
ターゲットアプリを宣伝するプロジェクトを追加します。

1.キャンペーン設定ページの「**Promoting in**」セクションに移動し、「**ASSIGN**」をクリックします。
2.ターゲットアプリのプロモーションを行う公開済みの Unity Ads 適用プロジェクトを好きな数だけ選択します。

**注**：この要件を満たしていないプロジェクトは、サポート対象外として表示されます。このプロジェクトをクロスプロモーションのオプションとして選択するには、プロジェクトの所有者としてログインする必要があることに注意してください。

3.「**SAVE**」をクリックして選択内容を適用します。
 
![ゲームのプロモーションを行うアプリを追加。](https://github.com/Applifier/unity-ads/wiki/monetization/AddProjects.png)

**クリエイティブパックの追加**
クリエイティブパックは、クロスプロモーションキャンペーンのコンテンツです。仕様やセットアップ手順を含む、クリエイティブパックの詳細については、「[**キャンペーンの設定**](https://unityads.unity3d.com/help/advertising/configuring-campaigns)」のドキュメントで詳しく説明されています。

**注**：ほとんどの広告キャンペーンは同じプールからのクリエイティブアセットを共有することになりますが、クロスプロモーションキャンペーンの場合は別のリソースからのクリエイティブアセットを利用することになります。つまり、ターゲットアプリの広告キャンペーンをすでに作成済みであったとしても、まだそのクリエイティブアセットをクロスプロモーションの設定インターフェースにアップロードする必要があります。

**国の追加**
ターゲットアプリを宣伝したい国を追加します。

1.キャンペーン設定ページの「**Countries**」セクションに移動し、「**ADD**」をクリックして複数の国を一括選択するか、検索ツールを使用して特定の国を見つけます。
2.国を必要なだけ選択したら、「**ADD COUNTRIES**」をクリックして選択内容を適用します。

![キャンペーンに国を追加。](https://github.com/Applifier/unity-ads/wiki/monetization/AddCountries.png)

国の詳細については、「[**キャンペーンの設定**](https://unityads.unity3d.com/help/advertising/configuring-campaigns#bids)」ドキュメントの「**入札**」セクションを参照してください。ただし、クロスプロモーションをバックフィルとして配信する場合は自身の広告スペースに入札する必要がないため、クロスプロモーションでは現在、入札を使用していません。

**スケジュール**
クロスプロモーションキャンペーンには有効な**開始日**が必要です。このフィールドの初期値は現在の日付です。**終了日**はオプションです。スケジュール設定の詳細については、[こちら](https://unityads.unity3d.com/help/advertising/configuring-campaigns#scheduling)をクリックしてください。

**トラッキングリンク**
これらの URL は、このキャンペーンを通じて広告に対するユーザーインタラクションをトラッキングすることで、キャンペーンのパフォーマンスを測定します。

- **Start** は、広告の視聴開始時に発生します。
- **View** は、広告の視聴終了時に発生します。
- **Click** は、ユーザーがダウンロードボタンをクリックしたときに発生します。

**Click** アトリビューションは必須ですが、Unity では、より高いコンバージョン率をサポートするため、**Start** と **Click** のアトリビューションリンクを組み合わせて使用することをおすすめしています。

**注**：クロスプロモーションに複数の組織を使用する場合は、キャンペーンのインストールトラッキングで問題が発生しないように、必ず [Ads サポートまでご連絡ください](mailto:unityads-support@unity3d.com)。

トラッキングリンクの詳細については、[こちら](https://unityads.unity3d.com/help/advertising/configuring-campaigns#tracking-links)をクリックしてください。

**その他の設定**
その他の設定はオプションですが、使用することをおすすめします。

- 「**Campaign details**」の設定の詳細については、[こちら](https://unityads.unity3d.com/help/advertising/configuring-campaigns#campaign-details)をクリックしてください。
- 「**Targeting**」の設定の詳細については、[こちら](https://unityads.unity3d.com/help/advertising/configuring-campaigns#targeting)をクリックしてください。
