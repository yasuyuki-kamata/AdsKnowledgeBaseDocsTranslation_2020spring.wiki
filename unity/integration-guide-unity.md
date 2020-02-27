# Unity 向け組み込みガイド

## 概要
このガイドでは、Unity Ads を Unity 製ゲームに実装するための組み込み方法について説明します。

* Objective-C をご利用の iOS 開発者の方は、[こちらをクリックしてください](https://unityads.unity3d.com/help/ios/integration-guide-ios)。
* Java をご利用の Android 開発者の方は、[こちらをクリックしてください](https://unityads.unity3d.com/help/android/integration-guide-android)。
* Unity（C#）の API リファレンスについては、[こちらをクリックしてください](https://unityads.unity3d.com/help/unity/api-unity)。

**注**：収益化戦略のために動画広告、インタースティシャル広告、バナー広告を実装することだけが目的の場合は、より簡単に統合できる [`Advertisements` API](https://unityads.unity3d.com/help/unity/api-unity#advertisements) のご利用をお勧めします。ただし、[Personalized Placements](https://unityads.unity3d.com/help/unity/personalized-placements-unity) を実装する予定がある場合は、Unity Ads を[`Monetization` API](https://unityads.unity3d.com/help/unity/api-unity#monetization) と統合する必要があります。詳細については「[**Personalized Placements のための統合**](#integration-for-personalized-placements)」セクションを参照してください。

#### このガイドの内容：
* [基本的な広告の実装](#basic-ads-implementation)
* [リワード型広告](#rewarded-video-ads)
* [バナー広告](#banner-ads)
* [Personalized Placements のための統合](#integration-for-personalized-placements)
* [実装のテスト](#testing)
* [高度な収益化の提案](#optimizing-your-revenue)

## 基本的な広告の実装
### プロジェクトの設定
#### ビルドターゲットの設定
[「Build Settings」ウィンドウ](https://docs.unity3d.com/2018.1/Documentation/Manual/BuildSettings.html)を使用して、サポートされているプラットフォーム向けにプロジェクトを設定します。プラットフォームを「**iOS**」または「**Android**」に設定して、「**Switch Platform**」をクリックします。

![Unity エディターでのビルドターゲットの設定](https://github.com/Applifier/unity-ads/wiki/unity/BuildTargets.png)

### Unity Ads のインストール
アセットストアかエディターの Unity パッケージマネージャーを使って、Unity Ads の最新バージョンをダウンロードしてください。

**重要**：アセットかパッケージを選択する必要があります。両方をインストールすると、ビルドエラーが発生する可能性があります。

#### アセットパッケージを使用する
アセットストアから最新バージョンの Unity Ads を[ダウンロード](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123)します。アセットパッケージのダウンロードとインストールについては、「[アセットパッケージ](https://docs.unity3d.com/2018.1/Documentation/Manual/AssetPackages.html)」のドキュメントを参照してください。

#### パッケージマネージャーを使用する
以下の手順に従って、[Unity パッケージマネージャー](https://docs.unity3d.com/Manual/upm-ui.html)経由で最新バージョンの Unity Ads をインストールします。

1. In the Unity Editor, select **Window** > **Package Manager** to open the Package Manager.
2.リストから「**Advertisements**」パッケージを選択して、最新の検証済みバージョンを選択します。
3.「**Install**」または「**Update**」ボタンをクリックします。

### プレースメントの作成
[プレースメント](https://unityads.unity3d.com/help/monetization/placements)は、ゲーム内でトリガーされる、収益化コンテンツを表示するイベントです。プレースメントの管理は、[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで行います。その際、プロジェクトを選択し、左のナビゲーションバーから「**Monetization**」 > 「**Placements**」を選択します。

「**ADD PLACEMENT**」ボタンをクリックすると、プレースメントの作成プロンプトが表示されます。プレースメントに名前を付け、種類を選択します。

* 基本のインタースティシャル広告またはプロモーションコンテンツを表示するには、「**Non-rewarded**」を選択します。非リワード型プレースメントを使用すると、プレイヤーは指定された時間が経過した後、広告をスキップできます。
* プレイヤーがインセンティブを受け取る代わりに広告を表示することを選べるようにするには、「**Rewarded**」を選択します。リワード型プレースメントを使用すると、プレイヤーは広告をスキップできません。
* 専用のバナー広告プレースメントを作成するには、「**Banner**」を選択します。

Unity Ads 対応プロジェクトすべてには、デフォルトで（非リワード型の）`video` と（リワード型の）`rewardedVideo` プレースメントがあります。最初の実装では、ニーズに合う場合はこの 2 つのいずれかを使用することも、自身で作成することもできます。

### SDK の初期化
SDK を初期化するには、該当するプラットフォーム用のプロジェクトのゲーム ID を参照する必要があります。この ID は、[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで確認できます。そのためには、プロジェクトを選択し、左のナビゲーションバーから「**Settings**」 > 「**Project Settings**」を選択します（詳細については、「[ダッシュボードガイド](https://unityads.unity3d.com/help/resources/dashboard-guide#project-settings)」の「**Project Settings**」セクションを参照してください）。

ゲームスクリプトのヘッダーに、[`UnityEngine.Advertisements`](#monetization) 名前空間を含めます。SDK の初期化は、ゲームのランタイムライフサイクルの早い段階（できればローンチ段階）に [`Initialize`](#initialize) 関数を使用して行ってください。例を次に示します。

```
using UnityEngine;
using UnityEngine.Advertisements;

public class InitializeAdsScript : MonoBehaviour { 

    string gameId = "1234567";
    bool testMode = true;

    void Start () {
        Advertisement.Initialize (gameId, testMode);
    }
}
```

### インタースティシャルディスプレイ広告
[`Advertisements` API](https://unityads.unity3d.com/help/unity/api-unity#advertisements) を使用して全画面のインタースティシャル広告を表示するには、SDK を初期化して `Show` 関数を使います。

#### インタースティシャルの例
```
using UnityEngine;
using UnityEngine.Advertisement;

public class InterstitialAdsScript : MonoBehaviour { 

    string gameId = "1234567";
    bool testMode = true;

    // 広告サービスを初期化します。
    void Start () {
        Advertisement.Initialize (gameId, testMode);
    }

    // 広告を表示します。
    Advertisement.Show ();
}
```

### 動画リワード広告
広告を視聴したことに対してプレイヤーに報酬を与えると、ユーザーのエンゲージメントが向上し、結果として収益の増加につながります。たとえば、プレイヤーに与える報酬には、ゲーム内通貨、消耗品、追加のライフ、経験値の倍増などがあります。リワード型広告を効果的にデザインする方法の詳細については、[広告のベストプラクティス](https://unityads.unity3d.com/help/resources/best-practices)に関するドキュメントを参照してください。

ビデオ広告を最後まで視聴したプレイヤーに報酬を与えるには、[`ShowResult` の結果](https://unityads.unity3d.com/help/unity/api-unity#showresult)を使用したコールバックメソッドを実装し、ユーザーが広告の視聴を完了して報酬をもらう資格を得ているかをチェックします。

#### 動画リワードの例
```
using UnityEngine;
using UnityEngine.Advertisements;

public class RewardedAdsScript : MonoBehaviour, IUnityAdsListener { 

    string gameId = "1234567";
    myPlacementId = “rewardedVideo”;
    bool testMode = true;

    // 広告リスナーとサービスを初期化します。
    void Start () {
        Advertisement.AddListener (this);
        Advertisement.Initialize (gameId, testMode);
    }

    // IUnityAdsListener インターフェースメソッドを実装します。
    public void OnUnityAdsDidFinish (string placementId, ShowResult showResult) {
        // 各広告の視聴終了ステータス用の条件付きロジックを定義します。
        if (showResult == ShowResult.Finished) {
            // 広告を最後まで視聴したユーザーに報酬を与えます。
        } else if (showResult == ShowResult.Skipped) {
            //広告をスキップしたユーザーには、報酬は与えられません。
        } else if (showResult == ShowResult.Failed) {
            Debug.LogWarning (“The ad did not finish due to an error.);
        }
    }
    
    public void OnUnityAdsReady (string placementId) {
        //準備ができているプレースメントがリワード型の場合、広告を表示します。
        if (placementId == myPlacementId) {
            Advertisement.Show (myPlacementId);
        }
    }

    public void OnUnityAdsDidError (string message) {
        // エラーを記録します。
    }

    public void OnUnityAdsDidStart (string placementId) {
        //エンドユーザーが広告をトリガーした場合のオプションの動作です。
    } 
}
```

### 動画リワード広告ボタン
動画リワード広告では、プレイヤーが広告の視聴を選択できるボタンを実装するのが一般的です。リワード型広告のボタンを作成するには、以下のコード例を使用します。この広告ボタンを押すと、利用可能な場合に広告が表示されます。ボタンを設定するには、Unity エディターで以下の操作を行います。

1. Select **Game Object** > **UI** > **Button** to add a button to your Scene.
2. Select the button you added to your Scene, then add a script component to it using the Inspector (**Add Component** > **New Script**). Name the script `RewardedAdsButton` to match the class name.
3.スクリプトを開いて、次のコードを追加します。

``` 
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.Advertisements;

[RequireComponent (typeof (Button))]
public class RewardedAdsButton : MonoBehaviour, IUnityAdsListener {
    
    #if UNITY_IOS
    private string gameId = "1486551";
    #elif UNITY_ANDROID
    private string gameId = "1486550";
    #endif
    
    Button myButton;
    public string myPlacementId = "rewardedVideo";

    void Start () {   
        myButton = GetComponent <Button> ();

        // Set interactivity to be dependent on the Placement’s status:
        myButton.interactable = Advertisement.IsReady (myPlacementId); 
        
        // Map the ShowRewardedVideo function to the button’s click listener:
        if (myButton) myButton.onClick.AddListener (ShowRewardedVideo);
        
        // Initialize the Ads listener and service:
        Advertisement.AddListener (this);
        Advertisement.Initialize (gameId, true);
    }

    // Implement a function for showing a rewarded video ad:
    void ShowRewardedVideo () {
        Advertisement.Show (myPlacementId);
    }

    // Implement IUnityAdsListener interface methods:
    public void OnUnityAdsReady (string placementId) {
        // If the ready Placement is rewarded, activate the button: 
        if (placementId == myPlacementId) {        
            myButton.interactable = true;
        }
    }

    void OnUnityAdsDidFinish (string placementId, ShowResult showResult) {
        // Define conditional logic for each ad completion status:
        if (showResult == ShowResult.Finished) {
            // Reward the user for watching the ad to completion.
        } else if (showResult == ShowResult.Skipped) {
            // Do not reward the user for skipping the ad.
        } else if (showResult == ShowResult.Failed) {
            Debug.LogWarning (“The ad did not finish due to an error.”);
        }
    }

    public void OnUnityAdsDidError (string message) {
        // Log the error.
    }

    public void OnUnityAdsDidStart (string placementId) {
        // Optional actions to take when the end-users triggers an ad.
    } 
}
```

## バナー広告
### プレースメントの設定
バナー広告には、特定のタイプの専用バナープレースメントが必要です。

![ゲーム内のバナー広告の例](https://github.com/Applifier/unity-ads/wiki/unity/BannerExample.png)

### スクリプトの実装
プレースメントスクリプトのヘッダーで、`Banner` クラスを含む `UnityEngine.Advertisements` 名前空間を宣言します。次に、SDK を初期化し、`Banner.Show` を使用してバナー広告を表示します。

#### バナー広告の例

```
using System.Collections;
using UnityEngine;
using UnityEngine.Advertisements;

public class BannerAdScript : MonoBehaviour {

    public string gameId = "1234567";
    public string placementId = "bannerPlacement";
    public bool testMode = true;

    void Start () {
        Advertisement.Initialize (gameId, testMode);
        StartCoroutine (ShowBannerWhenReady ());
    }

    IEnumerator ShowBannerWhenReady () {
        while (!Advertisement.IsReady (placementId)) {
            yield return new WaitForSeconds (0.5f);
        }
        Advertisement.Banner.Show (placementId);
    }
}
```

**重要**：`Banner` クラスは [`Advertisements` API](https://unityads.unity3d.com/help/unity/api-unity#advertisements) に含まれます。バナー広告を [`Monetization` API](https://unityads.unity3d.com/help/unity/api-unity#monetization) と連動させて使用する場合（後述の「**Personalized Placements のための統合**」セクションを参照）、`Advertisements` API のいずれかのクラスやメンバーにアクセスする前に Monetization SDK を初期化する必要があります。Monetization SDK を初期化する前に `Advertisements` API にアクセスすると、コンテンツの取得に失敗します。

#### バナーの位置
デフォルトでは、バナー広告は画面の下部中央に固定して表示され、320 x 50 または 728 x 90 ピクセルの解像度がサポートされています。バナーのアンカーを指定するには、[`Banner.SetPosition`](https://unityads.unity3d.com/help/unity/api-unity#set-position) API を使用します。例を次に示します。

```
Advertisement.Banner.SetPosition (BannerPosition.TOP_CENTER);
```

## Personalized Placements のための統合
Unity の収益化プラットフォームには、強力な収益ツールが用意されています。ゲームでアプリ内課金と広告を使用すると、Unity の機械学習データモデルでは、最適化された収益化戦略に向けてコンテンツタイプをシームレスに組み合わせることができます。Unity が収益の最適化のために行っている支援の詳細については、Personalized Placements に関するドキュメントを参照してください。

Personalized Placements のための Unity Ads 統合の場合には、`Advertisements` API ではなく [`Monetization` API](https://unityads.unity3d.com/help/unity/api-unity#monetization) が必要になることから、手順が若干異なります。

### 初期化
ゲームスクリプトのヘッダーに、`UnityEngine.Monetization` 名前空間を含めます。SDK の初期化は、ゲームのランタイムライフサイクルの早い段階（できればローンチ段階）に `Initialize` 関数を使用して行ってください。例を次に示します。

```
using UnityEngine.Monetization;

public class UnityAdsScript : MonoBehaviour { 

    string gameId = "1234567";
    bool testMode = true;

    void Start () {
        Monetization.Initialize (gameId, testMode);
    }
}
```

### 基本的な（非リワード型）広告の実装
`PlacementContent` は、プレースメントで表示できる収益化コンテンツを表すオブジェクトです（詳細については、[コンテンツタイプ](https://unityads.unity3d.com/help/monetization/content-types)と [Personalized Placements](https://unityads.unity3d.com/help/monetization/placements#personalized-placements) に関するドキュメントを参照してください）。表示の準備ができたときにコンテンツを取得するには `GetPlacementContent` 関数を使用し、取得したコンテンツを表示するには [`Show`](https://unityads.unity3d.com/help/unity/api-unity#show) 関数を使用します。例を次に示します。

```
using UnityEngine.Monetization;

public class UnityAdsPlacement : MonoBehaviour {

    public string placementId = "video";

    public void ShowAd () {
        StartCoroutine (ShowAdWhenReady ());
    }

    private IEnumerator ShowAdWhenReady () {
        while (!Monetization.IsReady (placementId)) {
            yield return new WaitForSeconds(0.25f);
        }

        ShowAdPlacementContent ad = null;
        ad = Monetization.GetPlacementContent (placementId) as ShowAdPlacementContent;

        if(ad != null) {
            ad.Show ();
        }
    }
}
```

この例では、コルーチンで `IsReady` 関数を使用して、渡されたプレースメント ID が利用可能な `PlacementContent` かどうかを確認しています。コンテンツが利用可能な場合は、変数として格納され、`Show` 関数で実行されます。

### リワード型広告の実装
広告を視聴したことに対してプレイヤーに報酬を与えると、ユーザーのエンゲージメントが向上し、結果として収益の増加につながります。たとえば、プレイヤーに与える報酬には、ゲーム内通貨、消耗品、追加のライフ、経験値の倍増などがあります。リワード型広告を効果的にデザインする方法の詳細については、[広告のベストプラクティス](https://unityads.unity3d.com/help/resources/best-practices)に関するドキュメントを参照してください。

広告の視聴に対してプレイヤーに報酬を与えるには、基本的な実装のセクションで詳しく説明したのと同じ手順に従ってください。ただし、広告の表示には、広告を最後まで視聴したプレイヤーのためのカスタムロジックを含む報酬コールバックメソッドを使用します。

#### プレースメントの選択
リワード型広告は、[リワード型プレースメント](https://unityads.unity3d.com/help/monetization/placements#placement-types)を通じて表示する必要があります。また、Unity Ads 対応プロジェクトすべてには、デフォルトで `'rewardedVideo'` プレースメントがあります。このプレースメントを実装に使用することも、[自身で作成する](https://unityads.unity3d.com/help/monetization/placements#creating-new-placements)することもできます（ただし、プレースメントがリワード型として設定されていることを確認してください）。

#### スクリプトへのコールバックメソッドの追加
`Show` 関数は SDK が [`ShowResult`](https://unityads.unity3d.com/help/ios/api-ios#showadcallbacks) 列挙型を返すために使用するコールバックを受け入れます。この結果は、プレイヤーが広告を最後まで視聴したかスキップしたかを示します。この情報を使用して、各シナリオの処理方法を示すカスタム関数を作成します。例を次に示します。

```
using UnityEngine.Monetization;

public class RewardedAdsPlacement : MonoBehaviour {

    public string placementId = "rewardedVideo";

    public void ShowAd () {
        StartCoroutine (WaitForAd ());
    }

    IEnumerator WaitForAd () {
        while (!Monetization.IsReady (placementId)) {
            yield return null;
        }

        ShowAdPlacementContent ad = null;
        ad = Monetization.GetPlacementContent (placementId) as ShowAdPlacementContent;

        if (ad != null) {
            ad.Show (AdFinished);
        }
    }

    void AdFinished (ShowResult result) {
        if (result == ShowResult.Finished) {
            //  対象のプレイヤーに報酬を提供します。
        }
    }
}
```

#### リワード型広告のボタンのコード例
リワード型広告では、通常、プレイヤーに広告の視聴を促すボタンを使用します。以下に、コンテンツが利用可能であれば、押したときに広告を表示する、リワード型広告のボタンを作成する方法を説明します。

1.Unity エディターで、「**Game Object**」 > 「**UI**」 > 「**Button**」を選択してシーンにボタンを追加します。
2. With the Button selected, in the Inspector, click **Add Component** > **New Script** to add a script component to it. Name the script `UnityAdsButton` to match the class name.
3.スクリプトを開いて、次のコード例を追加します。

```
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.Monetization;

[RequireComponent (typeof (Button))]
public class UnityAdsButton : MonoBehaviour {

    public string placementId = "rewardedVideo";
    private Button adButton;

# if UNITY_IOS
   private string gameId = "1234567";
# elif UNITY_ANDROID
    private string gameId = "7654321";
# endif

    void Start () {
        adButton = GetComponent<Button> ();
        if (adButton) {
            adButton.onClick.AddListener (ShowAd);
        }

        if (Monetization.isSupported) {
            Monetization.Initialize (gameId, true);
        }
    }
  
    void Update () {
        if (adButton) {
            adButton.interactable = Monetization.IsReady (placementId);
        }
    }

    void ShowAd () {
        ShowAdCallbacks options = new ShowAdCallbacks ();
        options.finishCallback = HandleShowResult;
        ShowAdPlacementContent ad = Monetization.GetPlacementContent (placementId) as ShowAdPlacementContent;
        ad.Show (options);
    }

    void HandleShowResult (ShowResult result) {
        if (result == ShowResult.Finished) {
            // 対象のプレイヤーに報酬を提供します。
        } else if (result == ShowResult.Skipped) {
            Debug.LogWarning ("The player skipped the video - DO NOT REWARD!");
        } else if (result == ShowResult.Failed) {
            Debug.LogError ("Video failed to show");
        }
    }
}
```

**注**：この例では、ゲーム内のある時点でプレースメントコンテンツを表示する準備ができているかどうかをチェックします。代わりの方法として、コンテンツが利用可能になったら通知するリスナーを実装することもできます。

## テスト
ゲームを公開する前に、以下の手順に従ってテストモードを有効にします。

1.[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで、プロジェクトを選択します。
2.左のナビゲーションバーから「**Monetization**」 > 「**Platforms**」を選択します。
3.目的のプラットフォームを選択し、「**SETTINGS**」タブを選択します。
4.「**TEST MODE**」セクションまで下にスクロールし、「override client test mode」を切り替え、「**Force test mode ON**」ラジオボタンを選択します。

Unity エディターで、再生ボタンをクリックしてプロジェクトを実行し、広告の実装をテストします。

**注**：詐欺としてフラグが設定されないよう、広告の組み込みをテストする前にテストモードを有効にする必要があります。

## 収益の最適化
Unity Ads の実装に成功しました。Unity Ads では、皆さんが容易に収益を最大化できるようにすることを目標としています。これを念頭に、以下の今後の手順を検討してください。

* ゲームでアプリ内課金（IAP）を使用しますか？
    * 使用する場合は、[IAP Promo](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromo.html) を実装して、アプリ内販売を促進します。
    * 使用しない場合は、[Unity IAP](https://docs.unity3d.com/2018.1/Documentation/Manual/UnityIAP.html) を使用してアプリ内ストアを作成します。
* 広告と IAP Promo の設定が完了したら、[Personalized Placements](https://unityads.unity3d.com/help/monetization/placements#personalized-placements) を使用して広告と IAP 戦略をスピードアップし、ゲーム全体の収益を増加させます。
* 効果的な広告メカニクスの設計方法について洞察を得るには、[ベストプラクティス](https://unityads.unity3d.com/help/resources/best-practices)ガイドを確認してください。

[トップに戻る](#overview)