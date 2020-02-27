# 収益と支払

# 収益の獲得
Unity Ads は、ゲームに有料広告を表示することで収益を生み出します。ゲームで発生するトラフィックと[インプレッション](https://unityads.unity3d.com/help/resources/statistics#terminology)が増えるほど、収益も増加します。
 
Unity Ads は、請求の要点が異なる各種キャンペーン（視聴完遂数、クリック数、インストール数など）を配備しており、常に最も収益の高いキャンペーンを選び、ユーザーへ表示します。

## 収益化の要因
Unity Ads の平均 [eCPM](https://en.wikipedia.org/wiki/Cost_per_mille) は、プラットフォーム、リージョン、プレイヤーデモグラフィック、ゲーム内のプレースメントなど、さまざまな要素に左右されます。最も要となるのはゲームに参加するプレイヤーの数です。Ads 収益化の[**ベストプラクティスガイド**](https://unityads.unity3d.com/help/resources/best-practices)では、戦略的な実装を通して収益を最大化する方法についてのアドバイスを提供しています。

## 収益の分析
[Ads 収益化の Developer Dashboard](https://operate.dashboard.unity3d.com/) では、Ads 収益化の統計情報を参照できます。収益が $0.00 と表示されている場合は、しばらくの間お待ちいただく必要があるかもしれません。動画が開始されるたびに、インプレッションが作成されます。ただし、ターゲットとなるアルゴリズムが提供されるユーザーの性質を判断し、安定した収益を示し始めるには、約 5000 回のインプレッションが必要になる場合もあります。

Developer Dashboard を使用した収益のメトリックの分析の詳細については、「[**収益化の統計**](https://unityads.unity3d.com/help/resources/statistics)」のドキュメントを参照してください。

# 支払
## 自動支払
パブリッシャーは、毎月 Unity Ads の収益を自動支払で受け取れるようになりました。この記事では、組織の自動支払を設定するための手順を説明します。まず、[Unity ID](https://id.unity.com) ポータルにログインします。

**注**：Unity Ads は現在、米ドルでの支払のみサポートしています。

### 支払いプロファイル
支払を受け取るには、支払いプロファイルを設定する必要があります。支払いプロファイルは組織に関連付けられます。各組織のプロファイルは 1 つのサービスにつき 1 つであるため、Unity Ads の収益に対して作成できるプロファイルは 1 つだけです。

**注**：支払いプロファイルを参照、作成、更新するには、組織の**オーナー**である必要があります。組織と役割の詳細については、「[**Organization の管理**](https://docs.unity3d.com/2018.1/Documentation/Manual/OrgsManagingyourOrganization.html)」ドキュメントの「**Members & Groups**」セクションを参照してください。

目的の組織の支払いプロファイルインターフェースに移動するには、次の手順を行います。

1.[Unity ID](https://id.unity.com) ポータルにログインします。
2.左のナビゲーションバーで「**Organizations**」を選択します。
3.リストから目的の組織を選択します（このリストの「Organization」内でも自分の役割を参照できます。組織の**オーナー**であることを確認してください）。<br><br>
**重要**：特に複数の組織に対してオーナーパーミッションがある場合は、必ず正しい組織を選択してください。この選択に誤りがあると、支払を受け取れない可能性があります。<br><br>
4.左のナビゲーションバーのサブメニューから「**Payout Profile**」を選択します。

#### 支払いプロファイルの作成
組織の「**Payout Profile**」ページから、「**+ Add profile**」をクリックして新しいプロファイルを作成します。

![Unity ID ダッシュボードでの支払いプロファイルの追加](https://github.com/Applifier/unity-ads/wiki/resources/PayoutProfile.png)

#### SMS 2 要素認証（TFA）
支払いプロファイルを編集するには、SMS ベースの [2 要素認証](https://en.wikipedia.org/wiki/Multi-factor_authentication)を有効にする必要があります。これが組織で有効になっていない場合、ダッシュボード上で即時に有効にするように要求されます。SMS 2 要素認証がセットアップ済みである場合は、下の「[プロファイル情報](#populating-profile-information)」セクションに進んでください。

![Unity ID ダッシュボードで SMS 2 要素認証をセットアップする](https://github.com/Applifier/unity-ads/wiki/resources/TFA.png)

1.「**Activate TFA**」 > 「**Start setup**」をクリックして開始します。
2.Unity Developer Network（UDN）パスワードを確認し、「**Next**」をクリックします。
3.SMS メッセージを受信できる有効な電話番号を入力し、「**Next**」をクリックします。
4.指定した電話番号には SMS を通じて 6 桁のコードが送信されます。このコードを 60 秒以内にダッシュボードに入力して 2 要素認証を初期化します。

この手順が完了したら、ダッシュボードの支払いプロファイルセクションに戻り（「**Organizations**」 > 組織を選択 > 「**Payout Profile**」）、「**+ Add profile**」を選択します。2 要素認証のチェックを完了して次に進みます。

#### プロファイル情報の入力
「**Create Payout Profile**」ページで、以下の必須情報を入力します。

* 「**Country」**/「**Region**」
* 「**Payment recipient**」（支払の受け取り手、「**Company**」または「**Private individual**」。この情報はプロファイル作成後は変更できなくなります！ご注意ください）
* （企業のみ）「**Company Name**」
* （企業のみ）「**EU VAT**」（[欧州連合付加価値税](https://en.wikipedia.org/wiki/European_Union_value_added_tax)。このフィールドはオプションですが、EU VAT に登録している企業は ID を入力する必要があります）

**注**：フィンランドのパブリッシャーは EU VAT 企業として登録する必要があります。また、支払を受け取るためには、フィンランドの税金の前納登録（[ennakkoperintärekisteri](https://fi.wikipedia.org/wiki/Ennakkoperintärekisteri)）についても行っておく必要があります。

* （企業のみ）「**Contact Person**」と対応する「**Email**」アドレス
* （個人のみ）「**Full Name**」と対応する「**Email**」アドレス
* **「Address」**
* **「Postal Code」**
* **「City」**

「**Create**」をクリックしてプロファイルを作成します。

![Unity ID ダッシュボードでの支払いプロファイルの情報入力](https://github.com/Applifier/unity-ads/wiki/resources/PayoutProfileInfo.png)

プロファイル情報が保存されました。この情報は「**Edit**」（鉛筆アイコン）ボタンをクリックしていつでも編集できます。

#### 支払方法の追加
Unity は現在、Paypal と口座振替（現在は米国内の口座のみ）に対応しています。支払方法を追加するには、「**Payout Profile**」ページの「**Payout Method**」セクションに移動し、「**Edit**」または「**+ Add payout method**」ボタンをクリックします。

![Unity ID ダッシュボードで新しい支払方法を追加する](https://github.com/Applifier/unity-ads/wiki/resources/PayoutMethod.png)

「**Add Payout Method**」ページで、「**Payout Method**」ドロップダウンメニューからオプションを選択します。

![自動支払の支払方法を選択する](https://github.com/Applifier/unity-ads/wiki/resources/SelectPayoutMethod.png)

* さらに通知があるまで支払を保留するには、「**Hold my payments**」を選択します。このフィールドを他の 2 つの方法のいずれかに変更すると、指定された[最低支払額](#minimum-payout-amount-and-fulfillment)に達した場合に、累計された収益が全額支払われます。
* 指定口座への直接入金を設定するには、「**Bank transfer**」を選択します（下の「**口座振替**」セクションを参照してください)。
* 支払を Paypal 口座で直接受け取るには「**Paypal**」を選択します（下の「**Paypal**」セクションを参照してください）。

#### 口座振替
支払の受け取りに使用する口座の詳細を提供する必要があります。ドロップダウンから「**Bank transfer**」を選択し、「**Add bank transfer details**」ボタンをクリックします。

Unity の安全なパートナーである [Worldpay](https://www.worldpay.com/) を通じて銀行情報を処理するため、一時的にダッシュボードを離れます。

![Worldpay の安全な支払処理に移動する](https://github.com/Applifier/unity-ads/wiki/resources/Worldpay.png)

銀行の国によって、送金の種類（国内または海外）と Worldpay が要求する情報の種類が決まります。

![海外送金用の銀行情報フォームの例](https://github.com/Applifier/unity-ads/wiki/resources/WorldPayInfo.png)

Worldpay フォームへの入力が完了したら、「**Add Payout Method**」ページに戻ります。

**注**：口座振替の場合、Unity は、米国で 1.5 EUR、その他の国で 7.5 EUR のトランザクション手数料をいただいています。経由銀行または受け取り銀行によって追加の手数料が課される場合があります。米ドル以外の通貨で支払を受け取る場合は、両替手数料がかかります。

#### PayPal
PayPal での入金を設定するのに必要な情報は、最低支払額（以下のセクションを参照）と登録済みの PayPal メールアドレスだけです。

**注**：Paypal を通じて 20,000 USD の収益が支払われるごとに、Unity では 2%（EU で最大 14 USD、EU 以外で最大 90 USD）のトランザクション手数料をいただいています。

#### 最低支払額とフルフィルメント
支払を受け取る、未収収益の最低額を設定します。Unity は、毎月末に 60 日払いの条件で支払を処理します。つまり、支払残高は全額支払われ、60 日間の各支払期間内に受け取りとなります。

たとえば、最低支払額が $100 で、3月に $200 の収益があった場合、その期間の合計収益（$200）が 5 月末までに支払われます。

同じシナリオで、3 月に $50、4 月に $50 の収益があった場合、累計額が最低支払額に達したため 6 月末までに支払われます。

#### 設定の確定
支払方法と最低額の指定が完了したら、「**Create**」ボタンをクリックして選択内容を保存します。

### 税務情報
#### 検証
税務当局の要求に応じて、該当時に税金を源泉徴収するため、Unity は関連する税務情報を収集する必要があります。税務情報を有効にするには、「**Payout Profile**」ページの「**Payout Tax info**」セクションに移動し、「**Create**」ボタンをクリックします。

![Unity ID ダッシュボードで税務情報を追加する](https://github.com/Applifier/unity-ads/wiki/resources/TaxInfo.png)

以下の情報を提供することで税務調査を完成させるため、一時的にダッシュボードを離れます。
 
* 自分自身の基本情報
* 情報報告ドキュメントを受け取ることへの同意
* 総合的な課税のステータス
* 電子署名とその使用への同意

終了したら、「**Exit interview**」をクリックして「**Payout Profile**」ページに戻ります。「**Payout Tax info**」セクションの更新には数分かかります。更新されると、「**Tax status**」が「**Validated**」に変わります。

#### 個人としての支払をリクエストする
Unity は、支払相手を企業としてではなく、個人として処理できます。個人として登録するには、会社名の代わりに自分自身の正式な名前を入力します。この名前は必ず Unity 組織のオーナーの名前とも一致するようにしてください。

一般的に、企業や類似の団体への支払から税金が差し引かれることはありません。これに対し、個人である場合、支払はその個人の国とフィンランドの間の租税条約によって統制されます。これらの条約は、二重課税の可能性を減らし、個人課税規則のガイドラインを設定するために存在します。Ads の収入に対する税金は通常 0 ～ 15% ですが、国によってはこれよりも高い可能性があります。詳細については、お近くの税務署に相談してください。

Unity が支払から税金を差し引くことはありません。収益に対する税金の処理は自己責任で行ってください。

#### 付加価値税（VAT）登録番号
欧州連合（EU）は、加盟国に [VAT](https://en.wikipedia.org/wiki/VAT_identification_number) 番号を要求します。VAT 番号を申請する必要がある場合は、各国の現地法規によって指定されています。VAT 番号をお持ちでない場合は、対応する請求書フィールドに「No VAT」または「None」と記入してください。

### 支払履歴
Unity Ads の支払の記録はいつでも参照できます。

1.[Unity ID](https://id.unity.com) ポータルにログインします。
2.左のナビゲーションバーで「**Organizations**」を選択します。
3.リストから目的の組織を選択します。
4.左のナビゲーションバーのサブメニューから「**Transaction History**」を選択します。
5.「**Payouts**」タブを選択します。
6.照会したい日付範囲を選択してから、「**Apply**」ボタンをクリックすると請求書のリストが表示されます。

### プロファイル、支払方法、税務情報の変更
自分の情報は、「**Payout Profile**」ページからいつでも編集できます。

* 「**Payout Profile**」セクションで「**Edit**」ボタンをクリックします（受け取り人は変更できないのでご注意ください）。
* 「**Payout Method**」セクションで「**Edit**」ボタンをクリックします。
* 「**Payout Tax**」情報セクションで「**Update**」ボタンをクリックします。

**注**：変更しても現在の月の支払には影響しない可能性があります。変更をすぐに有効にする必要がある場合、または自動支払へのサインアップで一般的な問題が発生している場合は、[Unity Ads サポート](mailto:ads-support@unity3d.co.jp)にご連絡ください。
