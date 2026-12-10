---
layout: post
title: "Local coding models"
date: 2026-12-11
vol: "35"
quadrant: "Techniques"
ring: "Assess"
status: "前号 Caution から移動"
dates: ["2026-12-11"]
---

{% raw %}
コーディングエージェントが開発現場に入り込むにつれて、目立つようになった不満がいくつかあります。トークン課金が読めない、サブスクリプションの利用上限にすぐ当たる、ソースコードを外部の API に送ることに法務が首を縦に振らない、提供元が明日モデルを入れ替えたり打ち切ったりするかもしれない、といったものです。「Local coding models」は、これらの問題を「モデルを手元のマシンや自社サーバーで動かす」ことで避けようとする技法です。Thoughtworks Technology Radar Vol.35（2026 年 11 月）は、これを Techniques 象限の Assess に置きました。

## 「弱すぎる」から「用途を選べば使える」へ

ローカルでコード生成モデルを動かす試み自体は新しくありません。2023 年前後から、TabbyML の Tabby のような「自前 GPU サーバーで動く Copilot 代替」や、Ollama と Continue を組み合わせて IDE から手元のモデルを呼ぶ構成が知られていました。Xcode の予測コード補完や JetBrains の Full Line Code Completion のように、IDE に小さなモデルを組み込んで補完だけをローカルで行う製品もあります。

ただし当時の評価は厳しいものでした。Thoughtworks は 2025 年 4 月の Vol.32 で「Local coding assistants」を Hold（現在の Caution に相当）に置き、コードの機密性を理由に外部の AI アシスタントを警戒する組織が多いことを認めつつ、ローカルのアシスタントはクラウドの製品に能力で大きく劣るため「期待値を低くして進めるべき」と書いています。インライン補完や簡単な質問には qwen2.5-coder のようなモデルで足りるものの、複雑なソフトウェアエンジニアリングには力不足だという判断でした。

この評価を裏づけるデータもありました。Posit の Simon Couch と Sara Altman は 2026 年 2 月のブログ記事「Local models are not there yet」で、ヘルパー関数を切り出すだけの単純なリファクタリングを各モデルに 10 回ずつ解かせる評価を公開しています。Claude Sonnet 4.5 や Gemini 2.5 Pro が 8〜9 割以上成功したのに対し、ノート PC で動くサイズの Mistral 3.1 24B、GPT OSS 20B、Qwen 3 14B などは成功率 0% でした。手順を説明するだけでツールを呼ばない、ツール引数の形式を間違えて諦める、関数を書いたのに呼び出し側を直さず「完了」と報告する、といった失敗が並びます。Qwen3 Coder 30B は 70% 成功したものの、ノート PC には大きすぎるとして除外されました。著者らは結論として、こうした用途にローカルモデルは「推奨しない」と書いています。

それから 1 年足らずで状況が変わった、というのが Vol.35 の判断です。Thoughtworks は、コーディングエージェントの採用が広がり、オープンウェイトモデルが急速に成熟したことで、ローカルのコーディングモデルに価値を見いだすチームが出てきたと述べ、例として Qwen3.8-27B を挙げています。

## どんな仕事に使われているか

Thoughtworks が挙げる用途は、コードベースのインデックス作成、構造化ログの解析と要約、初期段階のコーディング、Git の差分やコミットの自動レビューです。いずれも「フロンティアモデルでなくても足りる仕事」であり、同じ号で Caution に置かれた「Blanket frontier model usage」（何でもかんでも最上位モデルに投げること）の裏返しとして位置づけられています。ローカルで動かせば、処理量に比例するクラウドのトークン費用がかからず、長時間のバックグラウンド処理を気兼ねなく回せ、ネットワークがないときの代替にもなる、というのが利点の説明です。

個人開発者の側でも、実践報告が 2026 年に入って増えました。2026 年 6 月の Hacker News の「Ask HN: Has anyone replaced Claude/GPT with a local model for daily coding?」には 500 件を超えるコメントが付き、投資家の Tomasz Tunguz はこれを集計して、モデルでは Qwen 3.6 35B-A3B（言及の 33%）と Qwen 3.6 27B（20%）が、ハーネスでは Pi と OpenCode がそれぞれ半数近くの言及を集めたとまとめています。Mixture-of-Experts で実効パラメータを抑えたモデルが、消費者向けハードウェアで実用的な速度を出せるようになったことが大きいという見方です。

LeadDev の 2026 年 6 月の記事では、llama.cpp の作者 Georgi Gerganov が M2 Ultra や RTX 5090 上で Qwen3.6-27B をほぼ毎日コーディングに使っていると語っています。ただし本人は用途を「特に目覚ましいものではない」保守作業だとしています。元 Meta・Google DeepMind の Mat Velloso は、Z.AI のオープンモデル GLM-5.2 を日常の開発に使い始めた理由として、プロプライエタリなモデルが予告なく提供終了しうることを挙げ、事業継続性と主権の問題だと述べています。

Sebastian Raschka は同じく 6 月の記事「Using Local Coding Agents」で、DGX Spark と Mac Mini 上で Ollama を動かし、Qwen Code、Codex CLI、Claude Code（`ollama launch claude` 経由）をローカルモデルにつなぐ構成を紹介しています。NVIDIA も Ollama 経由で Claude Code をローカルモデルにつなぐ手順を公式のプレイブックとして出しており、主要なハーネスがローカルモデルを受け付けるようになったことも、この技法が現実的になった背景にあります。

## 得るものと失うもの

得られるものとして繰り返し挙がるのは、コスト、プライバシー、可用性の 3 つです。トークン課金がなくなり、コードが外部に出ず、提供元の都合でモデルが変わることもありません。Hackaday が紹介した XDA Developers の Anurag Singh の事例は、Anthropic の月 20 ドルのプランで利用上限に当たり続けたため、16GB の MacBook Air で Qwen2.5 Coder 14B を動かすようにしたというものです。デバッグの相談相手としては「十分以上」だったと書いています。

失うものはまず能力です。Raschka の小規模なテストでは、推奨モデルの Qwen3.6 35B-A3B でも難しい推論とツール利用の課題は 5 問中 3 問しか解けず、最初にどのファイルを触るべきかの判断に弱さが残ると述べています。Gemma 4 E2B のような小型モデルはツール利用がほぼ成立しませんでした。速度も 5 万トークンの文脈で毎秒 30〜40 トークン程度、メモリは最大 30GB ほどを使います。先の Ask HN では、ローカルの Qwen を「手取り足取り導く必要のあるジュニア」、Claude Opus を「一緒に考えてくれるシニア」にたとえ、体感の生産性向上を Opus で 15 倍、ローカルで 5 倍と見積もるコメントがありました。複数ファイルにまたがる変更で差が目立つという指摘は、ほかのレビューでも共通しています。

運用の負担も見落とせません。Tabby のような自前ホスティングのレビューでは、サーバー、モデル選定、キャパシティ計画、更新、監視をすべて自分たちで持つことになると指摘されています。ハーネスとの相性も問題になります。Claude Code のシステムプロンプトは Claude 向けに書かれているため他のモデルでは噛み合わないことがある、という注意書きがあります。Raschka は、Claude Code は文脈を毎ターン送り直すためトークン消費が他のハーネスより大きく、モデルよりもハーネスの選択のほうがトークン量に効くと報告しています。「ローカルなら安全」とも言い切れません。Raschka は、Qwen Code が設定を変えない限り Alibaba 関連のエンドポイントにテレメトリを送りうることを指摘し、無効化の設定を載せています。

## 評価の割れ方

推す側の言い分は「差は縮まった、しかも無料だ」というものです。Tunguz は、SWE-bench Verified で Qwen 3.6 27B が 77.2%、Claude Sonnet 4.6 が 79.6% という数字を引き、射程圏内に入ったと書いています。ハードウェアを一度買えば限界費用がゼロになることに驚くコメントも引用されています。

懐疑的な側は、ベンチマークと実務の差を問題にします。Posit の評価は「単純なリファクタリングすら確実にこなせないエージェントは、もっと複雑な仕事では役に立たない」という立場で、プライバシーが理由なら主要プロバイダーのゼロデータ保持契約を使えばよいと提案しています。これは 2026 年初頭のノート PC サイズのモデルについての結論で、その後のモデル世代では結果が変わっている可能性があります。ただ、ハードウェアの制約が議論の前提になる点は今も同じです。Velloso も、商用ラボの資金と動機がなければオープンソースだけで進歩を続けられるかは疑問だと述べています。

その中間にあるのが「ローカルかクラウドか、ではなく両方を使い分ける」という見方で、Ask HN の議論のまとめ記事でも繰り返し出てきます。Thoughtworks の今回の判断もこの立場に近いものです。ローカルモデルでフロンティアモデルを置き換えることを勧めているのではなく、フロンティアを必要としない定型処理を手元に移して、コストと依存を減らすための選択肢として評価しています。同じ号で「Open-weight models」が Trial、「Blanket frontier model usage」が Caution に置かれていることと合わせると、モデルを仕事の重さに応じて選び分ける流れの一部としてこの blip が置かれていることが分かります。Adopt や Trial ではなく Assess にとどめたのは、用途が限られ、ハードウェアと運用の前提がチームによって大きく違うためだと読めます。

## 参考リンク

- [Local coding models | Thoughtworks Technology Radar](https://www.thoughtworks.com/radar/techniques/local-coding-models)
- [Local models are not there yet | Posit Blog](https://posit.co/blog/local-models-are-not-there-yet)
- [Using Local Coding Agents | Sebastian Raschka](https://magazine.sebastianraschka.com/p/using-local-coding-agents)
- [5x for Free: The Local Coding Stack | Tomasz Tunguz](https://tomtunguz.com/local-coding-models)
- [Engineering managers ditch cloud AI for local LLMs | LeadDev](https://leaddev.com/ai/engineering-managers-ditch-cloud-ai-for-local-llms)
{% endraw %}
