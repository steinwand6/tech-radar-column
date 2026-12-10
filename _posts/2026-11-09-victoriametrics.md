---
layout: post
title: "VictoriaMetrics"
date: 2026-11-09
vol: "35"
quadrant: "Platforms"
ring: "Adopt"
status: ""
dates: ["2026-11-09"]
---

{% raw %}
## Prometheus の「その先」をどうするか

2012 年に SoundCloud で生まれ、2016 年に CNCF の 2 番目のプロジェクトとなった Prometheus は、Kubernetes 時代のメトリクス監視の事実上の標準になりました。ただ Prometheus は、もともと 1 台のサーバーがローカルディスクに時系列データを持つ設計です。長期保存、冗長化、複数クラスタの横断クエリ、そして数百万〜数千万のアクティブ系列を抱える高カーディナリティなワークロードは、本体の守備範囲の外にあります。そこで「Prometheus の remote write の受け皿」として、Improbable 発の Thanos、Weaveworks 発の Cortex、その Cortex から Grafana Labs が 2022 年にフォークした Mimir といった選択肢が生まれました。

VictoriaMetrics もこの流れから出てきた時系列データベースです。共同創業者の Aliaksandr Valialkin 氏（Go の高速 HTTP ライブラリ fasthttp の作者として知られています）は、前職で Prometheus のスケーラビリティの壁にぶつかり、ClickHouse の列指向アーキテクチャを調べて「あの設計で Prometheus 的な監視システムを作れないか」と考えたことが出発点だった、とインタビューで語られています。2018 年にウクライナで会社が立ち上がり、2019 年にオープンソース化されました（Apache 2.0）。現在は米国に本社を置き、外部資金に頼らないブートストラップ型の経営で知られています。


## 何が違うのか

設計上の特徴は大きく 2 つあります。1 つは、データの置き場所に S3 などのオブジェクトストレージではなくブロックストレージ（ローカルディスクや EBS）を使うことです。Thanos や Mimir がオブジェクトストレージ前提で、キャッシュ層やコンパクタなど多くのコンポーネントを抱えるのに対し、VictoriaMetrics は単一バイナリのシングルノード版と、書き込み（vminsert）・読み出し（vmselect）・保存（vmstorage）の 3 コンポーネントに分かれたクラスタ版の 2 形態に絞っています。周辺には収集エージェントの vmagent、ルール評価の vmalert、Kubernetes 用の Operator が揃い、Prometheus の remote write、PromQL 互換 API、OpenTelemetry の取り込みに対応しているため、既存の計装や Grafana ダッシュボードを大きく変えずに差し替えられます。

もう 1 つは、問い合わせ言語に PromQL を拡張した MetricsQL を採用していることです。PromQL の使いにくい挙動（range 関数の外挿など）を意図的に変えており、ここが後で触れる評価の分かれ目になります。


## どんなチームが使っているか

公開事例を見ると、「Prometheus が重くなった中〜大規模の自前運用チーム」が典型です。プレゼンテーションツールの Prezi は、約 500 万アクティブ系列で老朽化した Prometheus 基盤の置き換えを検討しました。InfoQ の記事によると、マネージドサービスは高すぎるとして除外し、Thanos、Cortex/Mimir、VictoriaMetrics を比べた上で、シンプルさとコストを理由に VictoriaMetrics を選んでいます。PoC では Prometheus でタイムアウトしていた重いクエリが 3〜7 秒で返り、ストレージ約 70%、メモリ約 60% の削減、移行後のコストは約 30% 減と報告されています。

データベース監視ツールの Percona Monitoring and Management（PMM）は、2020 年のバージョン 2.12 で内部の時系列ストアを Prometheus から VictoriaMetrics に置き換えました。Percona のブログでは、ファイアウォール越しにクライアント側からメトリクスを push できること、リソース使用量の少なさ、MetricsQL の表現力が理由に挙げられています。このほか公式の事例集には Roblox、Criteo、Wix、Zomato などが並び、Wix は「マルチノードで部分的にデータが欠けて誤アラートが出るより、きれいに落ちる方がよい」という観点を評価した、と紹介されています。

Thoughtworks 自身も、Vol.35 の評価文で「あるプロジェクトでは VictoriaMetrics のクラスタが毎秒 500 万サンプル、メトリクスあたり 20〜30 ラベルを処理している」と書いています。


## 得るものと失うもの

得るものとしてよく挙がるのは、リソース効率と運用の単純さです。VictoriaMetrics 社が 2022 年に公開した Mimir との比較ベンチマーク（同一ハードウェア、約 550 万アクティブ系列で 24 時間）では、CPU 約 1.7 分の 1、メモリ約 5 分の 1、ディスクも大幅に少ないという結果でした。ただしこれはベンダー自身による測定で、記事中でも「Mimir のコンパクションが 24 時間では完了していない」「range クエリは試していない」「レプリケーション係数が異なる」といった留保を自ら挙げ、「100% 客観的なベンチマークはない」と書いています。

失うもの、あるいは注意点として語られるのは次のような点です。

- PromQL との完全互換ではないこと。Prometheus の共同作者 Julius Volz 氏の PromLabs による互換性テストでは、2021 年 10 月時点で VictoriaMetrics は 74% の合格率で、Thanos は全件合格でした。VictoriaMetrics の Roman Khavronenko 氏は「VictoriaMetrics は 100% PromQL 互換ではないし、今後もそうならない」と明言し、差分の多くは意図的な設計判断だと説明しています
- open core モデルであること。ダウンサンプリング、テナントごとの保持期間、自動バックアップなどは有償の Enterprise 版の機能です
- クラスタのレプリケーションの扱い。公式ドキュメントは、レプリケーション係数 N を維持するには最低 2N−1 台の vmstorage が必要で、レプリケーションは災害対策の代わりにならないと注意しています。Prezi も当初のマルチ AZ クラスタ構成が AZ 間通信費で高くつき、AZ ごとのシングルノード 2 台構成に組み替えています
- 単一企業が主導するプロジェクトで、CNCF のようなベンダー中立の統治下にないこと。比較記事の中には、独自のストレージ形式によるロックインを懸念点に挙げるものもあります

## 評価はどう分かれているか

推す側の言い分は「同じ仕事を少ない部品と少ないリソースでこなせる」に集約されます。Thanos はサイドカーやストアゲートウェイ、コンパクタ、Mimir はさらに多くのマイクロサービスとキャッシュを抱えるのに対し、VictoriaMetrics はシングルノードで足りる規模が広く、足りなくなっても 3 コンポーネントで済む、という主張です。Prezi が InfoQ に語った「シンプルさ」もこの文脈にあります。

懐疑的な側は、互換性とエコシステムの中心からの距離を問題にします。Thanos は既存の Prometheus に重ねていく形で段階的に導入でき、PromQL もそのまま動きます。Mimir は Grafana Labs の製品群と統合され、マルチテナンシーが最初から組み込まれています。Prezi の記事に寄せられた Reddit の議論では、remote write 中心の構成だと遅延が増え、ルール評価が中央に集まるため取り込みが滞ったときにアラートが壊れうる、という指摘も出ていました（一方で、ステートレスなエージェントの方がスケールしやすく保守も楽だという反論もあり、好みの問題として紹介されています）。比較記事では「段階移行のしやすさなら Thanos、運用の単純さなら VictoriaMetrics、厳密なマルチテナンシーなら Mimir」という整理がよく見られます。

Thoughtworks は 2022 年の Trial 時点で、高カーディナリティへの強さ、Operator によるセルフサービス監視、中央サーバーが落ちても収集を続けられるコンポーネント構成を評価しつつ、「変化の速い領域なので Cortex や Thanos も注視すべき」と書いていました。4 年後の Vol.35 では「大規模な自前運用のオブザーバビリティ基盤にとって信頼できる選択肢に成熟した」として Adopt に上げています。理由に挙げているのは、Prometheus では厳しい大量・高カーディナリティのワークロードをさばけること、OpenTelemetry・Prometheus API・remote write に対応していて既存の計装を捨てずに導入できること、保持期間・カーディナリティ・コストが課題になった基盤に向くことです。同じ号では姉妹プロダクトのログ基盤 VictoriaLogs も Trial に入っています。

裏返すと、Thoughtworks の推奨は「自前で運用する大規模基盤」に限定された文脈のものです。Prometheus 単体で足りる規模や、マネージドサービスで済ませる組織に向けた評価ではない点は、評価文の書きぶりからも読み取れます。

## 参考リンク

- Thoughtworks Technology Radar Vol.35 — VictoriaMetrics: [thoughtworks.com/radar/platforms/victoriametrics](https://www.thoughtworks.com/radar/platforms/victoriametrics)
- VictoriaMetrics 公式ドキュメント（事例集）: [docs.victoriametrics.com/victoriametrics/casestudies](https://docs.victoriametrics.com/victoriametrics/casestudies/)
- InfoQ「Prezi の Prometheus から VictoriaMetrics への移行」: [infoq.com/news/2025/02/prezi-prometheus-victoriametrics](https://www.infoq.com/news/2025/02/prezi-prometheus-victoriametrics)
- VictoriaMetrics Blog「Grafana Mimir and VictoriaMetrics: performance tests」: [victoriametrics.com/blog/mimir-benchmark](https://victoriametrics.com/blog/mimir-benchmark/)
- PromLabs「PromQL vendor compatibility round three」: [promlabs.com/blog/…/promql-vendor-compatibility-round-three](https://promlabs.com/blog/2021/10/14/promql-vendor-compatibility-round-three)
{% endraw %}
