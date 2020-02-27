# サーバー間のアイテム授受コールバック

![S2S コールバックの図](https://github.com/Applifier/unity-ads/wiki/resources/s2sIllustration.png)

サーバー間のコールバックは、ユーザーが広告の視聴を終えたときにあなたのサーバーに送信されます。これらのコールバックを使用すると、プレイヤーに報酬として仮想アイテムを与えたり、たとえばチートを検出して防いだりできます。

注：デフォルトでは、サーバー間のアイテム授受コールバックは利用できません。ゲームでこのコールバックを有効にするには、[サポートにお問い合わせ](mailto:ads-support@unity3d.co.jp)ください。メッセージにはゲーム ID とそれぞれのコールバック URL を記入してください。その後、コールバックの署名と検証に使用する秘密ハッシュをお送りします。

プレイヤーが動画の視聴を完了すると、Unity Ads サーバーから、指定した URL に署名付きコールバックが送信されます。これは動画が実際に終了する前に行われるため、授与サイクルは、ユーザーがゲームに復帰する前に完了します。報酬の通知は、広告視聴が完了した後に表示します。これは、動画が実際に終了するまで、ユーザーの注意をそらさないようにするためです。

トラフィックによっては、コールバックが届くまでに時間がかかる場合があります。スムーズなゲームプレイ体験を確実にするため、即座にプレイヤーに報酬を与え、チートに対するサニティチェックに S2S コールバックを使用してください。

S2S コールバックを使用するには、広告を表示する前にサーバー ID（sid）を設定する必要があります。

Unity の例：

```
using UnityEngine;
using System.Collections;
using UnityEngine.Monetization;

public class UnityAdsManager : MonoBehaviour {
    public string gameId;
    public string placementId = "rewardedVideo"
    public bool testing = false;

    public void Awake (){
        Monetization.Initialize (gameId, testing);
    }

    //  プレースメントの準備ができたら、このメソッドを呼び出す
    public void ShowAd () {
        ShowAdPlacementContent ad = Monetization.GetPlacementContent (placementId) as ShowAdPlacementContent;
        ad.gamerSid = "example";
        ad.Show ();
    }
}
```

ネイティブの Unity Ads SDK では、```PlayerMetaData``` API を使用してこれを行います。

Android の例：
```
    if(UnityAds.isReady()) {
            PlayerMetaData playerMetaData = new PlayerMetaData(context);
            playerMetaData.setServerId("example");
            playerMetaData.commit();

            UnityAds.show(activity);
        }
```

iOS の例：

```
    if([UnityAds isReady]) {
            id playerMetaData = [[UADSPlayerMetaData alloc] init];
            [playerMetaData setServerId:@"example"];
            [playerMetaData commit];

            [UnityAds show:self];
        }
```

#### コールバックの発信元
コールバックは、[https://static.applifier.com/public_ips.json](https://static.applifier.com/public_ips.json) に掲載されている IP アドレス/ネットワークから発信されます。このリストは毎月 1 日に更新されます。パブリッシャーはその他の場所からのコールバックを安全に無視またはブロックできます。

#### コールバック URL のフォーマット
このリクエストは、HTTP/1.1 ```GET``` リクエストで、以下のフォーマットの URL に送信されます。
>
> [CALLBACK_URL][SEPARATOR1]sid=[SID][SEPARATOR]oid=[OID][SEPARATOR]hmac=[SIGNATURE]
>

上記の各パラメーターとその内容を以下に説明します。

|パラメーター|内容|
|---------|-------|
|CALLBACK_URL|コールバック URL のベース URL。例：`https://developer.example.com/award.php?productid=1234`。これを設定するには、unityads-support@unity3d.com までお問い合わせください。 |
|SEPARATOR1|`&` または `?`。URL 内でこれより前に `?` が存在しない場合は `?` を使用します。それ以外の場合は `&` を使用します。|
|SID|ユーザー ID、またはエンドポイントに送信するカスタムデータ。上の例では、各種プラットフォームでのサーバー ID の設定を示しています。例：`1234567890`|
|SEPARATOR|`&`|
|OID|Unity Ads サーバーによって生成された一意のオファー ID。例：`0987654321`|
|SEPARATOR|`&`|
|SIGNATURE|パラメーター文字列の HDMAC-MD5 ハッシュ。詳細は下記を参照。例：`106ed4300f91145aff6378a355fced73`|

例：
https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321&hmac=106ed4300f91145aff6378a355fced73

### コールバック URL への署名
コールバック URL リクエストでは、URL パラメーターに署名が付けられます。この署名は、hmac を除くすべての URL パラメーターを「キー=値」の形でカンマ区切りでアルファベット順に並べて連結して作成されたパラメータ文字列の HDMAC-MD5 ハッシュです。

たとえば、SID と OID を持つコールバック URL `https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321` のパラメーター文字列は「`oid=0987654321,productid=1234,sid=1234567890`」となり、これが、秘密ハッシュキー「`xyzKEY`」（この秘密ハッシュは Unity のサポートエンジニアがコールバックを有効にしたときに支給されます）でハッシュされ、「`106ed4300f91145aff6378a355fced73`」というハッシュが生成されます。この結果、授与コールバックは次の URL に対して送信されます。

```
https://developer.example.com/award.php?productid=1234&sid=1234567890&oid=0987654321&hmac=106ed4300f91145aff6378a355fced73
```

**注：**コールバック URL に含まれるパラメーターはすべて、署名の算出にアルファベット順で含める必要があります。それ以外の方法では署名が一致しません。

#### コールバックへの応答
リクエストがすべてのチェックをパスし、ユーザーにアイテムが授与された場合、URL は HTTP/1.1 200 OK を返し、その HTTP リクエストの本文には「```1```」という文字が含まれます。

```
HTTP/1.1 200 OK
Date: Wed, 22 Feb 2012 23:59:59 GMT
Content-Length: 8

1
```
エラーが発生した場合、サーバーは HTTP エラー 400 番台または 500 番台の人間が判読可能なエラー付きで返します。たとえば、OID がすでに使用済みの場合や署名が一致しないなどのエラー場合、あるいはユーザーが最終的に約束のアイテムを受け取れなかった場合は次のようになります。

```
HTTP/1.1 400 ERROR
Date: Wed, 22 Feb 2012 23:59:59 GMT
Content-Length: 12

Duplicate order
```

####   でのコールバックの例```node.js```
以下の例は、```node.js``` および express を使用して署名を検証する方法を示しています。

```
// NODE.js S2S コールバックエンドポイントのサンプル実装
// Unity Ads

var express = require('express');
var crypto = require('crypto')
var app = express();


app.listen(process.env.PORT || 3412);

function getHMAC(parameters, secret) {
	var sortedParameterString = sortParams(parameters);
	return crypto.createHmac('md5', secret).update(sortedParameterString).digest('hex');
}

function sortParams(parameters) {
	var params = parameters || {};
	return Object.keys(params)
		.filter(key => key !== 'hmac')
		.sort()
		.map(key => params[key] === null ? `${key}=` : `${key}=${params[key]}`)
		.join(',');
}

app.get('/', function (req, res) {

	var sid = req.query.sid;
	var oid = req.query.oid;
	var hmac = req.query.hmac;

	// 秘密ハッシュキーを環境変数として保存します。何も設定されていない場合、デフォルトで xyzKEY になります
	var secret = process.env.UNITYADSSECRET || 'xyzKEY';

	var newHmac = getHMAC(req.query, secret);

	if (hmac === newHmac) {
		// 署名が一致

		// ここで重複 OID（プレイヤーが報酬をすでに受け取っていること）を確認し、存在する場合は 403 を返します

		// 重複がない場合、仮想アイテムをプレイヤーに授与します。失敗した場合は 500 を返します。

		//重複チェックのため OID を保存します。失敗した場合は 500 を返します。

		//コールバックがチェックをパスしたら、200 を返し、メッセージ本文に「1」を含めます。
		res.status(200).send('1');

	} else {
		// 一致なし
		res.sendStatus(403);
	}

});
```

#### PHP でのコールバックの例
以下の例は、PHP で署名を検証する方法を示しています。

```
<?php
function generate_hash($params, $secret) {
   ksort($params); // All parameters are always checked in alphabetical order
   $s = '';
   foreach ($params as $key => $value) {
     $s .= "$key=$value,";
   }
   $s = substr($s, 0, -1);
   $hash = hash_hmac('md5', $s, $secret);
   return $hash;
}

$hash = $_GET['hmac'];
unset($_GET['hmac']);
$signature = generate_hash($_GET, 'xyzKEY'); // ここで Unity Ads サポートから入手した秘密ハッシュキーを挿入します
error_log("req hmac".$hash);
error_log("sig hmac".$signature);

// 署名を確認します
if($hash != $signature) { header('HTTP/1.1 403 Forbidden'); echo "Signature did not match"; exit; }

// オーダーが重複していないか確認します
if(check_duplicate_orders($_GET['oid']) { header('HTTP/1.1 403 Forbidden'); echo "Duplicate order"; exit; }

// 重複していなければ、プレイヤーにアイテムを授与し、成功したかどうかを確認します
if(!give_item_to_player($_GET['sid'], $_GET['product']) { header('HTTP/1.1 500 Internal Server Error'); echo "Failed to give item to the player"; exit; }

// 重複確認用にオーダー ID を保存します
if(save_order_number($_GET['oid']) { header('HTTP/1.1 500 Internal Server Error'); echo "Order ID saving failed, user granted item"; exit; }

// すべて問題なければ、「1」を返します
header('HTTP/1.1 200 OK');
echo "1";
?>
```

[1000]: https://blogs.unity3d.com/2016/08/22/unity-ads-platform-update-integration-tutorials/
