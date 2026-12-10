---
layout: post
title: "Server-driven UI"
date: 2026-10-11
vol: "34"
quadrant: "Techniques"
ring: "Trial"
status: ""
dates: ["2026-10-11"]
---

{% raw %}
## アプリストアの審査を待たずに画面を変えたい

Web なら、サーバーにデプロイした瞬間に全ユーザーの画面が変わります。ネイティブのモバイルアプリはそうはいきません。ビルドしてストア審査に出し、通ったあともユーザーがアップデートするまで古い画面が残ります。Shopify の Shop App チームは 2022 年のブログで、週 1 回のリリースサイクルのせいで実験を始められる頻度が限られ、クライアント側の修正がユーザーに届くまで最大 1 週間かかっていたと書いています。

Server-driven UI（SDUI）はこの制約への対処として広まった手法です。アプリには「セクション」「レイアウト」「アクション」といった汎用部品と、それを描画するレンダラーだけを入れておきます。どの部品をどの順に並べ、タップしたら何が起きるかは、サーバーが JSON や GraphQL のレスポンスで指定します。発想そのものは新しくありません。HTML がまさに「サーバーが画面構造を送る」仕組みであり、2021 年の Hacker News でも「HTML を独自に作り直しているだけでは」という反応が多く出ました。違いは、描画をネイティブ部品で行うので WebView の性能や操作感の問題を避けられる点です。

## Airbnb、Lyft、Reddit の事例

この手法を有名にしたのは、Airbnb が 2021 年 6 月に技術ブログで公開した Ghost Platform です。InfoQ の解説によれば、画面のレイアウト、セクションの並び、各セクションに表示するデータ、ユーザー操作に対するアクションまでを、Web・iOS・Android 共通の 1 つのバックエンドレスポンスで決めます。スキーマは「セクション（関連する UI 部品のまとまり）」「スクリーン（セクションの配置と表示形式）」「アクション（操作への応答）」の 3 要素で構成され、その下で GraphQL ベースのデータ層 Viaduct が各プラットフォームに型付きのモデルを提供しています。

Lyft は 2023 年に、自転車・スクーター事業の SDUI 移行の経緯を公開しました。2018 年にドックレススクーターを始めた頃、アプリはデータベースのモデルをほぼそのまま受け取っていました。電動自転車を追加したときに車種ごとに画面を切り替える enum を足し、事業が複雑になるにつれてサーバー主導の構成に移っていったという流れです。記事では、出荷を速めることに加えて、機能開発の人員配置を柔軟にすることも狙いに挙げています。

Reddit は 2023 年にフィード基盤を作り直しました。InfoQ によれば、以前の API はすべての投稿タイプの全属性を含む大きなオブジェクトを返していましたが、新設計ではサーバーが「描画すべき UI 要素」を汎用セルのグループとして送ります。クライアントは投稿タイプごとの表示方法を知る必要がなくなり、不要なデータを削ったことも効いて、ホームフィードの読み込みは 12% 速くなったと報告されています。ほかにも、DoorDash が 2021 年に汎用の SDUI コンポーネントで開発速度を上げた事例を公開しており、Yandex は DivKit、Cash App は Redwood というフレームワークをオープンソースで出しています。

規模感の目安として、Google の Vipin Singh が 2026 年 7 月に公開したプレプリントがあります。DivKit、Redwood、Lona、EnsembleUI、Spotify の HubFramework の 5 つのエンジンについて 1,966 件のコミットを分析し、スキーマ変更の約 67.7% が「純粋な追加」だったと報告しています。古いクライアントを壊さない方向での拡張が、この分野の基本動作になっていることがうかがえます。

## 速さと引き換えに背負うもの

得られるものははっきりしています。ストア審査を通さずに画面構成を変えられ、A/B テストをサーバー側だけで回せ、複数プラットフォームの表示をそろえやすくなります。

代わりに背負うものもあります。まず、古いアプリのバージョンが残り続けることです。サーバーが新しい部品を送っても、古いクライアントはその部品を知りません。Shopify は、各セクションにクライアント側のデフォルトレイアウトを持たせ、知らない型が来たらそれで描くことで対応しました。こうした後方互換の設計を、部品を追加するたびに考える必要があります。次に、デバッグの難しさです。表示のロジックがクライアントとサーバーにまたがるため、画面がおかしいときにどちらが原因かを切り分けにくくなる、と複数の解説記事が指摘しています。先のプレプリントでも、BFF（Backend for Frontend）の肥大化とアクセシビリティ対応の対応付けが分野横断の課題として挙がっています。

Thoughtworks 自身も、2022 年 3 月の初掲載時に「恐ろしく設定過剰な混乱」を見てきたと書き、すべての UI 開発に勧めるものではないとしていました。設定項目を増やし続けると、事実上の独自プログラミング言語をサーバーとクライアントの両方で保守することになります。Hacker News では「気をつけないと Lotus Notes を再発明する」というコメントもありました。

プラットフォーム規約の制約もあります。Apple の App Store Review Guideline 2.5.2 は、アプリの機能を追加・変更するコードのダウンロードと実行を禁じています。レイアウトやデータを差し替えるだけの SDUI は一般に問題ないとされますが、サーバーから送ったロジックで新機能を足し始めると、規約の境界に近づきます。

## 懐疑論と、Thoughtworks が Trial に戻した理由

2021 年に Airbnb の記事が Hacker News に載ったとき、反応は割れました。「エンジニアが自分の興味と履歴書のためにやっているだけ」「価格で並べ替える機能を先に作るべき」という辛辣な声があり、カタログ的なアプリには向くが複雑な操作のあるアプリには向かない、という指摘もありました。PWA や React Native を使えばこの境界の複雑さ自体が要らない、という意見も出ています。一方で、すべてをネイティブで描くので性能を犠牲にしないことや、フロントエンドの専門家ではないドメインのエンジニアが UI を増やせることを評価する声もありました。

似た目的の代替手段もいくつかあります。React Native や Expo の OTA アップデートは JavaScript ごと差し替える方式で、Microsoft の CodePush（App Center の一部）は 2025 年に提供を終えました。Basecamp の Hotwire Native や Phoenix の LiveView Native は、Web の仕組みをネイティブアプリに寄せる方向から同じ問題に取り組んでいます。SDUI は、描画を完全にネイティブに保ったまま画面構成だけを遠隔で変える、という位置づけです。

Thoughtworks の判断は揺れてきました。2022 年 3 月（Vol.26）に Trial で載せたあと、同年 10 月（Vol.27）には Assess に下げています。フレームワークを作り保守する投資は大きく、説得力のあるビジネス上の理由が要る、というのがその理由でした。Vol.34 で Trial に戻した理由として挙げているのは、Airbnb や Lyft のパターンが知られて以前の独自フレームワークほど複雑ではなくなったこと、そして実際に本番までの道のりを短くできているチームが増えていることです。それでも大規模アプリでの投資には強いビジネス上の理由と規律が要り、保守が難しくなる「god-protocol」を作らないよう注意すること、そしてアプリ全体ではなく変化の激しい領域に絞って使うことを条件として添えています。

## 参考リンク

- Thoughtworks Technology Radar: Server-driven UI — [thoughtworks.com/radar/techniques/server-driven-ui](https://www.thoughtworks.com/radar/techniques/server-driven-ui)
- Airbnb Tech Blog: A Deep Dive into Airbnb's Server-Driven UI System — [medium.com/airbnb-engineering](https://medium.com/airbnb-engineering/a-deep-dive-into-airbnbs-server-driven-ui-system-842244c5f5)（Hacker News での議論: [news.ycombinator.com/item?id=27707423](https://news.ycombinator.com/item?id=27707423)）
- Shopify Engineering: Server-Driven UI in Shop App — [shopify.engineering/server-driven-ui-in-shop-app](https://shopify.engineering/server-driven-ui-in-shop-app)
- InfoQ: Reddit Adopts Server-Driven UI for Its New Feed Architecture — [infoq.com/news/2023/09/reddit-feed-server-driven-ui](https://www.infoq.com/news/2023/09/reddit-feed-server-driven-ui/)
- Lyft Engineering: The Journey to Server Driven UI At Lyft Bikes and Scooters — [eng.lyft.com](https://eng.lyft.com/the-journey-to-server-driven-ui-at-lyft-bikes-and-scooters-c19264a0378e)
{% endraw %}
