# Unity API リファレンス

## 概要
この記事は、以下の名前空間の API に関するドキュメントです。

* [UnityEngine.Advertisements](#advertisements)
  * [UnityEngine.Advertisements.Banner](#banner)
* [UnityEngine.Monetization](#monetization)

## Advertisements
この名前空間は、リワード型動画広告、非リワード型動画広告、インタースティシャル広告、バナー広告などの基本的な広告コンテンツを実装するために使用します。

```
using UnityEngine.Advertisements;
```

### Initialize
指定したゲーム ID とテストモードのステータスで広告サービスを初期化します。

```
static void Initialize (string gameId, bool testMode)
```

### IsReady
広告が指定したプレースメントに表示できる状態かどうかを返します。

```
static bool IsReady (string placementId)
```

#### PlacementState
Unity Ads プレースメントのステートを列挙したものです。

```
enum UnityEngine.Advertisements.PlacementState
```

| **値** | **説明** |
| --------- | --------------- |
| `Ready` | プレースメントは広告を表示できる状態です。 |
| `NotAvailable` | プレースメントは利用できません。 |
| `Disabled` | プレースメントが無効になっています。 |
| `Waiting` | プレースメントは準備中です。 |
| `NoFill` | プレースメントに表示する広告がありません。 |

`PlacementState` の値を取り出す関数は以下のとおりです。

```
static PlacementState GetPlacementState (string PlacementId)
```

### Show
コンテンツを指定したプレースメントに表示します（準備ができている場合）。

```
static void Show (string placementId)
```

### IUnityAdsListener
広告の各種ステートを扱うためのインターフェースです。リワード型広告のロジックを定義するには、このリスナーをスクリプトに実装します。インターフェースには、以下のメソッドがあります。

```
public interface IUnityAdsListener {
    void OnUnityAdsReady (string placementId);
    void OnUnityAdsDidError (string message);
    void OnUnityAdsDidStart (string placementId);
    void OnUnityAdsDidFinish (string placementId, ShowResult showResult);
}
```

**注**：Unity では、仮にまったく使う予定がない場合でも、これらのメソッドをすべてコードに実装することをお勧めします。

#### OnUnityAdsReady
指定されたプレースメントを通じて広告コンテンツを表示する準備ができている場合のロジックを処理する `IUnityAdsListener` メソッドです。例を次に示します。

```
void OnUnityAdsReady (string placementId) {
    Advertisement.Show (placementId);
}
```

#### OnUnityAdsDidError
エラーが原因で広告コンテンツを表示できていない場合のロジックを処理するための `IUnityAdsListener` メソッドです。例を次に示します。

```
void OnUnityAdsDidError (string errorMessage) {
    Debug.LogWarning (errorMessage);
}
```

#### OnUnityAdsDidStart
プレイヤーが広告の再生をトリガーした場合のロジックを処理する `IUnityAdsListener` メソッドです。例を次に示します。

```
void OnUnityAdsDidStart (string placementId) {
    Debug.Log (“The ad started playing.”);
}
```

#### OnUnityAdsDidFinish
広告の終了に関するロジックを処理する `IUnityAdsListener` メソッドです。リスナーから `ShowResult` の結果にアクセスして、さまざまな終了ステートの条件付き動作を定義します（後述）。例を次に示します。

```
void OnUnityAdsDidFinish (string placementId, ShowResult showResult) {
    If (showResult == ShowResult.Finished) {
        // 広告を最後まで見たユーザーに報酬を与えます。
    } else if (showResult == ShowResult.Skipped) {
        //広告をスキップしたユーザーには、報酬は与えられません。
    } else if (showResult == ShowResult.Failed) {
        Debug.LogWarning (“The ad did not finish due to an error.);
    }
}
```

#### ShowResult
エンドユーザーと広告とのやり取りのステートを列挙したものです。広告が完了すると、SDK がこの値を `OnUnityAdsDidFinish` コールバックメソッドに渡します。

```
enum UnityEngine.Advertisements.ShowResult
```

| **値** | **説明** |
| --------- | --------------- |
| `Failed` | Unity サービスのエラーにより広告を最後まで表示できなかったことを示します。 |
| `Skipped` | ユーザーが広告をスキップしたことを示します。 |
| `Finished` | ユーザーが最後まで広告を見たことを示します。 |

#### AddListener
SDK バージョン 3.1 以上では、複数のリスナーを登録できます。メディエーションの顧客にとっては特に便利です。

```
public static void AddListener (IUnityAdsListener listener)
```

#### RemoveListener
アクティブなリスナーを削除できます。

```
public static void RemoveListener (IUnityAdsListener listener)
```

### Banner
バナー広告を実装するための静的クラスです。

#### SetPosition
`BannerPosition` 列挙型を使用してバナー広告の位置を設定します。

```
public void SetPosition (BannerPosition bannerPosition)
```

#### BannerPosition
バナー広告のアンカーとして設定可能な位置を列挙したものです。

```
public enum BannerPosition {
    TOP_LEFT,
    TOP_CENTER,
    TOP_RIGHT,
    BOTTOM_LEFT,
    BOTTOM_CENTER,
    BOTTOM_RIGHT,
    CENTER
}
```

#### Load
バナーに広告コンテンツをロードするための基本メソッドです。この関数は、必要に応じて、いくつかのパラメーターを使用して調整できます。

| **メソッド** | **説明** |
| ---------- | --------------- |
| `public static void Load ()` | デフォルトのプレースメント ID を持つバナー広告をロードします。コールバックはありません。 |
| `public static void Load (BannerLoadOptions options)` | デフォルトのプレースメント ID を持つバナー広告をロードします。ロードに成功した場合は `loadCallback` コールバックを発生させ、ロードに失敗した場合は `errorCallback` コールバックを発生させます。 |
| `public static void Load (string placementID)` | 特定のプレースメント ID を持つバナー広告をロードします。コールバックはありません。 |
| `public static void Load (string placementID, BannerLoadOptions options)` | 特定のプレースメント ID を持つバナー広告をロードします。ロードに成功した場合は `loadCallback` コールバックを発生させ、ロードに失敗した場合は `errorCallback` コールバックを発生させます。 |

コンテンツのロードに成功し、表示する準備ができているかどうかを確認するには、以下のメソッドを使用します。

```
public static bool isLoaded ()
```

#### Show
バナー広告コンテンツを表示するための基本メソッドです。この関数は、必要に応じて、いくつかのパラメーターを使用して調整できます。

| **メソッド** | **説明** |
| --------- | --------------- |
| `public static void Show ()` | デフォルトのプレースメント ID を持つバナー広告を表示します。コールバックはありません。 |
| `public static void Show (BannerOptions options)` | デフォルトのプレースメント ID を持つバナー広告を表示します。コンテンツが表示可能な場合は `showCallback` コールバックを発生させ、コンテンツが非表示の場合は `hideCallback` コールバックを発生させます。 |
| `public static void Show (string placementID)` | 特定のプレースメント ID を持つバナー広告を表示します。コールバックはありません。 |
| `public static void Show (string placementID, BannerLoadOptions options)` | 特定のプレースメント ID を持つバナー広告を表示します。コンテンツが表示可能な場合は `showCallback` コールバックを発生させ、コンテンツが非表示の場合は `hideCallback` コールバックを発生させます。 |

#### BannerOptions
これらのオプションを SDK に渡して、バナー内でイベントを通知します。

| **コールバック** | **説明** |
| ------------ | --------------- |
| `public BannerCallback showCallback { get; set; }` | このコールバックは、バナー広告がプレイヤーに表示されたときに発生します。 |
| `public BannerCallback hideCallback { get; set; }` | このコールバックは、バナー広告がプレイヤーに対して非表示になったときに発生します。 |

#### BannerLoadOptions
これらのオプションを SDK に渡して、バナーをロードしたときにイベントを通知します。

| **コールバック** | **説明** |
| ------------ | --------------- |
| `public LoadCallback loadCallback [get, set]` | バナー広告がロードされ、表示できる状態になったときに発生します。 |
| `public ErrorCallback errorCallback [get, set]` | このコールバックは、バナー広告のロードプロセス中にエラーが発生した場合に発生します。このコールバックが呼び出された場合は、バナーがロードされなかったとみなされます。後でもう一度 Load の呼び出しを試行することができます。 |

#### Hide
この関数を使用すると、バナー広告を除去する代わりに非表示にすることができます。

```
public static void Hide (bool destroy = false);
```

### サービスのプロパティー
#### isInitialized
広告システムが問題なく初期化されたかどうかを返します。

```
static bool isInitialized [get, set]
```

#### isSupported
現在のプラットフォームが SDK でサポートされているかどうかを返します。

```
static bool isSupported [get]
```

#### debugMode
SDK からのログ出力数を制御します。

```
static bool debugMode [get, set]
```

#### version
アクティブな Unity Ads SDK のバージョンを返します。

```
static string version [get]
```

#### isShowing
広告が現在表示されているかどうかを返します。

```
static bool isShowing [get, set]
```


[トップに戻る](#advertisements)


## Monetization
[Personalized Placements](https://unityads.unity3d.com/help/unity/personalized-placements-unity) を実装するには、この Monetization 名前空間を使用します。

```
using UnityEngine.Monetization;
```

### Initialize
プロジェクト用に SDK を初期化します。

```
public static void Initialize (string gameID, bool testMode)
```

`gameId` パラメーターは、[Developer Dashboard で確認](#initializing-the-sdk)できる、プロジェクトのゲーム ID です。`testMode` パラメーターはゲームがテストモードであるかどうかを示します。`testMode` が `true` の場合、表示されるのはテスト広告のみです。`testMode` が `false` の場合、公開中の広告が表示されます。詐欺としてフラグが設定されないよう、ゲームのローンチ前にテストモードを使用することが重要です。

### IsReady
`PlacementContent` が特定のプレースメントに対して準備ができているかどうかをチェックします。

```
public static boolean IsReady (string placementId);
```

`placementId` パラメーターは、[Developer Dashboard で設定されたプレースメント ID](https://unityads.unity3d.com/help/monetization/placements#creating-new-placements) です。この関数は、`PlacementContent` の準備が完了している場合は `true`、それ以外の場合は `false` を返します。

### GetPlacementContent
特定のプレースメントに対する `PlacementContent` オブジェクトを返します。

```
public static PlacementContent GetPlacementContent (string placementId);
```

`placementId` パラメーターは、[Developer Dashboard で設定されたプレースメント ID](https://unityads.unity3d.com/help/monetization/placements#creating-new-placements) です。この関数は、`PlacementContent` オブジェクトが利用可能な場合はそのオブジェクトを返し、それ以外の場合は null を返します。

**注**：`PlacementContent` を変数として設定した場合は、それを正しいタイプ（[`ShowAdPlacementContent`](#showadplacementcontent) または [`PromoAdPlacementContent`](#promoadplacementcontent)）としてキャストする必要があります。詳細については、[コンテンツタイプ](https://unityads.unity3d.com/help/monetization/content-types)に関するドキュメントを参照してください。

### IMonetizationListener
実装して SDK に渡すインターフェースです。

```
public interface IMonetizationListener {   
    void OnPlacementContentReady (string placementId, PlacementContent placementContent);   
    void OnPlacementContentStateChange (string placementId, PlacementContent placementContent, Monetization.PlacementContentState previousState, Monetization.PlacementContentState newState);
}
```

#### OnPlacementContentReady
プレースメント ID と `PlacementContent` オブジェクトを受け取り、表示する準備ができたコンテンツを SDK でどのように処理するかを指示します。

#### OnPlacementContentStateChange
渡された `PlacementContent` における状態の変更を SDK でどのように処理するかを指示します。

#### SetListener
`PlacementContent` イベントのリスナーを設定します。この listener パラメーターは、イベントコールバックのリスナーです。

```
public static void SetListener (IMonetizationListener listener);
```

#### GetListener
現在の収益化リスナーを返します。listener オブジェクトは、イベントコールバックのリスナーです。
   
```
public static IMonetizationListener GetListener ();
```

### PlacementContent
プレースメントで表示できる収益化コンテンツを表すオブジェクトです。

#### RewardablePlacementContent
`PlacementContent` クラスを拡張し、報酬の付与が可能なコンテンツに拡張機能を提供します。

#### ShowAdPlacementContent
`RewardablePlacementContent` クラスを拡張し、動画広告コンテンツに機能性を提供します。

#### Show
`PlacementContent` を `ShowAdPlacementContent` としてキャストすると、その表示には `Show` 関数が使用されます。ゲーム内報酬を処理するために、広告が最後まで視聴されたか、スキップされたか、表示できなかったかを示す[コールバックメソッド](#showadcallbacks) を渡すことができます。

```
public void Show (ShowAdCallbacks showAdCallbacks)

public void Show (ShowAdFinishCallback finishCallback)
```

リワード型 `PlacementContent` の場合、リスナーを使用してコンテンツが完了したかどうかを確認し、目的の動作を処理します。

#### ShowAdCallbacks
広告の実行後、`ShowResult` 列挙型で `[[ShowOptions.resultCallback]]` に渡されます。

| 値 | 説明 |
| ----- | ----------- |
| `Finished` | プレイヤーが広告を最後まで視聴したことを示します。 |
| `Skipped` | プレイヤーが広告を最後まで視聴しなかったことを示します。 |
| `Failed` | 広告の表示が失敗したことを示します。 |

```
public delegate void ShowAdFinishCallback (ShowResult finishState);

public delegate void ShowAdStartCallback ();

public struct ShowAdCallbacks {
    public ShowAdFinishCallback finishCallback;
    public ShowAdStartCallback startCallback;
}
```

#### PromoAdPlacementContent
`ShowAdPlacementContent` クラスを拡張し、[IAP Promo](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromo.html) コンテンツに機能性を提供します。詳細については、「[**Native Promo**](https://unityads.unity3d.com/help/beta/native-promo)」のドキュメントを参照してください。

#### gamerSid
[サーバー間のアイテム授受コールバック](https://unityads.unity3d.com/help/resources/s2s-redeem-callbacks)で使用される一意のサーバー識別子です。

```public string gamerSid```



[トップに戻る](#overview)