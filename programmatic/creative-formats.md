# サポートされるクリエイティブフォーマット

ユニファイドオークションでは、モバイル静的[ディスプレイ広告](#static-display-ads)（HTML）と[動画広告](#video-ads)（VAST）のフォーマットをサポートしています。この記事は、デマンドサイドプラットフォーム（DSP）パートナー向けの仕様とベストプラクティスを概説します。

## 静的ディスプレイ広告
静的ディスプレイ広告、ディスプレイインタースティシャル広告、ディスプレイ広告は、Unity では同じ広告フォーマットとして扱われます。いずれも、動きのないグラフィックアセットを表示するインタースティシャル[プレースメント](https://unityads.unity3d.com/help/monetization/placements)に使用されるという点では共通しているためです。このフォーマットでは一般的に、広告主が指定した URL を遷移先とするハイパーリンクやクリックイベントを含む画像が使用されます。例を次に示します。

```<a href="https://click-destination.com"><img src="https://ad-image.jpg"></a>``` 

### 仕様
ディスプレイ広告フォーマットの要件は、以下のとおりです。

* コンテンツは、HTML ドキュメント全体や Web ページ全体としてではなく、HTML（または JS）コードのスニペットとしてフォーマットされている必要があります。
* If the content was created with JavaScript only, it must be wrapped with ```<script>``` tags. 
* Unity SDK は、広告マークアップをモバイルデバイスのウェブビュー内で全画面表示にしてレンダリングします。ただし、コンテンツのサイズ調整と中央配置については、広告パートナーが責任を負うこととします。Unity は、デフォルトでコンテンツを左上隅にロードします。これを避けるには、CSS を使用してさまざまなサイズのモバイル画面の中央にコンテンツを配置します。

デバイス、プラットフォーム、ネットワーク接続に合わせて送信するアセットを最適化できるように、ユニファイドオークションの[入札リクエスト](https://unityads.unity3d.com/help/programmatic/bid-requests)から入手できる情報を活用することを強くお勧めします。

#### ディスプレイ広告の例
ハイパーリンクを含む HTML の例：
```
<style>html, body { margin: 0; padding: 0; width: 100%; height: 100%; vertical-align: middle; } html { display: table; } body { display: table-cell; vertical-align: middle; text-align: center; -webkit-text-size-adjust: none; } </style><a href="https://click-link-with-tracking.com/click?with-click-information"><img src="https://host-url.com/display/ad_image.fig" width="320" height="480"></a><img height="1" width="1" src="https://impression-tracking.com/pixel?id=1234">
```

JS スクリプトを含む HTML の例：
```
<script src="https://display-ad.com/ad-location-js-file"><script><style>some css style</style><img src="https://impression-pixel-url">
```

## 動画広告
[VAST](https://www.iab.com/guidelines/digital-video-ad-serving-template-vast-3-0/)（Video Ad Serving Template）は、広告をデジタル動画プレイヤーに配信するためのユニバーサル XML スキーマです。Unity は VAST 3.0（[IAB](https://www.iab.com/)（Internet Advertising Bureau）が開発と管理を行う規格）をサポートしているほか、一部の機能を除いて 2.0 との下位互換性もあります。

### Unity における VAST のしくみ
一般的な VAST XML テンプレートには、以下のものが含まれます。

* 各イベントを追跡するためのインプレッションとエラー URL
* 動画の長さに関する情報と、ホストされるアセットの URL
* 動画の開始、動画の 25% 再生、中間、動画の 75% 再生、視聴完了の各イベントを示す動画トラッキング URL
* クリックトラッキング URL と動画クリックイベント用の遷移先 URL
* 動画アセットのコンパニオン広告情報、トラッキング URL、クリックスルー URL（オプション）

**重要**：Unity SDK は VAST XML を解析して動画のメディアファイルを取得し、関連するトラッキング URL を起動します。正しいメディアアセットで XML を適切にフォーマットすることが重要です。さもないと、VAST 入札レスポンスを受信したにもかかわらず、SDK がレンダリングに失敗することになります。

### 仕様
動画広告フォーマットの要件は、以下のとおりです。

* Unity は、オプションのコンパニオン広告とともに、リニア動画広告で VAST 2.0 と 3.0 をサポートしています。
* VAST InLine は、動画広告のレンダリングに必要な要素をすべて備えています。
* VAST ラッパーは、ラッパー 5 つ分の深度までの他の VAST XML にリダイレクトできます。
* サポートされる動画メディアファイルは、以下のとおりです。
    * MIME タイプは iOS と Android のどちらについても ```'video/mp4'``` のみ
    * 動画の長さは 40 秒未満。動画の長さタグが必須。フォーマットは ```HH:MM:SS```
    * 動画ファイルのサイズは 20MB 未満
* Unity は、最初の動画広告の終了後に表示されるコンパニオン広告をサポートしています。
    * ```<StaticResource>``` as an image/jpeg, image/jpg, image/gif, or image/png. 
* クリックイベントについては、クリックスルー URL は単一アイテムでなければなりませんが、クリックトラッキング URL は複数アイテムでも問題ありません。
    * ```<CompanionClickTracking>``` is not currently supported, but may be in the future.
    * 横長サイズは 480 × 320 ピクセル
    * 縦長サイズは 320 × 480 ピクセル
*  For error reporting, Unity fires an ```<Error>``` tracking URL with an associated error code: 
    * ```100```：XML 解析エラー
    * ```20x```：サポートされていない再生時間またはサイズ
    * ```30x```：ラッパー関連のエラー
    * ```40x```：メディアファイル関連のエラー
    * ```60x```：コンパニオン広告関連のエラー
    * ```90x```：その他の未定義エラー
* Unity は 3.0 から広告ポッド、ノンリニア広告、インダストリーアイコンをサポート**していません**。

### ベストプラクティス
* VAST XML スキーマの例については、後述の「[XML フォーマットの例](#example-xml-formats)」を参照してください。
* VAST ラッパーのリダイレクト件数は 2 から 3 にとどめましょう。適切な VAST XML ファイルになるよう、最終的なリダイレクト先の URL を確認するようにしましょう。
* タグ属性として、```'bitrate'```、```'delivery'```、```'type'```、```'width'```、```'height'``` を含めるようにしましょう。
* 動画ファイルの推奨サイズは、WiFi 環境のユーザーを想定している場合は 5MB、モバイルデータ通信やビットレート 512kbps 以下の環境のユーザーを想定している場合は 2MB です。Unity SDK は、ビットレートと再生時間からファイルサイズを算出します。

### よくある問題
入札レスポンスで落札したものの、クリエイティブがインプレッションを獲得しない場合や、トラッキングイベントを送信しない場合は、いくつかの原因が考えられます。

* 空の XML：ラッパー ```VASTTagURI``` から返された XML が空または不正である
* XML parsing error: Missing required tag elements like ```<VAST>```, ```<Duration>```, or ```<MediaFile>```. 
* Video file size too large: The available ```<MediaFile>``` in video/mp4 is over 20 MB. 
* 動画の長さの超過：再生時間が 40 秒を超えている

### XML フォーマットの例
Example VAST Linear ad with Companion in ```<InLine>```: 
```
<VAST version="3.0">
    <Error id="to-track-error"><![CDATA[http://error-tracking-url]]></Error>
    <Ad id="ad_id">
        <InLine>
            <AdSystem>2.0</AdSystem>
            <AdTitle>ad title</AdTitle>
            <Impression id="to-track-impression"><![CDATA[http://impression-url]]></Impression>
            <Error id="to-track-error"><![CDATA[http://error-tracking-url]]></Error>
            <Creatives>
                <Creative>
                    <Linear>
                        <Duration>00:00:15</Duration>
                        <TrackingEvents>    
                        // start, firstQuartile, midepoint, thirdQuartile, complete, mute, unmute
                            <Tracking event='start'><![CDATA[http://tracking-url]]></Tracking>
                            ....
                        </TrackingEvents>
                        <VideoClicks>
                            <ClickThrough><![CDATA[https://video_click.com]]></ClickThrough>
                            <ClickTracking><![CDATA[https://video_click_tracking.com]]></ClickTracking>
                        </VideoClicks>
                        <MediaFiles>
                            <MediaFile delivery='progressive' width='16' height='9' type='video/mp4' bitrate='600' apiFramework='NONE'><![CDATA[https://media_file_site.your_file.mp4]]>
                            </MediaFile>
                            //  ... multiple media files per quality
                        </MediaFiles>
                    </Linear>
                </Creative>
            <Creative>
                <CompanionAds>  // For end card
                    <Companion>   // Static resource asset only usually image file
                        <StaticResource creativeType="image/jpeg">
                            <![CDATA[end card url]]>
                        </StaticResource>
                        <TrackingEvents>
                            <Tracking event='creativeView'><![CDATA[https://endcard_tracking]]></Tracking>
                        </TrackingEvents>
                        <CompanionClickThrough><![CDATA[[https://click_url](https://click_url)]]></CompanionClickThrough>
                        <CompanionClickTracking><![CDATA[https://tracking_url]]></CompanionClickTracking>
                    </Companion>
                </CompanionAds>
            </Creatives>
        </InLine>
    </Ad>
</VAST>
```
Example VAST in ```<Wrapper>```: 
```
<VAST version="2.0">
    <Ad id="1234">
        <Wrapper>
            <Error><![CDATA[https://vast_wrapper_error.tracking.com]]></Error>
            <Impression>...</Impression>
            <VASTAdTagURI><![CDATA[http://vast-ad--url]]></VASTAdTagURI>  // point to inline xml
        </Wrapper>
    </Ad>
</VAST>
```