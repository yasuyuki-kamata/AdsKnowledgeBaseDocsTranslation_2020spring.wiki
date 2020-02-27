# Android API リファレンス

## 概要
この記事は、以下の名前空間の API に関するドキュメントです。

* [UnityAds](#unityads)
* [UnityBanners](#unitybanners)
* [UnityMonetization](#unitymonetization)

## UnityAds
この名前空間は、リワード型動画広告、非リワード型動画広告、インタースティシャル広告、バナー広告などの基本的な広告コンテンツを実装するために使用します。

```
import com.unity3d.ads.UnityAds;
```

### initialize
指定したゲーム ID とテストモードのステータスで広告サービスを初期化します。

```
public static void initialize (final Activity activity, final String gameId, final IUnityAdsListener listener, final boolean testMode)
```

| **パラメーター** | **データ型** | **説明** |
| ------------- | ------------- | --------------- |
| `activity` | Activity | アプリを呼び出している Android デバイスの現在のアクティビティーです。 |
| `gameId` | String | [Unity ゲーム ID](https://unityads.unity3d.com/help/resources/dashboard-guide#project-settings) です。[Developer Dashboard](https://operate.dashboard.unity3d.com/) で確認できます。 |
| `listener` | `IUnityAdsListener` | `IUnityAdsListener` コールバックのリスナーです（後述）。 |
| `testMode` | Boolean | `true` に設定すると、テスト広告のみ表示されます。 |

以下の関数を使って、初期化のステータスをチェックできます。

```
public static boolean isInitialized ()
```

以下の関数を使って、現在のプラットフォームが SDK でサポートされているかをチェックできます。

```
public static boolean isSupported ()
```

### setDebugMode
SDK からのログ出力数を制御します。より堅実にログを残すには、`true` に設定します。

```
public static void setDebugMode (boolean debugMode)
```

### getDebugMode
SDK からのデバッグログの現在のステータスを返します。

```
public static boolean getDebugMode ()
```

### isReady
広告が指定した[プレースメント](https://unityads.unity3d.com/help/monetization/placements)に表示できる状態かどうかを返します。

```
public static boolean isReady (String placementId)
```

### show
コンテンツを指定したプレースメントに表示します（準備ができている場合）。

```
public static void show (final Activity activity, final String placementId)
```

| **パラメーター** | **データ型** | **説明** |
| ------------- | ------------- | --------------- |
| `activity` | Activity | アプリを呼び出している Android デバイスの現在のアクティビティーです。 |
| `placementId` | String | [プレースメント ID](https://unityads.unity3d.com/help/monetization/placements#placement-settings) です。[Developer Dashboard](https://operate.dashboard.unity3d.com/) で確認できます。 |

#### PlacementState
Unity Ads プレースメントのステートを列挙したものです。

```
enum UnityEngine.Advertisements.PlacementState
```

| **値** | **説明** |
| --------- | --------------- |
| `READY` | プレースメントは広告を表示できる状態です。 |
| `NOT_AVAILABLE` | プレースメントは利用できません。 |
| `DISABLED` | プレースメントが無効になっています。 |
| `WAITING` | プレースメントは準備中です。 |
| `NO_FILL` | プレースメントに表示する広告がありません。 |

`PlacementState` の値を取り出す関数は以下のとおりです。

```
public static PlacementState getPlacementState (String placementId)
```

### IUnityAdsListener
広告の各種ステートを扱うためのインターフェースです。リワード型広告のロジックを定義するには、このリスナーをスクリプトに実装します。インターフェースには、以下のメソッドがあります。

```
public interface IUnityAdsListener {
    void onUnityAdsReady (String placementId);
    void onUnityAdsError (UnityAds.UnityAdsError error, String message);
    void onUnityAdsStart (String placementId);
    void onUnityAdsFinish (String placementId, UnityAds.FinishState result);
}
```

**注**：Unity では、仮にまったく使う予定がない場合でも、これらのメソッドをすべてコードに実装することをお勧めします。

#### onUnityAdsReady
指定されたプレースメントを通じて広告コンテンツを表示する準備ができている場合のロジックを処理する `IUnityAdsListener` メソッドです。例を次に示します。

```
void onUnityAdsReady (String placementId) {
    Advertisement.show (activity, placementId);
}
```

#### onUnityAdsStart
プレイヤーが広告の再生をトリガーした場合のロジックを処理する `IUnityAdsListener` メソッドです。例を次に示します。

```
void onUnityAdsStart (String placementId) {
    Debug.Log (“The ad started playing.”);
}
```

#### OnUnityAdsFinish
広告の終了に関するロジックを処理する `IUnityAdsListener` メソッドです。リスナーから `FinishState` の結果にアクセスして、さまざまな終了ステートの条件付き動作を定義します（後述）。例を次に示します。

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

#### onUnityAdsError
エラーが原因で広告コンテンツを表示できていない場合のロジックを処理するための `IUnityAdsListener` メソッドです。例を次に示します。

```
void onUnityAdsError (UnityAds.UnityAdsError error, String errorMessage) {
    Debug.LogWarning (errorMessage);
}
```

#### FinishState
エンドユーザーと広告とのやり取りのステートを列挙したものです。広告が完了すると、SDK がこの値を `onUnityAdsFinish` コールバックに渡します。

```
enum UnityAds.FinishState
```

| **値** | **説明** |
| --------- | --------------- |
| `ERROR` | Unity のエラーにより広告を最後まで表示できなかったことを示します。 |
| `SKIPPED` | ユーザーが広告をスキップしたことを示します。 |
| `COMPLETED` | ユーザーが最後まで広告を見たことを示します。 |

#### addListener
SDK バージョン 3.1 以上では、複数のリスナーを登録できます。メディエーションの顧客にとっては特に便利です。

```
public static void addListener (IUnityAdsListener listener)
```

#### removeListener
アクティブなリスナーを削除できます。

```
public static void removeListener (IUnityAdsListener listener)
```

#### setListener
`IUnityAdsListener` コールバックに現在のリスナーを設定します。これはリスナーを 1 つしか使わない場合に使用します。

```
public static void getListener ()
```

#### getListener
`IUnityAdsListener` コールバックの現在のリスナーを取得します。追加された最初のリスナーを返します。

```
public static void getListener ()
```

[トップに戻る](#overview)


## UnityBanners
バナー広告を実装するためのクラスです。

```
import com.unity3d.services.banners.UnityBanners;
```

### IUnityBannerListener
バナーのさまざまなステートを処理するために実装するインターフェースです。リスナーには、以下のメソッドが含まれます。

```
public interface IUnityBannerListener {
    void onUnityBannerLoaded (String placementId, View view);
    void onUnityBannerUnloaded (String placementId);
    void onUnityBannerShow (String placementId);
    void onUnityBannerClick (String placementId);
    void onUnityBannerHide (String placementId);
    void onUnityBannerError (String message);
}
```

**注**：Unity では、仮にまったく使う予定がない場合でも、これらのメソッドをすべてコードに実装することをお勧めします。

#### onUnityBannerLoaded
Unity バナーによる広告のロードが完了したときに呼び出されます。ビューパラメーターは、ビュー階層に挿入されるバナーを参照します。

#### onUnityBannerUnloaded
広告コンテンツがバナーからアンロードされ、ビューへの参照を削除する必要があるときに呼び出されます。

#### onUnityBannerShow
Unity バナーが初めてユーザー見えるかたちで表示された時に呼び出されます。

#### onUnityBannerClick
Unity バナーがクリックされたときに呼び出されます。

#### onUnityBannerHide
Unity バナーが非表示にされたときに呼び出されます。

#### onUnityBannerError
バナー表示時にエラーが発生したときに呼び出されます。

### setBannerPosition
`BannerPosition` 列挙型を使用してバナー広告の位置を設定します。

```
public static void setBannerPosition (BannerPosition position)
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

### loadBanner
バナーに広告をリクエストするための基本メソッドです。

```
public static void loadBanner (final Activity activity, final String placementId)
```

### destroy
不要になったバナーをビュー階層から削除するには、このメソッドを呼び出します。

```
public static void destroy ()
```


[トップに戻る](#overview)


## UnityMonetization
[Personalized Placements](https://unityads.unity3d.com/help/android/personalized-placements-android) を実装するには、この名前空間を使用します。

```
import com.unity3d.services.monetization.UnityMonetization;
```

### initialize
実行時にゲーム内の Unity Ads を初期化します。エラーを回避するために、初期化はゲームのランタイムライフサイクルの早い段階（できればブート時）に行うようにしてください。広告を表示する前に初期化しておく必要があります。

```
public static void initialize (Activity activity, String gameId, IUnityMonetizationListener listener, boolean testMode);
```

`activity` パラメーターは現在の Android アクティビティーを表します。`gameID` パラメーターは、[Developer Dashboard に表示された](#initializing-the-sdk)プロジェクトのゲーム ID です。`listener` パラメーターは、`IUnityMonetizationListener` コールバックのリスナーです（後述）。`testMode` パラメーターはゲームがテストモードであるかどうかを示します。`testMode` が `true` の場合、表示されるのはテスト広告のみです。`testMode` が `false` の場合、公開中の広告が表示されます。詐欺としてフラグが設定されないよう、ゲームのローンチ前にテストモードを使用することが重要です。

### IUnityMonetizationListener
広告コンテンツの各種ステートを扱うためのインターフェースです。インターフェースには、以下のメソッドがあります。

#### onPlacementContentReady
この関数は、`PlacementContent` オブジェクトを特定のプレースメントに表示する準備ができたことを通知します。

#### onPlacementContentChanged
この関数は、準備ができた `PlacementContent` オブジェクトのステータスが再読み込みにより変化したときに通知します。

以下は `IUnityMonetizationListener` の実装例です。
```
private class UnityMonetizationListener implements IUnityMonetizationListener {
    
    @Override
    public void onPlacementContentReady (String placementId, PlacementContent placementContent) {
        // プレースメント ID をチェックして動作を決定します。
        switch (placementId) {
            case "mixedPlacement":
                if (placementContent instanceof PromoAdPlacementContent) {
                    PromoAdPlacementContent promoPlacementContent = ((PromoAdPlacementContent) placementContent)
                    // Promo コンテンツの準備が完了したら、Promo 表示の準備をします。
                } else if (placementContent instanceof ShowAdPlacementContent) {
                    ShowAdPlacementContent adPlacementContent = ((ShowAdPlacementContent) placementContent);
                    // 広告コンテンツの準備が完了したら、動画広告表示の準備をします。
                }
                break;
            case "rewardedVideo":
                if (placementContent instanceof ShowAdPlacementContent) {
                    ShowAdPlacementContent adPlacementContent = ((ShowAdPlacementContent) placementContent);
                    if (adPlacementContent.isRewarded ()) {
                        // リワード型コンテンツの準備が完了したら、表示用のコンテンツを準備し、リワード型ハンドラーを実装します。 
                    }
                }
                break;
        }
    }

    @Override
    public void onPlacementContentStateChange (String placementId, PlacementContent placementContent, UnityMonetization.PlacementContentState previousState, UnityMonetization.PlacementContentState newState) {
    }
}
```

#### `setListener`
`PlacementContent` コールバックイベントに `IUnityMonetizationListener` リスナーを設定します。

```
public static void setListener (IUnityMonetizationListener listener);
```

#### getListener
`PlacementContent` コールバックイベントの現在の `IUnityMonetizationListener` リスナーを返します。

```
public static IUnityMonetizationListener getListener ();
```

### isReady
`PlacementContent` オブジェクトが特定のプレースメントに対して準備ができているかどうかをチェックします。コンテンツの準備ができている場合は `true`、そうでない場合は `false` を返します。

```
public static boolean isReady (String placementId);
```

### PlacementContent
プレースメントで表示できる収益化コンテンツを表すオブジェクトです。

#### getPlacementContent
特定のプレースメントに対して準備ができている `PlacementContent` オブジェクトを返します。準備ができているコンテンツがない場合は `null` を返します。

```
public static PlacementContent getPlacementContent (String placementId);
```

この関数を継承し、返された `PlacementContent` を特定のタイプとしてキャストできます。返されたコンテンツのタイプが異なる場合は、`null` を返します。

```
public static <T extends PlacementContent> T getPlacementContent (String placementId, Class<T> asClass);
```

`asClass` パラメーターは、キャスト先のタイプを表します。

#### isReady
この関数は、`PlacementContent` オブジェクトを表示する準備ができている場合は `true`、できていない場合は `false` を返します。

```
public boolean isReady ();
```

#### getType
この関数は、表示可能な `PlacementContent` のタイプを返します。

```
public String getType ();
```

以下の文字列値が有効です。

| **文字列値** | **説明** |
| ------------ | ----------- |
| `SHOW_AD` | [`ShowAdPlacementContent`](#showadplacementcontent) クラス拡張を使用した動画広告コンテンツを指します。 |
| `PROMO_AD` | [`PromoAdPlacementContent`](#promoadplacementcontent) クラス拡張を使用した IAP Promo コンテンツを指します。 |
| `NO_FILL` | 指定したプレースメントに利用できる `PlacementContent` がないことを指します。 |

#### RewardablePlacementContent
リワード型コンテンツをサポートする機能を使用して `PlacementContent` クラスを拡張します。

#### isRewarded
この関数は、`PlacementContent` がリワード型の場合は `true`、それ以外の場合は `false` を返します。

```
public boolean isRewarded ();
```

#### ShowAdPlacementContent
動画広告コンテンツをサポートする機能を使用して `RewardablePlacementContent` クラスを拡張します。

#### show
この関数は使用可能な `ShowAdPlacementContent` を表示します。この関数が各広告の [`FinishState`](#finishstate) にどのように応答するかを定義するには `IShowAdListener` インターフェースを実装します。

```
public void show (Activity activity, IShowAdListener listener);
```

#### IShowAdListener
動画広告の [`FinishState`](#finishstate) に `onAdsFinished` コールバックメソッドを提供するには、このインターフェースを実装します。

#### onAdsFinished
広告が最後まで視聴されたか、スキップされたか、エラーで終了したかを処理するロジックを指定するには、このメソッドを実装します。

```
void onAdFinished (String placementId, UnityAds.FinishState withState);
```

##### FinishState
終了時の広告の最終的な状態を表す列挙型。リワード型広告を処理するにはこれを使用します。

| 値 | 説明 |
| ----- | ----------- |
| `COMPLETED` | プレイヤーは広告を最後まで視聴しました。 |
| `SKIPPED` | プレイヤーは広告の再生途中でスキップしました。 |
| `ERROR` | 広告のロードに失敗しました。 |

以下は `onAdsFinished` の実装例です。

```
@Override
public void onAdFinished (String s, UnityAds.FinishState finishState) {
    Log.d ("PlacementId: " + s + " " + finishState);

    if (finishState == UnityAds.FinishState.COMPLETED) {
        if (s.equals (rewardedPlacementId)) {
            // ここでプレイヤーに報酬を与えます。
        }
    } else if (finishState == UnityAds.FinishState.SKIPPED) {
        //必要に応じて、スキップのロジックを実装します。
    } else if (finishState == UnityAds.FinishState.ERROR) {
        //必要に応じて、別の広告を取得します。
    }
}
```

#### PromoAdPlacementContent
`ShowAdPlacementContent` クラスを拡張し、[IAP Promo](https://docs.unity3d.com/2018.1/Documentation/Manual/IAPPromo.html) コンテンツに機能性を提供します。詳細については、「[**Native Promo**](https://unityads.unity3d.com/help/beta/native-promo)」のドキュメントを参照してください。


[トップに戻る](#overview)