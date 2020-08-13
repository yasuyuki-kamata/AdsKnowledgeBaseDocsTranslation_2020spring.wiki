# 広告出稿スタートガイド

## 概要
このドキュメントにおいては、Unity によるセルフサービス式の広告[キャンペーンダッシュボード](https://acquire.dashboard.unity3d.com)を通じて、総合的に広告主のユーザー獲得をサポートいたします。このダッシュボードを使用すれば、自作のアプリに対して、効果の高い広告キャンペーンをすばやく簡単に作成することができます。

### クイックリンク
* [Reach extension](#reach-extension)
* [Unity Developer ID の作成](#creating-a-unity-developer-id)
* [キャンペーンダッシュボードへのアプリの追加](#キャンペーンダッシュボードへのアプリの追加)
* [キャンペーンの作成](#キャンペーンの作成)
* [キャンペーンの設定](#キャンペーンの設定)
* [キャンペーンの最適化](#キャンペーンの最適化)

## Reach extension

Reach Extension を使用すると、より多くの配信面にアクセスできるようになり、Unity の最適化ツールとモバイル広告に関する専門知識を活用しつつ、別のアドエクスチェンジからユーザーにリーチできます。2020 年 6 月 2 日より、すべての新規ユーザー獲得キャンペーンに Unity の配信面に加えて Reach Extension の配信面が追加されます。1 つの管理画面からすべての配信面にわたってターゲティング戦略を管理できます。

**注：**Reach Extension の配信面は、[Audience Pinpointer](https://unityads.unity3d.com/help/advertising/audience-pinpointer) のキャンペーンや [LAT ターゲティング](https://unityads.unity3d.com/help/advertising/configuring-campaigns#limited-ad-tracking)では利用できません。

詳細については、[Reach Extension に関する FAQ](https://unityads.unity3d.com/help/advertising/advertising#reach-extension-faqs) を参照してください。

**注：**Reach Extension は現在ベータ版です。

## Unity Developer ID の作成
まず、Unity Developer ID を作成します。すでにアカウントをお持ちの場合は、このステップを飛ばします。

1. [ここ](http://id.unity.com)をクリックして Unity ID ログインページにアクセスし、アカウントの新規作成オプションを選択します。
2. 指示に従って、ユーザー ID とパスワードを作成します。
3. メールでアカウントを確認します。
4. アプリやキャンペーンを追加するには、Developer Dashboard の「[Acquire](https://acquire.dashboard.unity3d.com)」セクションに移動します。

## キャンペーンダッシュボードへのアプリの追加
アカウントの作成と確認を終えると、[Developerダッシュボード](https://acquire.dashboard.unity3d.com) にアプリを追加できるようになります。

1. 「**Campaigns**」ページで、ダッシュボードの右上隅にある「**ADVERTISE APP**」を選択します。
2. 画面の指示に従って、アプリのストア URL を入力します。
3. 「**ADVERTISE THIS APP**」を選択して続行します。

![プロダクトURLからアプリを特定する](https://github.com/Applifier/unity-ads/wiki/advertising/AdvertiseApp.png)

## キャンペーンの作成
アプリの新規キャンペーンを作成します:

1. 「**CREATE CAMPAIGN**」 をクリックします。
2. キャンペーン名を決めます。わかりやすくなるよう、名前にアプリ名、プラットフォーム、ターゲットの地域を含むフォーマットを使用することをおすすめします。（例 "_TrashDash_iOS_Tier1_" など）
3. キャンペーンのタイプを選択します。デフォルトのタイプは **CPI** です。これはより多くのユーザーを獲得することに特化しています。**リテンション** と **ROAS** キャンペーンについては、[Audience Pinpointer](./audience-pinpointer) のドキュメントを参照してください。
4. **Create** をクリックしてキャンペーンを作成します。
 
![新しいキャンペーンを作成](https://github.com/Applifier/unity-ads/wiki/advertising/NewCampaign.png)

## キャンペーンのステータス
新しいキャンペーンを作成すると、そのステータスが「Campaigns」ページの上部に表示されます。各キャンペーンをアクティブ化するには、以下に示す 3 つのコンポーネントが最低でも必要になります。

* [クリエイティブパック](./configuring-campaigns#クリエイティブパック)
* [入札](./configuring-campaigns#入札)
* [トラッキング URL](./configuring-campaigns#トラッキングリンク)

![キャンペーンのステータス](https://github.com/Applifier/unity-ads/wiki/advertising/CampaignStatus.png)

これらの設定の詳細については、[キャンペーンの設定](./configuring-campaigns)のドキュメントを参照してください。

キャンペーンをアクティブ化するオプションは、これらの基準を満たすまで無効な状態のままになります。基準を満たした後、キャンペーンのステータスのセクションに戻り、「**GO LIVE WITH YOUR CAMPAIGN**」を選択してアクティブ化してください。

**注**：キャンペーンは、承認され次第稼働になります（[キャンペーンの審査](./advertising#キャンペーンの承認プロセスに変更はありますか)のドキュメントを参照）。キャンペーンが公開されたら、代わって「**PAUSE CAMPAIGN**」ボタンが表示されるようになります。キャンペーンが一時停止されると、ボタンは「**RESUME CAMPAIGN**」になります。

キャンペーンの設定はすべて、ダッシュボードの「[Campaigns](https://acquire.dashboard.unity3d.com)」ページからいつでも変更可能です。関連付けられているキャンペーンとそれらの名前、残りの予算、ステータス（**有効**または**一時停止**）のリストを表示するには、アプリを検索します。設定を編集するにはキャンペーンの「**Campaign Name**」を選択します。

## キャンペーンの設定
次に、キャンペーンを好みに合わせて設定します。「**[キャンペーンの設定](./configuring-campaigns)**」のドキュメントでは、以下のトピックについて詳しく説明しています。

* [クリエイティブパック](./configuring-campaigns#クリエイティブパック)
* [入札](./configuring-campaigns#入札)
* [予算](./configuring-campaigns#予算)
* [配信スケジュール](./configuring-campaigns#スケジューリング)
* [ユーザーターゲティング](./configuring-campaigns#アプリターゲティング)
* [トラッキング URL](./configuring-campaigns#トラッキングリンク)

## キャンペーンの最適化
最後に、キャンペーンのデザインを最大限に生かすために[ベストプラクティスをよく読む](./campaign-optimization)ことをおすすめします。

[⇧ トップに戻る](#概要)
