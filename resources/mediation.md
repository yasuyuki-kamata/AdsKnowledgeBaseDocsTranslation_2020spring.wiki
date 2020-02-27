# メディエーションガイド

## メディエーションスタックに Unity Ads を組み込む
Unity Ads は、[ユニファイドオークション](https://unity.com/solutions/unity-ads)を通じて最大の価値を提供すると同時に、ワークフローに合わせてメディエーションソリューションをシームレスに組み込むこともできます。

Unity Ads の組み込みプロセスは、メディエーションパートナーが指示します。広く利用されているメディエーションパートナー向けの組み込みガイドと SDK アダプターは以下でご確認ください。

* [MoPub](https://developers.mopub.com/docs/mediation/networks/unityads/)
* [AdMob](https://developers.google.com/admob/unity/mediation/unity)
* [IronSource](https://developers.ironsrc.com/ironsource-mobile/unity/unityads-mediation-guide/#step-1)
* [Fyber](https://unity.fyber.com/docs/)

## よくある質問
#### Unity Ads はすべてのメディエーションベンダーに組み込めますか？
Unity Ads は、信頼されているメディエーションパートナーのほとんどに組み込むことができます。上記のパートナーは Unity に特化した詳細な組み込みガイドを提供しております。確実に成功させるためにも、これらのパートナーのいずれかからご利用されることを強く推奨いたします。別のパートナーを選ばれる場合は、Unity Ads との互換性を確保するため対象パートナーに組み込みリソースがあるかどうか確認することをおすすめいたします。

#### メディエーションベンダーを選ぶ際に考慮すべきパフォーマンスの問題はありますか？
Unity では、カスタマイズ可能な SDK アダプターを提供するオープンソースのメディエーションパートナーに組み込むことをおすすめします。これにより、メディエーターと広告ソース（Unity）の間のデータの不一致が最小になり、より良好な結果が得られます。

#### メディエーションで Unity Ads を実行するためには Unity Ads SDK が必要ですか？
はい。メディエーションパートナーが Unity のネットワークを呼び出せるように、Unity Monetization SDK をインストールする必要があります。インストール方法の詳細については、Unity 収益化の[スタートガイド](https://unityads.unity3d.com/help/monetization/getting-started)ドキュメントを参照してください。各プラットフォームの最新 SDK は、以下のリンクからダウンロードおよびインポートできます。

* [Unity（C#）](https://assetstore.unity.com/packages/add-ons/services/unity-ads-66123)
* [iOS（Objective-C）](https://github.com/Unity-Technologies/unity-ads-ios)
* [Android（Java）](https://github.com/Unity-Technologies/unity-ads-android/releases)

#### Unity Ads とメディエーションスタックを並行して実行できますか？
Unity Ads はメディエーションスタックとは別に実行できます。Unity 製のゲームの場合、[Unity アセットストア](https://assetstore.unity.com/packages/add-ons/services/unity-monetization-3-0-66123)からアセットパッケージをダウンロードできます。Unity 以外で制作されたゲームの場合でも、[iOS](https://github.com/Unity-Technologies/unity-ads-ios) または [Android](https://github.com/Unity-Technologies/unity-ads-android/releases) 向けの SDK をダウンロードして、同じ機能をすべて利用することができます。Unity Monetization SDK 3.0 に含まれる内容については、こちらの [Unity ブログ記事](https://blogs.unity3d.com/2018/10/19/revolutionizing-how-game-developers-monetize-with-unity-monetization-sdk-3-0/)をお読みください。

#### メディエーションパートナーを通じて Unity Ads を実行する場合も、Unity Monetization SDK のすべての機能を引き続き利用できますか？
Monetization SDK のほぼすべての機能はメディエーションと互換性があります。ただし、最も高度な収益化機能である [Personalized Placements](https://unity.com/solutions/mobile-business/monetize-your-game/personalized-placements) は、広告のタッチポイントすべてが Unity を介した場合に最もパフォーマンスを発揮します。これは、Personalized Placements により、Unity の機械学習アルゴリズムが最も高く予測するプレイヤー LTV に基づいて広告の表示内容が自動的に決定されることで、広告とアプリ内課金収益システムが結び付けられるためです。

#### Unity Ads をメディエーションスタックの複数の位置に配置できますか？
はい、できます。Unity Ads は、ウォーターフォール型で複数の価格層に組み込むことができます。その場合、収益は Unity とメディエーションパートナーのどちらが報告する数値に基づいていることになるのでしょうか？その答えは、Unity Ads を通じて生まれた収益はすべて、Unity が報告した売上高に基づく、ということになります。Unity が報告する数値とメディエーターが報告する数値に大きな違いはないはずですが、オープンソースのメディエーションパートナーを利用することで、この 2 つのソースを可能な限り近づけることができます。
