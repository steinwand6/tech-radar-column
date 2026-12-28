---
layout: post
title: "Apple Core AI"
date: 2026-12-29
vol: "35"
quadrant: "Languages & Frameworks"
ring: "Assess"
status: "新規"
dates: ["2026-12-29"]
---

{% raw %}
iPhone のアプリに機械学習モデルを組み込む標準的な方法は、2017 年に登場した Core ML でした。画像分類や物体検出のように、入力を 1 回渡せば答えが 1 回返るモデルには、よく合う仕組みです。ところが LLM は、途中の計算結果を保持しながら、1 トークンずつ何百回も推論を繰り返します。サイズも大きく、読み込みやメモリの扱いを細かく制御できないと、実用的な速さになりません。

このずれを埋めるために Apple が作ったのが Core AI です。2026 年 6 月の WWDC で発表され、9 月に iOS 27 とともに正式公開されました。Thoughtworks は 11 月の Vol.35 で初めて取り上げ、Assess に置いています。

## PyTorch から端末の中まで

Core AI は、開発者が用意したモデルを Apple シリコン上で動かすためのフレームワークです。PyTorch のモデルを専用ツールで `.aimodel` 形式に変換し、必要なら量子化で小さくして、Swift のコードから呼び出します。CPU、GPU、そして AI 処理専用の Neural Engine を、1 つの API で使い分けられます。

特徴的なのは「特殊化」という工程です。配布されたモデルは、端末で最初に読み込まれるとき、その機種のチップと OS に合わせて最適化され、結果がキャッシュされます。2 回目以降の読み込みは速くなりますが、初回は待たされます。負担を減らすため、重いコンパイルを開発側の Mac で済ませておくツールも用意されています。

Apple のほかの AI 向けの仕組みとは、次のように役割が分かれます。

- **Foundation Models**: Apple 製のモデルを呼び出す API。モデルを用意する必要がない
- **Core AI**: 自分で選んだニューラルネットワークをアプリに載せる
- **Core ML**: 決定木や表形式データなど。iOS 26 以前にも対応する
- **MLX**: 研究や実験、手元の Mac で公開モデルを動かす用途が中心

もっとも、この整理が最初から伝わっていたわけではありません。発表直後の Hacker News では pzo が、Core AI、Core ML、MLX の関係に「本当に混乱している」と書き、長所と短所をもっと説明すべきだと求めました。Core ML に廃止の期日は示されていませんが、Apple の文書は、ニューラルネットワーク以外のモデルを使う場合に Core ML を見るよう案内しています。

## Google も土台に使い始めた

公開から 3 か月ほどで、大きな採用例が出ました。Google は 12 月 17 日、自社の推論ランタイム LiteRT に、Core AI を経由して Neural Engine を使う機能を加えました。Apple と共同で開発したものです。

Google が M4 Pro 搭載の MacBook Pro で測ったところ、1 万 6,000 トークンの文書を小型モデル Gemma 4 E2B で要約する処理は、GPU で 9.06 秒、Neural Engine で 5.95 秒でした。消費エネルギーは約 13 分の 1 です。一方、文章を書き出す速度は GPU が毎秒 77.8 トークン、Neural Engine が 45.0 トークンで、GPU に分があります。長い文書を読み込む裏方の処理には向き、長い返答を書かせる処理には向かないという結果です。いずれも Google 自身による計測で、第三者の再現はまだ報じられていません。

画像認識では、物体検出モデル YOLO の開発元 Ultralytics が、iOS 向け SDK に Core AI 対応を加えました。同社が 12 月に公開した iPhone 17 Pro での計測では、最大サイズの YOLO26x の検出が、Core ML の 19.13 ミリ秒から 12.36 ミリ秒に縮んでいます。

ただし、この差は INT8 という 8 ビットの量子化を使った場合のものです。FP16 のまま変換した中型以上のモデルは、INT8 の Core ML 版より 2 割ほど遅くなりました。CPU だけで動かす用途には、同社は Core ML を勧めています。そして SDK の既定は、今も Core ML のままです。

両社とも、開発者向けの部品を提供する側です。一般のアプリが Core AI に移行して効果を公表した事例は、今回調べた範囲では見つかりませんでした。

## 速さの評価は条件で変わる

LLM の速度でよく比較されるのは、同じ Apple が開発する MLX です。韓国の OptAI が iPhone 17 Pro で小型の Qwen3-0.6B を動かした計測（iOS 27 ベータ版）では、Core AI の GPU 実行が毎秒 181 トークン、MLX が 112 トークンでした。ところが Core AI も、初回は 71 トークンまで落ちます。Neural Engine で動かすと 49 トークンで、メモリ使用量は比較した中で最大でした。

この優位は、モデルが大きくなると縮みます。Wccftech が 6 月に紹介した個人開発者のベンチマークでは、Mac での差は 0.6B のモデルで約 2.47 倍、8B では約 1.05 倍でした。Hacker News の mfro も、Apple の公式ツールと変換済みモデルを試した結果、MLX や llama.cpp と比べて目立った性能向上は見られなかったと書いています。

それでも推す人は、単純な速さとは別の点を評価します。jkman は、Neural Engine を使えない MLX は、一般ユーザー向けの製品では選択肢にならないと主張しました。GPU を空けておけることや電池の持ちは、アプリでは重要だという見方です。サーバーが要らず、データが端末の外に出ず、トークンごとの料金もかからないという利点は、Apple も前面に出しています。

## 初回の待ち時間と、黙って間違える不具合

代償としてまず挙がるのは、初回の待ち時間です。LiteRT の Gemma 4 では、M4 での初回コンパイルに、短い文脈用のファイルで約 27 秒、長い文脈用で約 149 秒かかります。Apple の開発者フォーラムには、iPhone 18 Pro での特殊化に、Core ML の 12.8 秒に対して Core AI では 161.6 秒かかったという報告もあります。モデルが小さければ話は別で、Ultralytics の最小モデルは M4 で 0.6 秒以内に終わっています。

事前コンパイルにも制約があります。対象は A17 Pro 以降の iPhone や M1 以降の Mac など、Apple Intelligence 対応機種に限られ、端末側の処理も完全にはなくなりません。機種ごとに別のファイルができるため、Apple は、サーバーに置いて端末に合うものだけをダウンロードさせる方法を勧めています。

より厄介なのが、エラーを出さずに誤った結果を返すという報告です。Apple の公開リポジトリには、同じ推論関数を並行して呼ぶと、Neural Engine で 100 回中 18 回の結果が誤っていたという issue が寄せられました。CPU では起きていません。モバイル端末の性能を測るアプリを開発する MLCommons の issue でも、Neural Engine での計算誤りが複数挙げられ、当面は従来型のモデルを Core ML に残し、Core AI は LLM の実験に限るという方針が提案されています。不具合の一部は、その後の Xcode の更新で修正が進んでいます。

移行の手間もあります。動作には iOS 27 や macOS 27 以降が必要で、シミュレーターでは動かず、実機での確認が欠かせません。変換の入口は PyTorch なので、手元に Core ML 形式のファイルしかなければ、元のモデルに戻って変換し直すことになります。Hacker News の wahnfrieden は、今も iOS 15 向けに Core ML の機能を配布していると述べ、27 に上げられない端末が多く使われていると指摘しました。

## Apple 専用という選択

Core AI に対しては、断片化を嘆く声もあります。Hacker News の wtallis は、AI フレームワークの乱立は業界全体の問題で、Core ML、MLX、Core AI を抱える Apple も同じ状況になったと見ています。Android にも同じ機能を届けたいチームには、llama.cpp や LiteRT のように複数の OS で動くランタイムが比較対象になります。もっとも、LiteRT が内部で Core AI を使い始めたことで、両者は競合であると同時に、上下の層として組み合わさる関係にもなりました。

Thoughtworks の評価文は、Core AI を Core ML の現代的な後継と位置付け、外部サービスに頼らず AI 機能を iOS アプリに組み込める点を紹介しています。とりわけ注目しているのは推論の速さではなく、Xcode に加わった評価用の Evaluations フレームワークです。通常のテストの流れの中で、合成データを使った計測や、口調や関連性を別のモデルに採点させる評価ができます。これまで独自のスクリプトや外部ツールが必要だった作業です。

一方、評価文には自社プロジェクトでの採用例は出てきません。Assess は「自社にどう影響するかを理解するために調べる価値がある」という位置付けで、採用を勧める段階ではありません。Google や Ultralytics が対応を進めながら、Ultralytics が既定を Core ML のままにしている現状とも重なる判断です。

## 参考リンク

- [Apple Core AI — Thoughtworks Technology Radar](https://www.thoughtworks.com/radar/languages-and-frameworks/apple-core-ai)
- [Core AI 公式ドキュメント（Apple Developer）](https://developer.apple.com/documentation/coreai)
- [Core AI vs Core ML for YOLO26（Ultralytics）](https://www.ultralytics.com/blog/core-ai-vs-core-ml-yolo26)
- [Gemma 4 と LiteRT の Core AI 対応（MACCUS）](https://maccus.fr/en/gemma-4-litert-accelerators/)
- [Apple Core AI Framework をめぐる議論（Hacker News）](https://news.ycombinator.com/item?id=48449665)
{% endraw %}
