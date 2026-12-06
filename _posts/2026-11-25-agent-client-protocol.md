---
layout: post
title: "Agent Client Protocol（ACP）"
date: 2026-11-25
vol: "35"
quadrant: "Platforms"
ring: "Assess"
status: "新規"
dates: ["2026-11-25"]
---

{% raw %}
コーディングエージェントをエディタの中で使おうとすると、エージェントの数とエディタの数を掛け合わせただけの統合作業が発生します。Claude Code、Codex、Gemini CLI、Copilot といったエージェントはそれぞれ独自の出力形式と権限確認の作法を持ち、VS Code、JetBrains IDE、Neovim、Emacs の側はそれぞれ別の拡張機構を持っています。結果として、エージェントの開発元は最も利用者の多い VS Code 向け拡張だけを先に作り、その他のエディタの利用者はターミナルでエージェントを動かしてエディタと行き来する、という状況が 2025 年ごろには一般的になっていました。Agent Client Protocol（ACP）は、この「N×M 問題」をエディタとエージェントの間に共通のプロトコルを置くことで解こうとする仕様です。

## LSP の発想をエージェントに持ち込む

ACP は 2025 年 8 月に、エディタ Zed を開発する Zed Industries が Google と組んで発表しました。最初の参照実装は Gemini CLI です。The Register の取材に対して Google は、Gemini CLI だけに頼ると開発者がコマンドラインと IDE を絶えず行き来することになり集中が削がれる、という問題意識が出発点だったと説明しています。

設計上の手本は Language Server Protocol（LSP）です。LSP は「言語ごと × エディタごと」に補完や定義ジャンプを実装する負担を、言語サーバーという独立プロセスと JSON-RPC の取り決めで解消しました。ACP も同じ形を取り、エージェントはエディタの子プロセスとして起動され、標準入出力越しに JSON-RPC 2.0 でやり取りします。プロトコルが定めるのは、セッションの開始と再開、プロンプトの送信、進捗のストリーミング、ツール実行前の権限確認、キャンセルといった「クライアントがエージェントを操縦するための」操作です。ユーザーに見せるテキストは Markdown を基本とし、差分表示のようなコーディング特有の要素には専用の型が用意されています。

MCP（Model Context Protocol）との関係は補完的だと説明されています。MCP がエージェントと外部ツールの間をつなぐのに対し、ACP はクライアント（エディタ）とエージェントの間をつなぎます。JSON の表現は可能な範囲で MCP のものを再利用しており、エディタが自分の持つ MCP サーバーの設定をエージェントに渡す仕組みもあります。

## 誰が実装しているか

発表から 2 か月後の 2025 年 10 月、JetBrains が ACP の採用と Zed との共同開発を表明しました。「ベンダーロックインなし」を掲げ、同年 12 月には IntelliJ IDEA や PyCharm などにベータ対応が入っています。2026 年 1 月 28 日には両社が ACP Registry をベータ公開し、対応エージェントを設定ファイルの手編集なしにワンクリックで導入できるようにしました。gihyo.jp の記事によれば、開始時の掲載は Auggie CLI、Claude Code（アダプター経由）、Codex CLI（アダプター経由）、Factory Droid、Gemini CLI、GitHub Copilot、Mistral Vibe、OpenCode、Qwen Code の 9 件です。同じ日に GitHub も Copilot CLI の ACP 対応（`copilot --acp`）をパブリックプレビューとして出しており、IDE 統合のほか CI/CD パイプラインや独自フロントエンドからの利用を想定用途に挙げています。

その後の広がりについては、個人ブログの集計ですが、2026 年 10 月時点でレジストリ掲載が 42 エージェント、クライアント一覧にはエディタ・IDE が 19 種とそれ以外のクライアントが 100 以上、という数字が紹介されています。エディタ側でネイティブに対応しているのは Zed と JetBrains IDE で、Neovim（CodeCompanion、avante.nvim）、Emacs（agent-shell）、Sublime Text、Qt Creator などはコミュニティ製プラグインが担っています。Python ノートブックの marimo のように、エディタ以外のクライアントが実装している例もあります。SDK は Rust と TypeScript が 2026 年 6 月に 1.0 に達し、仕様は Zed のリポジトリから独立した GitHub organization に移されました。

採用する動機は立場によって異なります。Helix のように AI 機能を内蔵していないエディタの利用者からは、標準があれば小さなエディタでもエージェントを取り込めるという期待が Hacker News で語られました。エージェントを作る側、特に後発のベンダーにとっては、エディタごとの拡張を作らずに複数の IDE へ一度に出られる経路になります。Thoughtworks の評価文も、ACP によってエージェントのハーネスが差し替え可能になる点に注目しています。

## 引き換えになるもの

共通プロトコルである以上、表現できるのは各エージェントの共通部分に寄ります。Zed の GitHub Discussions に立った「Future of ACP」というスレッドでは、外部エージェントは「二級市民的なサポート」しか受けられない、という不満が出ています。具体的には、Claude Code を ACP 経由で使うと履歴が見られない、UI が標準的なチャット形式に制約される、結局エディタ内のターミナルで本家の CLI を動かすほうへ利用者が流れるのではないか、という指摘です。別の Issue では、ACP 経由の外部エージェントが Zed の持つプロジェクト診断（LSP 由来の警告など）を読めず、CLI のリンターを再実行するしかない、という報告もあります。Zed 内蔵のエージェントにはこのアクセスがあるため、同じエディタの中で統合の深さに差が出ていることになります。

アダプター方式の脆さも挙げられます。Anthropic は Claude Code 本体に ACP を組み込んでおらず、Zed が Claude Agent SDK を包むアダプターを保守しています。Claude Code のリポジトリには ACP 対応を求める Issue（#6686）が立ち、400 を超える賛同リアクションを集めましたが、Anthropic からの公式な回答がないまま、2026 年 2 月に非アクティブを理由とするボットの処理で「not planned」としてクローズされました。初期のアダプターについては、プロンプトでプロセスが落ちる、ファイルを文脈に加えると「Prompt is too long」になる、といった報告が同じ Issue に残っています。本家 CLI の機能追加にアダプターが追随し続けなければならない構造は、その後も変わっていません。

もう一つの制約はトランスポートです。安定版の仕様が定めているのは標準入出力だけで、エージェントはエディタと同じマシンで動く前提になっています。クラウド上の長時間稼働サンドボックスで動くリモートエージェントはこのモデルに収まりません。2026 年 4 月に Transports Working Group が発足し、Streamable HTTP と WebSocket の提案が 7 月に Active になりましたが、参照実装は Goose で進行中の段階とされています。Copilot CLI の TCP モードのように、仕様の外で独自に補っている実装もあります。

## 評価が割れている点

推す側の言い分は、切り替えコストが下がることでエージェント提供者が囲い込みではなく品質で競うようになる、というものです。JetBrains は自社製エージェント Junie を持ちながら他社エージェントを受け入れる立場を取っており、Hacker News では「出来の悪い VS Code フォークが乱立する状況を終わらせてくれるのでは」という声もありました。

懐疑的な側の論点は大きく三つあります。一つ目は名前です。「ACP」は IBM の BeeAI 発の Agent Communication Protocol と略称が衝突しており、そちらは Google の A2A に合流したものの、解説記事が両者を混同する例は今も見られます。発表時の Hacker News スレッド（281 ポイント、98 コメント）でも真っ先に指摘されたのがこの点でした。二つ目はプロトコルの乱立です。MCP、A2A、AG-UI に続いてまた一つ増えるのか、MCP では足りないのか、LSP の拡張ではいけないのか、という疑問が並び、xkcd の「標準」の漫画を引く人もいました。これに対しては、LSP はプログラミング言語のためのものでエージェントを載せるのは範囲の逸脱だ、という反論が同じスレッドに出ています。

三つ目が最も実質的で、VS Code が動いていないことです。Stack Overflow の調査で 75% 超の開発者が使うとされる VS Code について、ACP 対応を求める Issue は「検討中」のままで、担当の Microsoft エンジニア Rob Lourens 氏は 2025 年 9 月に「興味深いが、すぐに実装する予定はない」とコメントしています。The Register は、VS Code はすでにあらゆるエージェントが対応せざるを得ないエディタであり、Microsoft には ACP を支持する動機が最も薄い、と分析しました。同紙はまた、共同開発者である Zed の市場シェアが小さいことも指摘しています。VS Code 向けにはコミュニティ製の ACP クライアント拡張が複数ありますが、ネイティブ対応と比べると完成度に差があるという評価が一般的です。

LSP が普及したのは、最大のエディタを持つ Microsoft 自身が提唱者だったことが大きいとされます。ACP は逆に、2 番手以下のエディタ陣営と後発エージェント陣営の利害が一致して広がった仕様で、最大のエディタと、最も利用者の多いエージェントの一つを持つベンダーが、どちらも正式には乗っていません。それでもレジストリの掲載数が 1 年足らずで 9 から 40 超へ増えたことは、エージェント側の需要が実在することを示しています。

Thoughtworks は Vol.35 で ACP を Platforms の Assess に置きました。評価文は、IDE 内でエージェントを使うにはエディタごとのプラグインが必要という現状を課題として挙げ、ACP を「AI エージェントとホスト環境の間の、オープンで標準的な境界」を確立するものと位置づけています。ホスト環境として IDE だけでなくターミナルや CI/CD パイプラインも挙げている点は、Copilot CLI が示した用途と重なります。関連 blip として 2018 年の LSP と 2025 年の MCP が並べられており、どちらも初出は Assess でした。

## 参考リンク

- [Thoughtworks Technology Radar: Agent Client Protocol (ACP)](https://www.thoughtworks.com/radar/platforms/agent-client-protocol-acp)
- [Agent Client Protocol 公式サイト](https://agentclientprotocol.com/get-started/introduction)
- [The Register: JetBrains backs open AI coding standard that could gnaw at VS Code dominance](https://www.theregister.com/2025/10/07/jetbrains_acp_vs_code/)
- [Hacker News: Agent Client Protocol (ACP)](https://news.ycombinator.com/item?id=45074147)
- [gihyo.jp: JetBrainsとZed、ACP Registryを公開](https://gihyo.jp/article/2026/01/acp-registry)
{% endraw %}
