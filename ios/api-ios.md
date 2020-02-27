# iOS API リファレンス

## 概要
この記事は、以下の名前空間の API に関するドキュメントです。

* [UnityAds](#unityads)
* [UnityAdsBanner](#unityadsbanner)
* [UnityMonetization](#unitymonetization)

## UnityAds
この名前空間は、リワード型動画広告、非リワード型動画広告、インタースティシャル広告、バナー広告などの基本的な広告コンテンツを実装するために使用します。

`#import <UnityAds/UnityAds.h>`

### initialize
指定したゲーム ID とテストモードのステータスで Unity Ads サービスを初期化します。

```
+ (void)initialize:(NSString *)gameId
    delegate:(nullable id<UnityAdsDelegate>)delegate
    testMode:(BOOL)testMode;
```

| **パラメーター** | **データ型** | **説明** |
| ------------- | ------------- | --------------- |
| `gameId` | NSString | [Unity ゲーム ID](https://unityads.unity3d.com/help/resources/dashboard-guide#project-settings) です。[Developer Dashboard](https://operate.dashboard.unity3d.com/) で確認できます。 |
| `delegate` | `UnityAdsDelegate` | `UnityAdsDelegate` コールバックのデリゲートです（後述）。 |
| `testMode` | BOOL | テストモードを有効にするには `YES` に、無効にするには `NO` に設定します。テストモードでは、ゲームはライブ広告を受信しません。 |

### isReady
広告が指定した[プレースメント](https://unityads.unity3d.com/help/monetization/placements)に表示できる状態かどうかを返します。

```
+ (BOOL)isReady:(NSString *)placementId;
```

### show
指定したプレースメントにコンテンツを表示します（コンテンツが利用可能な場合）。

```
+ (void)show:(UIViewController *)viewController placementId:(NSString *)placementId;
```

#### UnityAdsPlacementState
Unity Ads プレースメントのステートを列挙したものです。

```
typedef NS_ENUM(NSInteger, UnityAdsPlacementState)
```

| **値** | **説明** |
| --------- | --------------- |
| `kUnityAdsPlacementStateReady` | プレースメントは広告を表示できる状態です。 |
| `kUnityAdsPlacementStateNotAvailable` | プレースメントは利用できません。 |
| `kUnityAdsPlacementStateDisabled` | プレースメントが無効になっています。 |
| `kUnityAdsPlacementStateWaiting` | プレースメントは準備中です。 |
| `kUnityAdsPlacementStateNoFill` | プレースメントに表示する広告がありません。 |

`UnityAdsPlacementState` の値を取り出す関数は以下のとおりです。

```
(UnityAdsPlacementState)getPlacementState:(NSString *)placementId;
```

### UnityAdsDelegate
広告の各種ステートを扱うためのインターフェースです。リワード型広告のロジックを定義するには、このリスナーをスクリプトに実装します。インターフェースには、以下のメソッドがあります。

```
@protocol UnityAdsDelegate <NSObject>
- (void)unityAdsReady:(NSString *)placementId;
- (void)unityAdsDidStart:(NSString *)placementId;
- (void)unityAdsDidFinish:(NSString *)placementId
    withFinishState:(UnityAdsFinishState)state;
- (void)unityAdsDidError:(UnityAdsError)error withMessage:(NSString *)message;
@end
```

#### onUnityAdsReady
指定されたプレースメントを通じて広告コンテンツを表示する準備ができている場合のロジックを処理する `UnityAdsDelegate` メソッドです。例を次に示します。

```
- (void)unityAdsReady:(NSString *)placementId;
```

##### onUnityAdsDidStart
プレイヤーが広告の再生をトリガーした場合のロジックを処理する `UnityAdsDelegate` メソッドです。例を次に示します。

```
- (void)unityAdsDidStart:(NSString *)placementId;
```

#### onUnityAdsDidFinish
広告の終了に関するロジックを処理する `UnityAdsDelegate` メソッドです。リスナーから `UnityAdsFinishState` の結果（後述）にアクセスして、さまざまな終了ステートの条件付き動作を定義します。例を次に示します。

```
- (void)unityAdsDidFinish:(NSString *)placementId
withFinishState:(UnityAdsFinishState)state {
    if (state == kUnityAdsFinishStateCompleted) {
        // 広告を最後まで見たユーザーに報酬を与えます。
    } else if (state == kUnityAdsFinishStateSkipped) {
        // 広告をスキップしたユーザーには報酬を与えません。
    } else if (state == kUnityAdsFinishStateError) {
        Debug.LogWarning (“The ad did not finish due to an error.);
    }    
}
```

#### onUnityAdsDidError
エラーが原因で広告コンテンツを表示できていない場合のロジックを処理するための `UnityAdsDelegate` メソッドです。例を次に示します。

```
- (void)unityAdsDidError:(UnityAdsError)error withMessage:(NSString *)message;
```

#### UnityAdsFinishState
エンドユーザーと広告とのやり取りのステートを列挙したものです。広告が完了すると、SDK がこの値を `onUnityAdsDidFinish` コールバックに渡します。

```
typedef NS_ENUM(NSInteger, UnityAdsFinishState)
```

| **値** | **説明** |
| --------- | --------------- |
| `kUnityAdsFinishStateError` | Unity のエラーにより広告を最後まで表示できなかったことを示します。 |
| `kUnityAdsFinishStateSkipped` | ユーザーが広告をスキップしたことを示します。 |
| `kUnityAdsFinishStateCompleted` | ユーザーが最後まで広告を見たことを示します。 |

#### addDelegate
SDK の初期化後にデリゲートを登録できます。

```
+ (void)addDelegate:(id<UnityAdsDelegate>)delegate;
```

#### removeDelegate
SDK の初期化後にアクティブなデリゲートを削除できます。

```
+ (void)removeDelegate:(id<UnityAdsDelegate>)delegate;
```

### サービスのプロパティー
#### isSupported
現在のプラットフォームが SDK でサポートされているかどうかを返します。

```
+ (BOOL)isSupported;
```

#### setDebugMode
デバッグモードで SDK からのログ出力数を制御します。デバッグモードを切り替えるには、以下のメソッドを使用します。

```
+ (void)setDebugMode:(BOOL)enableDebugMode;
```

#### getDebugMode
デバッグモードのステータスを取得するには、以下のメソッドを使用します。

```
+ (BOOL)getDebugMode;
```

#### getVersion
アクティブな Unity Ads SDK のバージョンを返します。

```
+ (NSString *)getVersion;
```


[トップに戻る](#overview)


## UnityAdsBanner
広告バナーの処理、表示/非表示を行うための静的クラス。

### setBannerPosition
`UnityAdsBannerPosition` 列挙型を使用してバナー広告の位置を設定します。

```
+ (void)setBannerPosition:(UnityAdsBannerPosition)bannerPosition;
```

#### UnityAdsBannerPosition
バナー広告のアンカーとして設定可能な位置を列挙したものです。

```
typedef NS_ENUM(NSInteger, UnityAdsBannerPosition) {
    kUnityAdsBannerPositionTopLeft,
    kUnityAdsBannerPositionTopCenter,
    kUnityAdsBannerPositionTopRight,
    kUnityAdsBannerPositionBottomLeft,
    kUnityAdsBannerPositionBottomCenter,
    kUnityAdsBannerPositionBottomRight,
    kUnityAdsBannerPositionCenter,
    kUnityAdsBannerPositionNone
};
```

### loadBanner
バナー広告コンテンツをロードするための基本メソッド。この関数は、必要に応じて、いくつかのパラメーターを使用して調整できます。

| **メソッド** | **説明** |
| ------ | ----------- |
| `+ (void)loadBanner` | デフォルトのプレースメント ID を持つバナー広告をロードします。 |
| `+(void)loadBanner:(NSString *)placementId` | 特定の[プレースメント ID](https://unityads.unity3d.com/help/monetization/placements#placement-settings)（[Developer Dashboard](https://operate.dashboard.unity3d.com/) で確認できます）を持つバナー広告をロードします。 |

例を次に示します。

```
-(void) loadBanner {
    if ([UnityAds isReady: self.bannerPlacementId]) {
        [UnityAdsBanner loadBanner: self.bannerPlacementId];
    }
}
```

#### destroy
バナー広告を破棄します。結果として、ビュー階層から削除され、プレイヤーから見えなくなります。

```
+(void) destroy;
```

### UnityAdsBannerDelegate
バナー広告の各種ステートを扱うためのデリゲートインターフェースです。インターフェースには、以下のメソッドがあります。

```
@protocol UnityAdsBannerDelegate <NSObject>
- (void)unityAdsBannerDidLoad:(NSString *)placementId view:(UIView *)view;
- (void)unityAdsBannerDidUnload:(NSString *)placementId;
- (void)unityAdsBannerDidShow:(NSString *)placementId;
- (void)unityAdsBannerDidHide:(NSString *)placementId;
- (void)unityAdsBannerDidClick:(NSString *)placementId;
- (void)unityAdsBannerDidError:(NSString *)message;
@end
```

**注**：Unity では、仮にまったく使う予定がない場合でも、これらのメソッドをすべてコードに実装することをお勧めします。

#### unityAdsBannerDidLoad
このコールバックは、バナー広告がロードされ、表示できるようになったときに発生します。ここでは、view はビュー階層に配置するビューを指します。例を次に示します。

```
-(void) unityAdsBannerDidLoad: (NSString *) placementId view: (UIView *) view {
    // 後のために bannerView を格納します。
    self.bannerView = view;
    // バナーをビュー階層に追加します。
    [self.view addSubview:self.bannerView];
}
```

#### unityAdsBannerDidUnload
このコールバックは `[UnityBanners destroy]` 時に発生し、バナーが完全に破棄されたため、参照の削除が可能になったことを通知します（たとえば、`unityAdsBannerDidLoad` で指定されたビューを削除できます）。

```
-(void) unityAdsBannerDidUnload: (NSString *) placementId {
    self.bannerView = nil;
}
```

#### unityAdsBannerDidShow
このコールバックは、バナー広告がビュー階層に入り、プレイヤーに表示されるようになったときに発生します。

``` 
-(void) unityAdsBannerDidShow: (NSString *) placementId;
```

#### unityAdsBannerDidHide
このコールバックは、バナー広告がビュー階層からの削除またはウィンドウの変更によってプレイヤーに表示されなくなったときに発生します。

``` 
-(void) unityAdsBannerDidHide: (NSString *) placementId;
```

#### unityAdsBannerDidClick
このコールバックは、プレイヤーがバナー広告をクリックしたときに発生します。

```
-(void) unityAdsBannerDidClick: (NSString *) placementId;
```

#### unityAdsBannerDidError
このコールバックは `UnityAdsBanner` でエラーが発生したときに発生します。すべてのエラーがログに記録されますが、このメソッドではデバッグの補助も提供します。また、このコールバックを使用すると、さまざまなエラーシナリオから統計情報を収集することもできます。

```
-(void) unityAdsBannerDidError: (NSString *) message;
```

#### setDelegate と getDelegate
Unity Ads からのバナーコールバックの送信先として割り当てられた `UnityAdsBannerDelegate` を設定または取得します。

```
+(nullable id <UnityAdsBannerDelegate>) getDelegate;
```

```
+(void)setDelegate: (id <UnityAdsBannerDelegate>) delegate;
```


[トップに戻る](#overview)


## UnityMonetization
[Personalized Placements](https://unityads.unity3d.com/help/ios/personalized-placements-ios) を実装するには、この `UnityMonetization` 名前空間を使用します。

```
#import <UnityAds/UnityMonetization.h>
```

### UnityMonetizationDelegate
`UMONPlacementContent` オブジェクトの各種ステートを扱うためのインターフェースです（後述）。インターフェースには、以下のメソッドがあります。

#### placementContentReady
この関数は `UMONPlacementContent` オブジェクトが特定のプレースメントに対して準備でき、表示する準備ができたことを通知します。

```
- (void) placementContentReady: (NSString *) placementId placementContent: (UMONPlacementContent *) decision;
```

#### placementContentStateDidChange
この関数は、準備ができた `UMONPlacementContent` オブジェクトのステータスが再読み込みにより変化したときに通知します。

```
-(void) placementContentStateDidChange: (NSString *) placementId placementContent: (UMONPlacementContent *) placementContent previousState: (UnityMonetizationPlacementContentState) previousState newState: (UnityMonetizationPlacementContentState) newState;
```

以下は `UnityMonetizationDelegate` の実装例です。

```
@interface MyMonetizationDelegate <UnityMonetizationDelegate>
@end

@implementation MyMonetizationDelegate
-(void) placementContentReady:(NSString *)placementId placementContent:(UMONPlacementContent *)placementContent {
    if ([placementId isEqualToString:@"video"]) {
        self.interstitial = placementContent;
    } else if ([placementId isEqualToString:@"rewardedVideo"]) {
        self.rewardedVideo = placementContent;
    }
}

-(void) placementContentStateDidChange:(NSString *) placementId placementContent: (UMONPlacementContent *) decision previousState: (UnityMonetizationPlacementContentState) previousState newState: (UnityMonetizationPlacementContentState) newState {
    if (newState != kPlacementContentStateReady) {
        // コンテンツは準備できていないため広告の表示を無効にします。
    }
}
@end
```


### UMONPlacementContent
プレースメントで表示できる収益化コンテンツを表すオブジェクトです。

#### ready
この関数は、コンテンツの表示の準備ができている場合は `YES`、できていない場合は `NO` を返します。

```
@property (nonatomic, readonly, getter = isReady) BOOL ready;
```

#### getType
この関数は、表示可能な `UMONPlacementContent` のタイプを返します。

```
@property (nonatomic, readonly) NSString *type;
```

以下の文字列値が有効です。

| **文字列値** | **説明** |
| ------------ | ----------- |
| `SHOW_AD` | [`UMONShowAdPlacementContent`](#umonshowadplacementcontent) クラス拡張を使用した動画広告コンテンツを参照します。 |
| `PROMO_AD` | [`UMONPromoAdPlacementContent`](#umonpromoadplacementcontent) クラス拡張を使用して IAP Promo コンテンツを参照します。 |
| `NO_FILL` | 指定したプレースメントに利用できる `UMONPlacementContent` がないことを指します。 |

#### UMONRewardablePlacementContent
リワード型コンテンツをサポートする機能を使用して `UMONPlacementContent` クラスを拡張します。

#### isRewarded
この関数は、`UMONPlacementContent` がリワード型の場合は `YES`、それ以外の場合は `NO` を返します。

```
@property (nonatomic) BOOL rewarded;
```

#### UMONShowAdPlacementContent
動画広告コンテンツをサポートする機能を使用して `UMONRewardablePlacementContent` クラスを拡張します。

#### show
この関数は使用可能な `UMONShowAdPlacementContent` を表示します。この関数が各広告の [`UnityAdsFinishState`](#unityadsfinishstate) にどのように応答するかを定義するには `UMONShowAdDelegate` デリゲートを実装します。

```
-(void) show: (UIViewController *) viewController withDelegate: (id <UMONShowAdDelegate>) delegate;
```

### UMONShowAdDelegate
動画広告の `UnityAdsFinishState` に `unityAdsDidFinish` コールバックメソッドを提供するにはこのデリゲートを実装します。

#### unityAdsDidFinish
広告が最後まで視聴されたか、スキップされたか、エラーで終了したかを処理するロジックを指定するには、このメソッドを実装します。

```
-(void) unityAdsDidFinish: (NSString*) placementId withFinishState: (UnityAdsFinishState) finishState;
```

#### UnityAdsFinishState
終了時の広告の最終的な状態を表す列挙型。リワード型広告を処理するにはこれを使用します。

| **値** | **説明** |
| ----- | ----------- |
| `kUnityAdsFinishStateCompleted` | プレイヤーは広告を最後まで視聴しました。 |
| `kUnityAdsFinishStateSkipped` | プレイヤーは広告の再生途中でスキップしました。 |
| `kUnityAdsFinishStateError` | 広告のロードに失敗しました。 |

以下は `unityAdsDidFinish` の実装例です。

```
- (void) unityAdsDidFinish: (NSString *) placementId withFinishState: (UnityAdsFinishState) finishState {

    NSLog (@"UnityAds FINISH: %@", placementId);

    if (finishState == kUnityAdsFinishStateCompleted && [placementId isEqualToString: @"rewardedVideo"]) {
        // プレイヤーに報酬を与えます
        ((UMONShowAdPlacementContent *) self.rewardedContent).rewarded = YES;
        NSLog (@"Reward the player");
    }
}
```

#### UMONPromoAdPlacementContent
`UMONShowAdPlacementContent` クラスを拡張し、[IAP Promo](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromo.html) コンテンツに機能性を提供します。詳細については、「[**Native Promo**](https://unityads.unity3d.com/help/beta/native-promo)」のドキュメントを参照してください。


[トップに戻る](#overview)