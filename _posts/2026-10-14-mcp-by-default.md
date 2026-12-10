---
layout: post
title: "MCP by default"
date: 2026-10-14
vol: "34"
quadrant: "Techniques"
ring: "Caution"
status: ""
dates: ["2026-09-30", "2026-10-14"]
---

{% raw %}
<p class="edition">2026-09-30 配信（Vol.34 / Techniques / Caution）</p>

## 「とりあえず MCP」への異議

AI エージェントに社内 API や SaaS を触らせたいとき、ここ 1 年半ほどの定番の答えは「MCP サーバーを立てる」でした。Model Context Protocol（MCP）は 2024 年 11 月に Anthropic が公開したオープン標準で、LLM アプリと外部ツールの接続を「モデル × ツール」の組み合わせごとに作り込む状況を、共通のプロトコル 1 本にまとめる狙いで生まれました。その後 OpenAI や Google DeepMind、Microsoft、AWS が相次いで採用し、2025 年 12 月 9 日には Anthropic が Linux Foundation 傘下に新設された Agentic AI Foundation（AAIF）へ寄贈しています。AAIF は Anthropic、Block、OpenAI が共同で設立したもので、寄贈時点で月間 SDK ダウンロード 9,700 万、稼働サーバー 1 万という数字が公表されました。

Thoughtworks の Radar も 2025 年 4 月の号で MCP 自体を Assess に載せています。ところが Vol.34 では、「MCP を初期設定のように使うこと」を独立した blip として Caution リングに置きました。技術そのものを否定するのではなく、「まず MCP から考える」という既定動作を問題にしている点がこの blip の特徴です。


## 「抽象化税」という主張

Thoughtworks の評価文の中心にあるのが「抽象化税（abstraction tax）」という言葉です。エージェントと API の間にプロトコルの層が 1 枚挟まるたびに伝わる情報が減り、複雑な API ほど損失が積み重なる、という見方です。そのうえで、「`--help` がよくできていて、構造化された JSON を返し、エラー処理が予測できる CLI があれば、エージェントに必要なものは大抵揃う」と書いています。

この主張の背景には、2025 年後半から開発者の間で積み重なってきた不満があります。一番分かりやすいのはコンテキスト消費です。libGDX の作者として知られる Mario Zechner は 2025 年 11 月のブログ「What if you don't need MCP at all?」で、Playwright MCP が 21 ツールで 13.7k トークン（Claude のコンテキストの 6.8%）、Chrome DevTools MCP が 26 ツールで 18.0k トークン（9.0%）を、プロンプトを書く前から占有していると測りました。代わりに Puppeteer Core で書いた 4 本の小さな Node.js スクリプトを渡したところ、説明は約 225 トークンで済み、エージェントはそれらをシェル上でつなげて使えた、と報告しています。Flask の作者 Armin Ronacher も 2025 年 8 月に「MCP に 30 個のツールは要らない。必要なのはコードだ」という趣旨の記事を書き、Python インタプリタ 1 つだけを公開する「ウーバーツール」構成を紹介しました。

MCP の提唱元である Anthropic 自身も、同じ問題を認めています。2025 年 11 月のエンジニアリングブログ「Code execution with MCP」では、ツール定義がコンテキストを埋めること、中間結果がツール呼び出しのたびにモデルを往復して膨らむことの 2 点を挙げました。MCP サーバーをコードの API として見せ、エージェントにスクリプトを書かせる方式に切り替えると、Google Drive から Salesforce へのデータ移送の例で 15 万トークンが 2,000 トークンに減った（98.7% 減）としています。Cloudflare も「Code Mode」と呼ぶ同系統の方式を出し、2,500 以上の API エンドポイントを 2 つのツール、約 1,000 トークンで扱えると述べています。

議論が大きく広がったのは 2026 年 2 月 28 日、Eric Holmes の「MCP is dead. Long live the CLI」が Hacker News のトップに上がったときです。Holmes の論点は、LLM は man ページや Stack Overflow、シェルスクリプトを大量に学習しているので git、kubectl、aws、jq などの CLI をすでに使いこなせる、というものでした。挙げた不満はコンテキストコスト、デバッグのしにくさ、合成のしにくさ、認証の面倒さ、運用負荷の 5 つです。


## MCP を擁護する側の言い分

一方で、MCP を擁護する側からの反論も具体的です。認証基盤ベンダーの Descope は 2026 年 3 月の記事で、リモート MCP が OAuth 2.1 と PKCE を前提にしている点を挙げ、「エージェントが誰かの代理で動く」場面、つまりユーザーごとの認可、ツール単位の権限スコープ、監査ログ、テナント分離が必要な本番システムでは MCP が土台になると論じました。個人の開発者が手元で git や docker を叩くのとは前提が違う、という整理です。データ基盤 Quarri を作っている David Jayatillake は 2026 年 5 月に「MCP is the everyone-else interface」を書き、CLI を入れられない社用 PC の利用者や、ターミナルを開かない非エンジニアにとっては「URL を貼るだけ」のリモート MCP しか現実的な入口がない、と指摘しています。Holmes の記事への反論記事にも、シェルがある・良い CLI が既にある・利用者が自分のマシン上の開発者である、の 3 条件が揃ったときだけ CLI が勝つ、という整理が見られます。

トークン効率の議論も、時間とともに前提が変わっています。Checkly の Stefan Judis は 2026 年 7 月の記事で、「CLI の方が 1 桁トークン効率が良い」という話は 2025 年時点では正しかったが、今は古いと書きました。Claude Code などのエージェント実行環境がツール定義を必要時まで読み込まない遅延ロードを入れたこと、MCP 仕様側でも大きな結果をインラインで返さずリソースリンクとして渡せるようになったことが理由です。同じ Playwright の作業で比べると、MCP 版のセッションが 48k〜50k トークン、CLI 版が 45k〜48k トークンでほぼ差がなかったとしています。


## 見落とされがちな論点、セキュリティ

MCP と CLI のどちらを選んでも残る問題として、セキュリティがあります。2025 年 5 月に Invariant Labs は、公式 GitHub MCP サーバーを使うエージェントが公開リポジトリの悪意ある Issue を読んだだけで乗っ取られ、プライベートリポジトリの内容を公開 PR に書き出してしまう攻撃を示しました。原因はサーバーの実装バグではなく、信頼できない入力と強い権限が同じエージェントに集まる構造そのものにあり、「簡単な解決策はない」とされています。MCP 擁護側は、プロトコルのほうが権限スコープや監査を強制しやすいと主張しています。一方で、ツールを数多く「つなぎっぱなし」にする既定動作こそが攻撃面を広げている、という見方もあります。Thoughtworks は同じ Vol.34 で「Toxic flow analysis for AI」も Assess に残しており、この問題を別の blip として追い続けています。


## トレードオフの構図と Thoughtworks の判断

ここまでの議論を並べると、得るものと失うものは比較的はっきりしています。MCP で得られるのは、型の付いたツール契約、クライアントをまたいだ相互運用、OAuth による認可境界、組織としてのガバナンスです。代わりに、抽象化による情報の目減り、サーバーの運用、コンテキスト消費、そしてデバッグの際に 1 枚余分な層をたどる手間を払うことになります。CLI とコード実行は、学習済みの知識をそのまま使え、パイプで合成できる身軽さがある一方、シェルを前提とし、認可や監査を自分で組み立てる必要があります。なお、Agent Skills や「必要になった時点でだけ文脈を読み込む」という発想は、同じ Vol.34 で「Agent Skills」「Progressive context disclosure」として Trial に入っています。

Thoughtworks の結論は、MCP の利点（構造化されたツール契約、OAuth の認証境界、マルチテナントのガバナンス）は本物だと認めつつ、まず「プロトコルレベルの相互運用が本当に要るのか」を問い、ガバナンスや統合のメリットが複雑さと情報損失に見合う場合にだけ採用せよ、というものです。つまり MCP の利用そのものではなく、検討なしに選ぶ習慣を Caution の対象にしています。1 年前に MCP 自体を Assess で取り上げた Radar が、今回はその使われ方を別の blip として扱った形です。

### 参考リンク

- Thoughtworks Technology Radar: MCP by default — [thoughtworks.com/radar/techniques/mcp-by-default](https://www.thoughtworks.com/radar/techniques/mcp-by-default)
- Anthropic Engineering「Code execution with MCP」 — [anthropic.com/engineering/code-execution-with-mcp](https://www.anthropic.com/engineering/code-execution-with-mcp)
- Mario Zechner「What if you don't need MCP at all?」 — [mariozechner.at/posts/2025-11-02-what-if-you-dont-need-mcp](https://mariozechner.at/posts/2025-11-02-what-if-you-dont-need-mcp/)
- Checkly「CLIs are more token-efficient than MCP. Or are they?」 — [checklyhq.com/blog/mcp-vs-cli-token-efficiency](https://www.checklyhq.com/blog/mcp-vs-cli-token-efficiency/)
- Invariant Labs: GitHub MCP の脆弱性 — [invariantlabs.ai/blog/mcp-github-vulnerability](https://invariantlabs.ai/blog/mcp-github-vulnerability)

<p class="edition">2026-10-14 配信（Vol.34 / Techniques / Caution）</p>

AI エージェントに社内システムや SaaS を触らせるとき、つなぎ方は長らくチームごとにばらばらでした。プロンプトに API 仕様を貼る、関数呼び出し用の JSON スキーマを手書きする、といった具合で、M 個のエージェントと N 個のサービスをつなぐには M×N 通りの接続を作る必要がありました。この問題に対して Anthropic が 2024 年 11 月に公開したのが Model Context Protocol（MCP）です。JSON-RPC の上でツールの一覧・スキーマ・呼び出しを標準化し、サーバーを一度書けば Claude、ChatGPT、Cursor、Gemini、Microsoft Copilot、VS Code など対応クライアントすべてから使える、という M+N の構図を約束しました。

普及は急でした。2025 年 12 月 9 日、Anthropic は MCP を Linux Foundation 傘下の Agentic AI Foundation（AAIF）に寄贈し、Block の goose、OpenAI の AGENTS.md と並ぶ創設プロジェクトになっています。Anthropic の発表では、公開されている MCP サーバーは 1 万を超えていました。Thoughtworks が Vol.34 で Caution（旧 Hold）に置いたのは MCP そのものではなく、この勢いのなかで「エージェントとの連携と言えばまず MCP サーバー」と反射的に選ぶ姿勢、つまり *MCP by default* です。


## Thoughtworks が警告していること

評価文は MCP の価値を認めるところから始まります。構造化されたツール契約、OAuth による認証境界、統制されたマルチテナントアクセスが要る場面では MCP は本当に役に立つ、と書いています。そのうえで、Justin Poehnelt の言う「抽象化税（abstraction tax）」、つまりエージェントと API の間にプロトコル層が 1 枚挟まるたびに表現力が落ち、複雑な API ほどその損失が積み重なるという問題を挙げています。代わりに示しているのは、`--help` が充実し、JSON で構造化された出力を返し、エラーの扱いが予測可能な CLI です。Simon Willison の「MCP でやりたいことのほとんどは CLI ツールで済む」という言葉も引用しています。結論は「MCP を否定するのではなく、プロトコルレベルの相互運用性が本当に必要かをまず問え」です。

この判断は前号の流れを引き継いでいます。2025 年 11 月の Vol.33 では、既存 API をそのまま MCP に変換する *Naive API-to-MCP conversion* を Hold に置いていました。人間向けに細かく分かれた API をエージェントが連鎖的に呼ぶとトークン消費が膨らみ、破壊的な操作も防ぎにくい、という理由です。Vol.34 はその指摘を「変換の仕方」から「そもそも MCP を選ぶかどうか」に広げた形です。


## 「CLI で足りる」派の言い分

Poehnelt は 2026 年 3 月 6 日の記事で、成熟したエンタープライズ CRM を MCP 化する例を挙げています。`create_account` のような絞り込んだツールにすればモデルは扱いやすいものの、ネストした関連やカスタムフィールドを扱う `bulkUpdate` のような操作は表現できません。逆に API 全体を公開すると、ツール定義だけでコンテキストが埋まります。彼が勧めるのは、エージェントが `crm schema ...` のように必要なときだけスキーマを引く CLI と Skills の組み合わせで、コンテキストのコストを API の大きさではなくタスクの大きさに比例させる考え方です。

この議論を大きく広げたのが Perplexity です。CTO の Denis Yarats は 2026 年 3 月 11 日の Ask 2026 で、社内のエージェント基盤を MCP から従来型の API と CLI に寄せていると述べたと報じられています。理由として伝えられているのは、ツール定義が長いセッションでコンテキストを圧迫することと、MCP サーバーごとに認証フローが異なり複数サービスを同時につなぐと手間が増えることの 2 点です。Y Combinator の Garry Tan も、信頼性と速度を理由に MCP ではなく CLI を自作したと伝えられています。ただし Perplexity が手放したのはクライアントとしての利用で、自社の MCP サーバーは提供を続けている、と補足する解説もあります。

数字も出ています。ScaleKit が Claude Sonnet 4 で 75 回試したベンチマークでは、CLI のほうが操作あたりのトークンが 4〜32 分の 1 で、成功率は CLI の 100% に対して MCP が 72% でした。当時の GitHub 公式 MCP サーバーは 93 個のツールを持ち、スキーマだけで約 5 万 5000 トークンあったと紹介されています（その後デフォルトは 52 個に削減）。


## MCP 側からの反論

一方で、批判の矛先は「プロトコル」ではなく「雑に作られたサーバー」だという声も根強くあります。Kaxil の「"MCP Sucks"（Until It Doesn't）」（2026 年 4 月）は、ScaleKit のベンチマークがツール定義の遅延読み込みを考慮していないと指摘しています。Claude Code はスキーマを必要時に読み込むのが既定になり、Cursor は同種の仕組みでエージェント全体のトークンを 46.9% 減らしたと報告しています。さらに MCP には、ターミナルを持たない利用者（Claude Desktop やモバイルアプリ、サーバー側のボット、非エンジニア）にも届けられる配布の仕組みと、トークン単位でツールを出し分けて監査ログを残せる統制の仕組みがある、という主張です。

セキュリティの観点から MCP を推す議論もあります。MCP ガバナンス製品を売る Stacklok は、CLI 型のエージェントは呼び出したユーザーの認証情報を環境変数や設定ファイル経由でそのまま継承するので、他人の代理で動く企業エージェントには向かないと論じています。MCP なら下流の認証情報をサーバー側に置いてエージェントから隠せ、ユーザーごとの OAuth で権限を絞ったり取り消したりできる、という主張です。シェルを渡すこと自体のリスクも現実のもので、Adversa は Claude Code の拒否ルールがサブコマンドを 50 個超つなげたコマンドで効かなくなる問題を報告し、Anthropic が修正しています。


第三の道としての「コードで呼ぶ」
対立を和らげる流れもあります。Cloudflare は 2025 年 9 月の「Code Mode: the better way to use MCP」で、MCP ツールを TypeScript API に変換してモデルにコードを書かせるほうが、ツールを直接呼ばせるより上手くいくと報告しました。モデルは実在する TypeScript を大量に学習している一方、ツール呼び出しの学習例は限られた人工的なものだから、という説明です。Anthropic も 2025 年 11 月の「Code execution with MCP」で、Google Drive の議事録を Salesforce に移す例でトークンを 15 万から 2000（98.7% 減）に減らしたと書いています。MCP を「エージェントが直接呼ぶ道具」から「コードの裏側にある接続層」に格下げする考え方で、抽象化税の一部を払わずに済ませる試みと見ることもできます。ただし、効果の数字は単一事例だという指摘もあります。


## 整理すると

議論はおおむね「どちらが勝つか」から「どこで使い分けるか」に移っています。複数の解説に共通する線引きは次のとおりです。

- 開発者がターミナルで使うエージェント、対象の API が既知で安定している場合は CLI と Skills が軽く、表現力も保ちやすい
- 非エンジニアやターミナルのない環境に配る場合、他人の代理で動き認証情報の隔離と監査が要る場合、マルチテナントで権限を出し分ける場合は MCP の統制機能が効く
- MCP を使う場合も、API 全体を自動変換せず、少数のツールに絞って設計する
Thoughtworks の Caution もこの線引きに近い立場で、MCP を避けよとは言っていません。問われているのは選定の順序で、「まず MCP」ではなく「まず要件、MCP はその結果」という順に変えることを求めています。ただ、MCP は AAIF のもとで主要ベンダーがそろって支える標準になっており、遅延読み込みや Code Mode のような改良が進めば、CLI 派の挙げるコスト差は縮んでいくという見方もあります。どちらの見通しが正しいかは、まだ決着していません。

### 参考リンク

- Thoughtworks Technology Radar: MCP by default — [thoughtworks.com/radar/techniques/mcp-by-default](https://www.thoughtworks.com/radar/techniques/mcp-by-default)
- Justin Poehnelt: The MCP Abstraction Tax — [justin.poehnelt.com/posts/mcp-abstraction-tax](https://justin.poehnelt.com/posts/mcp-abstraction-tax/)
- Kaxil: "MCP Sucks" (Until It Doesn't) — [kaxil.substack.com/p/mcp-vs-cli-vs-rest](https://kaxil.substack.com/p/mcp-vs-cli-vs-rest)
- Cloudflare: Code Mode: the better way to use MCP — [blog.cloudflare.com/code-mode](https://blog.cloudflare.com/code-mode/)
- Anthropic: Code execution with MCP — [anthropic.com/engineering/code-execution-with-mcp](https://www.anthropic.com/engineering/code-execution-with-mcp)
{% endraw %}
