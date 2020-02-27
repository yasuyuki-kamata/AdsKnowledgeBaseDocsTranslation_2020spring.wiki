# 入札リクエスト

## 概要
Unity が広告リクエストを受信すると、ユニファイドオークションからすべての入札候補者に入札リクエストが送信されます。入札リクエストには、ユーザーが使用を制限していない場合にパーソナライズ広告で使用されるデータも含まれます（[データプライバシー](https://unityads.unity3d.com/help/programmatic/data-privacy)に関するドキュメントを参照してください）。

**注**：入札リクエストを受信するためには、```HTTPS``` プロトコルをサポートするエンドポイントを使用する必要があります。

Unity は、JSON（JavaScript Object Notation）形式の入札リクエストデータをサポートしています。標準的な JSON 表現の MIME タイプは ```application/json``` で、HTTP ヘッダーフィールドで以下のように指定します。

```contentType: application/json```
 
Unity は Accept-Encoding を gzip 圧縮に設定してリクエストを送信します。レスポンスも圧縮することを強くお勧めします。詳細については、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**2.4 データエンコーディング**」セクションを参照してください。

**注**：Unity は利用可能な場合、以下の入札レスポンス属性を渡します。ただし、「説明」欄で別途指定されている場合を除きます。

## request オブジェクト
入札リクエストを表すオブジェクトクラスです。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---|
| ```id``` | string | ```"id": "bcaIDT1Nbv0zU8mn9tXQ6j"``` | Unity が生成する ID です。この ID は[入札レスポンスオブジェクト](#bid-responses)に含めるかたちで戻す必要があります。 |
| ```pmp``` | オブジェクト | 詳細については「[```pmp``` オブジェクト](#pmp-objects)」セクションを参照してください。 | 買い手と売り手の直接取引のうち、インプレッションに関連する可能性があるものを格納するためのプライベートマーケットプレイスコンテナーです。実際の取引は [```deal``` オブジェクト](#deal-objects) のコレクションとして表わされます。 |
| ```imp``` | オブジェクト | 詳細については「[```impression``` オブジェクト](#impression-objects)」セクションを参照してください。 | Unity は入札リクエスト 1 件あたり 1 つの ```impression``` オブジェクトをサポートしています。 |
| ```at``` | int | ```"at": 2``` | 使用されたオークションの種類です。ユニファイドオークションはすべてセカンドプライスオークションなので、値は常に ```2``` になります。 |
| ```app``` | オブジェクト | 詳細については「[```app``` オブジェクト](#app-objects)」セクションを参照してください。 | ゲームの情報を示す ```app``` オブジェクトです。 |
| ```device``` | オブジェクト | 詳細については「[```device``` オブジェクト](#device-objects)」セクションを参照してください。 | ユーザーのデバイスの情報を示す ```device``` オブジェクトです。 |
| ```tmax``` | int | ```"tmax": 200``` | Timeout value in milliseconds.<br><br>**Note**: We suggest partners respond within 200 ms to avoid the network connection dropping. |
| ```bcat``` | string array | ```"bcat": ["IAB9-9", "IAB8"]``` | Blocked advertiser categories, using [IAB taxonomy IDs](#appendix--iab-category-mapping).<br><br>**Note**: This attribute is supported but optional. |
| ```badv``` | string array | ```"badv": ["blockedAdvertiser.com"]``` | Blocked list of advertisers, using their domains.<br><br>**Note**: This attribute is supported but optional. |
| ```regs``` | オブジェクト | 詳細については「[ユーザーの同意](#user-consent-classes)」セクションを参照してください。 | このリクエストに適用される業界、法令、または政府の規制を指定する ```regs``` オブジェクトです。 |

## pmp オブジェクト
買い手と売り手の直接取引のうち、インプレッションに関連する可能性があるものに関するプライベートマーケットプレイス属性の情報を示すオブジェクトクラスです。詳細については、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**3.2.11 オブジェクト：pmp**」セクションをご覧ください。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```private_auction``` | int | ```"private_auction": 0``` | Indicator of auction eligibility to seats named in the [```deal``` objects](#deal-objects):<br><br><ul><li>```0``` (default; all bids are accepted)</li><li>```1``` (bids are restricted to the deals specified and the terms therein)</li></ul> |
| ```deals``` | オブジェクト配列 | 詳細については「[```deal``` オブジェクト](#deal-objects)」セクションを参照してください。 | このインプレッションに適用可能な特定の取引の情報を示す ```deal``` オブジェクトの配列です。 |

## deal オブジェクト
売り手と買い手の間で無条件に成立した特定の取引を示すオブジェクトクラスです。これが存在するということは、当該取引の条件の下でインプレッションが利用可能であることを意味します。詳細については、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**3.2.12 オブジェクト：deal**」セクションをご覧ください。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```id``` | string | ```"id": "abcdef12345"``` | 直接取引の一意識別子です。 |
| ```at``` | int | ```"at": 3``` | Optional override of the auction type of the bid request:<br><br><ul><li>```1``` (first price)</li><li>```2``` (second price plus)</li><li>```3``` (the value passed in ```bidfloor``` is the agreed upon deal price).</li></ul> |
| ```wadomain``` | string array | ```"wadomain": ["advertiser1.com", "advertiser2.com"]``` | この取引への入札が認められている広告主のドメインの配列です。これがないということは、広告主に関する制限がないことを意味します。 |

## impression オブジェクト
アドインプレッションを示すオブジェクトクラスです。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```id``` | string | ```"id": "1"``` | Unity は入札リクエスト 1 件あたり 1 つの ```impression``` オブジェクトをサポートしています。そのため、```id``` の値は常に ```1``` になります。 |
| ```video``` | オブジェクト | 詳細については「[```video``` オブジェクト](#video-objects)」セクションを参照してください。 | The ```video``` object describes a video impression.<br><br>**Note**: This attribute is always passed for video ads only. |
| ```banner``` | オブジェクト | 詳細については「[```banner``` オブジェクト](#banner-objects)」セクションを参照してください。 | The ```banner``` object describes a banner display impression.<br><br>**Note**: This attribute is only passed for banner and display ads. |
| ```instl``` | int | ```"instl": 1``` | バナー広告リクエストの値は ```0``` です。その他のプレースメントはすべてインタースティシャルで、値は ```1``` になります。詳細については、「[プレースメント](https://unityads.unity3d.com/help/monetization/placements)」のドキュメントを参照してください。 |
| ```secure``` | int | ```"secure": 1``` | Unity ではインプレッションにセキュアな ```HTTPS URL``` クリエイティブアセットとマークアップが必要です。値は常に ```1``` です。 |
| ```tagid``` | string | ```"tagid": "15939-video"``` | Unity passes ```<appID>-<adType>``` as the identifier. |

### video オブジェクト
動画広告のインプレッションを示す ```impression``` オブジェクトクラスのサブセットです。詳細については、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**3.2.7 オブジェクト：video**」セクションを参照してください。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```mimes``` | string array | ```"Mimes": ["video/mp4"]``` | コンテンツの MIME タイプです。現時点でサポートされているのは ```["video/mp4"]``` のみです。 |
| ```minduration``` | int | ```"minduration": 15``` | 動画広告の最短継続時間（秒単位）です。値は常に ```15``` になります。 |
| ```maxduration``` | int | ```"maxduration": 30``` | 動画広告の最長継続時間（秒単位）です。値は常に ```30``` になります。 |
| ```w``` | int | ```"w": 1024``` | 動画プレイヤーの幅です。デバイス非依存ピクセル（[DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)）単位で示されます。 |
| ```h``` | int | ```"h": 600``` | 動画プレイヤーの高さです。デバイス非依存ピクセル（[DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)）単位で示されます。 |
| ```pos``` | int | ```"pos": 7``` | 動画の位置です。Unity Ads のインベントリでは常に全画面（```7```）に設定されます。サポートされている値の完全なリストについては、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の **5.4 にある動画の位置に関する表**を参照してください。 |
| ```protocols``` | int 型の配列 | ```"protocols": [2, 3, 5, 6]``` | Array of supported video protocols. For a complete list of supported values, see table **5.8 Protocols** in the [OpenRTB API guide](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>**Note**: Unity fully supports VAST 2.0 (```2```) and VAST 2.0 Wrapper (```5```), and may support some features of VAST 3.0 (```3```) and VAST 3.0 Wrapper (```6```). Please check with your account manager for details. |
| ```battr``` | int 型の配列 | ```"battr": [ 1, 3, 5, 6, 8, 9, 13]``` | Blocked creative attributes. For a complete list of supported values, see table **5.3 Creative Attributes** in the [OpenRTB API guide](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>**Note**: Unity’s policy is to block the following by default:<br><br><ul><li>```[1]``` Audio Ad (auto-play)</li><li>```[3]``` Expandable (automatic)</li><li>```[5]``` Expandable (user initiated - rollover)</li><li>```[6]``` In-Banner video ad (auto-play)</li><li>```[8]``` Pop (e.g., Over, Under, or Upon Exit)</li><li>```[9]``` Provocative or Suggestive Imagery</li><li>```[13]``` User Interactive (e.g. embedded games)</li></ul> |

### banner オブジェクト
バナー広告のインプレッションを示す ```impression``` オブジェクトクラスのサブセットです。詳細については、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**3.2.6 オブジェクト：banner**」セクションを参照してください。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```w``` | int | ```"w": 480``` | バナー表示の幅です。デバイス非依存ピクセル（[DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)）単位で示されます。 |
| ```h``` | int | ```"h": 320```  | バナー表示の高さです。デバイス非依存ピクセル（[DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)）単位で示されます。 |
| ```format``` | オブジェクト配列 | ```"format": [{"w": 768, "h": 1024}]``` | Array of ```format``` objects representing the banner display sizes permitted. Supported sizes:<br><br><ul><li>250x300</li><li>300x250</li><li>320x480</li><li>480x320</li><li>768x1024</li><li>1024x768</li></ul>**Note**: If no banner format is specified, the dimensions default to the ```h``` and ```w``` values. If you have questions about supporting different dimensions, please contact Unity. |
| ```pos``` | int | ```"pos": 7``` | 広告の位置です。サポートされている値の完全なリストについては、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**5.4 広告の位置**」にある表を参照してください。 |
| ```api``` | int 型の配列 | ```"api": [5]``` | パブリッシャーがサポートしている API フレームワークです。Unity は MRAID 2.0（```5```）をサポートしています。サポートされている値の完全なリストについては、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**5.6 API フレームワーク**」にある表を参照してください。 |
| ```battr``` | int 型の配列 | ```"battr": [ 1, 3, 5, 6, 8, 9]``` | Blocked creative attributes. For a complete list of supported values, see table **5.3 Creative Attributes** in the [OpenRTB API guide](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>**Note**: Unity’s policy is to block the following by default:<br><br><ul><li>```[1]``` Audio Ad (auto-play)</li><li>```[3]``` Expandable (automatic)</li><li>```[5]``` Expandable (user initiated - rollover)</li><li>```[6]``` In-Banner video ad (auto-play)</li><li>```[8]``` Pop (e.g., Over, Under, or Upon Exit)</li><li>```[9]``` Provocative or Suggestive Imagery</li></ul> |

## app オブジェクト
広告リクエストを発信するアプリを示すオブジェクトクラスです。詳細については、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**3.2.14 オブジェクト：app**」セクションを参照してください。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```id``` | string | ```"id": "a1b2c3d4e5f6g7h8i9j0123456789abc"``` | エクスチェンジ専用のアプリケーション ID です。 |
| ```bundle``` | string | Google example:<br><br>```"bundle": "com.unityexample.game"```<br><br>Apple example:<br><br>```"1198634425"``` | Application bundle or package name, intended to be unique across exchanges.<br><br><ul><li>**Android** apps pass the Bundle ID.</li><li>**iOS** apps pass the Bundle ID or Store ID.</li></ul>**Note**: This attribute may not be passed in circumstances where contractual agreements with the publisher prohibit it. |
| ```name``` | string | ```"name": "Trash Dash"``` | App name.<br><br>**Note**: This attribute may not be passed in circumstances where contractual agreements with the publisher prohibit it. |
| ```storeurl``` | string | ```"storeurl": "https://itunes.apple.com/us/app/trash-dash/id1198634425?mt=8"``` | App store URL for an installed app (for [QAG](https://archive.iab.com/iab.atlasworks.com/QAGInitiative/overview.html) 1.5 compliance).<br><br>**Note**: This attribute is supported but optional. |

## device オブジェクト
エンドユーザーのデバイスを示すオブジェクトクラスです。詳細については、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**3.2.18 オブジェクト：device**」セクションを参照してください。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```ifa``` | string | ```"ifa": "ab12c456-78de-90f1-ghi2-j3kl4567890m"``` | The Android Advertising ID (AID) or iOS Identifier for Advertisers (IFA/IDFA) sanctioned for advertiser use in the clear (not hashed).<br><br>**Note**: This field is cleared where required by [COPPA or GDPR compliance](https://unityads.unity3d.com/help/programmatic/data-privacy). |
| ```make``` | string | ```"make": "Apple"``` | デバイスのメーカーです。 |
| ```model``` | string | ```"model": "iPhone7,2"``` | デバイスのモデルです。 |
| ```ua``` | string | ```"ua": "Mozilla/5.0 (iPhone; CPU iPhone OS 10_0 like Mac OS X) AppleWebKit/602.1.50 (KHTML, like Gecko) Mobile/14A345"``` | ウェブブラウザーのユーザーエージェント文字列です。 |
| ```lmt``` | int | ```"lmt": 0``` | "Limit Ad Tracking" signal commercially endorsed (e.g., iOS or Android).<br><br><ul><li>```0``` indicates tracking is unrestricted.</li><li>```1``` indicates tracking must be limited per commercial guidelines. This attribute is always passed when set to ```1```. |
| ```ip``` | string | ```"ip": "12.34.5.6"``` | Device IP address.<br><br>**Note**: This field is masked where required by [COPPA or GDPR compliance](https://unityads.unity3d.com/help/programmatic/data-privacy). |
| ```language``` | string | ```"language": "en"``` | ブラウザーの言語です。[ISO-639-1-alpha-2](https://en.wikipedia.org/wiki/ISO_639-1) コードで表示されます。 |
| ```connectiontype``` | int | ```"connectiontype": 1``` | Network connection type. For a complete list of supported values, see table **5.22 Connection Type** in the [OpenRTB API guide](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>**Note**: This attribute is supported but optional. |
| ```geo``` | オブジェクト | 詳細については「[```geo``` オブジェクト](#geo-objects)」セクションを参照してください。 | デバイスの位置情報です（ユーザーの現在の位置と見なされます）。 |
| ```devicetype``` | int | ```"devicetype": 4``` | The general type of device. For a complete list of supported values, see table **5.21 Device Type** in the [OpenRTB API guide](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>Please note that separation between phone and tablet was introduced in in OpenRTB version 2.2:<br><br><ul><li>```1``` indicates a Mobile or Tablet device.</li><li>```4``` specifies a phone.</li><li>```5``` specifies a tablet.</li></ul>To enforce precision, Unity uses ```4``` and ```5``` whenever possible. When mixed device types do occur, please choose one or the other. |
| ```os``` | string | ```"os": "ios"``` | デバイスのオペレーティングシステムです。 |
| ```osv``` | string | ```"osv": "3.1.2"``` | デバイスのオペレーティングシステムのバージョンです。 |
| ```hwv``` | string | ```"hwv": "samsung SM-J200H"``` | デバイスのハードウェアのバージョンです。 |

## geo オブジェクト
デバイスの地理的位置を示すオブジェクトクラスです。詳細については、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**3.2.19 オブジェクト：geo**」セクションを参照してください。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```lat``` | float | ```"lat": 50.2981``` | Latitude from ```-90.0``` (south) to ```90.0``` (north).<br><br>**Note**: This field is cleared where required by [COPPA or GDPR compliance](https://unityads.unity3d.com/help/programmatic/data-privacy). |
| ```lon``` | float | ```"lon": 57.1814``` | Longitude from ```-90.0``` (west) to ```90.0``` (east).<br><br>**Note**: This field is cleared where required by [COPPA or GDPR compliance](https://unityads.unity3d.com/help/programmatic/data-privacy). |
| ```type``` | int | ```"type": 2``` | Source of location data. Unity derives location information from the device’s IP Address (```2```).<br><br>**Note**: This field is cleared where required by [COPPA or GDPR compliance](https://unityads.unity3d.com/help/programmatic/data-privacy). |
| ```country``` | string | ```"country": "USA"``` | 国や地域です。[ISO-3166-1-alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) コードで表記されます。 |
| ```city``` | string | ```"city": "San Francisco"``` | City, using United Nations Code for Trade & Transport Locations. See **Appendix A** in the [OpenRTB API guide](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf) for a link to the codes.<br><br>**Note**: This field is cleared where required by [COPPA or GDPR compliance](https://unityads.unity3d.com/help/programmatic/data-privacy).|
| ```utcoffset``` | int | ```"utcoffset": -480``` | Local time, expressed as the number of +/- minutes from UTC.<br><br>**Note**: This field is cleared where required by [COPPA or GDPR compliance](https://unityads.unity3d.com/help/programmatic/data-privacy).|

## 入札リクエストの例
### VAST の入札リクエスト
```
{ 
    "id": "bcaIDT1Nbv0zU8mn9tXQ6j", 
    "at": 2, 
    "tmax": 200, 
    "imp": [{ 
        "id": "1", 
        "secure": 1, 
        "instl": 1, 
        "tagid": "15939-video", 
        "video": { 
            "mimes": [
                "video/mp4" 
            ], 
            "minduration": 15, 
            "maxduration": 30, 
            "protocols": [2, 3, 5, 6], 
            "pos": 7, 
            "battr": [1, 3, 5, 6, 8, 9, 13], 
            "w": 1024, 
            "h": 600 
        } 
    }], 
    "app": { 
        "id": "1", 
        "bundle": "com.unity3d.ads.example", 
        "name": "Unity Mobile Game", 
        "storeurl": "https://itunes.apple.com/us/app/unitygame/id12345678?mt=8" 
    }, 
    "device": { 
        "ifa": "ab12c456-78de-90f1-ghi2-j3kl4567890m", 
        "make": "Apple", 
        "model": "iPhone", 
        "lmt": 0, 
        "ua": "Mozilla/5.0 (iPhone; CPU iPhone OS 10_0 like Mac OS X) AppleWebKit/602.1.50 (KHTML, like Gecko) Mobile/14A345", 
        "os": "ios", 
        "ip": "12.34.5.6", 
        "devicetype": 4, 
        "carrier": "Apple", 
        "osv": "10.1", 
        "hwv": "iphone6", 
        "geo": { 
            "lat": 55.5492, 
            "lon": 59.0456, 
            "country": "USA", 
            "city": "San Francisco", 
            "type": 2, 
            "utcoffset": 180 
        }, 
        "connectiontype": 3, 
        "language": "en", 
        "h": 1184, 
        "w": 768 
    }, 
    "regs": { 
        "coppa": 0 
    }, 
    "ext": {} 
}
``` 

### MRAID（プレイアブル）の入札リクエスト
```
{ 
    "id": "bcaIDT1Nbv0zU8mn9tXQ6j", 
    "imp": [{ 
        "id": "1", 
     	"banner": { 
    	    "w": 1024, 
       	    "h": 768, 
       	    "battr": [1, 3, 5, 6, 8, 9], 
       	    "pos": 7, 
       	    "api": [5] 
    	}, 
	"instl": 1, 
	"tagid": "com.unity-game.trashdash-m3-ios-display", 
	"secure": 1 
   }], 
    "app": { 
        "id": "a1b2c3d4e5f6g7h8i9j0123456789abc", 
        "name": "Example Game", 
        "bundle": "com.unity.examplegame", 
        "storeurl": "https://itunes.apple.com/us/app/unitygame/id12345678?mt=8" 
    }, 
    "device": { 
        "ifa": "ab12c456-78de-90f1-ghi2-j3kl4567890m", 
   	"ua": "Mozilla/5.0 (iPad; CPU OS 11_2_2 like Mac OS X) AppleWebKit/604.4.7 (KHTML, like Gecko) Mobile/15C202", 
   	"geo": { 
     	    "lat": 55.5492, 
     	    "lon": 59.0456, 
     	    "country": "USA", 
     	    "city": "San Francisco", 
     	    "type": 2, 
     	    "utcoffset": 180 
        }, 
	"lmt": 1, 
	"ip": "12.34.5.6", 
	"devicetype": 5, 
	"model": "iPad5,3", 
	"os": "ios", 
	"osv": "11.2.2", 
	"hwv": "iPad Air 2 (Wi-Fi)", 
	"h": 768, 
	"w": 1024, 
	"language": "en", 
	"connectiontype": 2 
    }, 
    "at": 2, 
    "tmax": 200, 
    "regs": {}, 
    "ext": {} 
}
```
 
### MRAID（ノンプレイアブル）の入札リクエスト
```
{ 
    "id": "ApJv9QAmN3FJjEcTtFDtW3", 
    "imp": [{ 
	"id": "1", 
    	"banner": { 
       	    "w": 480, 
       	    "h": 320, 
       	    "battr": [1, 3, 5, 6, 8, 9, 13], 
       	    "pos": 7 
     	}, 
	"instl": 1, 
	"tagid": "com.pixel.gun3d-display", 
	"secure": 1 
    }], 
    "app": { 
	"id": "1", 
	"bundle": "com.unity3d.ads.example", 
	"name": "Unity Mobile Game", 
	"storeurl": "https://itunes.apple.com/us/app/unitygame/id12345678?mt=8" 
    }, 
    "device": { 
        "ua": "Mozilla/5.0 (Linux; Android 5.1.1; SM-J200H Build/LMY48B; wv) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/64.0.3282.137 Mobile Safari/537.36", 
   	"geo": { 
     	    "lat": 55.5492, 
     	    "lon": 59.0456, 
     	    "country": "USA", 
     	    "city": "San Francisco", 
     	    "type": 2, 
     	    "utcoffset": 180 
   	}, 
	"ip": "12.34.5.6", 
	"devicetype": 4, 
	"make": "samsung", 
	"model": "SM-J200H", 
	"os": "android", 
	"osv": "5.1", 
	"hwv": "samsung SM-J200H", 
	"h": 540, 
	"w": 960, 
	"language": "ru", 
	"carrier": "Tele2", 
	"connectiontype": 2, 
	"ifa": "dd92e219-68ae-43b9-bcb7-e6fb7557806e" 
    }, 
    "at": 2, 
    "tmax": 200, 
    "regs": {}, 
    "ext": {} 
}
```

[トップに戻る](#overview)

### 付録：IAB カテゴリの対応表
この表は、公式の IAB コンテンツカテゴリと、それぞれの RTB ID（リクエスト内でブロックされているカテゴリを表す ```request.bcat``` フィールドを使って渡されるもの）をまとめたものです。また、それぞれの IAB カテゴリと、パブリッシャーが Unity の [Developer Dashboard](https://operate.dashboard.unity3d.com/) で絞り込めるコンテンツカテゴリとの対応も示しています。

| **Unity カテゴリ**| **IAB カテゴリ** | **RTB ID** |
|:---|:---|:---| 
| アルコール飲料 | カクテル/ビール | IAB8-5 |
| アルコール飲料 | タバコ | IAB9-9 |
| アルコール飲料 | ワイン | IAB8-18 |
| コンテストおよびショッピング | クーポン | IAB22-2 |
| コンテストおよびショッピング | ショッピング | IAB22 |
| コンテストおよびショッピング | コンテストおよび景品 | IAB22-1 |
| マッチングおよびソーシャルメディア | マッチング | IAB14-1 |
| マッチングおよびソーシャルメディア | ウェディング | IAB14-7 |
| マッチングおよびソーシャルメディア | 結婚 | IAB14-4 |
| 食品 | 外食 | IAB8-9 |
| 食品 | ベジタリアン | IAB8-17 |
| 食品 | 中華料理 | IAB8-4 |
| 食品 | コーヒー/紅茶 | IAB8-6 |
| 食品 | 食品アレルギー | IAB8-10 |
| 食品 | アメリカ料理 | IAB8-1 |
| 食品 | 日本料理 | IAB8-14 |
| 食品 | 健康食/低脂肪食 | IAB8-12 |
| 食品 | イタリア料理 | IAB8-13 |
| 食品 | ケイジャン/クレオール | IAB8-3 |
| 食品 | 食品および飲料 | IAB8 |
| 食品 | バーベキューおよびグリル | IAB8-2 |
| 食品 | 特定料理 | IAB8-7 |
| 食品 | メキシコ料理 | IAB8-15 |
| 食品 | フランス料理 | IAB8-11 |
| 食品 | ビーガン | IAB8-16 |
| 食品 | デザートおよびパン | IAB8-8 |
| 健康フィットネスアプリ | ダイエット | IAB7-44 |
| 健康およびフィットネスアプリ | エクササイズ | IAB7-1 |
| 健康およびフィットネスアプリ | リハビリ | IAB7-36 |
| 医療 | 小児科 | IAB7-35 |
| 医療 | パニック/不安 | IAB7-34 |
| 医療 | うつ | IAB7-18 |
| 医療 | 双極性障害 | IAB7-9 |
| 医療 | メンズヘルス | IAB7-31 |
| 医療 | 心理/精神医学 | IAB7-37 |
| 医療 | 代替医療 | IAB7-5 |
| 医療 | コレステロール | IAB7-12 |
| 医療 | 自閉症/PDD | IAB7-8 |
| 医療 | ホリスティックヒーリング | IAB7-26 |
| 医療 | 禁煙 | IAB7-41 |
| 医療 | ハーブ療法 | IAB7-25 |
| 医療 | 心臓病 | IAB7-24 |
| 医療 | 失禁 | IAB7-29 |
| 医療 | 胸やけ/逆流性食道炎 | IAB7-22 |
| 医療 | 風邪 & インフルエンザ | IAB7-15 |
| 医療 | 睡眠障害 | IAB7-40 |
| 医療 | ウィメンズヘルス | IAB7-45 |
| 医療 | デンタルケア | IAB7-17 |
| 医療 | ぜんそく | IAB7-7 |
| 医療 | 甲状腺疾患 | IAB7-43 |
| 医療 | アレルギー | IAB7-4 |
| 医療 | 薬物乱用 | IAB7-42 |
| 医療 | パニック障害/不安症 | IAB7-34 |
| 医療 | 皮膚病 | IAB7-19 |
| 医療 | セクシュアリティ | IAB7-39 |
| 医療 | 不妊 | IAB7-30 |
| 医療 | 慢性疲労 | IAB7-13 |
| 医療 | 頭痛/偏頭痛 | IAB7-23 |
| 医療 | 過敏性腸症候群/クローン病 | IAB7-27 |
| 医療 | 栄養 | IAB7-32 |
| 医療 | 糖尿病 | IAB7-20 |
| 医療 | がん | IAB7-11 |
| 医療 | AIDS/HIV | IAB7-3 |
| 医療 | てんかん | IAB7-21 |
| 医療 | 注意欠陥障害（ADD） | IAB7-2 |
| 医療 | 関節炎 | IAB7-6 |
| 医療 | 整形外科 | IAB7-33 |
| 医療 | 慢性疼痛 | IAB7-14 |
| 医療 | 難聴 | IAB7-16 |
| 医療 | 健康 & フィットネス | IAB7 |
| 医療 | 脳腫瘍 | IAB7-10 |
| 法律、政府、政治 | 法的問題 | IAB11-2 |
| 法律、政府、政治 | 移住 | IAB11-1 |
| 法律、政府、政治 | 政治 | IAB11-4 |
| 法律、政府、政治 | 法律、政府、政治 | IAB11 |
| 宝くじおよびギャンブル | ギャンブル | IAB9-7 |
| ニュースおよび天気予報 | 国際ニュース | IAB12-1 |
| ニュースおよび天気予報 | ローカルニュース | IAB12-3 |
| ニュースおよび天気予報 | 天気予報 | IAB15-10 |
| ニュースおよび天気予報 | 国内ニュース | IAB12-2 |
| ニュースおよび天気予報 | ニュース | IAB12 |
| パーソナルファイナンス | パーソナルファイナンス | IAB13 |
| パーソナルファイナンス | 金融ニュース | IAB13-3 |
| パーソナルファイナンス | オプション | IAB13-9 |
| パーソナルファイナンス | 老後 | IAB13-10 |
| パーソナルファイナンス | クレジット、債務、ローン | IAB13-2 |
| パーソナルファイナンス | ヘッジファンド | IAB13-5 |
| パーソナルファイナンス | 税金対策 | IAB13-12 |
| パーソナルファイナンス | 投資入門 | IAB13-1 |
| パーソナルファイナンス | 投資 | IAB13-7 |
| パーソナルファイナンス | フィナンシャルプランニング | IAB13-4 |
| パーソナルファイナンス | 株 | IAB13-11 |
| パーソナルファイナンス | 保険 | IAB13-6 |
| パーソナルファイナンス | 投資信託 | IAB13-8 |
| 宗教および精神世界 | 末日聖徒 | IAB23-9 |
| 宗教および精神世界 | 宗教 & 精神世界 | IAB23 |
| 宗教および精神世界 | カトリック | IAB23-4 |
| 宗教および精神世界 | 仏教 | IAB23-3 |
| 宗教および精神世界 | ペイガニズム/ウイッカ | IAB23-10 |
| 宗教および精神世界 | 無神論/不可知論 | IAB23-2 |
| 宗教および精神世界 | ユダヤ教 | IAB23-8 |
| 宗教および精神世界 | イスラーム | IAB23-7 |
| 宗教および精神世界 | ヒンドゥー教 | IAB23-6 |
| 宗教および精神世界 | 新興宗教 | IAB23-1 |
| 宗教および精神世界 | キリスト教 | IAB23-5 |
|  | キャンプ | IAB20-9 |
|  | 地質学 | IAB15-4 |
|  | 出張 | IAB20-7 |
|  | ヨーロッパ | IAB20-14 |
|  | 自動車文化 | IAB2-4 |
|  | 登山 | IAB17-8 |
|  | サーフィン/ボディボード | IAB17-37 |
|  | 教育 | IAB5 |
|  | ユーモア | IAB1-4 |
|  | カリブ海 | IAB20-11 |
|  | ギリシャ | IAB20-16 |
|  | 10 代の子を持つ親 | IAB6-6 |
|  | ボクシング | IAB17-5 |
|  | 就職イベント | IAB4-4 |
|  | メキシコ & 中米 | IAB20-21 |
|  | アート & クラフト | IAB9-2 |
|  | ギター | IAB9-16 |
|  | カヌー/カヤック | IAB17-6 |
|  | ホームビデオ/DVD | IAB19-17 |
|  | ワゴン | IAB2-23 |
|  | 宝石製作 | IAB9-19 |
|  | フリーライター | IAB9-13 |
|  | ホームシアター | IAB10-6 |
|  | 日本 | IAB20-20 |
|  | クーペ | IAB2-7 |
|  | 娯楽 | IAB10-2 |
|  | キャリア相談 | IAB4-11 |
|  | ハネムーン/小旅行 | IAB20-17 |
|  | 競馬 | IAB17-16 |
|  | ウォーキング | IAB17-42 |
|  | NASCAR レース | IAB17-22 |
|  | 卓球 | IAB17-39 |
|  | データベース | IAB19-12 |
|  | マウンテンバイク | IAB17-21 |
|  | オリンピック | IAB17-23 |
|  | ランニング/ジョギング | IAB17-30 |
|  | 水上スキー/ウェイクボード | IAB17-43 |
|  | カメラ & ビデオカメラ | IAB19-5 |
|  | 大型動物 | IAB16-5 |
|  | 3D グラフィックス | IAB19-1 |
|  | クロスオーバー | IAB2-8 |
|  | アート/テクノロジー | IAB9-1 |
|  | 高齢者介護 | IAB6-9 |
|  | フランス | IAB20-15 |
|  | キャリア | IAB4 |
|  | マーケティング | IAB3-11 |
|  | 奨学金 | IAB4-8 |
|  | バレーボール | IAB17-41 |
|  | アパレル | IAB18-5 |
|  | アパレル | IAB18-5 |
|  | アパレル | IAB18-5 |
|  | アパレル | IAB18-5 |
|  | ミニバン | IAB2-14 |
|  | カードゲーム | IAB9-7 |
|  | 系譜学 | IAB9-14 |
|  | ビーズ細工 | IAB9-3 |
|  | 室内装飾 | IAB10-7 |
|  | 不動産 | IAB21 |
|  | 獣医学 | IAB16-7 |
|  | 出版 | IAB9-15 |
|  | オートバイ | IAB17-25 |
|  | クルーズ | IAB20-12 |
|  | マンション | IAB21-1 |
|  | コンバーチブル | IAB2-6 |
|  | 広告 | IAB3-1 |
|  | 学費援助 | IAB4-3 |
|  | 求職 | IAB4-5 |
|  | インラインスケート | IAB17-19 |
|  | 音楽 | IAB1-6 |
|  | パフォーマンスビークル | IAB2-17 |
|  | セダン | IAB2-20 |
|  | 離婚サポート | IAB14-2 |
|  | Visual Basic | IAB19-32 |
|  | 家族 & 親子関係 | IAB6 |
|  | 自動車修理 | IAB2-2 |
|  | 語学 | IAB5-8 |
|  | イタリア | IAB20-19 |
|  | テーマパーク | IAB20-25 |
|  | 企業向け | IAB3 |
|  | コンピューターネットワーク | IAB19-8 |
|  | 葉巻 | IAB9-9 |
|  | 切手 & コイン | IAB9-29 |
|  | アフリカ | IAB20-2 |
|  | 在宅勤務 | IAB4-9 |
|  | 脚本制作 | IAB9-28 |
|  | チアリーディング | IAB17-7 |
|  | テニス | IAB17-40 |
|  | テレビ | IAB1-7 |
|  | ハッチバック | IAB2-11 |
|  | 環境保護対策 | IAB3-8 |
|  | シェアウェア/フリーウェア | IAB19-30 |
|  | キャンドル & 石けん製作 | IAB9-6 |
|  | メール | IAB19-15 |

[トップに戻る](#overview)