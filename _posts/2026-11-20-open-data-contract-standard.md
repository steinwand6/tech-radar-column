---
layout: post
title: "Open Data Contract Standard（ODCS）"
date: 2026-11-20
vol: "35"
quadrant: "Languages & Frameworks"
ring: "Adopt"
status: ""
dates: ["2026-11-20"]
---

{% raw %}
## 「アプリ側のスキーマ変更で、分析基盤が黙って壊れる」問題への標準フォーマット

データ基盤でよく起きる事故に、上流のサービスがカラム名や型、値の意味を変えた結果、下流のパイプラインやダッシュボードが誰にも気付かれずに壊れる、というものがあります。原因は、データを作る側と使う側の間の約束が、どこにも書かれていないことにあります。この約束を、機械が読める形で明文化しようというのが「データコントラクト」という考え方です。ODCS は、そのコントラクトを書くための YAML の標準フォーマットです。

データコントラクトという言葉を広めたのは、決済サービス GoCardless のエンジニア Andrew Jones だとされています。同社では、あるサービスのスキーマ変更が下流の利用者を静かに壊すことが繰り返されていました。Jones は 2021 年にこの考え方を発表し、同年 12 月に GoCardless の技術ブログで実装を紹介しています。2022 年 8 月には、物流スタートアップ Convoy のデータ責任者だった Chad Sanderson が「The Rise of Data Contracts」を書き、議論が一気に広がりました。

ODCS の前身は、PayPal が自社のデータメッシュのために作った社内テンプレートです。PayPal は 2023 年 5 月にこれを Apache ライセンスで公開し、同年 11 月に Linux Foundation AI & Data と AIDA User Group が共同で Bitol プロジェクトを立ち上げました。ODCS は Bitol の管理下で、PayPal 版と互換のフォークとして始まっています。2024 年に v3.0 で品質ルールの記述が強化され、2025 年に v3.1 が出ました。Bitol は 2026 年 7 月に LF AI & Data の Graduated プロジェクトになっています。

## 1 ファイルに何を書くのか

ODCS のコントラクトは 1 つの YAML ファイルです。中身はテーブルの列や型を書く「スキーマ」だけではありません。品質ルール、SLA（鮮度や可用性）、所有チーム、アクセスできるロール、データが置かれたサーバー、料金、問い合わせ窓口まで、合わせて 15 前後のセクションを持ちます。API の世界で OpenAPI がやったことを、データの世界でやろうとしていると言えます。

品質ルールの書き方は 4 種類あります。人間向けの文章で書く「text」、行数や NULL の数のように定義済みの指標を使う「library」、対象 DB の方言で書く「sql」、そして特定のツール用の書式をそのまま埋め込む「custom」です。custom の例としては、Soda、Great Expectations、dbt tests、Monte Carlo が公式ドキュメントに挙がっています。つまり ODCS 自身は検査を実行しません。「何を約束するか」を書く共通の形式であり、検査は既存のツールに任せる作りです。

## 誰が使っているか

具体的な採用企業名は、ほとんど公表されていません。Bitol の TSC 議長 Jean-Georges Perrin が 2026 年 7 月に公開した集計では、ODCS と姉妹規格の ODPS（Open Data Product Standard）に関心を示した組織は、2025 年 3 月の 9 から、2026 年 5 月末には 114 に増えたとされます。内訳は 21 か国、テック企業が 50、金融が 15、製造業が 14 などです。ただし本人も注記しているとおり、これは関心を示した組織の数であり、本番で使っている数ではありません。地域別では欧州が 75 組織と多く、データメッシュの議論が盛んな欧州が中心になっていることがうかがえます。

ツール側への取り込みは、具体的に確認できます。オープンソース版の Unity Catalog や、メタデータ基盤の Egeria が ODCS を組み込み、DataHub や OpenMetadata も ODCS 形式の取り込みに対応しています。大きな転機になったのは、競合していた「Data Contract Specification（DCS）」が引退を決めたことです。DCS は INNOQ（とそこから独立した Entropy Data）が開発したもので、オープンソースの Data Contract CLI も同じチームの製品です。ODCS v3.1 のリリースを受けて、DCS は ODCS に一本化すると発表しました。DCS のサポートは 2026 年末までで、Data Contract CLI は現在 ODCS を標準形式にしています。Thoughtworks の評価文も、この統合を Adopt の根拠の 1 つに挙げています。

## 得るものと、向かない場面

利点としてよく挙がるのは、ベンダーに縛られない共通の形式があることです。カタログ、品質検査ツール、CI のどれを替えても、コントラクトのファイルはそのまま使えます。Thoughtworks は、宣言的な構造なので人間にも AI エージェントにも読みやすく、レビューや検証がしやすい点を最近の関心の理由に挙げています。データエンジニアリングのニュースレターを書く Ananth Packkildurai も 2026 年 4 月の記事で同じ方向の主張をしています。AI エージェントは会議やチケットで曖昧さを補えないので、データの仕様は文書ではなく、実行できる制約として書くべきだという主張です。ただしこの記事は ODCS を名指ししていません。

一方で、YAML の形式を決めても、組織の問題は解決しないという指摘は根強くあります。BI ツール Mode の創業者 Benn Stancil は 2022 年 9 月の記事で、データコントラクトは「壊れやすい技術的な仕組みを、交渉のテーブルに置き換えるだけだ」と書きました。アプリのエンジニアや Salesforce の管理者に、データ構造を変えないと約束させるのは現実的ではない。データチームに必要なのは事前の承認ではなく変更の通知であり、ステージング環境でテストしてから本番に出す方が現実的だ、というのが彼の立場です。

Chad Sanderson と Mark Freeman は 2025 年 10 月の記事で、別の角度から批判しています。多くのチームはデータウェアハウスの側にコントラクトを置くが、それは自分たちが管理できる場所だからにすぎない。問題の根本はアプリのコードにあるので、下流に置いたコントラクトは「管理できているという錯覚」しか生まない、という批判です。Sanderson は、上流のコードの段階で検査するツールを作る Gable の創業者でもあります。ODCS のようなファイル形式をどの場所で検査するかは、標準そのものでは決まりません。

ブームとしてのデータコントラクトに冷めた見方もあります。Packkildurai は先の記事で、業界は何年もデータコントラクトを「分類」することに時間を使い、実際の作り方（強制の仕組み、互換性のルール、失敗したときの扱い）にはほとんど手を付けてこなかったと振り返っています。Data Engineering Central の Daniel Beach も、データ分野の新しい概念の多くは SaaS を売るための宣伝を兼ねていると、懐疑的に書いています。

## 代わりになるもの

用途が近い仕組みとしては、2023 年に dbt が導入した model contracts があります。これはモデルの出力の列名と型をビルド時に検査するもので、ウェアハウス内の変換だけが対象です。Kafka の世界では、Confluent Schema Registry の data contracts がイベントのスキーマにルールや移行の手順を付けられます。どちらも特定のツールに組み込まれた「強制の仕組み」です。それに対して ODCS は、ツールをまたいで持ち運べる「記述の形式」です。そのため、ODCS で書いた内容を dbt や Soda の検査に変換して実行する、という組み合わせ方が一般的です。

## リング判断

Thoughtworks は Vol.35 で ODCS を Languages & Frameworks の Adopt に新規で置きました。理由として挙げているのは 3 点です。データメッシュやデータプロダクトを作る複数の顧客が、ODPS と組み合わせて ODCS に移りつつあること。DCS の引退で、標準が事実上 1 つにまとまりつつあること。そして、AI エージェントにとって読みやすい形式であることです。評価文は ODCS を「データプロダクトを作るチームにとって妥当なデフォルト」と表現しています。この判断は、2025 年 11 月に Data Contract CLI を Trial に置いたときからの流れの延長にあります。一方で、Stancil や Sanderson が指摘する「誰がどこで約束を守らせるか」という問題は、フォーマットの統一とは別の問題として残る、という見方もあります。

## 参考リンク

- Thoughtworks Technology Radar Vol.35 — Open Data Contract Standard (ODCS): [thoughtworks.com/radar/languages-and-frameworks/open-data-contract-standard-odcs](https://www.thoughtworks.com/radar/languages-and-frameworks/open-data-contract-standard-odcs)
- ODCS 公式仕様（Bitol / Linux Foundation AI & Data）: [bitol-io.github.io/open-data-contract-standard](https://bitol-io.github.io/open-data-contract-standard/latest/)
- Jean-Georges Perrin「13x Growth: Your Competitors Are Already Adopting Open Data Standards」（採用集計）: [dataintelligenceplatform.substack.com](https://dataintelligenceplatform.substack.com/p/13x-growth-your-competitors-are-already)
- Benn Stancil「Fine, let's talk about data contracts」: [benn.substack.com/p/data-contracts](https://benn.substack.com/p/data-contracts)
- Chad Sanderson & Mark Freeman「Your Data Contracts Are in the Wrong Spot」: [dataproducts.substack.com](https://dataproducts.substack.com/p/your-data-contracts-are-in-the-wrong)
{% endraw %}
