---
layout: post
title: "Chaos Mesh"
date: 2026-12-08
vol: "35"
quadrant: "Tools"
ring: "Trial"
status: "新規"
dates: ["2026-12-08"]
---

{% raw %}
## 分散データベースのテストから生まれた道具

分散システムの障害は、単体テストや結合テストではほとんど再現できません。ノード間のネットワークが片方向だけ切れる、ディスクの書き込みが数秒遅れる、時計が飛ぶ、といった状況は、実際に起こしてみないと振る舞いが分からないからです。Netflix が 2010 年代前半に Chaos Monkey で広めた「本番でわざと壊す」という発想は、この問題への一つの答えでしたが、Chaos Monkey ができるのは仮想マシンのインスタンスを無作為に落とすことだけで、Spinnaker に依存し、Kubernetes が主流になった後の環境には合いませんでした。

Chaos Mesh は、分散 SQL データベース TiDB を開発する PingCAP が、自社製品を検証するために作った社内のテスト基盤を前身としています。PingCAP は Kubernetes 上で数百の TiDB クラスターを動かしながら障害注入を繰り返しており、その仕組みを TiDB 専用ではない汎用ツールとして切り出したものが 2019 年の暮れに公開されました。2020 年 7 月に CNCF の Sandbox プロジェクトとなり、同年 10 月に 1.0 が出て、2022 年 2 月には Incubating に昇格しています。昇格時点で CNCF が挙げた数字は、GitHub スター 4,500、60 以上の組織から 125 人超のコントリビューター、採用組織 50 以上というものでした。

## 障害を Kubernetes のリソースとして書く

最大の特徴は、障害の定義を Kubernetes のカスタムリソース（CRD）として書く点です。`PodChaos`、`NetworkChaos`、`IOChaos`、`StressChaos`、`TimeChaos`、`DNSChaos`、`HTTPChaos`、`JVMChaos` といった種類ごとのリソースがあり、ラベルセレクターで対象の Pod を絞り、期間や割合を YAML で指定して `kubectl apply` すれば実験が始まります。実験が YAML であるということは、Git で管理でき、レビューでき、CI や GitOps のパイプラインにそのまま載るということです。NetEase Fuxi の QA エンジニアは CNCF の発表の中で「CRD の上に作られていること自体が出発点として有利だ」と述べています。

構成は三つの部品からなります。Web UI と API を提供する Chaos Dashboard、実験のスケジュールと管理を担う Chaos Controller Manager、そして各ノードに DaemonSet として常駐し、対象 Pod の名前空間に入り込んでネットワークデバイスやファイルシステム、カーネルに実際に手を加える Chaos Daemon です。2.0 以降は複数の実験と状態確認を順番や並列に組み合わせる Workflow、cron 形式で繰り返す Schedule が加わり、Kubernetes の外にある物理マシンや仮想マシンに障害を入れる Chaosd、AWS や GCP の API を通じてインスタンスを止める種類の実験も用意されました。PingCAP 創業時のメンバーは InfoQ の取材に対し、依存しているのは Kubernetes API と Linux カーネルの基本機能だけだと説明しています。

## 誰が何に使っているか

公式の ADOPTERS.md を読むと、利用者に二つの系統があることが分かります。一つはデータベースやミドルウェアの開発元で、製品そのものの正しさを検証するために使っています。PingCAP は Chaos Mesh の上に TiPocket という自動テスト基盤を作り、DataStax は AstraDB を検証する分散テストツール Fallout に組み込み、Percona は Kubernetes Operator のテストに、RabbitMQ はネットワーク遅延下での挙動の調査に、GreptimeDB は分散クラスターの可用性の確認に使っています。認可データベース SpiceDB を作る Authzed は `TimeChaos` で時刻をずらし、時計に依存する整合性の検証を行っています。Apache APISIX のチームは、通常の CI では拾えない本番特有の状況を再現するために Chaos Mesh を CI に組み込んだと自ら記事にしています。

もう一つは、サービスを運用する側の企業です。ByteDance は社内のカオスエンジニアリング基盤の障害注入エンジンとして採用し、Tencent はオンラインゲームの障害分離とサービス縮退の検証に、保険の Prudential は SRE のツール群の一つとして Java のマイクロサービス基盤での計画的な障害演習に使っています。中国の電気自動車メーカー Xpeng は、ローリングアップデートの検証や MQTT の試験に加えて、車載システム向けに不安定な 4G 回線を模擬する用途を挙げており、同社のエンジニアは「テストのコスト削減にも役立っている」と語っています。クラウド事業者では Microsoft が Azure Chaos Studio に Chaos Mesh を組み込み、AKS クラスターへの障害注入の実体として使っています。

利用者の一覧に中国企業とデータベース関連の企業が多いのは、出自をそのまま反映したものと言えます。

## 強い権限という前提

Chaos Mesh が実現している障害注入の深さは、Chaos Daemon が既定で特権コンテナとして動くことと引き換えです。他の Pod のネットワーク名前空間やファイルシステムに入り込める常駐プロセスが全ノードにいる、という状態を受け入れる必要があります。

この前提が現実の問題になったのが 2025 年 9 月です。JFrog のセキュリティ研究チームが「Chaotic Deputy」と名付けた 4 件の脆弱性（CVE-2025-59358〜59361）を公表しました。Controller Manager が既定で有効にしていたデバッグ用の GraphQL サーバーに認証がなく、クラスター内のネットワークに届く相手なら、権限のない Pod からでも問い合わせができました。さらに 3 件は入力をそのままシェルコマンドに連結する OS コマンドインジェクションで、CVSS は 9.8 です。JFrog の説明によれば、これらを組み合わせると Chaos Daemon 経由で他の Pod のサービスアカウントトークンを盗み出し、クラスター全体の乗っ取りに至ります。Azure Chaos Studio も影響を受けるものとして名指しされました。報告は 2025 年 5 月、修正版の 2.7.3 が出たのは 8 月です。JFrog はこの記事で、カオスエンジニアリングのツールは障害を起こすために広い権限を持つよう設計されており、一つの欠陥がクラスター全体の侵害に直結すると指摘しています。

運用面の不満も記録されています。競合である Gremlin が公開している比較記事は、自社に有利な立場からの記述である点を割り引く必要がありますが、アドホックな実験は止めるか期間を指定しない限り走り続けること、スケジュールには追加の YAML が必要なこと、Dashboard に入れる人なら誰でもクラスター全体に実験を仕掛けられることを弱点として挙げ、「より安全な既定値」が課題だと評しています。Mattermost の技術ブログに載った入門記事でも、cron の設定が最も難しい部分だったこと、コンテナランタイムに合わせて Daemon の設定を変える必要があること、そして Chaos Mesh は対象が本番かどうかを知らないという注意が書かれています。PingCAP 自身も、クラスターごとに Chaos Mesh を入れる必要があり複数クラスターをまとめて扱えないことを過去の記事で認めていました。

## 代替との位置関係

オープンソースで最もよく比べられるのは、同じく CNCF Incubating の LitmusChaos です。Litmus は実験を共有する ChaosHub と、実験中にサービスの健全性を判定するプローブの仕組みを持ち、複数ステップのシナリオを組みやすいとされます。一方で学習コストが高いという評価が複数の比較記事に共通しており、Chaos Mesh は障害の種類の深さと UI の取っつきやすさで選ばれる、という整理が一般的です。Litmus の開発元は 2022 年に Harness に買収され、商用版が Harness のプラットフォームに組み込まれました。インドの EC 大手 Flipkart は、大型セールに備えたマルチテナントのカオス基盤を Litmus で構築した事例を CNCF で公開しています。

商用の Gremlin は、Kubernetes に限らず Linux や Windows のホストも対象にでき、信頼性スコアや推奨シナリオ、監査向けの機能、サポートを売りにしています。クラウド事業者も AWS Fault Injection Service や Azure Chaos Studio を自前で提供しており、後者が内部で Chaos Mesh を使っていることは先に触れたとおりです。CLI で実験を記述する Chaos Toolkit は、Gremlin の比較記事では「すぐ使える製品というより、その上に組み立てる枠組み」と位置づけられています。

## カオスエンジニアリング自体の広がり方

ツールの評価とは別に、カオスエンジニアリングという実践そのものがどこまで根づいているかについては見方が分かれます。Gremlin が 2021 年に 400 人超を対象に行った調査では、開発・テスト環境で実験したことがある人が 63% だったのに対し、本番で実施した人は 34%、一度も実施したことがない人が 40% でした。The New Stack はこの数字を紹介しつつ、回答者が自発的に集まった標本である以上、市場全体ではもっと低いだろうと書いています。ステージングは本番と同じにならないので本番でやらなければ意味が薄い、という主張と、まず非本番環境から始めるべきだという AWS のガイダンスのような立場は、今も並立しています。Chaos Mesh の採用事例に、製品を出荷前に検証するデータベースベンダーが多いことは、本番での実験よりもテスト工程での障害注入として定着している面を示しています。

## Thoughtworks の判断

Thoughtworks は 2026 年 11 月の Vol.35 で Chaos Mesh を Tools 象限の Trial に置きました。Radar に載るのはこれが初めてで、手法としての「Chaos Engineering」が 2019 年に取り上げられて以来、具体的なツールとしての登場です。評価文は、障害を宣言的なカスタムリソースとして定義することで使い慣れた道具でバージョン管理できる点、障害シナリオの幅広さ、再現性と影響範囲の制御を挙げ、大規模に繰り返し自動で回すテストに向くとしています。特に、GPU を密に積んだ AI 基盤は耐障害性の検証が難しい一方で重要であり、そうした環境にも適するという点に触れているのが今号らしいところです。大規模な学習ジョブが途中で何度も失敗することは学術的なサーベイでも報告されており、GPU クラスター向けの障害注入を扱う講演や書籍も出てきていますが、Chaos Mesh 自体の公式ドキュメントに GPU 固有の障害種別は見当たらず、この用途はまだ既存の障害種別を組み合わせて対応している段階です。

## 参考リンク

- [Chaos Mesh — Thoughtworks Technology Radar](https://www.thoughtworks.com/radar/tools/chaos-mesh)
- [Chaos Mesh 公式ドキュメント](https://chaos-mesh.org/docs/)
- [Chaos Mesh moves to the CNCF Incubator — CNCF](https://www.cncf.io/blog/2022/02/16/chaos-mesh-moves-to-the-cncf-incubator/)
- [Chaotic Deputy: Critical vulnerabilities in Chaos Mesh lead to Kubernetes cluster takeover — JFrog](https://jfrog.com/blog/chaotic-deputy-critical-vulnerabilities-in-chaos-mesh-lead-to-kubernetes-cluster-takeover)
- [Comparing Chaos Engineering tools — Gremlin](https://www.gremlin.com/community/tutorials/chaos-engineering-tools-comparison)
{% endraw %}
