---
layout: post
title: "React Native"
date: 2026-11-03
vol: "34"
quadrant: "Languages & Frameworks"
ring: "Adopt"
status: ""
dates: ["2026-11-03"]
---

{% raw %}
## 「Web と同じ書き方で、本物のネイティブ UI を」

2010 年代前半、Facebook はモバイルで HTML5 に賭けて失敗した会社でした。2012 年に Mark Zuckerberg 自身が「HTML5 に賭けすぎたのが最大の失敗だった」と語り、iOS アプリはネイティブで書き直されます。一方で Web 側では、宣言的に UI を記述し差分だけを反映する React が社内で成果を上げていました。「React の書き方と開発速度を保ったまま、WebView ではなく iOS / Android のネイティブ部品を描画できないか」という発想から、2013 年の社内ハッカソンで生まれたのが React Native です。2015 年 1 月の React.js Conf で発表され、同年 3 月に iOS 版、9 月に Android 版がオープンソース化されました。

前身として比較されたのは、Cordova（PhoneGap）や Ionic のような WebView ベースのハイブリッド方式です。Thoughtworks も 2015 年 11 月の初掲載時に「Ionic のようなハイブリッドと違い、ネイティブ UI コンポーネントを使う」点を最大の違いとして挙げています。JavaScript でロジックを書き、画面には UIKit や Android View の実物が並ぶ。この「書き方は Web、見た目はネイティブ」という組み合わせが、React Native の出発点でした。

## ブリッジという長年の弱点と、New Architecture

初期の React Native は、JavaScript スレッドとネイティブ側を非同期の「ブリッジ」でつなぎ、両者のやり取りを JSON にシリアライズして送っていました。この設計は単純でしたが、スクロールやジェスチャーのように高頻度でやり取りする場面ではボトルネックになり、起動時に全ネイティブモジュールを初期化するため大きなアプリほど起動が遅くなりました。

Meta は 2018 年頃からこの部分の作り直しに取り組みます。JavaScript から C++ のオブジェクトを直接呼べる JSI、C++ で書き直されたレンダラー Fabric、必要になるまでモジュールを読み込まない TurboModules、そしてモバイル向けに最適化された JavaScript エンジン Hermes です。これらをまとめた「New Architecture」は 2024 年 10 月の 0.76 でデフォルトになり、2025 年 10 月の 0.82 では旧アーキテクチャを有効にすること自体ができなくなりました（公式ブログによれば、旧 API のコード削除は次バージョン以降に段階的に行う方針です）。Vol.34 の評価文が Adopt への移動理由として真っ先に挙げているのも、この JSI と Fabric による改善です。

## 誰が、何のために使っているか

React Native の採用は「アプリ全体を書く」使い方と「既存のネイティブアプリに部分的に埋め込む」使い方に大きく分かれます。

前者の代表が Discord です。iOS 版は早くから React Native で、Android については性能への懸念から長く見送っていましたが、Hermes の登場が決め手となり 2022 年に移行しました。2025 年の同社ブログ「Supercharging Discord Mobile」では、大量の絵文字を扱うピッカーを Android の RecyclerView を裏で使うリスト部品に置き換えるなど、ボトルネックだけネイティブ部品で補う手法が紹介されています。

後者の代表が Microsoft です。DevClass の 2024 年の取材で、同社のエンジニアは Office、Outlook、Teams、Xbox などで React Native を使っていると説明し、既存コードベースに新機能を足していく「ブラウンフィールド開発」が中心だと述べています。Windows / macOS 向けの実装も Microsoft 自身が保守しています。また Amazon は Fire TV 向けの Vega OS で React Native ランタイムを OS に組み込み、アプリを React Native で書く形を取っています。

開発環境の面では Expo の存在が大きくなりました。2024 年に公式ドキュメントが「フレームワークなしでも使えるが、多くの開発者は Expo のようなフレームワークを使う方が得をする」と書き換えられ、ビルド、OTA 配信、ネイティブ設定の生成までを Expo に任せるのが標準的な始め方になっています。

## 得るものと失うもの

得るものは明快です。iOS と Android でコードの大部分を共有でき、Web の React と人材・知識を共有でき、Fast Refresh によって変更が即座に画面に反映されます。Thoughtworks も「状態管理には慎重な計画が要るが、Fast Refresh による生産性と、スキルセットを共有できる利点がそのコストを上回る」と書いています。

失うものとして繰り返し語られてきたのは、抽象化の層が一枚増えることです。OS の新機能が出たとき、対応するライブラリが追いつくまで待つか、自分でネイティブモジュールを書く必要があります。結局は Swift / Kotlin が分かる人も必要になり、3 種類の専門性を抱えることになります。依存ライブラリの追随も課題です。公式は旧アーキテクチャを使える最後の版を 0.81（Expo SDK 54）としており、New Architecture に対応していないサードパーティ製ライブラリに依存しているアプリは、その対応を待つか置き換えるかを迫られます。

## 「やめた」事例：Airbnb と Shopify

この技術の評価を語るうえで避けられないのが、2 つの撤退事例です。

1 つ目は 2018 年 6 月の Airbnb です。Gabriel Peal 氏が同社エンジニアリングブログの連載で経緯を書き、そのうちの 1 本「Sunsetting React Native」で、技術的・組織的な理由から React Native をやめてネイティブに注力すると発表しました。大きなアプリでは React Native の初期化に高性能端末でも数秒かかったこと、3 つのプラットフォームすべてに専門家をそろえる難しさ、などが理由です。ただし同じ連載では、社内エンジニアの 63% が「もう一度選べるなら React Native を選ぶ」と回答していたことも紹介されています。Artsy の Ash Furrow 氏のように「これを React Native の失敗と読むのは誤読だ」と反論する声もありました。

2 つ目はもっと新しく、2026 年 9 月の Shopify です。Shopify は 2020 年に「React Native がモバイルの未来だ」と宣言し、5 年かけて全 6 アプリを移行、2025 年の振り返り記事でも成功と総括していました。ところが 2026 年 9 月の記事「Native is now the future of mobile at Shopify」で、Swift と Kotlin への回帰を発表します。理由として挙げたのは性能ではなく、AI コーディングエージェントの進歩です。2 つのプラットフォームで同じ機能を書く手間を AI がかなり肩代わりできるようになり、「同じものを 2 回作らなくて済む」という React Native の最大の利点が薄れた、という説明でした。Shopify 自身は「2020 年の Shopify には React Native が正しく、今の Shopify にはネイティブが正しい」と書いています。同社が保守していた react-native-skia と FlashList は新たな保守者を探し、restyle は 2026 年末にアーカイブされると Simon Willison 氏がまとめています。

この発表には反応が割れました。Pragmatic Engineer の Gergely Orosz 氏は「AI ツールが良くなるにつれ、ネイティブ開発の欠点は消えていく」との見方を示しています。同時に Orosz 氏は、AI エージェントと働く以上コードの検証が欠かせなくなるとも書いています。LinkedIn などでは「React Native が失敗したから離れたわけではない」と、撤退を技術の評価と切り分ける指摘も見られました。なお Shopify は、Swift と Kotlin の実装に共通のビジネスロジックのテストスイートを用意し、両方が同じテストを通ることを出荷条件にしていると説明しています。

## 代替との比較と、Thoughtworks の判断

比較対象として最もよく挙がるのは Google の Flutter です。Flutter は Dart で書き、OS の UI 部品を使わず自前のエンジンで画面を描画します。見た目をプラットフォーム間で完全にそろえやすい反面、OS 標準の部品とは別物になります。比較記事の多くは、市場シェアでは Flutter がやや優勢、採用できる人材の厚さでは JavaScript / React 人口を背景に React Native が有利、とまとめています。JetBrains の Kotlin Multiplatform はビジネスロジックだけを共有して UI は各 OS のネイティブで書く方式で、大企業向けの選択肢として伸びていますが、成熟度ではまだ両者に及ばないという評価が一般的です。

Thoughtworks のラーダーでは、React Native は 2015 年 11 月に Assess、2016 年に Trial と評価された後、約 10 年間掲載されていませんでした。Vol.34 でいきなり Adopt として戻り、「クロスプラットフォームのモバイル開発における既定の選択肢」と位置付けています。理由は、New Architecture によってブリッジのボトルネックと起動速度の問題が解消され、複雑な画面遷移やデータ量の多い処理で大きな性能向上を確認したこと、そして Expo と React を含むエコシステムが成熟・安定したことです。同じ号では React JS も React Compiler を理由に Adopt で再掲されており、その評価文では 2025 年に Linux Foundation の下で設立された React Foundation に Meta、Microsoft、Amazon、Expo、Callstack、Software Mansion、Vercel が参加したことも、長期的な安定性の根拠として挙げられています。

2026 年には、Thoughtworks が「性能と成熟度の問題は解決した」として Adopt に上げた一方、Shopify は「問題は性能ではなく、AI によってコード共有の価値そのものが変わったこと」として撤退を決めました。同じ年に、評価の軸が異なる 2 つの判断が並んだことになります。

## 参考リンク

- Thoughtworks Technology Radar: React Native — [thoughtworks.com/radar/languages-and-frameworks/react-native](https://www.thoughtworks.com/radar/languages-and-frameworks/react-native)
- React Native 0.82 - A New Era（公式ブログ） — [reactnative.dev/blog/…/react-native-0.82](https://reactnative.dev/blog/2025/10/08/react-native-0.82)
- Native is now the future of mobile at Shopify（Shopify Engineering） — [shopify.engineering/back-to-native](https://shopify.engineering/back-to-native)
- Sunsetting React Native（Airbnb Engineering, Gabriel Peal） — [medium.com/airbnb-engineering/…](https://medium.com/airbnb-engineering/1868ba28e30a)
- React Native and why Microsoft uses it for its own cross-platform development（DevClass） — [devclass.com/2024/04/11/react-native-and-why-microsoft-uses-it-for-its-own-cross-platform-development](https://devclass.com/2024/04/11/react-native-and-why-microsoft-uses-it-for-its-own-cross-platform-development)
{% endraw %}
