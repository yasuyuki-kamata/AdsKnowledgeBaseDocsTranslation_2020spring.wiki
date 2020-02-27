# 最適化機能

## 概要
ユニファイドオークションには、パートナーがエクスチェンジでの購入戦略を最適化するための追加機能があります。この記事では、以下の機能を取り上げます。

* [コンテキストデータの拡張](#contextual-data-extensions)
* [ビューアビリティ（MRC）データの拡張](#viewability-data-extensions)
* [失札通知](#loss-notifications)

## コンテキストデータの拡張
Unity はアプリやユーザーに配信されたインプレッションに関する追加の指標を提供しています。入札戦略の微調整にお役立てください。以下のデータセットを有効にするには、担当のアカウントマネージャーにお問い合わせください。

| **属性** | **データ型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```mediationOrdinal``` | int | ```"mediationOrdinal": 1``` | 開発者が Mediation Ordinal を実装します。Mediation Ordinal は、他の広告ネットワークも含めてゲームセッション内にいくつの広告があるのかを表示します。 |
| ```mute``` | bool | ```"mute": true``` | リクエストが作成された時点でのデバイスのミュート状態を示します。 |
| ```gameCategory``` | string | ```"gameCategory": "Games"``` | Google Play と Apple App Store におけるカテゴリ定義です。 |
| ```subGameCategory``` | string | ```"subGameCategory": "Simulation"``` | Google Play と Apple App Store におけるゲームのサブカテゴリ定義です。 |
| ```sessionDepth``` | int | ```"sessionDepth": 1``` | 現在のセッションで広告が配信された回数です。 |

**注**：リクエスト内に存在しない場合には、ここに挙げたデータ信号を Unity が渡すことはありません。

### コンテキストデータを含む入札リクエストの例
```
{ 
    "id": "ueBgFDxOdJ1Y9uairdIkVB", 
        "imp": [{ 
            "id": "1", 
                "banner": { 
                    "w": 320, 
                    "h": 480, 
                    "battr": [1, 3, 5, 6, 8, 9], 
                    "pos": 7 
                }, 
            "instl": 1, 
            "tagid": "com.unity.example-vast", 
            "secure": 1 
        }], 
        "app": { 
            "id": "123abc4d5e0aa0473a80e9e1f43528d8", 
            "name": "Example Game", 
            "bundle": "123456789", 
            "storeurl": "https://itunes.apple.com/us/app/ExampleGame/id123456789?mt=8" 
        }, 
        "device": { 
            "ua": "Mozilla/5.0 (iPhone; CPU iPhone OS 11_2_5 like Mac OS X) AppleWebKit/604.5.6 (KHTML, like Gecko) Mobile/15D60", 
            "geo": { 
                "lat": 50.0144, 
                "lon": -50.2772, 
                "type": 2, 
                "country": "USA", 
                "city": "San Francisco", 
                "utcoffset": -480 
            }, 
            "ip": "123.123.12.123", 
            "devicetype": 4, 
            "model": "iPhone7,2", 
            "os": "ios", 
            "osv": "11.2.5", 
            "hwv": "iPhone 6", 
            "h": 667, 
            "w": 375, 
            "language": "en", 
            "carrier": "ATT", 
            "connectiontype": 2, 
            "ifa": "12345AB-C6789-DEFG-0123" 
        }, 
    "at": 2, 
    "tmax": 200, 
    "regs": {}, 
    "ext": { 
        "mediationOrdinal": 1, 
        "mute": true, 
        "gameCategory": "Games", 
        "subGameCategory": "Simulation" 
        "sessionDepth": 1 
    } 
}
```

[トップに戻る](#overview)

##ビューアビリティデータの拡張
ユニファイドオークションでは、[入札リクエスト](https://unityads.unity3d.com/help/programmatic/bid-requests)に含まれる特定のビューアビリティ指標が提供されます。Unity は、厳選したビューアビリティパートナー（[MOAT Analytics](https://moat.com/analytics)）との提携を通じて、各入札リクエスト内の [MRC](http://mediaratingcouncil.org/)（Media Rating Council）と [GroupM](https://www.groupm.com/about-groupm) の定義に基づくビューアビリティの測定履歴を提供します。

### ビューアビリティの標準的な定義
[MRC のビューアビリティ要件](http://www.mediaratingcouncil.org/063014%20Viewable%20Ad%20Impression%20Guideline_Final.pdf)では、動画広告がビューアブルであると判定されるためには、動画の 50% 以上が画面に 2 秒以上表示される必要があります。

### metrics オブジェクト
[OpenRTB v2.5 の仕様](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)のセクション 3.2.5 に基づいて、Unity はビューアビリティデータを入札リクエストの ```metrics``` オブジェクトを通じて送信します。

| **属性** | **データ型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```type``` | string | ```valid_and_viewable_perc``` | ビューアビリティパートナーが測定する指標です（今回の場合は MOAT Valid and Viewable Rate で、これは MRC の基準でビューアブルだった有効インプレッション数と定義されます）。 |
| ```value``` | float | ```0.995``` | 数値で表された指標の値です（小数点以下 3 桁）。 |
| ```vendor``` | string | ```MOAT``` | ビューアビリティ測定パートナーです。 |

### 入札リクエストの例
```
{ 
    "id": "abCdEFgOdJ1Y9abcdeIkZB", 
    "imp": [{ 
        "id": "1", 
        "video": { 
            "mimes": [ 
                "video/mp4" 
            ], 
            "minduration": 15, 
            "maxduration": 30, 
            "protocols": [2, 3, 5, 6], 
            "w": 375, 
            "h": 667, 
            "linearity": 1, 
            "sequence": 1, 
            "battr": [1, 3, 5, 6, 8, 9, 13], 
            "pos": 7 
        }, 
        "instl": 1, 
        "tagid": "com.unity.example-vast", 
        "secure": 1, 
        "metrics": [{ 
            "type": "valid_and_viewable_perc", 
            "value": 0.994, 
            "vendor": "MOAT" 
        }], 
        "app": { 
            "id": "123abc4d5e6fg7890a80e9e1f43528d8", 
            "name": "Example Game", 
            "bundle": "123456789", 
            "storeurl": "https://itunes.apple.com/us/app/ExampleGame/id123456789?mt=8" 
        }, 
        "device": { 
            "ua": "Mozilla/5.0 (iPhone; CPU iPhone OS 11_2_5 like Mac OS X) AppleWebKit/604.5.6 (KHTML, like Gecko) Mobile/15D60", 
            "geo": { 
                "lat": 50.0144, 
                "lon": -50.2772, 
                "type": 2, 
                "country": "USA", 
                "city": "San Francisco", 
                "utcoffset": -480 
            }, 
            "ip": "123.123.12.123", 
            "devicetype": 4, 
            "model": "iPhone7,2", 
            "os": "ios", 
            "osv": "11.2.5", 
            "hwv": "iPhone 6", 
            "h": 667, 
            "w": 375, 
            "language": "en", 
            "carrier": "ATT", 
            "connectiontype": 2, 
            "ifa": "12345AB-C6789-DEFG-1234" 
        }, 
        "at": 2, 
        "tmax": 200, 
        "regs": { 
            "ext": {} 
        } 
    }] 
}
```

[トップに戻る](#overview)

## 失札通知
Unity はリアルタイムの失札通知を提供することで、パートナーの広告入札の成功を後押ししたいと考えています。失札通知では、落札できなかった要因もお伝えします。広告パートナーは、Unity のインベントリ全体を効率よくカバーする入札戦略に必要な情報をリアルタイムで入手することができます。

### 統合
失札通知を受信するには、オプションの ```lurl```（失札 URL）をレスポンスの [bid オブジェクト](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects)に含めます（入札レスポンスの生成に関する完全版ガイドについては Unity の OpenRTB の[入札レスポンス](https://unityads.unity3d.com/help/programmatic/bid-responses)に関する仕様を参照してください）。これにより、Unity が入札レスポンス内に[失札理由コード](#loss-reason-codes)を入力できるようになります。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```lurl``` | string | ```"lurl": "http://example.com/?bid=123456&loss=${AUCTION_LOSS}"``` | 失札通知 URL です。オークションで落札できなかったときにエクスチェンジから呼び出されます。  |

Unity は ```${AUCTION_LOSS}``` マクロ内に失札理由コードを返します。

#### 失札理由コード
以下は、Unity から返される可能性のある失札理由コードです。以下のコードのうち「```1001```」は、OpenRTB 2.5 仕様では定義されていない Unity 独自の失札理由です。

| **コード** | **理由** | **説明** |
|:---|:---|:---| 
| `1` | 内部エラー | Unity の内部エラーです。 |
| `2` | インプレッション獲得期限切れ | インプレッションの表示に時間がかかりすぎていて、インプレッショントラッカーが無効になっています。 |
| `3` | 無効な入札レスポンス | パートナーが入力のない状態のレスポンスを送信したり、そもそもレスポンスを送信しなかったり、レスポンスが Unity の [OpenRTB 検証ツール](https://unityads.unity3d.com/help/programmatic/endpoint-test-tool)で不合格になったりした場合です。 |
| `4` | 無効な取引 ID | 入札レスポンスの [取引 ID](https://unityads.unity3d.com/help/programmatic/bid-requests#deal-objects) が入札リクエストの取引と一致していません。 |
| `5` | 無効なオークション ID | 入札リクエストの [ID](https://unityads.unity3d.com/help/programmatic/bid-requests#request-objects) が入札レスポンスの ID と一致していません。 |
| `6` | 無効な（不正な）広告主のドメイン | 入札レスポンスの ```adomain```（広告ドメイン）[属性フィールド](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects)のフォーマットが無効です。 |
| `7` | 広告マークアップの欠落 | ```adm```（広告マークアップ）[属性フィールド](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects)が空欄になっています。 |
| `8` | クリエイティブ ID の欠落 | ```crid```（クリエイティブ ID）[属性フィールド](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects)が空欄になっています。 |
| `9` | 入札価格の欠落 | ```price```（入札価格）[属性フィールド](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects)が空欄になっています。 |
| `101` | 最低取引価格を下回る入札 | 入札価格がリクエストに設定されている[最低入札価格](https://unityads.unity3d.com/help/programmatic/bid-requests#deal-objects)を下回っています。  |
| `102` | 高額入札者の存在 | より高い入札価格の入札者がいて落札できませんでした。 |
| `104` | 購入者シートのブロック | パブリッシャーが購入者またはパートナーをブロックしています。 |
| `200` | フィルタリングされたクリエイティブ（不明な理由） | クリエイティブがフィルタリングされたものの、その原因が不明の場合に使用する汎用コードです。 |
| `201` | フィルタリングされたクリエイティブ（承認待ち） | クリエイティブのステータスが承認待ちの場合です。 |
| `202` | フィルタリングされたクリエイティブ（承認却下） | クリエイティブが Unity のレビューで承認されなかった場合です。 |
| `203` | フィルタリングされたクリエイティブ（無効なサイズ） | クリエイティブの[幅と高さ](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects)がリクエストで定義されているサイズに合っていません。 |
| `205` | フィルタリングされたクリエイティブ（除外広告主） | パブリッシャーが広告主を除外しています。 |
| `206` | フィルタリングされたクリエイティブ（除外アプリバンドル） | パブリッシャーがアプリバンドルをブロックしています。 |
| `209` | フィルタリングされたクリエイティブ（除外カテゴリ） | パブリッシャーが広告コンテンツのカテゴリをブロックしています。 |
| `212` | フィルタリングされたクリエイティブ（動画の長さ） | [動画の長さ](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-ext-objects)が 30 秒を超えています。 |
| `1000` | Unity 検証ツール不合格 | 入札がリクエスト - レスポンス統合ガイドで指定されている Unity の OpenRTB 基準に従っていないため、検証の結果不合格になりました。 |
| `1001` | 無効な JSON 形式 | 入札レスポンスの JSON 形式が不正です。 |
| `1002` | 市場ルールによるブロック全般 | Unity オークションで何らかの市場ルールによるブロックが発生した場合の汎用エラーコードです。 |
| `1003` | 対象年齢上限の超過 | 宣伝対象のアプリの対象年齢が原因でパブリッシャーが入札をブロックしました。 |

[トップに戻る](#overview)