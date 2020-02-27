# ユニファイドオークション入門

## ユニファイドオークションの使用を開始する
ユニファイドオークションのドキュメントハブにようこそ。この記事では、Unity のリアルタイムのエクスチェンジ入札システムに参加するためのプラットフォームに関する情報と統合に関するドキュメントを紹介します。ユニファイドオークションでは、デマンドサイドパートナー（DSP）が、専用のインベントリ、充実した広告フォーマット、全世界で 8 万種類以上のアプリを利用する 15 億人の Unity ユーザーにアクセスできます。

ユニファイドオークションでは、DSP と広告主が個々のアドインプレッションに入札できます。ユニファイドオークションはすべてセカンドプライスオークションです。つまり、落札者は 2 番目に高かった入札額 + 1 セントの金額を支払うことになります。Unity の実装は OpenRTB 2.3 の仕様に基づいています。また、[IAB](https://www.iab.com/our-story/)（Interactive Advertising Bureau）によって任意とされているパラメーターが要求されることもあります。統合ガイドラインをお読みになり、不明な点がございましたら Unity に[お問い合わせください](mailto:ads-programmatic@unity3d.com)。

### 要件
ユニファイドオークションに参加するにあたっては、以下の参加基準をご確認ください。
* **OpenRTB 2.3 以降のサポート**：Unity は OpenRTB 2.3 と一部の OpenRTB 2.5 コンポーネントをサポートしています。パートナーは、[こちら](https://www.iab.com/wp-content/uploads/2015/06/OpenRTB-API-Specification-Version-2-3.pdf)に記載されているものと同等の仕様をサポートしている必要があります。
* **nURL インプレッショントラッキングの実装**：```nURL``` は、入札レスポンスの [```bid``` オブジェクト](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects)内のフィールドか、リアルタイム入札（RTB）のエクスチェンジに呼び出される落札通知 URL です。属性の「説明」欄に記載されているように、```nURL``` は Unity インテグレーションに必要な独自の入札レスポンス要件のうちの 1 つです。
* **開発リソース**：Unity バージョンの OpenRTB を実装するパートナーは、以下の作業を完了するために十分な開発リソースを有している必要があります。
  * Unity がパートナーの統合をサポートする最適な方法を把握するための[統合前アンケート](https://goo.gl/forms/LOEA8HYrOeweVCbD3)
  * クリエイティブアセットの検証
  * 不一致チェックとすり合わせ

### しくみ
1.Unity がモバイルデバイスからの広告リクエストを受信します。
2.Unity がすべての入札パートナーのエンドポイントに対する ```HTTP POST``` リクエストを発信します（各入札者はやり取り全体で 200 ミリ秒以内に応答する必要があります）。Unity はこの値を入札リクエストの ```tmax``` [フィールド](https://unityads.unity3d.com/help/programmatic/bid-requests#request-objects)を通じて渡します。
3.ユニファイドオークションが、入札者の有効なレスポンスに基づいてセカンドプライスオークションを実施します。
4.落札者が決定すると、Unity が事前キャッシュのために落札者の HTML とクライアント宛のインプレッショントラッカーを取得します。
5.ユーザーが広告を表示させると、Unity は落札者の [```nURL```](https://unityads.unity3d.com/help/programmatic/bid-responses#bid-objects)（必須フィールド）に ping を実行し、DSP にインプレッション獲得を通知します。
6.クリエイティブがエンドユーザーに対してレンダリングされ、Unity がクリエイティブのペイロードと合わせて他のイベントトラッカーを起動します。

## ドキュメントのリソース
* OpenRTB（リアルタイム入札）の仕様
  * [入札リクエスト](https://unityads.unity3d.com/help/programmatic/bid-requests)
  * [入札レスポンス](https://unityads.unity3d.com/help/programmatic/bid-responses)
* [データプライバシー](https://unityads.unity3d.com/help/programmatic/data-privacy)
  * [ユーザーが拒否した場合のエンドポイント削除](https://unityads.unity3d.com/help/programmatic/data-privacy#endpoint-deletion-for-user-opt-out)
* [最適化機能](https://unityads.unity3d.com/help/programmatic/optimization)
  * [コンテキストデータの拡張](https://unityads.unity3d.com/help/programmatic/optimization#contextual-data-extensions)
  * [ビューアビリティ（MRC）データの拡張](https://unityads.unity3d.com/help/programmatic/optimization#viewability-data-extensions)
  * [失札通知](https://unityads.unity3d.com/help/programmatic/optimization#loss-notifications)
* [クリエイティブフォーマットの仕様](https://unityads.unity3d.com/help/programmatic/creative-formats)
* [FAQ](https://unityads.unity3d.com/help/programmatic/faq)