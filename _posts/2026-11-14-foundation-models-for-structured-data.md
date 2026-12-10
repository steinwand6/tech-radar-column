---
layout: post
title: "Foundation models for structured data"
date: 2026-11-14
vol: "35"
quadrant: "Techniques"
ring: "Assess"
status: ""
dates: ["2026-11-14"]
---

{% raw %}
## テキストと画像の外に取り残されたデータ

生成 AI のブームは文章と画像を中心に進んできましたが、企業の中で意思決定に使われるデータの多くは、リレーショナルデータベースの行と列、取引ログ、イベント列です。この種のデータでは、10 年近く XGBoost・LightGBM・CatBoost といった勾配ブースティング木（GBDT）が定番の座にあります。2022 年の NeurIPS 論文、Grinsztajn・Oyallon・Varoquaux の「Why do tree-based models still outperform deep learning on tabular data?」は、1 万件規模の中規模データでは木モデルが依然として最良だと示し、「表データに深層学習は効かない」という通説を裏付ける文献として広く引用されてきました。

ただ、GBDT にはタスクごとに特徴量を作り、学習し、チューニングし直す手間がつきまといます。不正検知、与信、解約予測のそれぞれに別のモデルと特徴量パイプラインがあり、それぞれを保守し続ける必要があります。Thoughtworks が Vol.35 で新たに載せた「Foundation models for structured data」は、表データやイベント列に対しても、大規模に事前学習した 1 つのモデルを軽い調整や推論時の文脈提示だけで複数タスクに使い回す、という発想を指しています。

## 二つの系譜：合成データで「学び方」を学ぶモデルと、自社データで事前学習するモデル

この技術には大きく二つの流れがあります。

一つ目は TabPFN に代表される「汎用の表データ基盤モデル」です。フライブルク大学の Frank Hutter らのグループが 2022 年に発表した TabPFN は、Prior-Data Fitted Networks（PFN）という、Transformer にベイズ推論を近似させる研究から生まれました。実データではなく、構造因果モデルから生成した大量の合成データセットで事前学習し、新しい表を与えると学習なしに 1 回の順伝播で予測を返します。2025 年 1 月には Nature に TabPFN v2 の論文が載り、1 万行・500 特徴量までのデータで既存手法を上回ると報告しました。開発元のスタートアップ Prior Labs は 2025 年 11 月に TabPFN-2.5 を公開し、対象を 5 万行・2,000 特徴量まで広げたうえで、デフォルト設定の XGBoost に対する高い勝率を自社ベンチマークで示しています。2026 年 6 月には Google Research が TabPFN と TabICL の設計を組み合わせた TabFM を発表し、BigQuery から SQL の AI.PREDICT で呼べるようにしました。Thoughtworks の blip が名前を挙げているのもこの TabPFN と TabFM です。さらに Kumo AI の KumoRFM は、単一の表ではなく複数テーブルからなるデータベース全体を時系列つきのグラフとして扱い、推論時に関連する行を集めて文脈として与える方式を取っています。

二つ目は、金融事業者が自社の取引イベント列で事前学習する「ドメイン特化型」です。Stripe は 2025 年 5 月の Sessions で、数百億件の決済で自己教師あり学習した Payments Foundation Model を発表しました。応用 ML を率いる Gautam Kedia は、大口加盟店へのカードテスティング攻撃の検知率が 59% から 97% に上がったと述べています（この数字はカードテスティングという特定攻撃・大口顧客に限った値だと注記する解説もあります）。ブラジルの Nubank は 2024 年 6 月に取引データ向け自己教師ありモデルのスタートアップ Hyperplane を買収し、取引をキーと値のトークン列として扱う nuFormer を開発、与信や推薦などに使っていると公表しています。英国の Revolut も 2026 年 4 月に、2,600 万人分・約 240 億件のバンキングイベントで学習した PRAGMA の論文を出し、共通のバックボーンを LoRA で各タスクに合わせる構成を説明しました。Thoughtworks の評価文が「イベント列やトランザクションログで事前学習し、リスク評価・予測分析・顧客維持に軽い fine-tuning で使う」と書いている対象は、こちらの流れと重なります。

## 得るものと失うもの

推進側が挙げる利点は、特徴量エンジニアリングとタスクごとのモデル構築の削減です。Stripe も Nubank も、以前は与信・不正・紛争対応などにそれぞれ専用モデルが必要だったが、1 つの表現を使い回せるようになった、という説明をしています。TabPFN 系の場合は、少量データでチューニングなしに強い精度が出ることが売りで、データが少ない領域ほど効果が大きいとされます。

一方で失うものも具体的に指摘されています。最もよく挙がるのは計算コストとレイテンシです。Gangwani と Bansal の論文「Light-Weight Benchmarks Reveal the Hidden Hardware Cost of Zero-Shot Tabular Foundation Models」は、4 つのデータセットのうち 3 つで木モデルが基盤モデルと同等以上の精度を出し、しかも GPU なし・0.4 秒以内で推論を終えたと報告しました。TabICL は Higgs データで 0.8 ポイント精度を上げた代わりに、約 960 秒と 9GB の VRAM を要し、TabPFN は 10 万行の Higgs をそもそも処理できなかったとしています（検証は旧版が対象で、TabPFN-2.5 は MLP や木への蒸留機能で低レイテンシ化を打ち出しています）。保険分野では Deprez らの「Is TabPFN the Silver Bullet for Insurance Pricing?」が、請求頻度の予測で TabPFN は GLM に及ばず、推論も大幅に遅いため「既存のアクチュアリー手法を置き換える段階にはない」と結論づけました。ただし、データが少ない請求額の予測では競争力があったとも書いています。

ライセンスも実務上の論点です。TabPFN-2.5 以降の重みと Google の TabFM の重みは非商用ライセンスで、本番利用や業務判断への出力の利用には商用契約が必要です。コードはオープンソースでも、重みを自由に使えるわけではありません。

ドメイン特化型について公開されている事例は、数十億〜数百億件規模のイベントを持つ Stripe・Nubank・Revolut といった大手フィンテックに集中しています。加えて、Georg Philipp Krog は PRAGMA を論じた記事「PRAGMA solves half the problem」で、表現モデルは「何であるか」は学べても「何をしてはならないか」という規則は表現できず、判断の根拠説明や規制上の説明責任はモデルの外に別途必要だと指摘しています。Krog は、PRAGMA 論文に載っている AML（マネーロンダリング対策）での結果を、この主張の中心的な根拠に挙げています。

## 評価はどう分かれているか

推す側は、テキストで起きた「タスク別モデルから基盤モデルへ」の移行が表データでも始まったと見ます。Nature 掲載、Google のような大手の参入、BigQuery への組み込み、そして Stripe・Nubank・Revolut の本番事例がその根拠です。懐疑的な側は、独立した検証の少なさを問題にします。「beats XGBoost」を示すベンチマークの多くは開発元によるもので、統計学者による論文「TabPFN: One Model to Rule Them All?」は TabPFN の強さを認めつつも、完璧なモデルではないと明言しています。Calvin McCarter による分析は、TabPFN がベンチマークに過適合しているわけではないとしつつ、周期的な関数の内挿や外挿はできないことを示しました。

Thoughtworks は 2025 年 4 月の Vol.32 で TabPFN 単体を Assess に置き、今回は個別ツールではなく「構造化データ向け基盤モデル」という技法として改めて Assess に置きました。評価文は、構造化データが企業データの大半を占めるにもかかわらず生成 AI の議論から外れてきたことを指摘し、特徴量パイプラインを減らせる可能性に注目して「評価することを勧める」としています。リングは Trial ではなく Assess で、本番採用を広く勧める段階とはしていません。

## 参考リンク

- Thoughtworks Technology Radar Vol.35 — Foundation models for structured data: [thoughtworks.com/radar/techniques/foundation-models-for-structured-data](https://www.thoughtworks.com/radar/techniques/foundation-models-for-structured-data)
- Stripe Sessions 2025 — Auth, fraud, and costs: Using AI to find equilibrium: [stripe.com/sessions/2025/auth-fraud-and-costs](https://stripe.com/sessions/2025/auth-fraud-and-costs)
- Gangwani & Bansal — Light-Weight Benchmarks Reveal the Hidden Hardware Cost of Zero-Shot Tabular Foundation Models: [arxiv.org/abs/2512.00888](https://arxiv.org/abs/2512.00888)
- Deprez ほか — Is TabPFN the Silver Bullet for Insurance Pricing?: [arxiv.org/abs/2605.22892](https://arxiv.org/abs/2605.22892)
- Georg Philipp Krog — PRAGMA solves half the problem: [georgphilipkrog.substack.com/p/pragma-solves-half-the-problem](https://georgphilipkrog.substack.com/p/pragma-solves-half-the-problem)
{% endraw %}
