# 入札レスポンス

## 概要
Unity は、JSON（JavaScript Object Notation）形式の入札レスポンスデータをサポートしています。標準的な JSON 表現の MIME タイプは "application/json" で、```HTTP``` ヘッダーフィールドで以下のように指定します。

```ContentType: application/json```

Unity 専用のエンドポイント宛の入札リクエストを受信したアプリケーションは、入札レスポンスを返さなければなりません。最大 200 ミリ秒以内に返さない場合は、入札しなかったものと見なされます。

Unity は Accept-Encoding を gzip 圧縮に設定してリクエストを送信します。レスポンスも圧縮することを強くお勧めします。詳細については、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**2.4 データエンコーディング**」セクションを参照してください。

ここでは response オブジェクトとその属性について、詳しく解説します。必須の属性については「説明」欄でその旨を記載しますが、すべての属性を含めることを推奨します。

## response オブジェクト
[入札リクエスト](https://unityads.unity3d.com/help/programmatic/bid-requests)に対する入札者のレスポンスに関する情報を示すオブジェクトクラスです。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```id``` | string | ```"id":"7jrUifdKuw3HDIR9dbqDVJ"``` | A Unity-generated ID passed with the bid request and returned with the bid response.<br><br>**Note**: This attribute is **required** in the response. |
| ```cur``` | string | ```"cur": "USD"``` | Unity は米ドル（USD）形式の値のみサポートしています。その他の [ISO 通貨コード](https://en.wikipedia.org/wiki/ISO_4217#Active_codes)はすべて、Unity オークションでは無視されます。 |
| ```bidid``` | string | ```"bidid": “CHYr9b0ODI8OGLpedtfCpuCH”``` | 入札者が生成するレスポンス ID で、ロギングと追跡に使われます。 |
| ```nbr``` | int | ```"nbr": 6``` | 入札を辞退する理由です。サポートされている値の完全なリストについては、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**5.24 入札辞退の理由コード**」にある表を参照してください。後述の「[入札辞退レスポンス](#no-bid-responses)」セクションも参照してください。 |
| ```seatbid``` | オブジェクト配列 | 詳細については「[```seatbid``` オブジェクト](#seatbid-objects)」セクションを参照してください。 | Unity Auction allows multiple ```seatbid``` objects in a response, however it currently only uses one ```seatbid``` object array.<br><br>The seatbid object chosen contains a ```bid.id``` equal to the ```impression.id```.<br><br>If multiple ```seatbid``` objects meet this criterion, Unity Auction selects one randomly.<br><br>**Note**: This attribute is **required** in the response. |

## seatbid オブジェクト
パートナーが複数のアカウントを代行して入札できるようにするための [```bid``` オブジェクト](#bid-objects)の配列を含むオブジェクトクラスです。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```bid``` | オブジェクト配列 | 詳細については「[```bid``` オブジェクト](#bid-objects)」セクションを参照してください。 | One or more bids. When making multiple bids, include your highest offer to maximize chances of winning the auction (Unity then applies the second highest bid price to the winning bid).<br><br>**Note**: This attribute is **required** in the response. |
| ```seat``` | string | ```"seat": "1234"``` | ID of the buyer seat (e.g., advertiser or agency on whose behalf you are making the bid).<br><br>**Note**: This attribute is **required** in the response. |
| ```group``` | int | ```"group": 0``` | Indicates whether the impression must be won or lost as a group:<br><br><ul><li>```0``` (default; impressions can be won individually)</li><li>```1``` (impressions must be won or lost as a group)</li></ul> |

## bid オブジェクト
購入者の入札に関する情報を含むオブジェクトクラスです。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```id``` | string | ```"bidid": "1234567890123456789"``` | Bidder-generated bid ID to assist with logging and tracking.<br><br>**Note**: This attribute is **required** in the response. |
| ```impid``` | string | ```"impid": "1"``` | ID of the impression associated with this bid. This value matches the impression ID provided in the bid request.<br><br>**Note**: This attribute is **required** in the response. |
| ```price``` | float | ```"price": 0.78``` | Bid price in cost per thousand impressions ([CPM](https://en.wikipedia.org/wiki/Cost_per_mille)). Unity Auction ignores values equal to or less than zero, or encrypted values.<br><br>**Note**: This attribute is **required** in the response. |
| ```adid``` | string | ```"adid": "12345678"``` | Bidder-generated ID of a pre-loaded ad to be served if the bid wins.<br><br>**Note**: This attribute is **required** in the response. |
| ```nurl``` | string | 詳細な例については「[入札レスポンスの例](#example-bid-responses)」セクションを参照してください。 | The win notice URL that Unity pings when an ad displays. This attribute also serves as the billable impression counter.<br><br>**Note**: Unity pings the ```nURL``` at the time of delivery and replaces the bid price macro (```${AUCTION_PRICE}```) with the actual price that the bid cleared (the second-highest bid value).<br><br>**Note**: This attribute is a **unique Unified Auction requirement**. |
| ```iurl``` | string | ```"iurl": "https://secure-datacenter.dsp.com/cr?id=12345678"``` | キャンペーンのコンテンツを代表する画像への URL です（広告の品質と安全性の確認用）。キャッシュバスティングは利用しません。 |
| ```cid``` | string | ```"cid": "1234"``` | 入札者が生成するキャンペーン ID で、広告の品質チェックに役立てられます。iURL 画像は、このコンテンツのコレクションを代表するものになっている必要があります。 |
| ```crid``` | string | ```"crid": "12345678"``` | パートナーが提供するクリエイティブ ID で、広告の品質チェックに役立てられます。 |
| ```dealid``` | string | ```"dealid": "Unity-MM-0034"``` | A unique identifier for the direct deal (if applicable).<br><br>**Note**: This ID must match the [deal ID](https://unityads.unity3d.com/help/programmatic/bid-requests#deal-objects) sent in the bid request.
| ```cat``` | string array | ```"cat": ["IAB3-12", "IAB21-2", "IAB10-9" "NEX3-102"]``` | IAB content categories that apply to the creative. For a complete list of supported values, see table **5.1 Content Categories** in the [OpenRTB API guide](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf).<br><br>**Note**: This attribute is **required** in the response. |
| ```adm``` | string | 詳細な例については「[入札レスポンスの例](#example-bid-responses)」セクションの **VAST レスポンス**の例を参照してください。 | Means of conveying ad markup in case the bid wins (supersedes the win notice if markup is included in both).<br><br>**Note**: This attribute is **required** in the response. |
| ```adomain``` | string array | Correct:<br><br><ul><li>```"adomain": ["yourgame.com"]```</li><li>```"adomain": ["studio.yourgame.com"]```</li></ul>Incorrect:<br><br><ul><li>```"adomain": ["yourgame.com/something"]```</li><li>```"adomain": ["www.yourgame.com"]```</li></ul> | Advertiser domain for blacklist checks. Creatives may not be rotated, and only one domain is allowed.<br><br>The format must be the root domain only, with no protocol (note that you may include subdomains if they are not "www"; see example).<br><br>**Note**: This attribute is **required** in the response. |
| ```bundle``` | string | Google example:<br><br>```"bundle": "com.unityexample.game"```<br><br>Apple example:<br><br>```"1198634425"``` | A platform-specific application identifier (store ID for the Apple App Store or Google Play) that is unique to the app and independent of the exchange.<br><br>**Note**: This attribute is a **unique Unified Auction requirement** for app advertisements. |
| ```attr``` | int 型の配列 | ```"attr": [1, 13]``` | クリエイティブの情報を示す属性の配列です。サポートされている値の完全なリストについては、[OpenRTB の API ガイド](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)の「**5.3 クリエイティブの属性**」にある表を参照してください。 |
| ```w``` | int | ```"h": 568``` | クリエイティブの幅です。デバイス非依存ピクセル（[DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)）単位で示されます。 |
| ```h``` | int | ```"w": 320``` | クリエイティブの高さです。デバイス非依存ピクセル（[DIPS](https://en.wikipedia.org/wiki/Device-independent_pixel)）単位で示されます。 |

### bid.ext オブジェクト
```bid``` オブジェクトを拡張するオブジェクトサブクラスです。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```appid``` | string | ```"appid": "1234567890123"``` | 宣伝対象のアプリのアプリストア ID です（該当する場合）。アプリストア ID の探し方の詳細については、Unity のダッシュボードに関するドキュメントの[ストア ID](https://unityads.unity3d.com/help/resources/dashboard-guide#store-ids) についての記述を参照してください。 |
| ```appname``` | string | ```"appname": "Example Game"``` | 宣伝対象のアプリ名です（該当する場合）。 |
| ```storeurl``` | string | ```"storeurl": "https://itunes.apple.com/us/app/trash-dash/id1198634425?mt=8"``` | App store URL of the app being advertised, if applicable.<br><br>**Note**: This attribute is a **unique Unified Auction requirement** for app advertisements. |
| ```length``` | int | ```"length": 15``` | ビデオの長さです（該当する場合）。秒単位で示されます。 |
 
## 入札レスポンスの例
### MRAID のレスポンス
```
{ 
    "id":"7jrUifdKuw3HDIR9dbqDVJ", 
    "seatbid":[{ 
        "bid":[{ 
            "id":"1234567890123456789", 
            "impid":"1", 
            "price":0.78, 
            "adid":"12345678", 
            "nurl":"https://secure-datacenter.dsp.com/ab?e=wqT_3FL8Bqh8AwAAAwDWRRUBCKfTuMUFEK7wir7HkaardRiKsMqYu7T-5gUgASotCQAAAQIs8D8R9ihcj8L16D8ZARAQAADwPyEREgApERKoMMm1mAU9uTlA5hRIAlCn0ZoeWJqiRmAAaPbPXnjY0QSAAQGKAQNVU0SSAQEG8FCYAQGgAQGoAQGwAQC4AQPAAQXIAQLCEQDYAQDgAQDwAQCKAnN1ZignYScsIDQ5NjA4NSwgMTQ4NzgwODkzNSk7dWYoD6InLCA2MzM1MDk1MSxCHgAsZycsIDM4MTc1NDQsQh0AAGkBVww0MTQ2OjkA8IeSAuUBIUNpN095d2lhc013SEVLZlJtaDRZQUNDYW9rWXdBRGdBUUFCSTVoUlF5YldZQlZnQVlPSUdhQUJ3QUhnQWdBRUFpQUVBa0FFQm1BRUJvQUVCcUFFRHNBRUF1UUVwaTRpREFBRHdQOEVCS1l1SWd3QUE4RF9KQVFBQUFBQUFBUEFfMlFFCQyIQUR3UC1BDtlmZ2E5UUVBQUNCQW1BS0tocXlzRGFBQ0FMVUMFKQhMMEMFCNBNQUNBTWdDQU5HJ0FOZ0NBT0FDQU9nQ0FQZ0NBSUFEQVpBREFKZ0RBUS4umgIxITdnaUV0dzboAEBtcUpHSUFBb2lvYXNyQTB4QRkA3BQBLtgCAOAC_eA56gI6cGxheS5nb29nbGUuY29tL3N0b3JlL2FwcHMvZGV0YWlscz9pZD1jb20ua2FyYXBwcy59cmFpbmNhYoADAIgDAZADAJgDFKADAaoDAMADkBzIAwDSAygIChIkYzJmNjMwMGItZDQ4Yi00MzcwLTljNTktNjM2OGIyMmM0MGUx2APtuF3dEwDoAwL4AwCABACSBAkvb3BlbnJ0YjKYBACiBA04OS4xODAuNjcuMTY1qAQBsgQMCAAQABigBiC8AzAAuAQAwAQAyAQA0gQNNTAuMy4xMzkuMjEz2gQCCADgBADwBKfRmh6CBRRjb20ua2FyYXBwcy50cmFpbmNhNogFAZgFAKAF_____wUEqAGqBSdVWC1lNTBlYTU5Yy1iNTgwLTQ3ZDAtNWY4MS03OWRjNzhjZjkxNjQ.\\u1134s=eefb9fawb327e7f035f8119da5ay9940689edf0a\\u0026referrer=play.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.karapps.traincab\\u0026pp=${AUCTION_PRICE}", 
            "adomain":[ "viaplay.fi" ], 
            "bundle":"com.unityexample.game", 
            "iurl":"https://secure-datacenter.dsp.com/cr?id=12345678", 
            "cid":"1234", 
            "crid":"12345678", 
            "cat":["IAB3-12", "IAB3-8", "IAB21-2", "IAB10-9", "IAB3", "NEX3-101", "IAB3-11", "IAB3-10", "NEX3-102", "IAB3-5", "IAB3-6"], 
            "attr":[], 
            "h":1, 
            "w":1, 
            "appid":"1234567890123", 
            "appname":"Example Game", "storeurl":"https://itunes.apple.com/us/app/trash-dash/id1198634425?mt=8", 
            "appcategory":["Games"], 
            "appsubcategory":["Adventure", "Action"] 
            "ext": { 
                "unity": { 
                    "mraidUrl": "" 
                } 
            } 
        }], 
        "seat":"1234" 
    }], 
    "bidid":"CHYr9b0ODI8OGLpedtfCpuCH", 
    "cur":"USD", 
}
 ``` 

### VAST のレスポンス
``` 
{ 
    "id": "7jrUifdKuw3HDIR9dbqDVJ", 
    "bidid": "CHYr9b0ODI8OGLpedtfCpuCH", 
    "cur": "USD", 
    "seatbid": [{ 
        "seat": "Example Partner", 
 	    "bid": [{ 
 	        "impid": "1", 
 	        "adomain": ["examplegame.com"], 
 	        "iurl": "https://secure-datacenter.dsp.com/cr?id=12345678", 
 	        "crid": "12345678", 
 	        "cid": "1234", 
 	        "adid": "87654321", 
 	        "cat": ["IAB9-25", "IAB9-25"], 
 	        "bundle": "com.unityexample.game", 
 	        "attr": [], 
 		    "h": 568, 
 		    "w": 320, 
 		    "id": "unrtb-com.unityexample.game-320x568-1ADJE5D8721B3-453S-9DYA-B0AVD69AA1A1", 
 		    "price": 15.04, 
 		    "nurl": "https://rtb-unity-east.yourdsp.co/ads/impression.go?partnerkey=unrtb&siteid=unrtb-com.catchall.game-320x568&adid=179e7ee9&adtype=5&deviceid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&earnings=${AUCTION_PRICE}&ip=82.73.235.50&countrycode=NL&apikey=unrtb&device=iPhone&os=10.3.2&ni=0&appid=123456789&adgroup=NewGame_iOS_NL&bizmodel=cpa&price=0&adom=abcdefghijk.com&adgroupid=180968&campaignid=123456789&creativeid=329c8ef3&ccimpid=X96142d9408c8a40179e7ee907061405&nb=0&accountid=1028&siteaccountid=9876543210&pubappid=1122334455&amu=0&its=1357924680&test=bt",
			"adm": "<?xml version=\"1.0\"?><VAST version=\"2.0\"><Ad id=\"179e7ee9\"><InLine><AdSystem>yourdsp</AdSystem><Error><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=err]]></Error><Impression><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=1234567890&adgroupID=180968&ra=&code=impression]]></Impression><Creatives><Creative AdID=\"179e7ee9\"><Linear><Duration>00:00:15</Duration><TrackingEvents><Tracking event=\"skip\"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123456789&adgroupID=180968&ra=&code=skip&s=]]></Tracking><Tracking event=\"engagedView\"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123456789&adgroupID=180968&ra=&code=engagedView&s=]]></Tracking><Tracking event=\"creativeView\"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=creativeView&s=]]></Tracking><Tracking event=\"start\"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=start&s=]]></Tracking><Tracking event=\"firstQuartile\"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=firstQuartile&s=]]></Tracking><Tracking event=\"midpoint\"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=midpoint&s=]]></Tracking><Tracking event=\"thirdQuartile\"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=thirdQuartile&s=]]></Tracking><Tracking event=\"complete\"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=complete&s=]]></Tracking></TrackingEvents><VideoClicks><ClickThrough><![CDATA[https://c.yourdsp.com/ads/c.php?a=unrtb&b=unrtb-com.catchall.game-320x568&c=179e7ee9&d=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&ct=0&nb=0&its=1499375139&gf=https%3A%2F%2Fcdngs.yourdsp.com%2F1028%2F768x1024_Unsub_NewGame_Video_All_ZHCN_MZCA02xbqA4.ipad_20170629_09_44_11_.mp4&f=&ra=&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&campaignID=123184311&adgroupID=180968&adgroup=NewGame_iOS_NL&defcpa=0&defcpc=0&appid=1186994231&creativeID=329c8ef3&adType=5&countrycode=NL&ccimpid=X96142d9408c8a40179e7ee907061405&accountid=1028&siteaccountid=4917655231945&pubappid=&sg=&it=&inf=0&price=0.04800847457627119&cg=New,Set&creativeID=329c8ef3]]></ClickThrough><ClickTracking><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=click]]></ClickTracking></VideoClicks><MediaFiles><MediaFile delivery=\"progressive\" type=\"video/mp4\" bitrate=\"500\" width=\"768\" height=\"1024\" scalable=\"true\" maintainAspectRatio=\"true\"><![CDATA[https://cdngs.yourdsp.com/1028/768x1024_Unsub_NewGame_Video_All_ZHCN_MZCA02xbqA4.ipad_20170629_09_44_11_.mp4]]></MediaFile></MediaFiles></Linear></Creative><Creative AdID=\"179e7ee9\"><CompanionAds><Companion width=\"768\" height=\"1024\"><StaticResource creativeType=\"image/jpeg\"><![CDATA[]]></StaticResource><TrackingEvents><Tracking event=\"creativeView\"><![CDATA[https://ads.yourdsp.com/ads/vast.php?appkey=unrtb-com.catchall.game-320x568&adid=179e7ee9&appid=1139609950&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&partnerkey=unrtb&campaignID=123184311&adgroupID=180968&ra=&code=engagedView]]></Tracking></TrackingEvents><CompanionClickThrough><![CDATA[https://c.yourdsp.com/ads/c.php?a=unrtb&b=unrtb-com.catchall.game-320x568&c=179e7ee9&d=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&ct=0&nb=0&its=1499375139&gf=https%3A%2F%2Fcdngs.yourdsp.com%2F1028%2F768x1024_Unsub_NewGame_Video_All_ZHCN_MZCA02xbqA4.ipad_20170629_09_44_11_.mp4&f=&ra=&aid=1ABAE8D8-21B3-453D-9DEA-B9ABD69AA1A1&campaignID=123184311&adgroupID=180968&adgroup=NewGame_iOS_NL&defcpa=0&defcpc=0&appid=1186994231&creativeID=329c8ef3&adType=5&countrycode=NL&ccimpid=X96142d9408c8a40179e7ee907061405&accountid=1028&siteaccountid=4917655231945&pubappid=&sg=&it=&inf=0&price=0.04800847457627119&cg=New,Set&creativeID=329c8ef3]]></CompanionClickThrough></Companion></CompanionAds></Creative></Creatives></InLine></Ad></VAST>", 
 		    "ext": { 
 			    "advertisername": "One Cool Advertiser", 
 			    "appid": "1234567890123", 
 			    "appname": "Example Game", 
 			    "storeurl": "https://itunes.apple.com/us/app/trash-dash/id1198634425?mt=8", 
 			    "length": 15, 
 			    "creativetype": "VAST 2.0" 
 		    } 
 		}] 
 	}] 
 } 
 ``` 

## 入札辞退レスポンス（NBR）
ユニファイドオークションでは、複数のタイプの入札辞退レスポンスをサポートしています。いずれかのレスポンスを使用して、インプレッションを入札しない意志を明示的に示すことが重要です。これをしないと、レスポンスがタイムアウトエラーと見なされる可能性があります。

| **レスポンス** | **例** |
|:---|:---| 
| コンテンツなし | ```HTTP 204 No Content``` |
| 空の JSON オブジェクト | ```{}``` |
| 整形式の入札レスポンス（理由コードありまたは理由コードなし） | ```{"id": “1234567890”, “seatbid”: {}, “nbr”: 2}``` |
| その他| <ul><li>```200 OK```</li><li>```302 Redirect```</li></ul> |

詳細については、[OpenRTB ガイドライン](https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-API-Specification-Version-2-5-FINAL.pdf)のセクション 7.1 にある**入札拒否の意思表示**に関するベストプラクティスを参照してください。

### NBR 理由コード
| **値** | **説明** |
|:---|:---| 
| ```0``` | 不明なエラー |
| ```1``` | 技術的エラー |
| ```2``` | 無効なリクエスト |
| ```3``` | 既知のウェブスパイダー |
| ```4``` | ノンヒューマントラフィックの疑い |
| ```5``` | クラウド、データセンター、またはプロキシの IP |
| ```6``` | 未サポートのデバイス |
| ```7``` | ブロック対象のパブリッシャーまたはサイト |
| ```8``` | ユーザーの不一致 |

## 入札額の難読化
```nURL``` を送信する際には、クライアント側でセンシティブな入札額情報のセキュリティを確保するため、```${AUCTION_PRICE:BF}``` の値を難読化するツールを導入することをお勧めします。

### 難読化の方法
データを難読化するため、Unity は Blowfish を ECB モードで使用し、PKCS5 パディング（ブロックサイズ 8 バイトのPKCS7 パディング）を入力データに適用しています。これによりデータは base64 でエンコードされた URL になるので、バイナリデータを URL の形で利用できます。ソースコードは、トラブルシューティングのリクエストがあったときに利用できます。

擬似コードの例：

```
base64_URLEncode(blowfish_ecb_encrypt_pkcs5_padding(plaintext))
``` 

| **パラメーター** | **値の例** |
|:---|:---| 
| key | `"encryption key"` |
| plaintext | `"10.20"` |
| encrypted, base64 URL encoded | `"z5eznndAkpE="` |

注：実際の製品では、Unity は別の暗号化キーを使用します。

### 暗号解読
データを解読するには、入力文字列を base64 URL デコードします。その後 PKCS5 パディングが暗号化されたデータから削除され、Blowfish ECB 暗号化が解除されます。

擬似コードの例：

```blowfish_ecb_decrypt_pkcs5_padding(base64_URLDecode(encodedtext))```

[トップに戻る](#overview)