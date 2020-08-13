# クリエイティブパック

クリエイティブパックは広告キャンペーンのコンテンツです。このページでは次のことを扱います:

* [クリエイティブアセットの仕様](#クリエイティブアセットの仕様)
* [クリエイティブパックの管理](#クリエイティブパックの管理)
* [プレイアブル広告](#プレイアブル広告)

## クリエイティブアセットの仕様
**重要**: Unityの[advertising content policy](https://unity3d.com/legal/advertising-content-policy)をご確認ください。ギャンブル広告は多くのパブリッシャーにとってデリケートな性質があるため、Unityはギャンブル性のある広告主に対して管理アカウント(managed account)になることを必須としています。非管理アカウントからのギャンブルのクリエイティブは審査時にリジェクトされます。管理アカウントやUnityのギャンブル広告ポリシーについては、[サポートにお問い合わせください](mailto:ads-support@unity3d.co.jp)。

### 動画広告
アプリを宣伝する動画広告アセットです。必要な動画は 1 つだけですが、動画を縦向きと横向きの両方でアップロードするとさらなる最適化が行われます。クリエイティブに両方が含まれる場合、表示に最適な向きを Unity の査定アルゴリズムが選択します。

- 30 秒以下
- H.264 でエンコードされた MP4 形式
- ピクセル比 16:9（横向きの場合）、9:16（縦向きの場合）
- 推奨されるファイルサイズは 10MB、最大ファイルサイズは 100MB。ビデオはさまざまなビットレートに合わせて再エンコードされます。最終的に表示される動画は、ユーザーが利用できるネットワークの速度とキャッシュの設定に合わせて最適化されます。
-（Apple のみ）Apple の要件により、Unity では Apple App Store ロゴのみを載せることを推奨。詳細については、[Apple のマーケティングに関するガイドライン](https://developer.apple.com/app-store/marketing/guidelines/#badges)を参照してください。

### エンドカード
エンドカードは、広告の最後に表示されるクリエイティブアセットで、宣伝される製品のダウンロードをユーザーに促す CTA が含まれています。
 
* JPG、PNG または GIF 形式を使用してください
* 以下のうちいずれかの寸法形式を使用してください:
  * 正方形のエンドカードの場合は、800 x 800（1:1）ピクセルの解像度を使用してください
  * それ以外の場合、横向きの画像には 800 x 600（4:3）ピクセルの解像度、縦向きの画像には 600 x 800（3:4）ピクセルの解像度を使用してください
* （Apple のみ）Apple の要件により、iOS の動画のエンドカードには Apple App Store ロゴのみを載せることを推奨。詳細については、[Apple のマーケティングに関するガイドライン](https://developer.apple.com/app-store/marketing/guidelines/#badges)を参照してください

**注**: 異なる端末サイズに対応するために、縦向きの画像と横向きの画像を使ったときに動的にクロッピングされることがあります。重要な情報が途切れないようにするために、縦向きの画像は上下、横向きの画像は左右にそれぞれ100ピクセルのバッファをご用意ください。

## クリエイティブパックの 管理
[Acquire ダッシュボード](https://acquire.dashboard.unity3d.com/)の **Campaigns** ページから **Manage creative packs** をクリックして、キャンペーンのクリエイティブパックの作成・割り当て・割り当ての解除・削除を行います。

![クリエイティブパックのページ](https://github.com/Applifier/unity-ads/wiki/advertising/CreativePacksManagement.png)

**クリエイティブパック**ページは、クリエイティブの種類、審査ステータス、紐付いているキャンペーンに関する情報を表示されています。サーチバーでクリエイティブをフィルターすることができます。カラムのヘッダーをクリックして、分類することができます。展開アイコンでクリエイティブ詳細を確認できます。

### 新しいクリエイティブパックを追加する
**Creative packs** のページから:

1. **Create** ボタンをクリックします。
2. **creative pack name** を入力します。
3. **end card** と **video** アセットをアップロードします。
4. **Create** ボタンをクリックします。<br><br>![新しいクリエイティブパックを追加する](https://github.com/Applifier/unity-ads/wiki/advertising/CreativePacksNewCreative.png)
5. エンドカードと動画の言語を選択し、**Create** ボタンをクリックして保存します。<br><br>![エンドカードと言語を選択する](https://github.com/Applifier/unity-ads/wiki/advertising/CreativePacksLanguage.png)

新しいクリエイティブパックがキャンペーンのクリエイティブパックのリストに **Pending** の状態で現れます。

**注**: [campaign configuration](https://unityads.unity3d.com/help/advertising/configuring-campaigns#adding-a-new-creative-pack) ページからも新しいクリエイティブパックを追加できます。

### クリエイティブ審査
すべての新しいクリエイティブパックは、関連するキャンペーンがはじめて配信される際に、人の手による審査を受けます。モデレーターはクリエイティブがUnityの[広告コンテンツポリシー](https://unity3d.com/legal/advertising-content-policy)に準拠していることを確認します。また、年齢カテゴリに対応する恐ろしい、暴力的な、または不適切なコンテンツに基づいて、アプリストアのパブリッシャーのガイドラインに従ってクリエイティブを年齢評価します。パブリッシャーはこれらのレーティングに基づいて、アプリに表示する[広告を制限](https://unityads.unity3d.com/help/resources/dashboard-guide#ad-filters)できます。

#### リジェクト
Unityがクリエイティブパックをリジェクトした場合、**Moderation** のステータスは **Rejected** になります。

クリエイティブパックのリジェクト理由については、名前の上にカーソルを乗せると表示されます。いくつかの例は次のとおりです:

* クリエイティブの内容がUnityの広告コンテンツポリシーに反しています。（例: アダルトコンテンツや薬物使用の表現がある）
* 向きの変更により拡縮またはUI要素が壊れます。
* 縦向きと横向きを入れ替えることにより広告が機能しないまたは表示が崩れます。
* 広告はデバイスのロック行動を考慮しません。ユーザーがスクリーンをロックすると音は止まり、アンロックすると再開します。
* クリエイティブがiOSのミュートボタンに反応しません。このスイッチを切り替えると、サウンドがアクティブまたは非アクティブになります。

クリエイティブがリジェクトされた場合、問題を修正して再度送信をしてください。要件についての詳細は、次の[クリエイティブアセットの仕様](#クリエイティブアセットの仕様)を参照してください。

**重要**: 多くのパブリッシャーの間で、ギャンブル広告は慎重に扱われるものであるため、Unity ではギャンブルの広告主がマネージドアカウントであることが求められます。マネージドパートナー以外によるギャンブルのクリエイティブは、モデレーションの際に却下されます。マネージドパートナーになることを希望する場合や、Unity のギャンブル広告ポリシーの詳細を確認するにはお問い合わせください。

**注**: キャンペーンを稼働させるには、承認済みのクリエイティブパックが少なくとも 1 つ含まれている必要があります。稼働中のキャンペーンに承認済みと保留中のクリエイティブパックが混在している場合、保留中のものが承認され次第自動的に実行されます。

### クリエイティブパックの詳細
**Creative packs** のページから、クリエイティブパックの名前または展開アイコンをクリックして詳細を開きます。三点リーダーをクリックするとクリエイティブパックのリネーム・削除ができます。

**重要**: クリエイティブパックを削除する前に、次の[クリエイティブパックの削除](#クリエイティブパックの削除)をお読みください。

**Show QR code** をクリックして、モバイル端末でどのように広告が表示されるかを[テスト](https://apps.apple.com/app/ad-testing/id1463016906)することもできます。

### クリエイティブパックを割り当てる
**Creative packs** のページからクリエイティブパックをキャンペーンに割り当てるには、割り当てたいクリエイティブパックを選択して **Assign** ボタンをクリックします。

![クリエイティブパックをキャンペーンに割り当てる](https://github.com/Applifier/unity-ads/wiki/advertising/CreativePacksAssignCreatives.png)

使用可能なキャンペーンのリストが表示されます。1 つのキャンペーンに複数のクリエイティブパックを割り当てることができます。1 つのキャンペーンに複数のクリエイティブパックが含まれているときは、アルゴリズムによってユーザーごとにそれぞれ最適なパックが表示されるように判定されます。つまり、同じ広告キャンペーンのセットアップに対して追加でクリエイティブパックを実行するために、複数のキャンペーンを作成する必要はありません。アプリが共通してさえいれば、複数のキャンペーンで同じクリエイティブパックを共有できます。選択したクリエイティブで使用するキャンペーンのチェックボックスをオンにし、「**Assign**」をクリックします。

![クリエイティブパックとリンクするキャンペーンを選択する](https://github.com/Applifier/unity-ads/wiki/advertising/CreativePacksSelectCampaigns.png)

**Creative packs** ページの **Assigned to** カラムは、それぞれのクリエイティブパックに関連するキャンペーンの数が反映されます。このフィールドをクリックすると、関連するキャンペーンを見ることができます。

## クリエイティブパックの割り当てを解除する
クリエイティブパックの割り当てを解除するには、割り当てと同じ手順に従い、割り当てるときとは異なり「**Unassign**」ボタンをクリックします。

**重要**：キャンペーンに割り当てられている唯一のクリエイティブパックの割り当ての解除を試行すると、確認メッセージを受け取ります。そのクリエイティブパックを削除するとそのキャンペーンが停止されるためです。

### クリエイティブパックの削除
クリエイティブパックを削除するには、削除するパックを選択し、「**Delete**」ボタンをクリックします。

**注**：クリエイティブパックを削除してもそれを構成するアセットは削除されません。その同じアセットを共有するその他のクリエイティブパックは影響を受けません。

削除すると、選択されたクリエイティブパックは「**Creative packs**」ページに表示されなくなります。

**重要**：キャンペーンに割り当てられている唯一のクリエイティブパックの削除を試行すると、確認メッセージを受け取ります。そのクリエイティブパックを削除するとそのキャンペーンが停止されるためです。

![](/https://github.com/Applifier/unity-ads/wiki/advertising/CreativePacksDeleteWarning.png)
<img src="https://github.com/Applifier/unity-ads/wiki/advertising/CreativePacksDeleteWarning.png" width="400" height="400">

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

### その他の注意事項
* Unity Ads SDK は広告のスキップをコントロールします。
* すべての start/view/click アトリビューションはサーバーサイドで処理されます。
* Unity Ads のローディング画面のオーバーレイは広告の start 時に出現し、最低2秒間表示します。これは SDK の初期化とプレイアブル広告の player の準備のためのものです。

### MRAID メソッド
MRAID はモバイルアプリでモバイルリッチメディア広告を表示するための共通 API です。MRAID は Unity Ads のウェブビューに含まれるので、ガイドラインに記載されている MRAID のメソッドを使用できます。

* MRAID メソッドの詳細な情報は [MRAID 2.0 ガイドライン](https://www.iab.com/guidelines/mobile-rich-media-ad-interface-definitions-mraid/)を参照してください。
* [MRAID 推奨設定](https://www.iab.com/guidelines/mobile-rich-media-ad-interface-definitions-mraid/)

* 次のメソッドはプレイアブル広告を扱うにあたって特に役立ちます。

### アプリストアのページへリンクする
`mraid.open` メソッドは、ゲームのアプリストアのページへリンクします。

`case "Android":mraid.open("https://play.google.com/store/apps/details?id=yourgame"); break;`

`case "iOS":mraid.open("https://itunes.apple.com/us/yourgame?mt=8");`

### ブートストラップ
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