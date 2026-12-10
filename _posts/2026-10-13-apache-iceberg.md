---
layout: post
title: "Apache Iceberg"
date: 2026-10-13
vol: "34"
quadrant: "Languages & Frameworks"
ring: "Adopt"
status: ""
dates: ["2026-10-13"]
---

{% raw %}
## Hive テーブルの「正しくない答え」から始まった

Iceberg は、Netflix で 2017 年に Ryan Blue 氏と Dan Weeks 氏が作り始めたテーブルフォーマットです。当時の Netflix のデータ基盤は Apache Hive のテーブルを Spark や Presto など複数のエンジンから読み書きしていましたが、Hive は「どのディレクトリにどのファイルがあるか」でテーブルを表現するため、あるジョブがデータを書き換えている最中に別のジョブが読むと中途半端な状態が見えてしまい、アトミックなコミットもありませんでした。Blue 氏は The New Stack のインタビューで、Cloudera 時代から見てきた Hive の正しさの問題が Netflix では「10 倍ひどかった」と語り、何年もパッチで回避した末に「テーブル内のデータの追跡の仕方そのものが間違っている」という結論に至ったと振り返っています。

そこで Iceberg は、テーブルを「ファイルの一覧を記録したメタデータのツリー」として定義し直しました。テーブルの状態はスナップショットとして管理され、新しいスナップショットへのポインタを楽観的並行制御で付け替えることでコミットがアトミックになります。これにより S3 のようなオブジェクトストレージ上の Parquet ファイル群に対して、ACID トランザクション、タイムトラベル、スキーマ進化、そしてパーティションをユーザーに意識させない「隠しパーティショニング」が使えるようになりました。2018 年に Apache に寄贈され、2020 年にトップレベルプロジェクトになっています。

## 誰が何のために使っているか

採用の中心は、ペタバイト級のデータを複数のエンジンで共有したい大規模組織です。Apple では Russell Spitzer 氏が 2024 年の Subsurface カンファレンスで、Iceberg が ETL からストリーミングまで数百のチームで使われていると紹介しており、行単位の更新（copy-on-write / merge-on-read）の実装にも Apple のエンジニアが深く関わりました。Airbnb は HDFS から S3 へ移った後も Hive Metastore がパーティション数の増加でボトルネックになり、日次の集約テーブルで凌いでいたことが Iceberg への移行理由だったと Qlik のまとめ記事は伝えています。

ここ 2 年で状況を大きく変えたのはベンダーの動きです。2024 年 6 月、Snowflake が Iceberg 用カタログ Polaris を発表（後に Apache Polaris として寄贈）した同じ週に、Databricks が Iceberg の生みの親たちが創業した Tabular を 10 億ドル超で買収しました。Databricks は自社の Delta Lake の推進役でもあるため、この買収は「テーブルフォーマット戦争」の決着として大きく報じられました。同年 12 月の re:Invent では AWS が S3 Tables を発表し、Iceberg テーブルを S3 のバケット機能として提供してコンパクションやスナップショット管理まで肩代わりするようになりました。Thoughtworks の今回の評価文も、AWS（Athena、EMR、Redshift）、Snowflake、Databricks、BigQuery という主要プラットフォームがすべてサポートしている点を Adopt の根拠に挙げています。

## 得るものと失うもの

最大の利点は、ストレージとクエリエンジンを切り離せることです。同じテーブルを Spark で書き、Trino や Snowflake で読み、DuckDB で手元から覗く、という使い方ができ、特定ベンダーの内部フォーマットにデータを閉じ込めずに済みます。Hacker News のスレッドでは、企業のデータ基盤刷新を手がけているという投稿者が、S3 Tables が出たことで Fabric・Snowflake・Databricks のどれも選ばず「素の Iceberg で十分」と考え始めたと書いていました。

一方で、失うものもはっきりしています。Quesma の Jacek Migdal 氏は 2025 年 5 月の記事「Don't let Apache Iceberg sink your analytics」で、Iceberg はペタバイト級のために設計されたため小さなテーブルでは間接参照の多さが負担になると指摘しました。1 行の更新でも複数のメタデータファイルが書かれるため、PostgreSQL ならミリ秒未満の操作が数秒かかること、頻繁な小さい書き込みが「ファイル爆発」を起こしデータとメタデータの定期的なコンパクションが欠かせないこと、楽観的並行制御のため書き込みスループットに上限があることなどを挙げ、「Iceberg はデータエンジニアリングチームの問題ではなくデータベースベンダーの問題であるべきだ」と述べています。Dremio のブログも、1 分ごとに 10 パーティションへ書くストリーミングジョブだけで 1 日 14,400 ファイルが生まれる例で小ファイル問題を説明しています。

もう一つの論点はカタログです。Iceberg はテーブルの最新状態を指すためにカタログ（REST カタログ、Glue、Polaris、Lakekeeper など）を必要とします。HN では「カタログ依存が嫌で、ディレクトリだけで済む Delta Lake を選んだ」という声と、「SQL や REST カタログの立ち上げは軽い」という反論が並んでいました。実装の偏りも繰り返し指摘されており、成熟しているのは Java 実装で、PyIceberg が Java 版に機能で追いついていないため採用をやめたというコメントや、「非 JVM の堅牢な実装がない」という不満が見られます。

## 世間での評価

推す側の言い分は「フォーマット戦争は終わった」というものです。同じ HN スレッドでは「主要ベンダーで自社フォーマットを持たないところはすべて Iceberg 支持に回った。今から Iceberg 以外で lakehouse 製品を作るのは間違いだろう」という書き込みがあり、現場では Iceberg が多数派、Databricks を使う組織では Delta Lake、Hudi はほとんど見ないという観察も出ていました。仕様面でも Iceberg v3 で削除ベクトル、行リネージ、VARIANT 型などが入り、2026 年には Databricks がパブリックプレビュー、Snowflake が GA で v3 に対応しています。

懐疑的な側からは、複雑さそのものへの批判が出ています。2025 年 5 月に DuckDB チームが DuckLake を発表した際、彼らはメタデータ管理の問題をさらにファイルの層で解こうとする Iceberg や Delta の設計を批判し、「どうせデータベースが要るならメタデータもそこに置けばいい」と主張しました。これに対し Snowflake の Russell Spitzer 氏は The Register の取材で、それらは Iceberg コミュニティがすでに取り組んでいる問題であり、重要なのは保存場所ではなく REST API だと反論しています。また Databricks による Tabular 買収については、HN で「Delta のような複雑さと擬似オープンソース的な運営が Iceberg に持ち込まれないか心配だ」という声も上がっていました。

Thoughtworks は 2022 年 3 月に Iceberg を Assess に置いた際、特定エンジンにネイティブではないため Spark で使うと Delta Lake ほどの最適化が得られない可能性を注意点として書いていました。今回の Vol.34 では Trial を経ずに Adopt へ引き上げ、スナップショットによる直列化可能な分離や楽観的並行制御による安全な同時書き込みといった正しさの保証、そして機能とガバナンスの両面で単一ベンダーに支配されていない開放性を、Delta Lake などの代替と比べた差として挙げています。そのうえで、多くのチームで安定したオープンなデータフォーマットとして信頼を得ているとして、モダンなデータ基盤を作る組織のデフォルトの選択肢として推奨しています。

## 参考リンク

- Thoughtworks Technology Radar: Apache Iceberg — [thoughtworks.com/radar/languages-and-frameworks/apache-iceberg](https://www.thoughtworks.com/radar/languages-and-frameworks/apache-iceberg)
- Apache Iceberg 公式 — [iceberg.apache.org](https://iceberg.apache.org/)
- The New Stack: Apache Iceberg: A Different Table Design for Big Data（Ryan Blue 氏インタビュー） — [thenewstack.io/apache-iceberg-a-different-table-design-for-big-data](https://thenewstack.io/apache-iceberg-a-different-table-design-for-big-data/)
- Quesma: Don't let Apache Iceberg sink your analytics: practical limitations in 2025 — [quesma.com/blog/apache-iceberg-practical-limitations-2025](https://quesma.com/blog/apache-iceberg-practical-limitations-2025/)
- Hacker News: Apache Iceberg（2025 年 1 月のスレッド） — [news.ycombinator.com/item?…](https://news.ycombinator.com/item?id=42799388)
{% endraw %}
