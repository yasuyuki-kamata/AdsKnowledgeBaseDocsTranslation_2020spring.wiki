# データプライバシー

## プライバシークラス
以下のオブジェクトクラスには、リクエスト元アプリの [COPPA](https://en.wikipedia.org/wiki/Children%27s_Online_Privacy_Protection_Act) 準拠フラグ、[GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation) 準拠フラグ、ユーザー同意フラグが格納されます。
 
* Unity の COPPA に対するアプローチの詳細については、Unity Analytics の [COPPA に関するドキュメント](https://docs.unity3d.com/2019.1/Documentation/Manual/UnityAnalyticsCOPPA.html)を参照してください。
* Unity の GDPR に対するアプローチの詳細については、[GDPR に関するリーガルドキュメント](https://unity3d.com/legal/gdpr)を参照してください。

ユニファイドオークションでは、ユーザーに GDPR や COPPA が適用されるかどうかや、ユーザーからの同意の有無に基づいて入札リクエストを取り込んで処理できるように、入札リクエストフィールドの変更点に対応するかたちで OpenRTB を更新した仕様を採用しています。

### regs オブジェクトと拡張機能
リクエスト元アプリの COPPA 準拠フラグと GDPR 準拠フラグを格納するオブジェクトクラスです。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```regs.coppa``` | int | <pre>"regs": {<br>&nbsp;&nbsp;"coppa": 1<br>}</pre> | Flag indicating if the bid request is subject to the COPPA regulations established by the USA FTC. <br><br><ul><li>```0``` indicates no.</li><li>```1``` indicates yes. This attribute is always passed when set to ```1```. |
| ```regs.ext.gdpr``` | int | <pre>"regs": {<br>&nbsp;&nbsp;"ext": {<br>&nbsp;&nbsp;&nbsp;&nbsp;"gdpr": 1<br>&nbsp;&nbsp;}<br>}</pre> | Upon confirming opt-out from a GDPR-affected user, the request structure for that user’s device sends a flag in the ```regs.ext``` object with the integer value ```1```.<br><br>Unity also strips all personally identifiable information (IDFA, AAID,  IP address, etc.) from the request.<br><br>This attribute is always passed when available. For more information on the spec, please reach out to your Unity account manager. |

### user オブジェクトの拡張機能
リクエスト元アプリのデータ収集に対するユーザーの同意を格納するオブジェクトクラスです。

| **属性** | **型** | **例** | **説明** |
|:---|:---|:---|:---| 
| ```user.ext.consent``` | string | <pre>"user": {<br>&nbsp;&nbsp;"ext": {<br>&nbsp;&nbsp;&nbsp;&nbsp;"consent": "1"<br>&nbsp;&nbsp;}<br>}</pre> | Flag indicating if the end user has consented to data collection.<br><br><ul><li>```"0"``` indicates no.</li><li>```"1"``` indicates yes.</li></ul> |

## ユーザーが拒否した場合のエンドポイント削除
GDPR 対象ユーザーのリクエストを引き続き受け付けられるように、Unity は、パートナー側のコンプライアンス体制として、エンドポイント経由で拒否/削除リクエストを処理できるようにしておくことを要請しています。Unity はまた、200 OK メッセージを通じて受信を確認する必要があります（下記の「**プロトコル**」セクションを参照）。

オプトアウト/削除リクエストを受信したパートナーは、Unity Ads から受け取った当該ユーザーのデータを完全に削除しなければなりません。データは、パートナーのエコシステムに含まれるすべてのシステムとサブシステムから削除する必要があります。データ処理に関する規約に、このコンプライアンス措置が必須のものとして追加される予定です。

### プロトコル
オプトアウト/削除リクエストのプロトコルは、以下のとおりです。

* Unity とパートナーのやり取りは HTTP を通じて実施します。そのため、パートナーはアクセス可能な HTTP エンドポイントをセットアップする必要があります。
* Unity が HTTP ```POST``` リクエストに含める形でオプトアウト/削除リクエストを送信します。
* The ```POST``` body follows this structure:<br><br><pre>{<br>&nbsp;&nbsp;"id": "xxx", // version 1 uuid identifies the request<br>&nbsp;&nbsp;"idfa": "xxxxxx", // IDFA of the user<br>&nbsp;&nbsp;"opt-out": true, // boolean flag indicating the user opt out<br>&nbsp;&nbsp;"ts": "1524785925" // unix timestamp<br>}</pre>
* ```200``` HTTP ステータスコードレスポンスは、パートナーがリクエストの受信を完了し、指定された IDFA のユーザーデータを削除する意思があることを意味します。
* パートナー側で IDFA が未確認の場合でも、```200``` HTTP ステータスコードを使ってレスポンスを返し、メッセージを受信したことと、データを削除する意思があることを表明する必要があります。
* Unity が ```200``` 以外の HTTP ステータスコードを受信した場合、確認が取れるまでリクエストを再送信します。
*長時間にわたって ```200``` HTTP ステータスコードが返されない場合、パートナーはコンプライアンス違反と見なされ、その時点で Unity は GDPR の対象になるすべてのデータの伝送を停止します。

いかなる理由があっても、この要件に準拠しないパートナーは GDPR の対象になる一切のトラフィックを受信できなくなります。エンドポイントソリューションを使用しているパートナーに関する例外は、ケースバイケースでのみ、認められます。

### 明示的な同意の例
```
{ 
    "user": { 
        "ext": { 
            "consent": "1" 
        } 
    }, 
    "regs": { 
        "ext": { 
            "gdpr": 1 
        } 
    } 
}
```
### ユーザーによる拒否の例
```
{ 
    "user": { 
        "ext": { 
            "consent": "0" 
        } 
    }, 
    "regs": { 
        "ext": { 
            "gdpr": 1 
        } 
    } 
}
```