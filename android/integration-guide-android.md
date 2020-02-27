# Android（Java）向け統合ガイド

## 概要
このガイドでは、Unity Ads をネイティブ Android ゲームに実装するための基本的な統合方法について説明します。

* Objective-C をご利用の iOS 開発者の方は、[こちらをクリックしてください](https://unityads.unity3d.com/help/ios/integration-guide-ios)。
* C# をご利用の Unity 開発者の方は、[こちらをクリックしてください](https://unityads.unity3d.com/help/unity/integration-guide-unity)。
Android（Java）の API リファレンスについては、*[こちらをクリックしてください](https://unityads.unity3d.com/help/android/api-android)

**注**：収益化戦略のために動画広告、インタースティシャル広告、バナー広告を実装することだけが目的の場合は、より簡単に統合できる [`UnityAds` API](https://unityads.unity3d.com/help/android/api-android#unityads) のご利用をお勧めします。ただし、[Personalized Placements](https://unityads.unity3d.com/help/android/personalized-placements-android) を実装する予定がある場合は、Unity Ads を[`UnityMonetization` API](https://unityads.unity3d.com/help/android/api-android#unitymonetization) と統合する必要があります。詳細については「[**Personalized Placements のための統合**](#integration-for-personalized-placements)」セクションを参照してください。

#### このガイドの内容：
* [基本的な広告の実装](#basic-ads-implementation)
* [リワード型広告](#rewarded-video-ads)
* [バナー広告](#banner-ads)
* [Personalized Placements のための統合](#integration-for-personalized-placements)
* [実装のテスト](#testing)
* [高度な収益化の提案](#optimizing-your-revenue)

## 基本的な広告の実装
### Unity Developer Dashboard にプロジェクトを作成する
Unity Developer（UDN）アカウントをまだお持ちでない場合は、[こちら](https://id.unity.com/)で作成してください。アカウントを用意できたら、以下の手順に従って Unity プロジェクトを作成します。

1.[Developer Dashboard](https://operate.dashboard.unity3d.com/) にログインし、「**Operate**」タブに移動します。
2.左のナビゲーションバーから「**Projects**」を選択します。
3.右上隅にある「**NEW PROJECT**」ボタンをクリックします。

プロジェクトのゲーム ID を見つけるには、プロジェクトを選択した後、左のナビゲーションバーから「**Monetization**」 > 「**Platforms**」を選択します。「**Apple App Store**」の「**Game ID**」をコピーします。これは、ゲーム内で Unity Ads サービスをアクティベートする際に必要となります。

### プレースメントの作成
[プレースメント](https://unityads.unity3d.com/help/monetization/placements)は、ゲーム内でトリガーされる、収益化コンテンツを表示するイベントです。プレースメントの管理は、[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで行います。その際、プロジェクトを選択し、左のナビゲーションバーから「**Monetization**」 > 「**Placements**」を選択します。

「**ADD PLACEMENT**」ボタンをクリックすると、プレースメントの作成プロンプトが表示されます。プレースメントに名前を付け、種類を選択します。

* 基本のインタースティシャル広告またはプロモーションコンテンツを表示するには、「**Non-rewarded**」を選択します。非リワード型プレースメントを使用すると、プレイヤーは指定された時間が経過した後、広告をスキップできます。
* プレイヤーがインセンティブを受け取る代わりに広告を表示することを選べるようにするには、「**Rewarded**」を選択します。リワード型プレースメントを使用すると、プレイヤーは広告をスキップできません。
* 専用のバナー広告プレースメントを作成するには、「**Banner**」を選択します。

Unity Ads 対応プロジェクトすべてには、デフォルトで（非リワード型の）`video` と（リワード型の）`rewardedVideo` プレースメントがあります。最初の実装では、ニーズに合う場合はこの 2 つのいずれかを使用することも、自身で作成することもできます。

### Unity Ads フレームワークをインポートする
Unity Ads フレームワーク、特に *unity-ads.aar* は[こちら](https://github.com/Unity-Technologies/unity-ads-android/releases)からダウンロードしてください。

#### Android Studio を使用する場合
1.Android Studio で Android プロジェクトを作成するか、既存の Android プロジェクトを開きます。
2.新しいモジュールを追加し、*unity-ads.aar* ファイルをインポートします。たとえば、モジュールに「unity-ads」という名前を付けます。
3.「Project」ビューでこのモジュールを右クリックし、「**Open Module Settings**」 > 「**app**」を選択して、「unity-ads」モジュールを依存関係として追加します。
4.java Activity ファイルに以下の import を追加します。

```
import com.unity3d.ads.IUnityAdsListener;
import com.unity3d.ads.UnityAds;
```

#### Android Studio を使用しない場合
お使いのビルドシステムで *.aar* パッケージを使用できない場合、Unity では、同様のリソースを ZIP ファイル（GitHub リリースでは *unity-ads.zip*）でも提供します。Unity Ads を使用するには、以下の手順に従います。

1.ビルドに *classes.jar* を含めます。
2.*AndroidManifest.xml* のマニフェストを手動でマージします。`AdUnitActivity` と `AdUnitSoftwareActivity` の両方のアクティビティーを必ず含めるようにしてください。また、`INTERNET` および `ACCESS_NETWORK_STATE` パーミッションも追加する必要があります。
3.ProGuard を使用している場合は、*proguard.txt* のすべての行を ProGuard 設定に追加します。

### Unity Ads SDK を初期化する
SDK を初期化するには、該当するプラットフォーム用のプロジェクトのゲーム ID を参照する必要があります。この ID は、[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで確認できます。そのためには、プロジェクトを選択し、左のナビゲーションバーから「**Settings**」 > 「**Project Settings**」を選択します（詳細については、「[ダッシュボードガイド](https://unityads.unity3d.com/help/resources/dashboard-guide#project-settings)」の「**Project Settings**」セクションを参照してください）。

ゲームスクリプトには、広告コールバックを処理する [`IUnityAdsListener` インターフェース](https://unityads.unity3d.com/help/android/api-android#iunityadslistener)を実装することになります。SDK を初期化するための初期化メソッドには、パラメーターとしてこのリスナーが必要です。ゲームのランタイムライフサイクルの早い段階で（広告の表示が必要になる前に）、SDK を初期化してください。例を次に示します。

```
import com.unity3d.ads.IUnityAdsListener;
import com.unity3d.ads.UnityAds;

public class InitializeAdsScript extends AppCompatActivity implements View.OnClickListener, IUnityAdsListener {

    private String unityGameID = "1234567";
    private Bool testMode = true;

    @Override
    protected void onCreate (Bundle savedInstanceState) {
        super.onCreate (savedInstanceState);
        setContentView (R.layout.activity_main);
        // 新しいリスナーを宣言します。
        final UnityAdsListener myAdsListener = new UnityAdsListener ();
        //SDK を初期化します。
        UnityAds.initialize (this, unityGameID, myAdsListener, testMode);
    }

    // IUnityAdsListener インターフェースメソッドを実装します。
    private class UnityAdsListener implements IUnityAdsListener {

        @Override
        public void onUnityAdsReady (String placementId) {
            // 表示する準備ができている広告用の機能を実装します。
        }

        @Override
        public void onUnityAdsStart (String placementId) {
            //ユーザーが広告の閲覧を開始したときのための機能を実装します。
        }

        @Override
        public void onUnityAdsFinish (String placementId, UnityAds.FinishState finishState) {
            //ユーザーが広告を終了したときのための機能を実装します。
        }

        @Override
        public void onUnityAdsError (UnityAds.UnityAdsError error, String message) {
            //Unity Ads サービスでエラーが発生したときのための機能を実装します。
        }
    }
}
```

`initialize` 関数では、`myActivity` パラメーターは現在の Android アクティビティーを表します。`unityGameID` 変数は、プロジェクトの [Unity ゲーム ID](https://unityads.unity3d.com/help/resources/dashboard-guide#project-settings) です。[Developer Dashboard](https://operate.dashboard.unity3d.com/) で確認できます。`myAdsListener` 変数は `IUnityMonetizationListener` コールバックのリスナーです。ブール値が `true` の場合は、ゲームがテストモードであることを示します。表示されるのはテスト広告のみです。

**注**：さしあたり空の関数であっても、各コールバックメソッドをリスナーのインターフェースに実装する必要があります。空の関数については、以降のセクションで必要になった場合に適切なロジックを入力していきます。それぞれのリスナーコールバックメソッドの詳細については、[`IUnityAdsListener` API](https://unityads.unity3d.com/help/android/api-android#iunityadslistener) に関するドキュメントを参照してください。

### インタースティシャルディスプレイ広告
広告 API を使用して全画面のインタースティシャル広告を表示するには、SDK を初期化して表示場所の[プレースメント ID](https://unityads.unity3d.com/help/monetization/placements#placement-settings) を含む Show 関数を使います。

#### インタースティシャル広告の例
```
import com.unity3d.ads.IUnityAdsListener;
import com.unity3d.ads.UnityAds;

public class ShowInterstitialAds extends AppCompatActivity implements View.OnClickListener, IUnityAdsListener {

    private String unityGameID = "1234567";
    private Bool testMode = true;
    private String placementId = “interstitial”;

    @Override
    protected void onCreate (Bundle savedInstanceState) {
        super.onCreate (savedInstanceState);
        setContentView (R.layout.activity_main);
        // 新しいリスナーを宣言します。
        final UnityAdsListener myAdsListener = new UnityAdsListener ();
        //SDK を初期化します。
        UnityAds.initialize (this, unityGameID, myAdsListener, testMode);
    }

    // プレースメントの準備ができている場合に広告を表示するための関数を実装します。
    @Override
    public void DisplayInterstitialAd () {
        if (UnityAds.isReady (placementId)) {
            UnityAds.show (placementId);
        }
    }

    // IUnityAdsListener インターフェースメソッドを実装します。
    private class UnityAdsListener implements IUnityAdsListener {

        @Override
        public void onUnityAdsReady (String placementId) {
            // 表示する準備ができている広告用の機能を実装します。
        }

        @Override
        public void onUnityAdsStart (String placementId) {
            //ユーザーが広告の閲覧を開始したときのための機能を実装します。
        }

        @Override
        public void onUnityAdsFinish (String placementId, UnityAds.FinishState finishState) {
            //ユーザーが広告を終了したときのための機能を実装します。
        }

        @Override
        public void onUnityAdsError (UnityAds.UnityAdsError error, String message) {
            //Unity Ads サービスでエラーが発生したときのための機能を実装します。
        }
    }
}
```

この例では、ゲーム内のどこからでも `DisplayInterstitialAd` を呼び出してインタースティシャル広告を表示できます。

### 動画リワード広告
広告を視聴したことに対してプレイヤーに報酬を与えると、ユーザーのエンゲージメントが向上し、結果として収益の増加につながります。たとえば、プレイヤーに与える報酬には、ゲーム内通貨、消耗品、追加のライフ、経験値の倍増などがあります。リワード型広告を効果的にデザインする方法の詳細については、[広告のベストプラクティス](https://unityads.unity3d.com/help/resources/best-practices)に関するドキュメントを参照してください。

ビデオ広告を最後まで視聴したプレイヤーに報酬を与えるには、`onUnityAdsFinish` リスナーコールバックメソッドの `FinishState` 結果を使用して、ユーザーが広告の視聴を完了して報酬をもらう資格を得ているかをチェックします。

#### 動画リワードの例
```
import com.unity3d.ads.IUnityAdsListener;
import com.unity3d.ads.UnityAds;

public class ShowRewardedAds extends AppCompatActivity implements View.OnClickListener, IUnityAdsListener {

    private String unityGameID = "1234567";
    private Bool testMode = true;
    private String placementId = “rewarded”;

    @Override
    protected void onCreate (Bundle savedInstanceState) {
        super.onCreate (savedInstanceState);
        setContentView (R.layout.activity_main);
        // 新しいリスナーを宣言します。
        final UnityAdsListener myAdsListener = new UnityAdsListener ();
        //SDK を初期化します。
        UnityAds.initialize (this, unityGameID, myAdsListener, testMode);
    }

    // プレースメントの準備ができている場合に広告を表示するための関数を実装します。
    @Override
    public void DisplayRewardedVideoAd () {
        if (UnityAds.isReady (placementId)) {
            UnityAds.show (placementId);
        }
    }

    // IUnityAdsListener インターフェースメソッドを実装します。
    private class UnityAdsListener implements IUnityAdsListener {

        public void onUnityAdsReady (String placementId) {
            // 表示する準備ができている広告用の機能を実装します。
        }

        @Override
        public void onUnityAdsStart (String placementId) {
            //ユーザーが広告の閲覧を開始したときのための機能を実装します。
        }

        @Override
        public void onUnityAdsFinish (String placementId, UnityAds.FinishState finishState) {
            //それぞれの広告完了ステータスに条件付きロジックを実装します。
           if (result == FinishState.COMPLETED) {
              // 最後まで広告を視聴したユーザーに報酬を与えます。
           } else if (result == FinishState.SKIPPED) {
              //広告をスキップしたユーザーには、報酬は与えられません。
           } else if (result == FinishState.ERROR) {
              //エラーを記録します。
           }
        }

        @Override
        public void onUnityAdsError (UnityAds.UnityAdsError error, String message) {
            //Unity Ads サービスでエラーが発生したときのための機能を実装します。
        }
    }
}
```

#### 動画リワード広告ボタン
動画リワード広告では、プレイヤーが広告の視聴を選択できるボタンを実装するのが一般的です。リワード型広告のボタンを作成するには、以下のコード例を使用します。この広告ボタンを押すと、利用可能な場合に広告が表示されます。ボタンを設定するには、Unity エディターで以下の操作を行います。

1. Select **Game Object** > **UI** > **Button** to add a button to your Scene.
2. Select the button you added to your Scene, then add a script component to it using the Inspector (**Add Component** > **New Script**). Name the script `RewardedAdsButton` to match the class name.
3.スクリプトを開いて、次のコードを追加します。

```
import com.unity3d.ads.IUnityAdsListener;
import com.unity3d.ads.UnityAds;
import android.view.View;
import android.widget.Button;

public class RewardedAdsButton extends AppCompatActivity implements View.OnClickListener, IUnityAdsListener {

    private String unityGameID = "1234567";
    private Bool testMode = true;
    private String placementId = “rewardedButton”;
    private Button rewardedAdsButton;

    @Override
    protected void onCreate (Bundle savedInstanceState) {
        super.onCreate (savedInstanceState);
        setContentView (R.layout.activity_main);
        // 新しいリスナーを宣言します。
        final UnityAdsListener myAdsListener = new UnityAdsListener ();
        // SDK を初期化します。
        UnityAds.initialize (this, unityGameID, myAdsListener, testMode);
    }

    // ビュー階層の中でボタンを探してボタンの Click 関数で広告が表示されるように設定します。
    final Button interstitialButton = (Button) findViewById (R.id.unityads_example_interstitial_button);
    interstitialButton.setOnClickListener (new View.OnClickListener () {
        @Override
        public void onClick (View v) {
            UnityAds.show (self, rewardedButton);
        }
    });

    // プレースメントの準備ができている場合に広告を表示するための関数を実装します。
    @Override
    public void DisplayRewardedAd () {
        if (UnityAds.isReady (placementId)) {
            UnityAds.show (placementId);
        }
    }

    // IUnityAdsListener インターフェースメソッドを実装します。
    private class UnityAdsListener implements IUnityAdsListener {

        public void onUnityAdsReady (String placementId) {
            // 表示する準備ができている広告用の機能を実装します。
        }

        @Override
        public void onUnityAdsStart (String placementId) {
            //ユーザーが広告の閲覧を開始したときのための機能を実装します。
        }

        @Override
        public void onUnityAdsFinish (String placementId, UnityAds.FinishState finishState) {
            //それぞれの広告完了ステータスに条件付きロジックを実装します。
           if (result == FinishState.COMPLETED) {
              // 最後まで広告を視聴したユーザーに報酬を与えます。
           } else if (result == FinishState.SKIPPED) {
              //広告をスキップしたユーザーには、報酬は与えられません。
           } else if (result == FinishState.ERROR) {
              //エラーを記録します。
           }
        }

        @Override
        public void onUnityAdsError (UnityAds.UnityAdsError error, String message) {
            //Unity Ads サービスでエラーが発生したときのための機能を実装します。
        }
    }
}
```

## バナー広告
### プレースメントの設定
バナー広告には、特定のタイプの専用バナープレースメントが必要です。バナープレースメントを作成するには、以下の操作を行います。

1.[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「Operate」タブで、プロジェクトを選択します。
2. Select **Monetization** > **Placements** from the left navigation bar. 
3.「**Add Placement**」をクリックし、作成プロンプトで「**Banner**」を選択します。

### スクリプトの実装
ゲームスクリプトに [`UnityBanners` API](https://unityads.unity3d.com/help/android/api-android#iunitybanners) をインポートし、SDK にコールバックを提供するために `IUnityBannerListener` インターフェースを実装します。バナーを表示または非表示にするには、`loadBanner` 関数と `destroy` 関数を使用します。次のスクリプトサンプルは、バナー広告を表示するための実装例です。

```
import com.unity3d.ads.IUnityAdsListener;
import com.unity3d.ads.UnityAds;
import com.unity3d.services.banners.UnityBanners;
import com.unity3d.services.banners.view.BannerPosition;
import android.view.View;

public class UnityBannerExample extends Activity {
    private String unityGameId = “1234567”;
    private Bool testMode = true;
    private String placementId = “banner”;
    private View bannerView;

    @Override
    protected void onCreate (Bundle savedInstanceState) {
        super.onCreate (savedInstanceState);
        setContentView (R.layout.unityads_example_layout);
        final Activity myActivity = this;
        // 新しいバナーリスナーを宣言してアクティブなバナーリスナーに設定します。
        final IUnityBannerListener myBannerListener = new UnityBannerListener ();
        UnityBanners.setBannerListener (myBannerListener);
        // Ads SDK を初期化します。
        UnityAds.initialize (this, unityGameID, myAdsListener, testMode);
    }

    // バナー広告を表示する関数と削除する関数を実装します。
    @Override
    public void ToggleBannerAd () {
        // バナーが存在しない場合は表示して、そうでない場合は今あるものを削除します。
        if (bannerView == null) {
            // オプションとしてバナーのアンカー位置を指定します。
            UnityBanners.setBannerPosition (BannerPosition.BOTTOM_CENTER);
            // プレースメントのコンテンツをリクエストしてバナーをロードします。
            UnityBanners.loadBanner (myActivity, "banner");
        } else {
            UnityBanners.destroy ();
        }
    }

    // バナーリスナーのインターフェースメソッドを実装します。
    private class UnityBannerListener implements IUnityBannerListener {

        @Override
        public void onUnityBannerLoaded (String placementId, View view) {
            // ロードされたバナーコンテンツをビュー階層に追加します。
            bannerView = view;
            ((ViewGroup) findViewById (R.id.unityads_example_layout_root)).addView (view);
        }

        @Override
        public void onUnityBannerUnloaded (String placementId) {
            // 使用されなくなったバナーをビュー階層から削除します。
            bannerView = null;
        }

        @Override
        public void onUnityBannerShow (String placementId) {
            // バナーが初めてユーザーに表示されたときに呼び出されます。
        }

        @Override
        public void onUnityBannerClick (String placementId) {
            //バナーがクリックされたときに呼び出されます。
        }

        @Override
        public void onUnityBannerHide (String placementId) {
            //ユーザーがバナーを非表示にしたときに呼び出されます。
        }

        @Override
        public void onUnityBannerError (String message) {
            //エラーが発生してバナーのロードや表示に失敗したときに呼び出されます。
        }
    }
}
```

バナー広告は他の広告フォーマットとの互換性が完全に確保されています。`UnityBanners` API と、上述の `UnityAds` 実装は、ゲームの広告コンテンツとして最高の組み合わせです。

### バナーの位置
デフォルトでは、バナー広告は画面の下部中央に固定して表示され、320 x 50 または 728 x 90 ピクセルの解像度がサポートされています。バナーのアンカーをカスタム指定するには、`UnityBanners.setBannerPosition` メソッドを使用します。例を次に示します。

```
UnityBanners.setBannerPosition (BannerPosition.TOP_CENTER);
```


[トップに戻る](#overview)


## Personalized Placements のための統合
Unity の収益化プラットフォームには、強力な収益ツールが用意されています。ゲームでアプリ内課金と広告を使用すると、Unity の機械学習データモデルでは、最適化された収益化戦略に向けてコンテンツタイプをシームレスに組み合わせることができます。Unity が収益の最適化のために行っている支援の詳細については、[Personalized Placements](https://unityads.unity3d.com/help/android/personalized-placements-android) に関するドキュメントを参照してください。

Personalized Placements のための Unity Ads 統合の場合には、`UnityAds` API ではなく `UnityMonetization` API が必要になることから、手順が若干異なります。

### 収益化フレームワークのインポート
Unity Ads フレームワーク、特に *unity-ads.aar* は[こちら](https://github.com/Unity-Technologies/unity-ads-android/releases)からダウンロードしてください。[`UnityMonetization`](https://unityads.unity3d.com/help/android/api-android#unitymonetization) API には SDK 3.0 以降が必要です。

#### Android Studio を使用する場合
1.Android Studio で Android プロジェクトを作成するか、既存の Android プロジェクトを開きます。
2.新しいモジュールを追加し、*unity-ads.aar* ファイルをインポートします。たとえば、モジュールに「unity-ads」という名前を付けます。
3.「Project」ビューでこのモジュールを右クリックし、「**Open Module Settings**」 > 「**app**」を選択して、「unity-ads」モジュールを依存関係として追加します。
4.java Activity ファイルに以下の import を追加します。

```
import com.unity3d.services.IUnityServicesListener;
import com.unity3d.services.monetization.UnityMonetization;
```

#### Android Studio を使用しない場合
お使いのビルドシステムで *.aar* パッケージを使用できない場合、Unity では、同様のリソースを ZIP ファイル（GitHub リリースでは *unity-ads.zip*）でも提供します。Unity Ads を使用するには、以下の手順に従います。

1.ビルドに *classes.jar* を含めます。
2.*AndroidManifest.xml* のマニフェストを手動でマージします。`AdUnitActivity` と `AdUnitSoftwareActivity` の両方のアクティビティーを必ず含めるようにしてください。また、`INTERNET` および `ACCESS_NETWORK_STATE` パーミッションも追加する必要があります。
3.ProGuard を使用している場合は、*proguard.txt* のすべての行を ProGuard 設定に追加します。

### 初期化
SDK を初期化するには、該当するプラットフォーム用のプロジェクトのゲーム ID を参照する必要があります。この ID は、[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで確認できます。そのためには、プロジェクトを選択し、左のナビゲーションバーから「**Settings**」 > 「**Project Settings**」を選択します（詳細については、「[ダッシュボードガイド](https://unityads.unity3d.com/help/resources/dashboard-guide#project-settings)」の「**Project Settings**」セクションを参照してください）。

ゲームスクリプトで、[`initialize`](https://unityads.unity3d.com/help/android/api-android#initialize) メソッドを呼び出し、ゲームのランタイムライフサイクルの早い段階（広告の表示が必要になる前）に SDK を初期化します。例を次に示します。

```
@Override
protected void onCreate (Bundle savedInstanceState) {
    super.onCreate (savedInstanceState);
    setContentView (R.layout.activity_main);

    UnityMonetization.initialize (myActivity, unityGameID, myListener, true);
}
```

この例では、`myActivity` 変数が現在の Android アクティビティーを表します。`unityGameID` 変数は、プロジェクトの [Unity ゲーム ID](https://unityads.unity3d.com/help/resources/dashboard-guide#project-settings) です。[Developer Dashboard](https://operate.dashboard.unity3d.com/) で確認できます。`myListener` 変数は `IUnityMonetizationListener` コールバックのリスナーです。SDK を初期化するためには、このリスナーを実装する必要があります。この方法の詳細については、[API](https://unityads.unity3d.com/help/android/api-android#iunitymonetizationlistener) を確認してください。ブール値が `true` の場合は、ゲームがテストモードであることを示します。表示されるのはテスト広告のみです。

### 基本的な（非リワード型）広告の実装
`PlacementContent` は、プレースメントで表示できる収益化コンテンツを表すオブジェクトです（詳細については、[コンテンツタイプ](https://unityads.unity3d.com/help/resources/content-types)と [Personalized Placements](https://unityads.unity3d.com/help/monetization/placements#personalized-placements) に関するドキュメントを参照してください）。表示の準備ができたときにコンテンツを取得するには `getPlacementContent` 関数を使用し、取得したコンテンツを表示するには [`show`](https://unityads.unity3d.com/help/android/api-android#show) 関数を使用します。例を次に示します。

```
@Override
    public void showAds (View view) {

        // プレースメントの準備ができているかどうかをチェックします。
        if (UnityMonetization.isReady (placementId)) {
            // 準備ができた PlacementContent を取得します。
            PlacementContent pc = UnityMonetization.getPlacementContent (placementId);
            // PlacementContent が目的のタイプであるかどうかをチェックします。
            if (pc.getType ().equalsIgnoreCase ("SHOW_AD")) {
                // PlacementContent を目的のタイプとしてキャストします：
                ShowAdPlacementContent p = (ShowAdPlacementContent) pc;
                // PlacementContent を表示します。
                p.show (this, this);
            }
        } else {
            Log.e ("This Placement is not ready!");
        }
    }
```

### リワード型広告の実装
広告を視聴したことに対してプレイヤーに報酬を与えると、ユーザーのエンゲージメントが向上し、結果として収益の増加につながります。たとえば、プレイヤーに与える報酬には、ゲーム内通貨、消耗品、追加のライフ、経験値の倍増などがあります。リワード型広告を効果的にデザインする方法の詳細については、[広告のベストプラクティス](https://unityads.unity3d.com/help/resources/best-practices)に関するドキュメントを参照してください。

広告の視聴に対してプレイヤーに報酬を与えるには、基本的な実装のセクションで詳しく説明したのと同じ手順に従ってください。ただし、広告の表示には、広告を最後まで視聴したプレイヤーのためのカスタムロジックを含む報酬コールバックメソッドを使用します。

#### プレースメントの選択
リワード型広告は、[リワード型プレースメント](https://unityads.unity3d.com/help/monetization/placements#placement-types)を通じて表示する必要があります。また、Unity Ads 対応プロジェクトすべてには、デフォルトで `rewardedVideo` プレースメントがあります。このプレースメントを実装に使用することも、[自身で作成する](https://unityads.unity3d.com/help/monetization/placements#creating-new-placements)することもできます（ただし、プレースメントがリワード型として設定されていることを確認してください）。

#### スクリプトへのコールバックメソッドの追加
`show` 関数では、SDK が `FinishState` 列挙型で返すために使用する `onAdsFinished` コールバックメソッドを受け取ります。この結果は、プレイヤーが広告を最後まで視聴したかスキップしたかを示します。この情報を利用して、各シナリオの処理方法を示すカスタム関数を作成します。例を次に示します。

```
@Override
public void onAdFinished (String s, UnityAds.FinishState finishState) {
    if (finishState == UnityAds.FinishState.COMPLETED) {
        if (s.equals (rewardedPlacementId)) {
            // ここでプレイヤーに報酬を与えます。
        }
    }
}
```

### リワード型広告のボタンのコード例
次の例では、ゲーム内のある時点で `PlacementContent` を表示する準備ができているかどうかをチェックします。代わりの方法として、コンテンツが利用可能になったら通知するリスナーを実装することもできます。

```
public class MainActivity extends AppCompatActivity implements View.OnClickListener, IUnityServicesListener, IShowAdListener {
    private Button rewardedAdsButton;
    private String unityGameID = "1234567";
    private String interstitialPlacementId = "video";
    private String rewardedPlacementId = "rewardedVideo";

    @Override
    protected void onCreate (Bundle savedInstanceState) {
        super.onCreate (savedInstanceState);
        setContentView (R.layout.activity_main);

        UnityMonetization.initialize (myActivity, unityGameID, myListener, true);

        rewardedAdsButton = findViewById (R.id.rewardedAdsButton);
        rewardedAdsButton.setOnClickListener (this);
    }

    @Override
    public void onClick (View view) {
        if (UnityMonetization.isReady (rewardedPlacementId)) {
            PlacementContent pc = UnityMonetization.getPlacementContent (rewardedPlacementId);
            if (pc.getType ().equalsIgnoreCase ("SHOW_AD")) {
                ShowAdPlacementContent p = (ShowAdPlacementContent) pc;
                p.show(this, this);
            }
        } else {
            Log.e ("This Placement is not ready!");
        }
    }

    @Override
    public void onAdFinished (String s, UnityAds.FinishState finishState) {
        if (finishState == UnityAds.FinishState.COMPLETED) {
            if (s.equals (rewardedPlacementId)) {
                // ここでプレイヤーに報酬を与えます。
            }
        }
    }
}
```

## テスト
ゲームを公開する前に、以下の手順に従ってテストモードを有効にします。

1.[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで、プロジェクトを選択します。
2.左のナビゲーションバーから「**Monetization**」 > 「**Platforms**」を選択します。
3.目的のプラットフォームを選択し、「**SETTINGS**」タブを選択します。
4.「**TEST MODE**」セクションまで下にスクロールし、「override client test mode」を切り替え、「**Force test mode ON**」ラジオボタンを選択します。

プロジェクトを実行し、広告の実装をテストします。

**注**：詐欺としてフラグが設定されないよう、広告の組み込みをテストする前にテストモードを有効にする必要があります。

## 収益の最適化
Unity Ads の実装に成功しました。Unity Ads では、皆さんが容易に収益を最大化できるようにすることを目標としています。これを念頭に、以下の今後の手順を検討してください。

* ゲームでアプリ内課金を使用する場合は、[Android 向けの課金組み込み](https://unityads.unity3d.com/help/android/purchasing-integration-android)を使用して IAP Promo を実装し、アプリ内販売を促進します。
* 広告と IAP Promo の設定が完了したら、[Personalized Placements](https://unityads.unity3d.com/help/monetization/placements#personalized-placements) を使用して広告と IAP 戦略をスピードアップし、ゲーム全体の収益を増加させます。
* 効果的な広告メカニクスの設計方法について洞察を得るには、[ベストプラクティス](https://unityads.unity3d.com/help/resources/best-practices)ガイドを確認してください。


[トップに戻る](#overview)