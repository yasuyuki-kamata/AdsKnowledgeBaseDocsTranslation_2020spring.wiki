# iOS（Objective-C）向け統合ガイド

## 概要
このガイドでは、Unity 製ゲームに Unity Ads を実装するための基本的な組み込み方法について説明します。

* C# をご利用の Unity 開発者の方は、[こちらをクリックしてください](https://unityads.unity3d.com/help/unity/integration-guide-unity)。
* Java をご利用の Android 開発者の方は、[こちらをクリックしてください](https://unityads.unity3d.com/help/android/integration-guide-android)。
* iOS（Objective-C）の API リファレンスについては、[こちらをクリックしてください](https://unityads.unity3d.com/help/ios/api-ios)。

**注**：収益化戦略のために動画広告、インタースティシャル広告、バナー広告を実装することだけが目的の場合は、より簡単に統合できる [`UnityAds` API](https://unityads.unity3d.com/help/ios/api-ios#unityads) のご利用をお勧めします。ただし、[Personalized Placements](https://unityads.unity3d.com/help/ios/personalized-placements-ios) を実装する予定がある場合は、Unity Ads を[`UnityMonetization` API](https://unityads.unity3d.com/help/ios/api-ios#unitymonetization) と統合する必要があります。詳細については「[**Personalized Placements のための統合**](#integration-for-personalized-placements)」セクションを参照してください。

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

Locate your Project’s Game ID by selecting your Project, then selecting **Monetization** > **Platforms** from the left navigation bar. Copy the **Apple App Store Game ID**, because you need it to activate the Unity Ads service in your game.

### プレースメントの作成
[プレースメント](https://unityads.unity3d.com/help/monetization/placements)は、ゲーム内でトリガーされる、収益化コンテンツを表示するイベントです。プレースメントの管理は、[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで行います。その際、プロジェクトを選択し、左のナビゲーションバーから「**Monetization**」 > 「**Placements**」を選択します。

「**ADD PLACEMENT**」ボタンをクリックすると、プレースメントの作成プロンプトが表示されます。プレースメントに名前を付け、種類を選択します。

* 基本のインタースティシャル広告またはプロモーションコンテンツを表示するには、「**Non-rewarded**」を選択します。非リワード型プレースメントを使用すると、プレイヤーは指定された時間が経過した後、広告をスキップできます。
* プレイヤーがインセンティブを受け取る代わりに広告を表示することを選べるようにするには、「**Rewarded**」を選択します。リワード型プレースメントを使用すると、プレイヤーは広告をスキップできません。
* 専用のバナー広告プレースメントを作成するには、「**Banner**」を選択します。

Unity Ads 対応プロジェクトすべてには、デフォルトで（非リワード型の）`'video'` と（リワード型の）`'rewardedVideo'` プレースメントがあります。最初の実装では、ニーズに合う場合はこの 2 つのいずれかを使用することも、自身で作成することもできます。

### Unity Ads フレームワークをインポートする
Unity Ads フレームワークは[こちら](https://github.com/Unity-Technologies/unity-ads-ios/releases)からダウンロードしてください。

1.このフレームワークを Unity プロジェクトフォルダー内にドラッグアンドドロップし、これをコピーします。
2.**ViewController** ヘッダー（**.h**）で、次のように Unity Ads をインポートし、Unity Ads デリゲートを設定します。

```
#import <UIKit/UIKit.h>
#import <UnityAds/UnityAds.h>

@interface ViewController : UIViewController<UnityAdsDelegate>
@end
```

### Unity Ads SDK を初期化する
SDK を初期化するには、該当するプラットフォーム用のプロジェクトのゲーム ID を参照する必要があります。この ID は、[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで確認できます。そのためには、プロジェクトを選択し、左のナビゲーションバーから「**Settings**」 > 「**Project Settings**」を選択します（詳細については、「[ダッシュボードガイド](https://unityads.unity3d.com/help/resources/dashboard-guide#project-settings)」の「**Project Settings**」セクションを参照してください）。

`ViewController` 実装（`.m`）に広告コールバックを処理する [`UnityAdsDelegate` インターフェース](https://unityads.unity3d.com/help/ios/api-ios#unityadsdelegate)を実装して、それを `initialize` メソッド内でパラメーターとして参照する必要があります。ゲームのランタイムライフサイクルの早い段階で（広告の表示が必要になる前に）、SDK を初期化してください。例を次に示します。

```
# import "ViewController.h"

@implementation ViewController

// SDK を初期化します。
- (void) viewDidLoad {
    [super viewDidLoad];
    [UnityAds initialize : @"1234567" delegate : self testMode : true];
}

// 広告リスナーコールバックメソッドを実装します。
- (void)unityAdsReady:(NSString *)placementId {
    // 表示できる状態になっている広告用のロジックを実行します。
}

- (void)unityAdsDidStart:(NSString *)placementId {
    //ユーザーが広告を開始したときのためのロジックを実行します。
}

- (void)unityAdsDidFinish:(NSString *)placementId
withFinishState:(UnityAdsFinishState)state {
    //ユーザーが広告を終了したときのためのロジックを実行します。
}

- (void)unityAdsDidError:(UnityAdsError)error withMessage:(NSString *)message {
    // Unity Ads サービスエラーのロジックを実行します。
}
@end
```

**注**：さしあたり空の関数であっても、各コールバックメソッドをリスナーのインターフェースに実装する必要があります。空の関数については、以降のセクションで必要になった場合に適切なロジックを入力していきます。それぞれのリスナーコールバックメソッドの詳細については、[`UnityAdsDelegate` インターフェース API](https://unityads.unity3d.com/help/ios/api-ios#unityadsdelegate) に関するドキュメントを参照してください。

### インタースティシャルディスプレイ広告
[`UnityAds` API](https://unityads.unity3d.com/help/ios/api-ios#unityads) を使用して全画面のインタースティシャル広告を表示するには、SDK を初期化して `show` 関数を使います。

#### インタースティシャル広告の例
```
# import "ViewController.h"

@implementation ViewController

- (instancetype)init {
    self = [super init];
    if (self) {
        [UnityAds initialize:@"1234567" delegate:self testMode:YES];
    }
    return self;
}

// 利用できる場合に指定したプレースメントに広告を表示する関数を実装します。
- (void)showAd:(NSString *)placementId {
    if ([UnityAds isReady:placementId]) {
        [UnityAds show:self placementId:placementId];
    }
}

// UnityAdsDelegate メソッドを実装します。

- (void)unityAdsReady:(NSString *)placementId {
    // 表示する準備ができている広告用の機能を実装します。
}

- (void)unityAdsDidStart:(NSString *)placementId {
    //ユーザーが広告の閲覧を開始したときのための機能を実装します。
}

- (void)unityAdsDidFinish:(NSString *)placementId
withFinishState:(UnityAdsFinishState)state {
    //ユーザーが広告を終了したときのための機能を実装します。
}

- (void)unityAdsDidError:(UnityAdsError)error withMessage:(NSString *)message {
    // Unity Ads サービスでエラーが発生したときのための機能を実装します。
}
@end
```

この例では、ゲーム内のどこからでも `showAd` を呼び出してインタースティシャル広告を表示できます。

### 動画リワード広告
広告を視聴したことに対してプレイヤーに報酬を与えると、ユーザーのエンゲージメントが向上し、結果として収益の増加につながります。たとえば、プレイヤーに与える報酬には、ゲーム内通貨、消耗品、追加のライフ、経験値の倍増などがあります。リワード型広告を効果的にデザインする方法の詳細については、[広告のベストプラクティス](https://unityads.unity3d.com/help/resources/best-practices)に関するドキュメントを参照してください。

ビデオ広告を最後まで視聴したプレイヤーに報酬を与えるには、`unityAdsDidFinish` コールバックメソッド用のロジックを追加して、ユーザーが広告の視聴を完了して報酬をもらう資格を得ているかをチェックします。

#### 動画リワードの例
```
# import "ViewController.h"

@implementation ViewController

- (instancetype)init {
    self = [super init];
    if (self) {
        [UnityAds initialize:@"1234567" delegate:self testMode:YES];
    }
    return self;
}

// 指定したプレースメントに広告を表示する関数を実装します。
- (void)showRewardedAd:(NSString *)placementId {
    // プレースメントがリワード型の場合：
    if ([self.placementId isEqualToString:placementId]) {
        // プレースメントに利用できるコンテンツがある場合に広告を表示します。
        if ([UnityAds isReady:placementId]) {
            [UnityAds show:self placementId:placementId];
        }
    }
}

// UnityAdsDelegate を実装して unityAdsDidFinish に入力します。

- (void)unityAdsReady:(NSString *)placementId {
    // 表示する準備ができている広告用の機能を実装します。
}

- (void)unityAdsDidStart:(NSString *)placementId {
    //ユーザーが広告の閲覧を開始したときのための機能を実装します。
}

- (void)unityAdsDidFinish:(NSString *)placementId
withFinishState:(UnityAdsFinishState)state {
    //プレイヤーが最後まで広告を視聴したかどうかに基づく条件付きロジックです。
    if ([self.placementId isEqualToString:placementId]) {
        if (state == kUnityAdsFinishStateCompleted) {
            // 広告を最後まで視聴したユーザーに報酬を与えます。
            [self.delegate giveReward:placementId finishState:state];
        } else if (state == kUnityAdsFinishStateSkipped) {
            // 広告をスキップしたユーザーには報酬を与えません。
        } else if (state == kUnityAdsFinishStateError) {
            Debug.LogWarning (“The ad did not finish due to an error.);
        }
    }    
}

- (void)unityAdsDidError:(UnityAdsError)error withMessage:(NSString *)message {
    //Unity Ads サービスでエラーが発生したときのための機能を実装します。
}
@end
```

## バナー広告
### プレースメントの設定
バナー広告には、特定のタイプの専用バナープレースメントが必要です。バナープレースメントを作成するには、以下の操作を行います。

1.[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「Operate」タブで、プロジェクトを選択します。
2. Select **Monetization** > **Placements** from the left navigation bar. 
3.「**Add Placement**」をクリックし、作成プロンプトで「**Banner**」を選択します。

### スクリプトの実装
`ViewController` の実装（`.m`）にコードを追加します。次のスクリプトサンプルは、バナー広告を表示するための実装例です。参照されているクラスの詳細については「[`UnityAdsBanner` API](https://unityads.unity3d.com/help/ios/api-ios#unityadsbanner)」セクションをご覧ください。

```
@interface ViewController: UIViewController <UnityAdsBannerDelegate>

@property (copy, nonatomic) NSString* bannerPlacementId;

@end

@implementation ViewController

-(void) viewDidLoad {
    [super viewDidLoad];
    [UnityAdsBanner setDelegate: self];
    [UnityAds initialize: @"1234567" delegate: nil testMode: YES];
}

// If the Placement is ready, load the banner:
-(void) loadBanner {
    if ([UnityAds isReady: self.bannerPlacementId]) {
        [UnityAdsBanner setDelegate: self];
        // Optionally set the banner anchor position:
        [UnityAdsBanner setBannerPosition:kUnityAdsBannerPositionBottomCenter];
        // Request ad content for your Placement, and load the banner:
        [UnityAdsBanner loadBanner: self.bannerPlacementId];
    }
}

-(void) unloadBanner {
    [UnityAdsBanner destroy];
}

-(void) unityAdsBannerDidClick: (NSString *) placementId {
    // Define behavior for the player clicking the banner.
}

-(void) unityAdsBannerDidError: (NSString *) message {
    // Define behavior for an error occurring within the banner.
    // Consider the banner unloaded.
}

-(void) unityAdsBannerDidHide: (NSString *) placementId {
    // The banner was hidden due to being removed from the view hierarchy or the window changing
}

-(void) unityAdsBannerDidShow: (NSString *) placementId {
    // The banner entered the view hierarchy and is visible to the user
}

// The banner loaded and is available to show:
-(void) unityAdsBannerDidLoad: (NSString *) placementId view: (UIView *) view {
    // Store the bannerView for later:
    self.bannerView = view;
    // Add the banner into your view hierarchy:
    [self.view addSubview:self.bannerView];
}

// The banner was destroyed, so references can be removed:
-(void) unityAdsBannerDidUnload: (NSString *) placementId {
    self.bannerView = nil;
}
@end
```

#### バナーの位置
デフォルトでは、バナー広告は画面の下部中央に固定して表示され、320 x 50 または 728 x 90 ピクセルの解像度がサポートされています。バナーのアンカーを指定するには、`setBannerPosition` メソッドを使用します。例を次に示します。

```
[UnityAdsBanner setBannerPosition:kUnityAdsBannerPositionTopCenter];
```


[トップに戻る](#overview)


## Personalized Placements のための統合
Unity の収益化プラットフォームには、強力な収益ツールが用意されています。ゲームでアプリ内課金と広告を使用すると、Unity の機械学習データモデルでは、最適化された収益化戦略に向けてコンテンツタイプをシームレスに組み合わせることができます。Unity が収益の最適化のために行っている支援の詳細については、[**Personalized Placements**](https://unityads.unity3d.com/help/monetization/placements) に関するドキュメントを参照してください。

### 収益化フレームワークのインポート
Unity Ads フレームワークは[こちら](https://github.com/Unity-Technologies/unity-ads-ios/releases)からダウンロードしてください。[`UnityMonetization`](https://unityads.unity3d.com/help/ios/api-ios#unitymonetization) API には SDK 3.0 以降が必要です。

1.このフレームワークを Unity プロジェクトフォルダー内にドラッグアンドドロップし、これをコピーします。
2.**ViewController** ヘッダー（**.h**）で、次のように Unity Ads をインポートし、Unity Ads デリゲートを設定します。

```
# import <UIKit/UIKit.h>
# import <UnityAds/UnityMonetization.h>

@interface ViewController : UIViewController<UnityMonetizationDelegate, UMONShowAdDelegate>
@end
```

### 初期化
SDK を初期化するには、該当するプラットフォーム用のプロジェクトのゲーム ID を参照する必要があります。この ID は、[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで確認できます。そのためには、プロジェクトを選択し、左のナビゲーションバーから「**Settings**」 > 「**Project Settings**」を選択します（詳細については、「[ダッシュボードガイド](https://unityads.unity3d.com/help/resources/dashboard-guide#project-settings)」の「**Project Settings**」セクションを参照してください）。

`ViewController` 実装（`.m`）で、[`setDelegate`](https://unityads.unity3d.com/help/ios/api-ios#setdelegate) メソッドを使用して収益化デリゲートを設定します。次に、[`initialize`](https://unityads.unity3d.com/help/ios/api-ios#initialize) メソッドを呼び出し、ゲームのランタイムライフサイクルの早い段階（広告の表示が必要になる前）に SDK を初期化します。例を次に示します。

```
# import "ViewController.h"

@implementation ViewController

- (void) viewDidLoad {
    [super viewDidLoad];
    [UnityMonetization initialize : @"1234567" delegate : self testMode : true];
}
@end
```

### 基本的な（非リワード型）広告の実装
PlacementContent は、プレースメントで表示できる収益化コンテンツを表すオブジェクトです。詳細については、コンテンツタイプと Personalized Placements に関するドキュメントを参照してください。

`UMONPlacementContent` は、プレースメントで表示できる収益化コンテンツを表すオブジェクトです（詳細については、[コンテンツタイプ](https://unityads.unity3d.com/help/monetization/content-types)と [Personalized Placements](https://unityads.unity3d.com/help/monetization/placements#personalized-placements) に関するドキュメントを参照してください）。表示の準備ができたときにコンテンツを取得するには [`UnityMonetizationDelegate`](https://unityads.unity3d.com/help/ios/api-ios##unitymonetizationdelegate) デリゲートの `placementContentReady` 関数を使用し、取得したコンテンツを表示するには show 関数を使用します。例を次に示します。

```
@interface ViewController : UIViewController <UnityMonetizationDelegate, UMONShowAdDelegate>

@property (strong) NSString* activePlacementId;

@end

@implementation ViewController

-(void) viewDidLoad {
    [super viewDidLoad];
    self.activePlacementId = @"video”;
    [UnityMonetization initialize: @"1234567" delegate: self testMode: YES];
}

-(void) showInterstitial {
    // PlacementContent の準備ができているかをチェックします。
    if ([self.interstitialVideo ready]) {
        // PlacementContent を表示します。
        [self.interstitialVideo show: self]
    }
}
@end
```

### リワード型広告の実装
広告を視聴したことに対してプレイヤーに報酬を与えると、ユーザーのエンゲージメントが向上し、結果として収益の増加につながります。たとえば、プレイヤーに与える報酬には、ゲーム内通貨、消耗品、追加のライフ、経験値の倍増などがあります。リワード型広告を効果的にデザインする方法の詳細については、[広告のベストプラクティス](https://unityads.unity3d.com/help/resources/best-practices)に関するドキュメントを参照してください。

広告の視聴に対してプレイヤーに報酬を与えるには、基本的な実装のセクションで詳しく説明したのと同じ手順に従ってください。ただし、広告の表示には、広告を最後まで視聴したプレイヤーのためのカスタムロジックを含む報酬コールバックメソッドを使用します。

#### プレースメントの選択
リワード型広告は、[リワード型プレースメント](https://unityads.unity3d.com/help/monetization/placements#placement-types)を通じて表示する必要があります。また、Unity Ads 対応プロジェクトすべてには、デフォルトで `'rewardedVideo'` プレースメントがあります。このプレースメントを実装に使用することも、[自身で作成する](https://unityads.unity3d.com/help/monetization/placements#creating-new-placements)することもできます（ただし、プレースメントがリワード型として設定されていることを確認してください）。

#### スクリプトへのコールバックメソッドの追加
`show` 関数は、広告の [`UnityAdsFinishState`](https://unityads.unity3d.com/help/ios/api-ios#unityadsfinishstate) を返すためのデリゲートを使用します。この結果は、プレイヤーが広告を最後まで視聴したかスキップしたかを示します。この情報を使用して、各シナリオの処理方法を示すカスタム関数を作成します。例を次に示します。

```
@interface ViewController : UIViewController <UnityMonetizationDelegate, UMONShowAdDelegate>

@property (strong) NSString* interstitialPlacementId;
@property (strong) NSString* rewardedPlacementId;
@property (strong) UMONPlacementContent* interstitialVideo;
@property (strong) UMONPlacementContent* rewardedVideo;
@end

@implementation ViewController

-(void) viewDidLoad {
    [super viewDidLoad];
    self.interstitialPlacementId = @"video”;
    self.rewardedPlacementId = @"rewardedVideo”;
    [UnityMonetization initialize: @"1234567" delegate: self testMode: YES];
}

-(void) showInterstitialVideo {
    if ([self.interstitialVideo ready]) {
        [self.interstitialVideo show: self withDelegate: self]
    }
}

-(void) showRewardedVideo {
    if ([self.rewardedVideo ready]) {
        [self.rewardedVideo show: self withDelegate: self];
    }
}

// PlacementContent を取得するためにデリゲートを実装します。
# pragma mark: UnityMonetizationDelegate

-(void) placementContentReady: (NSString *) placementId placementContent: (UMONPlacementContent *) placementContent {
    // 利用可能な PlacementContent をチェックして設定します。
    if ([placementId isEqualToString: self.interstitialPlacementId]) {
        self.interstitialVideo = placementContent;
    } else if ([placementId isEqualToString: self.rewardedPlacementId]) {
        self.rewardedVideo = placementContent;
    }
}

-(void) placementContentStateDidChange: (NSString *) placementId placementContent: (UMONPlacementContent *) decision previousState: (UnityMonetizationPlacementContentState) previousState newState: (UnityMonetizationPlacementContentState) newState {
    if (newState != kPlacementContentStateReady) {
        // コンテンツの準備ができていないため広告の表示を無効にします。
    }
}

-(void) unityServicesDidError: (UnityServicesError) error withMessage: (NSString *) message {
    NSLog (@"UnityMonetization ERROR: %ld - %@", (long) error, message);
}

// 広告の finishState を処理するためにデリゲートを実装します。
# pragma mark: UMONShowAdDelegate

-(void) unityAdsDidStart: (NSString *) placementId {
    // （オプション）広告の開始時にログに記録するか何らかのアクションを実行します。

    NSLog (@"Unity ad started for: %@", placementId);
}

-(void) unityAdsDidFinish: (NSString *) placementId withFinishState: (UnityAdsFinishState) finishState {
    // 広告が最後まで再生され、かつプレースメントがリワード型の場合、報酬ロジックを実行します。
    if (finishState == kUnityAdsFinishStateCompleted
        && [placementId isEqualToString:self.rewardedPlacementId]) {
        // 動画全体を視聴したことに対する報酬をプレイヤーに与えます。
    }
}
@end
```

#### リワード型広告のボタンのコード例
リワード型広告では、通常、プレイヤーに広告の視聴を促すボタンを使用します。上のスクリプト例を修正してボタンを含めましょう。そのためには、追加の変数を宣言し、ボタンが押されたときに `showRewardedVideo` を呼び出す関数を記述するだけです。

```
@property (strong) UIButton* rewardedVideoButton;

-(void) onRewardedVideoButtonTap {
    [self.showRewardedVideo];
}
```

## テスト
ゲームを公開する前に、以下の手順に従ってテストモードを有効にします。

1.[Developer Dashboard](https://operate.dashboard.unity3d.com/) の「**Operate**」タブで、プロジェクトを選択します。
2.左のナビゲーションバーから「**Monetization**」 > 「**Platforms**」を選択します。
3.目的のプラットフォームを選択し、「**SETTINGS**」タブを選択します。
4.「**TEST MODE**」セクションまで下にスクロールし、「**override client test mode**」を切り替え、「**Force test mode ON**」ラジオボタンを選択します。

プロジェクトを実行し、広告の実装をテストします。

**注**：詐欺としてフラグが設定されないよう、広告の組み込みをテストする前にテストモードを有効にする必要があります。

## 収益の最適化
Unity Ads の実装に成功しました。Unity Ads では、皆さんが容易に収益を最大化できるようにすることを目標としています。これを念頭に、以下の今後の手順を検討してください。

* ゲームでアプリ内課金を使用する場合は、[Android 向けの課金組み込み](https://unityads.unity3d.com/help/ios/purchasing-integration-ios)を使用して IAP Promo を実装し、アプリ内販売を促進します。
* 広告と IAP Promo の設定が完了したら、[Personalized Placements](https://unityads.unity3d.com/help/monetization/placements#personalized-placements) を使用して広告と IAP 戦略をスピードアップし、ゲーム全体の収益を増加させます。
* 効果的な広告メカニクスの設計方法について洞察を得るには、[ベストプラクティス](https://unityads.unity3d.com/help/resources/best-practices)ガイドを確認してください。


[トップに戻る](#overview)
