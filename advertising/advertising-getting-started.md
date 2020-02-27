# 広告出稿スタートガイド
# 概要
このドキュメントにおいては、Unity によるセルフサービス式の広告[キャンペーンダッシュボード](https://acquire.dashboard.unity3d.com)を通じて、総合的に広告主のユーザー獲得をサポートいたします。このダッシュボードを使用すれば、自作のアプリに対して、効果の高い広告キャンペーンをすばやく簡単に作成することができます。

## クイックリンク
* [Unity Developer Network アカウントの作成](#creating-a-unity-developer-network-account)
* [キャンペーンダッシュボードへのアプリの追加](#adding-apps-to-the-campaigns-dashboard)
* [キャンペーンの作成](#creating-campaigns)
* [キャンペーンの設定  ](#configuring-campaigns)
* [キャンペーンの最適化](#optimizing-campaigns)

# Unity Developer Network アカウントの作成
まず、Unity Developer Network（UDN）アカウントを作成します。すでにアカウントをお持ちの場合はこのステップを飛ばしてください。

1. [ここ](http://id.unity.com)をクリックして Unity ID ログインページにアクセスし、アカウントの新規作成オプションを選択します。
2. 指示に従って、ユーザー ID とパスワードを作成します。
3. メールでアカウントを確認します。
4. アプリやキャンペーンを追加するには、Developer Dashboard の「[Acquire](https://acquire.dashboard.unity3d.com)」セクションに移動します。

# キャンペーンダッシュボードへのアプリの追加
アカウントの作成と確認を終えれば、[Developer Dashboard](https://acquire.dashboard.unity3d.com) にアプリを追加できるようになります。

1. 「**Campaigns**」ページで、ダッシュボードの右上隅にある「**ADVERTISE APP**」を選択します。
2. 画面の指示に従って、アプリのストア URL を入力します。
3. 「**ADVERTISE THIS APP**」を選択して続行します。

![製品 URL によってアプリを特定。](https://github.com/Applifier/unity-ads/wiki/advertising/AdvertiseApp.png)
<p align="center"><i>製品 URL によってアプリを特定。</i></p>

# キャンペーンの作成
アプリに新しいキャンペーンを作成するには、「**CREATE CAMPAIGN**」を選択します。

![アプリに新しいキャンペーンを作成。](https://github.com/Applifier/unity-ads/wiki/advertising/CreateCampaign.png)
<p align="center"><i>アプリに新しいキャンペーンを作成。</i></p>
  
次に、キャンペーンに名前を付けます。わかりやすくなるようにアプリ名、プラットフォーム、ターゲット地域を含む形式を使用することをおすすめします（*TrashDash_iOS_Tier1* など）。キャンペーンを作成するには「**CREATE**」を選択します。
 
![新しいキャンペーンの名前付け。](https://github.com/Applifier/unity-ads/wiki/advertising/NameCampaign.png)
<p align="center"><i>新しいキャンペーンの名前付け。</i></p>

## キャンペーンのステータス
新しいキャンペーンを作成すると、そのステータスが「Campaigns」ページの上部に表示されます。各キャンペーンをアクティブ化するには、以下に示す 3 つのコンポーネントが最低でも必要になります。

* [クリエイティブパック](https://unityads.unity3d.com/help/advertising/configuring-campaigns#creative-packs)
* [入札](https://unityads.unity3d.com/help/advertising/configuring-campaigns#bids)
* [アトリビューションリンク](https://unityads.unity3d.com/help/advertising/configuring-campaigns#tracking-links)

![キャンペーンのステータス。](https://github.com/Applifier/unity-ads/wiki/advertising/CampaignStatus.png)
<p align="center"><i>キャンペーンのステータス。</i></p>

これらの設定の詳細については、「**[キャンペーンの設定](https://unityads.unity3d.com/help/advertising/configuring-campaigns)**」のドキュメントを参照してください。

キャンペーンをアクティブ化するオプションは、これらの基準を満たすまで無効な状態のままになります。基準を満たした後、キャンペーンのステータスのセクションに戻り、「**GO LIVE WITH YOUR CAMPAIGN**」を選択してアクティブ化してください。

**注**：キャンペーンは、承認され次第稼働になります（[キャンペーンのモデレーション](https://unityads.unity3d.com/help/advertising/advertising#has-the-campaign-approval-process-changed-)のドキュメントを参照）。キャンペーンが公開されたら、代わって「**PAUSE CAMPAIGN**」ボタンが表示されるようになります。キャンペーンが一時停止されると、ボタンは「**RESUME CAMPAIGN**」になります。

キャンペーンの設定はすべて、ダッシュボードの「[Campaigns](https://acquire.dashboard.unity3d.com)」ページからいつでも変更可能です。関連付けられているキャンペーンとそれらの名前、残りの予算、ステータス（**有効**または**一時停止**）のリストを表示するには、アプリを検索します。設定を編集するにはキャンペーンの「**Campaign Name**」を選択します。

# キャンペーンの設定
次に、キャンペーンを好みに合わせて設定します。「**[キャンペーンの設定](https://unityads.unity3d.com/help/advertising/configuring-campaigns)**」のドキュメントでは、以下のトピックについて詳しく説明しています。

* [クリエイティブパック](https://unityads.unity3d.com/help/advertising/configuring-campaigns#creative-packs)
* [入札](https://unityads.unity3d.com/help/advertising/configuring-campaigns#bids)
* [予算](https://unityads.unity3d.com/help/advertising/configuring-campaigns#budgets)
* [スケジュール](https://unityads.unity3d.com/help/advertising/configuring-campaigns#scheduling)
* [ユーザーターゲティング](https://unityads.unity3d.com/help/advertising/configuring-campaigns#targeting)
* [アトリビューショントラッキングリンク](https://unityads.unity3d.com/help/advertising/configuring-campaigns#tracking-links)

# キャンペーンの最適化
最後に、キャンペーンのデザインを最大限に生かすために[ベストプラクティスをよく読む](https://unityads.unity3d.com/help/advertising/campaign-optimization)ことをおすすめします。

[⇧ トップに戻る](#overview)
