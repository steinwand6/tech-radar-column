---
layout: post
title: "VictoriaLogs"
date: 2026-12-26
vol: "35"
quadrant: "Platforms"
ring: "Trial"
status: "新規"
dates: ["2026-12-26"]
---

{% raw %}
ログ基盤を自前で運用するチームは、長く二つの選択肢の間で悩んできました。Elasticsearch は何でも速く検索できますが、全文の索引を作るために CPU もメモリもディスクも大量に使います。Grafana Loki は索引をラベルだけに絞って安く貯められますが、ラベルで絞り込めない検索は、該当するログを端から読むことになります。VictoriaLogs は、この二つへの不満から生まれたログ専用のデータベースです。開発元は時系列データベース VictoriaMetrics の会社で、共同創業者で CTO の Aliaksandr Valialkin は 2023 年 6 月の初公開時、Hacker News で Elasticsearch と Loki を名指しし、運用の難しさ、使いにくいクエリ言語、資源消費の大きさを開発の動機に挙げました。

## 列に分けて、読まずに済ませる

下敷きにしたのは分析用データベース ClickHouse の設計です。受け取ったログをフィールドごとの列に分け、圧縮して保存します。検索時は必要な列だけを読み、ブルームフィルターを使って「この語は絶対に含まれない」と分かるブロックを飛ばします。全文索引は作らず、列の圧縮と読み飛ばしで速さを稼ぐ考え方です。

ClickHouse と違い、テーブル定義は要りません。どんなフィールドが来ても自動で列になります。`trace_id` や `user_id` のように値の種類が非常に多い項目は、Loki ではラベルにすると性能を落とす原因になりますが、VictoriaLogs では普通のフィールドとして検索できます。クエリには、パイプで処理をつなぐ独自言語 LogsQL を使います。

本番向けとされた v1.0.0 は 2024 年 11 月に出ました。翌 2025 年春には、複数台に分散するクラスター版も加わっています。ライセンスは Apache 2.0 です。

## 27 台を 1 台に、という投稿

よく引用されるのが、fukawi2 と名乗る利用者による 2025 年 5 月の Mastodon 投稿です。27 ノード、約 588 CPU コア、メモリ 4,656GB の Elasticsearch クラスターを、8 コア、64GB の VictoriaLogs 1 台に置き換えるという内容で、公式の FAQ からもリンクされています。ただし、書かれたのは直近 1 時間に 1 億件のログを送り込んだ段階でした。1 か月分たまったらどうかと問われた本人は「時間がたてば分かる」と答え、資源を 4 倍にしても年に 10 万ドル近く安いとも述べています。移行を終えた後の報告ではない点には注意が要ります。

継続利用の声もあります。2025 年 8 月の Hacker News では nklmilojevic が、Loki と、ClickHouse に Vector を組み合わせた自作の仕組みの両方から移ったと書きました。1 日に 4 億 2,800 万件、625GB を、8 vCPU、メモリ 16GB の 1 台で受けているそうです。これには camel_gopher が、その量にしては資源を使いすぎに見えると返し、比較対象に ClickHouse を挙げています。同じ数字でも、何と比べるかで評価が変わる例です。

機械学習基盤の TrueFoundry は、約 500GB、7 日分のログで Loki と比較しました。まれな文字列を探す検索は Loki の 12 秒に対して約 0.9 秒、ディスク使用量は 501GiB に対して 318GiB で、同社は取り込み量が多く開発者がよく検索するクラスターの標準を VictoriaLogs に切り替えています。一方で、ラベルを起点にした検索が中心で Grafana との密な統合を重視するなら Loki は優れた選択肢だとも書いています。

小さな環境での人気も目立ちます。Lobsters では algernon が、2014 年製の Mac Mini（メモリ 4GB、HDD）で 1 日約 500 万行を取り込み、24 時間程度の範囲ならたいてい 3〜4 秒で結果が返ると報告しました。

## 開発元のベンチマークが示す得手不得手

VictoriaMetrics は 2026 年 10 月、同じ大きさのマシン 1 台ずつで 6 製品を比べた結果と手順を公開しました。自社による測定で、しかも同社が認めるとおり、VictoriaLogs の得意な構造化ログが題材です。それでも、負けている項目が載っているため、設計の違いを読み取る材料になります。

取り込み速度の首位は毎秒 13 万 9 千行の Loki で、VictoriaLogs は 12 万行でした。フィールドに分解する手間のぶん、CPU も多く使います。その代わりディスクは Loki が 1.8 倍、Elasticsearch が 5 倍近くを必要とし、1 時間分のログから全アプリの HTTP 500 応答を数える処理は、Loki の 137 秒に対して 0.27 秒で終わりました。

Elasticsearch との比較は五分に近い内容です。よく出てくる単語を含む行の集計は、Elasticsearch の 0.07 秒に対して VictoriaLogs は 6.7 秒かかりました。全文索引を持たない代償です。逆に、二つの単語が並ぶ語句の検索やパーセンタイルの計算では VictoriaLogs が上回っています。古いアプリやネットワーク機器の平文ログでは利点が小さくなることも、同社自身が書いています。

## ローカルディスクという賭け

最も大きな分かれ目は保存先です。VictoriaLogs はデータをローカルのファイルシステムに置きます。S3 などのオブジェクトストレージへの対応は 2023 年の公開当初から予定に入っていましたが、2026 年 12 月下旬の時点でもロードマップに残ったままです。

ログを 7 年以上保管する手段を比べた 2026 年 5 月のブログ記事（blog.none.at）は、短期の運用向けとしては「印象的」と評価しながら、膨大なローカルストレージが必要になるとして候補から外しました。Valialkin の反論は、ログはよく圧縮できるのでブロックストレージでも費用差は大きくなく、S3 への依存はたいていの構成では不要だ、というものです。両方を使い分ける例もあり、EKS 上の環境を Loki から移した Gideon Warui は、直近 7 日分だけを VictoriaLogs に置き、長期保管分は Vector から S3 へ直接送っています。

可用性の考え方も独特です。クラスター版はログを各ノードに振り分けるだけで、複製は作りません。保存ノードが一つでも落ちると、取り込みは続きますが、検索は既定でエラーを返します。不完全な結果を黙って見せないための仕様です。検索も止めたくない場合は、独立したクラスターを二つ用意し、両方に同じログを送ります。公式ドキュメントは、自動復旧を備えた「魔法のような」仕組みは壊れたときに直せないと主張していますが、ノード故障時の自動復旧を当然と考えるチームには、手作業の多い設計に映るでしょう。

このほか、LogsQL は独自言語なので、Loki や Elasticsearch から移るにはダッシュボードと警告ルールの書き換えが必要です。取り込み側は Elasticsearch や Loki、OpenTelemetry などの形式をそのまま受け取れるため、送る側の変更は比較的軽く済みます。画面については、Hacker News の UncleFullstack が API を絶賛する一方で、付属の UI は「ひどい」と書きました。TrueFoundry も、周辺ツールや組み込みの連携が少ないことを弱点に挙げています。

## 競合も同じ方向へ

Loki 側も変わりつつあります。Grafana Labs は 2026 年の GrafanaCON で、ログを列に分けて保存する新形式 DataObjects を紹介し、分析的なクエリでは読み取り量が 20 分の 1、速度が 10 倍になると説明しました。すべてのクエリが速くなるわけではない、との断り付きです。Elasticsearch にもログ向けの省容量モード LogsDB があります。列指向でログを持つという発想自体は、VictoriaLogs だけのものではなくなりました。メトリクスやトレースも一つの画面で扱いたい場合は、ClickHouse を土台にした SigNoz や ClickStack が比較対象になります。

Thoughtworks は 2026 年 11 月の Vol.35 で VictoriaLogs を初めて取り上げ、Trial に置きました。AI クラウド基盤の監視を構築する中で使い、良い結果を得たといいます。Elasticsearch のような検索型の基盤より運用が単純で資源消費も少ないこと、Loki ほどラベル設計に気を使わずに済むこと、OpenTelemetry や Loki の形式を受け取れるため独自の収集経路に縛られないことが評価の理由です。同じ号で VictoriaMetrics は Adopt に上がりました。VictoriaLogs を Trial にとどめた理由や、オブジェクトストレージに未対応であることへの言及は、評価文にはありません。

## 参考リンク

- [VictoriaLogs — Thoughtworks Technology Radar](https://www.thoughtworks.com/radar/platforms/victorialogs)
- [VictoriaLogs 公式ドキュメント（クラスター版の可用性と複製）](https://docs.victoriametrics.com/victorialogs/cluster/)
- [VictoriaLogs vs Loki, Elasticsearch, OpenSearch, SigNoz and ClickStack（開発元のベンチマーク）](https://victoriametrics.com/blog/structured-log-ingestion-benchmark/)
- [VictoriaLogs vs Loki（TrueFoundry）](https://www.truefoundry.com/blog/victorialogs-vs-loki)
- [VictoriaLogs Practical Ingestion Guide をめぐる議論（Hacker News）](https://news.ycombinator.com/item?id=44930625)
{% endraw %}
