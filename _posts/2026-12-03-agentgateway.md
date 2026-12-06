---
layout: post
title: "agentgateway"
date: 2026-12-03
vol: "35"
quadrant: "Platforms"
ring: "Assess"
status: "新規"
dates: ["2026-12-03"]
---

{% raw %}
## エージェントの通信は、従来のプロキシの前提に収まらなかった

LLM を呼ぶだけのアプリケーションであれば、API ゲートウェイの前に「トークン数で課金・制限する」機能を足せばおおよそ用が足りました。ところがエージェントが MCP（Model Context Protocol）でツールを呼び、A2A（Agent-to-Agent）で別のエージェントと会話するようになると、通信の性質が変わります。MCP のセッションは長く張られたままになり、1 本の接続の中で「どのツールを誰が呼んだか」を見て認可しなければならず、SSE のストリームの途中でトークン数や最初のトークンまでの時間を測る必要も出てきます。リクエスト単位で振り分けて終わり、という HTTP プロキシの前提とは噛み合いません。

agentgateway は、この噛み合わなさを既存プロキシの拡張ではなく新しいデータプレーンで解こうとするプロジェクトです。Rust で書かれた単一バイナリのプロキシで、LLM 推論、MCP、A2A、通常の HTTP/gRPC を 1 つの経路で扱います。設定は YAML と xDS で受け取り、単体でも Kubernetes 上でも動きます。機能としては、コストやレイテンシに基づくモデルのルーティングとフォールバック、利用額の上限、ガードレール、MCP ツール単位のアクセス制御、OpenTelemetry による観測が並びます。

## Envoy の会社が Envoy を使わなかった経緯

開発元は Solo.io です。Envoy ベースの API ゲートウェイ Gloo で知られ、そのオープンソース版は 2025 年 3 月に kgateway として CNCF Sandbox に入りました。TrueFoundry のレビュー記事によれば、agentgateway のリポジトリが始まったのも同じ 2025 年 3 月です。

Envoy に最も詳しい部類の会社がなぜ Envoy を選ばなかったのかについて、Solo.io の Lin Sun 氏は The Next Platform の取材に「A2A や MCP を支えるために Envoy を再設計する投資には見合わないと判断した」と答えています。同社には、Istio の Ambient Mesh 向けに Envoy で軽量な mTLS プロキシを作ろうとして設定が複雑になりすぎ、Rust で書き直した（ztunnel）という前例がありました。それ以前の AI 対応は、Envoy の横に Go 製のサイドカーを置いて ext_proc で処理を挟む方式で、DEV Community にレビューを書いた spacewander 氏は、この方式の実運用での出来は平凡だったのだろうと推測しています。

その後の動きは速く、2025 年 8 月に Linux Foundation へ寄贈、同年 10 月の kgateway v2.1 で agentgateway がベータとして組み込まれ、Envoy 側の AI 機能は非推奨になりました。2026 年 2 月の kgateway v2.2 では独自のコントローラと CRD を持つようになり、2026 年 6 月には Linux Foundation 傘下の Agentic AI Foundation（AAIF）の 4 番目のホストプロジェクトになっています。Gloo AI Gateway という名前の製品はもう売られておらず、商用版は「Solo Enterprise for agentgateway」に置き換わりました。

## どこで使われているか

公開されている事例は、プラットフォームチームが「社内のエージェントとツールの間に関所を置く」ために採用したものが中心です。

ノルウェー最大の金融グループ DNB の事例では、決済基盤を運用するプラットフォームチームが kagent と組み合わせて導入しました。Slack や IDE から来る利用者とエージェントの間、エージェントと MCP サーバーの間の両方に agentgateway を置き、Microsoft Entra ID の JWT をそのまま伝播させて認可しています。既存の REST API を作り直さずに MCP サーバーとして見せる用途や、LLM へのアクセスを仮想的なモデル名の背後に隠す用途にも使っているとのことです。他の選択肢は、導入方式が侵襲的だったり、自社環境に合わないネットワークスタックを前提にしていたりしたと述べています。

中国の音声 AI 企業 iFLYTEK は 2026 年春からテスト環境で使い始め、3 か月ほどで十数本のプルリクエストを送る側に回りました。同社は比較対象を具体的に挙げていて、Kong や Apache APISIX のような「従来の API ゲートウェイに AI プラグインを足したもの」は MCP のセッションの扱いが合わず、Envoy AI Gateway や Envoy 版 kgateway は拡張の手間が大きく、LLM 専用のプロキシは LLM の境界で止まってしまう、と整理しています。一方で、レイテンシの急上昇の原因究明に半日かかった（原因は自社の MCP サーバーがセッションを長く握っていたこと）、疑問点はソースコードを読んで解決した、といった粗さも率直に書かれています。

ただし、これらの事例記事はどちらもプロジェクトの公式ブログに載ったもので、DNB の記事の執筆者は Solo.io の Lin Sun 氏です。規模を示す数字はどちらにもなく、iFLYTEK は本番投入の前段階です。AAIF は週間ダウンロード数が 10 万から 100 万超に伸びたと公表していますが、これもプロジェクト側の数字です。

## 得るものと失うもの

第三者による検証で評価が高いのは MCP まわりです。spacewander 氏は、複数バックエンドのツールを 1 つの MCP エンドポイントに束ねる多重化、JWT のクレームと MCP の属性を CEL 式で突き合わせる認可を、若いプロジェクトとしては印象的だと書いています。競合である TrueFoundry のレビューも、ツール単位の認可は実際に試して機能したとし、コントローラが 66 秒止まっている間もデータプレーンは配信を続けたこと、ライセンス確認の通信をしないことを利点に挙げました。

その一方で、同じ 2 本の記事が挙げる弱点は次のとおりです。

- MCP セッションの状態がプロセス内に保持されるため、複数インスタンスに分散すると経路が壊れうる（spacewander 氏は「MCP をデフォルトでステートフルにしたのは誤り」と指摘）
- オープンソース版のレート制限はインスタンス単位で、全体で共有する制限や予算管理 UI は商用版の機能
- 予算上限は事後判定で、上限を超えるリクエスト自体は通ってしまう。価格表にないモデルはコストが記録されない
- レスポンスキャッシュがなく、画像生成や音声は単なる HTTP として中継されトークンもコストも追えない
- マイナーリリースがほぼ月次で、v1.6.0 には破壊的変更が 5 件あった
- コミットの大半が Solo.io からで、特定のエンジニア 1 人への集中も大きい

spacewander 氏のレビューは 2025 年 12 月時点のもので、JWKS の定期更新がない、ドキュメントに載っているメトリクスがコードに存在しない、といった指摘のいくつかはその後変わっている可能性があります。TrueFoundry の記事は 2026 年 10 月付で比較的新しいものの、自社製品が有利になる比較表を含みます。性能についても、P99 で 1 ミリ秒未満のオーバーヘッドという数字は Solo.io 自身のベンチマークで、TrueFoundry は検証していないと断っています。

## 代替との位置関係と、評価の割れ方

AI ゲートウェイという分野は選択肢が多く、出自で大きく分かれます。LiteLLM は Python 製で 100 以上のプロバイダに対応し、セルフホストの定番として扱われていますが、今号の Radar では最近のセキュリティ CVE が足かせとして言及されています。Kong や APISIX は既存の API ゲートウェイにプラグインで AI 機能を足す路線、Envoy AI Gateway は Envoy Gateway の上に LLM 向けフィルタを載せる路線で、すでに Kong や Envoy を運用している組織には自然な延長になります。agentgateway はどれとも違い、プロキシそのものを書き直した点が特徴です。TrueFoundry は LiteLLM との違いを「対応範囲の広さ」対「効率」と表現しています。

推す側の言い分は、プロトコルをネイティブに理解するデータプレーンでなければツール単位・セッション単位の統制はできない、Apache 2.0 と財団ガバナンスで特定ベンダーに縛られない、というものです。Linux Foundation への寄贈時には AWS、Cisco、Huawei、IBM、Microsoft、Red Hat などが貢献企業として名を連ねました。

懐疑的な側の論点は 3 つあります。1 つは成熟度で、月次の破壊的変更と、kgateway 利用者が v2.2 で設定移行を強いられた経緯が挙げられます。2 つ目は中立性で、財団に入ってもコミットの出どころは Solo.io に偏っており、複数インスタンスでの運用に必要な機能が商用版に寄っているという指摘です。3 つ目はカテゴリ自体への疑問で、Jimmy Song 氏は AI ゲートウェイ全般について、ホップが 1 つ増えることによる遅延、MCP や A2A といった標準の定着が不透明なこと、小規模な構成には過剰になりうること、既存製品の看板の掛け替えが混じっていることを挙げています。Lin Sun 氏自身も、エージェントメッシュ全体は「まだそこまで来ていない」と認めています。なお、Hacker News や Reddit でのまとまった議論は今回の調査では見つからず、独立した立場からの検証はまだ少ない状態です。

Thoughtworks は Vol.35 で agentgateway を初めて取り上げ、Assess に置きました。評価文が特に注目しているのは Kubernetes 版で、Kubernetes のメトリクスを使って、関連するコンテキストをすでにキャッシュしている GPU レプリカや、実際の GPU 使用率が低いサーバーへリクエストを振り向けられる点です。そのため「セルフホストの推論基盤を運用している組織にとって評価に値する」という限定つきの位置づけになっています。同じ象限の Assess には llm-d や KAITO、Trial には KServe が並んでおり、オープンウェイトモデルを自前で動かす流れ（今号のテーマの 1 つ「フロンティアモデルの先へ」）の中の部品として見られていることが分かります。

## 参考リンク

- [Thoughtworks Technology Radar: agentgateway](https://www.thoughtworks.com/radar/platforms/agentgateway)
- [agentgateway 公式サイト](https://agentgateway.dev/)
- [Agentgateway review: a feature-rich new AI gateway（spacewander, DEV Community）](https://dev.to/spacewander/agentgateway-review-a-feature-rich-new-ai-gateway-53lm)
- [agentgateway (formerly Gloo AI Gateway): an honest review（TrueFoundry）](https://www.truefoundry.com/blog/agentgateway-formerly-gloo-ai-gateway-an-honest-review-of-solo-ios-ai-gateway)
- [Linux Foundation Brings Solo.io's Gateway Into The Agentic AI Fold（The Next Platform）](https://www.nextplatform.com/2025/09/02/linux-foundation-brings-solo-ios-gateway-into-the-agentic-ai-fold/)
{% endraw %}
