# クリエイティブアセットの仕様

クリエイティブアセットの詳細については、「**キャンペーンの設定**」ガイドの「[**クリエイティブパック**](./configuring-campaigns#クリエイティブパック)」を参照してください。

Unity の[広告コンテンツのポリシー](https://unity3d.com/legal/advertising-content-policy)を確認してください。

**重要**: 多くのパブリッシャーの間で、ギャンブル広告は慎重に扱われるものであるため、Unity ではギャンブルの広告主がマネージドアカウントであることが求められます。マネージドパートナー以外によるギャンブルのクリエイティブは、モデレーションの際に却下されます。マネージドパートナーになることを希望する場合や、Unity のギャンブル広告ポリシーの詳細を確認するには、[こちらからお問い合わせください](mailto:ads-support@unity3d.co.jp)。

## 動画について
アプリを宣伝する動画広告アセットを指します。必要な動画は 1 つだけですが、動画を縦向きと横向きの両方でアップロードすれば、合わせて最適化が行われます。クリエイティブに両方が含まれる場合、表示に最適な向きを Unity の査定アルゴリズムが選択します。

- 30 秒以下
- H.264 でエンコードされた MP4 形式
- ピクセル比 16:9（横向きの場合）、9:16（縦向きの場合）
- 推奨されるファイルサイズは 10MB、最大ファイルサイズは 100MB。ビデオはさまざまなビットレートに合わせて再エンコードされます。最終的に表示される動画は、ユーザーが利用できるネットワークの速度とキャッシュの設定に合わせて最適化されます。
-（Apple のみ）Apple の要件により、Unity では Apple App Store ロゴのみを載せることを推奨。詳細については、[Apple のマーケティングに関するガイドライン](https://developer.apple.com/app-store/marketing/guidelines/#badges)を参照してください。

## エンドカード
エンドカードとは、広告の最後に表示されるクリエイティブアセットを指し、宣伝される製品のダウンロードをユーザーに促す CTA が含まれています。
 
* JPG、PNG または GIF 形式を使用してください
* 以下のうちいずれかの寸法形式を使用してください:
  * 正方形のエンドカードの場合は、800 x 800（1:1）ピクセルの解像度を使用してください
  * それ以外の場合、横向きの画像には 800 x 600（4:3）ピクセルの解像度、縦向きの画像には 600 x 800（3:4）ピクセルの解像度を使用してください
* （Apple のみ）Apple の要件により、iOS の動画のエンドカードには Apple App Store ロゴのみを載せることを推奨。詳細については、[Apple のマーケティングに関するガイドライン](https://developer.apple.com/app-store/marketing/guidelines/#badges)を参照してください

**注**: 異なる端末サイズに対応するために、縦向きの画像と横向きの画像を使ったときに動的にクロッピングされることがあります。重要な情報が途切れないようにするために、縦向きの画像は上下、横向きの画像は左右にそれぞれ100ピクセルのバッファをご用意ください。

## プレイアブル広告
プレイアブル広告は、インタラクティブなゲームのデモをユーザーにすぐに遊んでもらえます。

### 要件
プレイアブル広告には次の必須要件があります:

* 一つの *HTML.index* ファイルを使用します。
* *index.html* ファイルはインライン化する必要があり、他のファイルまたはフォルダーへのリンクは含められません。
* ファイルは縮小化（minified, 空白スペースを削除することによる機械読み取りの最適化）をする必要があります。
* ファイルサイズは5MB以下である必要があります。
* この広告は Mobile Rich Media Ad Interface Definitions (MRAID) [2.0 ガイドライン](https://www.iab.com/guidelines/mobile-rich-media-ad-interface-definitions-mraid/) に従います。

このほか、UnityはMRAID以外の仕様として次のことが必要です:

* Android のゲームは Android バージョン 4.4 以上
* iOS のゲームは iOS バージョン 8.0 以上
* プレイアブル広告は縦画面と横画面の両方をサポートする必要があります。
* プレイアブル広告からネットワークリクエスト（XHR）はできません。
* プレイアブル広告は [`mraid.open`](#アプリストアのページへリンク) を使用してアプリストアへ直接リンクする必要があります。
* プレイアブルコンテンツが始まる前に MRAIDの `viewableChange` イベントを待ちます。

#### その他の注意事項
* Unity Ads SDK は広告のスキップをコントロールします。
* すべての start/view/click アトリビューションはサーバーサイドで処理されます。
* Unity Ads のローディング画面のオーバーレイは広告の start 時に出現し、最低2秒間表示します。これは SDK の初期化とプレイアブル広告の player の準備のためのものです。

### MRAID メソッド
MRAID はモバイルアプリでモバイルリッチメディア広告を表示するための共通 API です。MRAID は Unity Ads のウェブビューに含まれるので、ガイドラインに記載されている MRAID のメソッドを使用できます。

* MRAID メソッドの詳細な情報は [MRAID 2.0 ガイドライン](https://www.iab.com/guidelines/mobile-rich-media-ad-interface-definitions-mraid/)を参照してください。
* [MRAID ベストプラクティス](https://www.iab.com/guidelines/mobile-rich-media-ad-interface-definitions-mraid/)

* 次のメソッドはプレイアブル広告を扱うにあたって特に役立ちます。

### アプリストアのページへリンク
`mraid.open` メソッドは、ゲームのアプリストアのページへリンクします。

`case "Android":mraid.open("https://play.google.com/store/apps/details?id=yourgame"); break;`

`case "iOS":mraid.open("https://itunes.apple.com/us/yourgame?mt=8");`

#### ブートストラップ
SDKが準備完了になるまで待つ際には、このメソッドを使います:

```
// Wait for the SDK to become ready: 
if (mraid.getState() === 'loading') {
	// If the SDK is still loading, add a listener for the 'ready' event:
    mraid.addEventListener('ready', onSdkReady); 
} else {
	// Otherwise, if the SDK is ready, execute your function:
    onSdkReady(); 
}

// Implement a function that shows the ad when it first renders:
function onSdkReady() {
    // The viewableChange event fires if the ad container's viewability status changes.
    // Add a listener for the viewabilityChange event, to handle pausing and resuming: 
    mraid.addEventListener('viewableChange', viewableChangeHandler);
    // The isViewable method returns whether the ad container is viewable on the screen.
    if (mraid.isViewable()) {
        // If the ad container is visible, play the ad:
        showMyAd(); 
    }
}

// Implement a function for executing the ad:
function showMyAd() {
    // Insert code for showing your playable ad. 
}

// Implement a function that handles pausing and resuming the ad based on visibility:
function viewableChangeHandler(viewable) {
    if(viewable) {
    	// If the ad is viewable, show the ad:
        showMyAd(); 
    } else {
        // If not, pause the ad.
    }
}

```

### プレイアブル広告の実装をテストする
Unity は、ブラウザやシミュレーターの代わりにプレイアブル広告を実際の広告ユニットでテスト・デバッグするためのアプリを提供しています。
					
はじめに、テストアプリを適切なプラットフォームでダウンロードし、アプリから提供される指示に従ってください。

* [iOS](https://apps.apple.com/us/app/ad-testing/id1463016906)
* [Android](https://play.google.com/store/apps/details?id=com.unity3d.auicreativetestapp)