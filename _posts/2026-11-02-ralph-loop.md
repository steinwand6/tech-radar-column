---
layout: post
title: "Ralph loop"
date: 2026-11-02
vol: "34"
quadrant: "Techniques"
ring: "Assess"
status: ""
dates: ["2026-10-03", "2026-11-02"]
---

{% raw %}
<p class="edition">2026-10-03 配信（Vol.34 / Techniques / Assess）</p>

コーディングエージェントに長い作業を任せると、会話が積み上がるほど精度が落ちていきます。最初の指示は要約で薄まり、途中の試行錯誤やエラーログがコンテキストを埋め、終盤のエージェントは当初のゴールを見失いがちです。これに対する答えとして多くのツールは、役割を分けた複数エージェントのオーケストレーションへ進みました。Ralph loop は逆の方向を選んだ手法です。エージェントは 1 体だけで、毎回まっさらな状態から起動し、同じプロンプトを何度でも食べさせます。

## シェルの一行から始まった

名付け親はオーストラリアのオープンソース開発者 Geoffrey Huntley です。VentureBeat によると 2025 年 5 月ごろに数行の Bash スクリプトとして使い始め、同年 7 月 14 日のブログ記事「Ralph Wiggum as a "software engineer"」で手法として公開しました。中身は `while :; do cat PROMPT.md | claude-code ; done` という一行です。名前は『ザ・シンプソンズ』の、賢くはないがめげない少年ラルフ・ウィガムから来ています。1 回 1 回の実行は間抜けでも、繰り返せば最終的にたどり着く、という発想です。Huntley 自身は「不確定な世界の中で、確定的に下手」と表現しています。

仕組みの要は「記憶をモデルのコンテキストではなくファイルシステムに置く」ことです。仕様は `specs/` 配下、優先順位付きの作業リストは `fix_plan.md`、学んだことは `AGENTS.md` や進捗ログに書き出します。各イテレーションのエージェントはそれらとコード、git 履歴を読み、タスクを 1 つだけ選んで実装し、テストを回して終了します。次の周回はまた空のコンテキストから始まります。Huntley は型システム、静的解析、ユニットテストによる「バックプレッシャー」を重視し、失敗するたびにプロンプトに注意書きを足していく調整を「看板を立てる」と呼んでいます。彼が自作の難解プログラミング言語 CURSED（LLVM バックエンド、Rust 実装）をこの方法で作っていることも、よく引き合いに出されます。

Thoughtworks の評価文は、この手法の核心を「単純さ」とまとめています。エージェントのチームやスウォームを組む代わりに、1 体が仕様に向かって自律的に働き、周回を重ねるうちにコードベースが仕様へ収束していく、という説明です。毎回新しいコンテキストで始めるので、蓄積したコンテキストによる品質劣化を避けられる。ただしトークンのコストはかなりかかる、とも書いています。

## 誰が、何に使っているか

最もよく引用されるのは、Huntley が 2025 年 7 月に X で紹介した話です。Y Combinator 関係のエンジニアが、5 万ドルの受託案件の MVP を API 費用 297 ドルで「納品・テスト・レビュー済み」にしたというものです。The Register は 2026 年 1 月の記事で、Huntley が計算資源と SaaS 費用を時給約 10 ドルと見積もっていることを紹介しました。同じ記事では、Huntley が ZX Spectrum 向けの税計算アプリや、仕様書や製品ドキュメントから組み立てた Atlassian 製品のクローンを作った例にも触れています。Huntley は「ブランドや信用はクローンできないが、機能はクローンできる」と述べ、SaaS 事業への影響を懸念する立場も示しています。

企業の実践報告では、ドイツの codecentric の Johannes Barop が、シンプソンズの名言に投票する Web アプリ「Unpossible」を作った記録があります。16 フェーズ、約 4 時間、API 費用は約 70 ユーロで、テスト付きのアプリが手書きのコードなしで完成したそうです。彼の結論は、チェック可能なタスクリストを先に作ること、テストやセキュリティスキャンなど自動フィードバックの「ハーネス」を整えること、最初は 1 周ごとに見守り、慣れてから無人運転へ移ることでした。

ツール側でも広がりました。2025 年末には Anthropic の Boris Cherny が Claude Code 公式プラグイン「ralph-wiggum」として製品化しました。`/ralph-loop` に `--max-iterations` と完了条件の文字列を渡す形です。Block の goose も Ralph loop をチュートリアルとして実装しており、Thoughtworks によると周回の間に別モデルがレビューする拡張もあります。GitHub では snarktank/ralph が 2026 年 6 月時点で約 2 万スター、frankbria/ralph-claude-code などの派生実装も数千スターを集めています。

## 得るものと失うもの

得るものは、構成の単純さとコンテキスト劣化の回避です。Steve Kinney は「ファイルと git 履歴は、LLM のコンテキストウィンドウより優れた記憶層だ」と書いています。そして、多くのチームはマルチエージェントの協調コストを払う前に、よく調整された単一ループでできることをまだ使い切っていない、と主張しています。

失うものもはっきりしています。まず費用です。毎周リポジトリを読み直すため同じトークンを何度も払うことになり、Better Stack や Kinney は、上限を付けずに回すと朝起きて請求額に驚くことになると警告しています。次に、仕様への依存です。Kinney は「ループは仕様の質を良い方向にも悪い方向にも増幅する」と書いています。完了条件があいまいだと、ループは進まずに回り続けます。テストや型チェックのような機械的な検証がなければ、壊れたコードを平然とコミットします。Huntley 自身もプレースホルダー実装を残す癖や、ripgrep の検索結果がぶれて「未実装だ」と誤判定する問題を挙げています。最後に適用範囲です。Huntley は「既存のコードベースで Ralph を使うことは絶対にない」と書き、成功はグリーンフィールドに限ると明言しています。Kinney も、判断を要するアーキテクチャ決定、多数のファイルにまたがる密結合な変更、毎回読み直すには大きすぎる既存コードを苦手な場面に挙げています。

## 熱狂と懐疑

2026 年初頭、Ralph は一種のミームになりました。VentureBeat によれば、教育者の Matt Pocock は「これまで試したどの AI コーディングのオーケストレーションよりはるかに良い」と評し、Tally の CEO Dennison Bertram は「AGI に最も近いもの」とまで言いました。

懐疑の声も同じくらい大きいものでした。The Register の読者コメントには「本当に動くのか、誇大宣伝に見える」という反応がありました。Hacker News では、検証ゲートや状態管理が必要な構造化された仕事には向かないという指摘があります。生成された計画がセキュリティ、データモデリング、性能を考え抜いているのか、という疑問も出ています。

興味深いのは、推進派の内部でも「正しい Ralph」をめぐって論争が起きたことです。Anthropic の公式プラグインは、エージェントが終了しようとするのを Stop フックで止め、同じセッションに同じプロンプトを戻します。つまりコンテキストは毎回リセットされません。Matt Pocock の AI Hero には「Anthropic の Ralph プラグインがダメな理由」という記事が出ました。その主張は、モデルが賢く振る舞えるのはコンテキストの前半約 4 割の「スマートゾーン」までで、プラグインでは 3〜4 周目で「ダムゾーン」に入ってしまう、というものです。Huntley も自動コンテキスト圧縮で元の指示が薄まる点を懸念しています。彼は製品化そのものにも慎重で、「LLM は操作者のスキルの増幅器で、放置すれば良い結果は出ない。子守りが必要だ」と語っています。Claude Code のリポジトリには、Stop フックから新しいコンテキストのセッションを起動できるようにしてほしいという要望 issue も複数立っています。一方で Kinney は、コンテキストが残るプラグイン方式はデバッグには便利だとして、両者を別のトレードオフとして扱っています。

代替としてよく比べられるのは、Steve Yegge の Gas Town のように複数エージェントを並列に走らせてマージを調整する仕組みや、Tembo のようなマネージド型のオーケストレーションです。Ralph はその対極の「最小構成」として位置付けられています。

Thoughtworks は Ralph loop を Assess に置きました。同じ Vol.34 で「Team of coding agents」も Assess に、「Coding agent swarms」は Caution に置いています。複数エージェントの協調を全面的には勧めない中で、単一エージェントの反復という対案を「評価に値する」と示した格好です。Trial に上げなかった理由として評価文が明記しているのは「かなりのトークンコスト」です。それに加え、ここまで見てきたグリーンフィールド偏重や仕様品質への強い依存という限界を、多くの実践者自身が認めていることも背景にあります。

## 参考リンク（Ralph loop）

- Thoughtworks Technology Radar: Ralph loop — [thoughtworks.com/radar/techniques/ralph-loop](https://www.thoughtworks.com/radar/techniques/ralph-loop)
- Geoffrey Huntley「Ralph Wiggum as a "software engineer"」 — [ghuntley.com/ralph](https://ghuntley.com/ralph/)
- The Register「'Ralph Wiggum' loop prompts Claude to vibe-clone commercial software for $10 an hour」 — [theregister.com/2026/01/27/ralph_wiggum_claude_loops](https://www.theregister.com/2026/01/27/ralph_wiggum_claude_loops/)
- AI Hero「Why the Anthropic Ralph plugin sucks」 — [aihero.dev/why-the-anthropic-ralph-plugin-sucks](https://www.aihero.dev/why-the-anthropic-ralph-plugin-sucks)
- codecentric「The Ralph Wiggum Loop: autonomous code generation with a fresh context」 — [codecentric.de/en/knowledge-hub/blog/the-ralph-wiggum-loop-autonomous-code-generation-with-a-fresh-context](https://www.codecentric.de/en/knowledge-hub/blog/the-ralph-wiggum-loop-autonomous-code-generation-with-a-fresh-context)

<p class="edition">2026-11-02 配信（Vol.34 / Techniques / Assess）</p>

## 「賢く指揮する」より「同じ指示を何度も渡す」

コーディングエージェントに長い仕事を任せると、セッションが進むほどコンテキストウィンドウに過去のやり取りやエラーログが溜まり、出力の質が落ちていきます。HumanLayer CEO の Dex Horthy は講演で、ウィンドウが一定以上埋まると性能が急に落ちる領域を「Dumb Zone」と呼んだと紹介されています。かといって圧縮（compaction）に頼ると最初の指示が要約の中で薄まり、目標からずれていきます。Ralph loop は、この問題を巧みな仕組みではなく単純な繰り返しで回避しようとして出てきたテクニックです。

名付け親はオーストラリアのオープンソース開発者 Geoffrey Huntley です。2025 年 7 月のブログ記事「Ralph Wiggum as a "software engineer"」で、核心を `while :; do cat PROMPT.md | claude-code ; done` という 1 行で示しました。名前は『ザ・シンプソンズ』の、ずれた発言ばかりしながらも懲りないキャラクター Ralph Wiggum から取っています。毎回まっさらなコンテキストで同じプロンプトを読み込ませ、エージェントは計画ファイル（Huntley の例では `fix_plan.md`）と仕様書から「いま一番大事な 1 項目」を選んで実装し、終わったら終了します。するとループが同じプロンプトでまた起動します。進捗は LLM の記憶ではなく、ファイルと git 履歴に残ります。Huntley はこれを「不確定な世界の中で、決定的に下手であること」と表現しています。

Huntley の記事には、背後の設計の考え方が細かく書かれています。テスト・型チェッカー・静的解析で壊れたコードを早く弾く「バックプレッシャー」、検索やビルドをサブエージェントに任せて主コンテキストを「スケジューラ」として軽く保つこと、エージェントが失敗するたびにプロンプトに注意書き（記事の比喩では、滑り台から落ちた Ralph のために立てる「看板」）を足して「チューニング」していくこと、などです。

## 広まり方と使われ方

Huntley は自作のプログラミング言語「CURSED」をこのループで作らせました。LLVM をターゲットにしたコンパイラ言語で、HumanLayer の振り返り記事によれば実装は C、Rust、Zig と書き直されながら 2025 年 9 月に公開されています。学習データに存在しない言語を、エージェント自身が書けるようになったという点が話題になりました。Huntley は同じ記事で、5 万ドルの受託案件の MVP を API 費用 297 ドルで納めたという知人の逸話も紹介しています。ただし、これは 1 件の体験談です。

流行が一気に広がったのは 2025 年 12 月です。VentureBeat によれば、Claude Code を率いる Anthropic の Boris Cherny が公式プラグイン ralph-wiggum としてこの手法を取り込みました。外側の bash ループではなく、Claude Code の Stop Hook で終了を横取りし、「完了の合言葉」が出力されるまで同じプロンプトを差し戻す方式です。その後 YouTube や X で解説が急増し、VentureBeat は Tally の CEO Dennison Bertram の「AGI に一番近いものかもしれない」という発言や、教育者 Matt Pocock の好意的な評価を紹介しています。便乗した暗号資産 $RALPH まで作られ、Huntley は自分とは無関係だと述べています。The Register（2026 年 1 月）によれば、Huntley は Y Combinator 参加企業の多くがこの手法を使っていると話しています。

具体的な使われ方として報じられているのは、終わりの状態が機械的に確かめられる作業です。Tessl の記事は Vercel の Chris Tate による Jest から Vitest への移行を紹介しています。テストが通り旧設定が消えたことを完了条件にし、反復回数・トークン・費用に上限をかけたものです。VentureBeat は、React 16 から 19 への移行を 14 時間無人で走らせた事例を挙げています。Hacker News では、公式プラグインをフォークして 24 時間無人で回し、CI の結合テストのバグを直させたという報告（jes5199）や、仕様を事前に詰めて個人用の Mac メニューバーアプリを作ったという報告（Veen）もあります。実装も広がっており、Thoughtworks は Block の goose を挙げています。goose には、作業担当と別モデルのレビュー担当を交互に回すレシピを加える提案も出ています。

## トレードオフ

得られるものは、仕組みの単純さと、コンテキスト劣化の回避です。複数エージェントの役割分担や引き継ぎを設計する必要がなく、1 本のループと良い仕様書・計画ファイルさえあれば回せます。その代わり、毎回まっさらな状態でコードベースを読み直すため、トークン消費はかなり大きくなります。Thoughtworks も評価文で「significant token cost」と明記しています。Tessl の記事は、Boris Cherny が共有したスクリーンショットで 1 回の実行が約 200 万トークンを消費していたことに触れており、David Factor は Hacker News の議論で CURSED の総費用が約 1.4 万ドルと語られていたことを引いています。

もう一つの代償はレビューのしにくさです。夜通し回したループが残すのは巨大な差分で、Dex Horthy 自身も 6 時間かけた Ralph のフロントエンドのリファクタリングがマージ競合で結局取り込めなかったと書いています。権限確認を飛ばす `--dangerously-skip-permissions` を前提にした使い方が多いため、VentureBeat は使い捨ての VM などのサンドボックスで動かすよう求める専門家の声を紹介しています。

向かない場面については、提唱者自身がはっきり書いています。Huntley は Ralph の得意分野を新規プロジェクトの立ち上げとし、「9 割まで持っていく」ものと位置づけ、「既存のコードベースで Ralph を使うことはまずない」と述べています。Horthy も、仕様の甘いまま走らせた GTD アプリの実験は出来が悪かったと振り返り、探索的な作業には向かず、終わりの状態がはっきり定義されている必要があると結論づけています。UX や業務ロジックのように「正しさ」を機械で判定しにくい仕事では、ループは進んでいる感覚を生むだけだ、というのが懐疑派の共通の指摘です。

*評価が割れるところ*（Ralph loop 続き）

推す側の言い分は「単純さこそが強み」です。Horthy はこれをコンテキストエンジニアリングの好例と見ており、Ralph の核心は「永遠に回すこと」ではなく「小さな作業を切り出し、独立したコンテキストウィンドウで処理すること」だと説明します。そのため彼は Anthropic の公式プラグインに批判的です。`--dangerously-skip-permissions` なしでは分かりにくい形で失敗する、見つけにくい場所にフックを仕込む、状態ファイルを先に消すとリポジトリで Claude が壊れる、といった点を挙げ、さらに 1 セッション内で回して圧縮に頼る方式は要点を外していると述べて「5 行の bash ループを使い続ける」と書いています。Huntley も、圧縮を「悪魔」と呼び、公式プラグインが初心者に誤った印象を与えかねないと懸念していると Tessl は伝えています。

懐疑的な側の論点は大きく 2 つです。1 つは新しさへの疑問で、Hacker News では「余計な手順のついた vibe coding」（vemv）、ループを繰り返すほどコードの質の悪さが積み重なる（f311a）という声があり、エージェントが早々に「COMPLETE」と宣言してしまい完了判定が当てにならないという報告（odie5533）もあります。もう 1 つは適用範囲の問題で、David Factor は「ループは簡単な部分にすぎない」と書いています。信頼性を決めるのは成功の定義と失敗の検出とフィードバックの質であり、良し悪しを測れないままループを回すのは「試行回数が増えるだけ」だという主張です。彼は、一発の指示、人が見ながらの反復、毎回のチェックの順に段階を踏み、成功が検証でき、退行を弾けて、費用に上限がある場合にだけ外側のループに進むべきだとしています。

代替との比較では、Steve Yegge の Gas Town のように数十のエージェントを並列で動かし、調整役のエージェントが統合する「群れ」型のオーケストレーションが対極にあります。こちらは並列性と引き換えに運用の複雑さや費用、マージ調整の負担が大きいと評されています。Thoughtworks も同じ Vol.34 で「Coding agent swarms」を Caution に置いており、Ralph loop をその反対側、つまり 1 体のエージェントが仕様に向かって反復し、コードベースが徐々に仕様へ収束していくことを期待する単純な方式として説明しています。

Thoughtworks の評価文は、コンテキスト劣化を避けられる利点と大きなトークン費用の両方を挙げたうえで、Ralph loop を「探ってみる価値がある」段階の Assess に置いています。Hacker News では、こうした工夫自体がモデルの進化ですぐに不要になるのではという声（ahurmazda）も出ており、手法として定着するのか、エージェント製品の機能に吸収されていくのかは、まだ定まっていません。

## 参考リンク（Ralph loop）

- Thoughtworks Technology Radar Vol.34（PDF、#25 Ralph loop）— [thoughtworks.com](https://www.thoughtworks.com/content/dam/thoughtworks/documents/radar/2026/04/tr_technology_radar_vol_34_en.pdf)
- Geoffrey Huntley「Ralph Wiggum as a "software engineer"」— [ghuntley.com/ralph](https://ghuntley.com/ralph/)
- Dex Horthy「A Brief History of Ralph」— [humanlayer.dev](https://humanlayer.dev/blog/brief-history-of-ralph)（HN スレッド: [news.ycombinator.com/item?id=46682325](https://news.ycombinator.com/item?id=46682325)）
- David Factor「The Ralph Wiggum Loop Isn't a Strategy」— [piperstreetsoftware](https://piperstreetsoftware.pages.dev/articles/ralph-loop-isnt-a-strategy.html)
- VentureBeat「How Ralph Wiggum went from The Simpsons to the biggest name in AI」— [venturebeat.com](https://venturebeat.com/ai/how-ralph-wiggum-went-from-the-simpsons-to-the-biggest-name-in-ai-right-now)
{% endraw %}
