---
layout: post
title: "Stacked pull requests"
date: 2026-11-21
vol: "35"
quadrant: "Techniques"
ring: "Caution"
status: ""
dates: ["2026-11-10", "2026-11-21"]
---

{% raw %}
<p class="edition">2026-11-10 配信（Vol.35 / Techniques / Caution）</p>

## レビュー待ちで手が止まる問題

大きな PR はレビューされず、小さく分けると前の PR のマージ待ちで手が止まる。Stacked pull requests はこの待ち時間への答えとして広まった手法です。変更を順序付きの小さな PR の連鎖に分け、各 PR は main ではなく 1 つ下の PR のブランチを base にします。作者は下層のレビュー中も上層を書き進められます。

源流は巨大企業の社内ツールです。Gergely Orosz（The Pragmatic Engineer）の解説によれば、Google は Piper で changelist を「chain」する運用を早くから行い、Meta は Phabricator の Differential で「stacked diffs」を定着させました。OSS では Gerrit の relation chain が同じ発想です。元 Facebook の Jackson Gabbard は 2018 年の記事で、PR は変更の抱き合わせを招くと批判し、「コミット 1 つ＝レビュー 1 つ」を積む方式のほうが生産性が高いと主張しました。


## GitHub 上での再現と普及

GitHub でも base を別の PR に向けることはできましたが、下層を直すたびに上層を手で rebase し直す必要があり、squash merge でハッシュが変わるとスタックの追跡が壊れます。この隙間を埋めるために PyTorch 開発者発の ghstack、Meta の Sapling と ReviewStack、元 Meta エンジニアが創業した Graphite が生まれました。Graphite の公開事例では Shopify が開発者あたりの出荷 PR 数 33% 増、Asana が 30 日で出荷コード 21% 増とされています（ベンダー発表で、統制された比較ではありません）。2025 年 12 月には Cursor が Graphite の買収を発表しました。

2026 年 4 月には GitHub 自身が gh-stack を private preview で公開しました。InfoQ によれば、`gh stack sync` で rebase を全層に連鎖させて一括 force-push し、CI は各 PR が main を直接狙っているかのように走ります。AI エージェント向けのスキルも同梱され、AI が生む大量のコードをさばく手段として関心が急に高まりました。


## 得るものと失うもの

推進派の言い分は「人が読めるサイズ」です。GitHub は 200〜400 行の PR は大きな PR より欠陥が 40% 少なく承認が 3 倍速いという研究を引き、Graphite 共同創業者の Tomas Reimers は 5〜20 層のスタックも実用的だと述べています。

一方で、ツールなしでは連鎖 rebase が避けられず、チーム全員がツールとマージ規約を揃えないと機能しません。Alan West（dev.to）は依存関係を追う負荷が利点を上回るので実用上限は 3〜4 層と書き、Reimers と見立てが大きく違います。Eric Meadows は「Stacked PRs are bad」で、作者のブロックを外す代わりにレビュアーを苦しめると批判し、Shawn Burke（SoFi）は多くのエンジニアには git の技量が足りないと指摘しています。


## 評価の割れ方と Thoughtworks の判断

gh-stack を扱った Hacker News のスレッドは 500 ポイント超を集め、「ようやく来た」という歓迎と「Phabricator や Gerrit が 10 年前にやっていた」という冷ややかな声に割れました。最も多い批判は、GitHub 版がコミットを第一級のレビュー単位にせず interdiff も見られない、本家とは別物だという点です。

代替として比較されるのは、トランクベース開発とフィーチャーフラグです。未完成のコードをフラグで隠して main に入れればスタックは不要という考え方ですが、フラグ負債のコストがあり、実証的な比較データは見当たりません。なお Orosz の記事は、本人が Graphite の小口投資家で引用者の多くが Graphite 社員だと明記しています。

Thoughtworks は Vol.35 でこの手法を Caution に置きました。AI 支援コーディングとともに関心が高まり GitHub がネイティブ対応したことは認めつつ、スタックは事前の分解不足への回避策になりがちで、問題を生むより既存の分解の問題を「露わにする」ものだとしています。最大のリスクは計画の代わりにスタックを使い、それが巨大な変更の言い訳になることで、推奨は作業を最初から小さく独立した単位として仕様化・分割・見積もり・デリバリーすることです。同じ号の Caution には「コーディングのスループットを生産性の指標にすること」も並んでいます。

### 参考リンク

- Thoughtworks Technology Radar Vol.35 — Stacked pull requests: [thoughtworks.com/radar/techniques/stacked-pull-requests](https://www.thoughtworks.com/radar/techniques/stacked-pull-requests)
- InfoQ「GitHub stacked PRs」(2026-04): [infoq.com/news/2026/04/github-stacked-prs](https://www.infoq.com/news/2026/04/github-stacked-prs)
- The Pragmatic Engineer「Stacked Diffs (and why you should know about them)」: [newsletter.pragmaticengineer.com/p/stacked-diffs](https://newsletter.pragmaticengineer.com/p/stacked-diffs)
- Jackson Gabbard「Stacked Diffs Versus Pull Requests」(2018): [jg.gg/2018/09/29/stacked-diffs-versus-pull-requests](https://jg.gg/2018/09/29/stacked-diffs-versus-pull-requests/)
- Graphite 事例（Shopify）: [graphite.com/customer/shopify](https://graphite.com/customer/shopify)

<p class="edition">2026-11-21 配信（Vol.35 / Techniques / Caution）</p>

## 「レビュー待ち」をなくすための積み重ね

大きな変更を 1 本のプルリクエストで出すとレビューが進まず、小さく分けて出すと前の PR がマージされるまで次の作業に手を付けられません。Stacked pull requests（stacked PRs）は、このどちらでもない道として出てきた手法です。変更を「依存関係のある小さな PR の列」に切り、2 番目の PR は main ではなく 1 番目の PR のブランチを、3 番目は 2 番目をベースにします。作者は下の段のレビューを待たずに上の段を書き進められ、レビュアーは 1 段ずつ小さな差分を読めます。

考え方自体は古いものです。Linux カーネルのメーリングリストでは、昔から `git format-patch` と `git send-email` で「パッチシリーズ」を送り、1 パッチずつレビューしてきました。Google は社内の changelist を連ねる「chaining」を使い、Meta は Phabricator のレビューツール Differential でこれを「stacked diffs」と呼んで広めました。Gerrit もコミットごとに Change-Id を振って 1 コミットを 1 レビューとして扱います。Mergify 共同創業者の Julien Danjou は「Twenty years of stacking commits」という記事で、2006 年のパッチメールから OpenStack の Gerrit までの 20 年を振り返っています。そのうえで「レビューの正しい単位はコミットであり、GitHub の PR はその回避策にすぎなかった」と書いています。

GitHub の PR はブランチに紐づくため、積み重ねると下の段が変わるたびに上の段をすべて rebase し、ベースを付け替える手間が生じます。この隙間を埋めるツールとして、元 Meta のエンジニアが創業した Graphite、Meta の Sapling と ghstack、Mergify Stack、Jujutsu（jj）などが生まれました。Graphite は 2025 年 12 月に Cursor に買収されています。そして 2026 年、GitHub 自身が `gh stack` という CLI 拡張とともにネイティブ対応を出しました。4 月に private preview、7 月末に public preview、10 月 6 日に一般提供（GA）という流れです。


## 誰が、なぜ使っているか

The Pragmatic Engineer の Gergely Orosz は、Uber で Phabricator の stacked diffs を使ったことを生産性の「wow」体験として振り返っています。同じ記事では、Phabricator を自社フォークで使い続ける Uber、Twitter/X、Rubrik、Gerrit を使う Wikimedia や Adevinta、Graphite の顧客として Vercel、Ramp、DuckDuckGo、The Browser Company が挙げられています。大きなモノレポで、多くのエンジニアが毎日小さな変更を出し続ける組織ほど恩恵が目立つ、という整理です。

2026 年に関心が急に高まった理由は AI です。コーディングエージェントは 1 回の指示で巨大な差分を出しがちです。GitHub 公式ブログの「Turn one giant AI-generated pull request to a reviewable stack」では、商品検索機能の追加で約 1,700 行の差分が出た例を、データ層・API・接続部・UI の 4 段に分け、段ごとに別のレビュアーが見る手順を紹介しています。Devin は「PR stacks」機能を出し、Mergify は Claude Code などのエージェント向けのスキルを配っています。GitHub の `gh stack` にもエージェントに積み方を教えるスキルが用意されています。Danjou の主張は、エージェントが人間の読める速さを超えて書くようになり、ボトルネックが実装からレビューに移ったというものです。GitHub は GA の告知で、preview 期間中にスタックを使ったリポジトリは他より 9% 多くコードをマージした、という自社の数字を出しています。


## 得るものと払うもの

得るものは、待ち時間の短縮とレビュー単位の縮小です。小さな段は読みやすく、テストしやすく、問題があれば戻しやすくなります。段ごとに承認したり、別の人に並行して見てもらったりもできます。

払うものは主に rebase のコストです。下の段にレビュー指摘が入れば、その上のすべての段を追従させる必要があります。Orosz も Uber 時代には rebase がほぼ毎日の習慣だったと書いています。squash merge との相性や連鎖的なコンフリクトは長く「未解決」とされてきました。GitHub の GA 版は、変わっていないコードの承認を rebase 後も保持する機能、rebase で作り直したコミットへの署名、マージキューへのスタック単位の投入、スタックの自動マージで、この摩擦を減らそうとしています。一方で preview 期間の公式ブログは、Web の「Rebase stack」ボタンを使うとコミットが押した人の名義になり署名が付かない、という注意を書いていました。ツールがまだ動いている途中であることは確かです。

向かない場面についても指摘があります。Danjou は、探索的な作業、密に結合した変更、バグ修正は段に分けにくく、アトミックなコミットと対話的 rebase に慣れていることが前提になると認めています。実務家の Alan West は、スタックの深さは 3〜4 段が現実的な上限だと述べています。


## 割れている評価と Thoughtworks の判断

推進派は、GitHub の参入を「Meta や Google で 10 年使われてきたやり方がようやく主流になった」証拠と見ています。InfoQ によると、GitHub の発表を扱った Hacker News のスレッドは 516 ポイント・282 コメントを集め、反応は割れました。懐疑派の代表的な言い分は「変更は独立しているか依存しているかのどちらかだ。独立なら別々の PR にすればよく、依存しているなら別々にレビューしても意味が薄い」というものです。「複数のコミットを別々の PR にするなら、元の PR がそもそもアトミックではなかったのでは」という声もありました。dev.to では Eric Meadows が、スタックは作者の手を止めないが、レビュアーは文脈を失い、レビューが悪夢になると批判しています。

Thoughtworks は Vol.35 でこの手法を新たに Techniques の Caution に置きました。評価文は、AI 支援コーディングとともに関心が高まったこと、GitHub がネイティブ対応したこと、レビュー待ちの短縮とレビュアーの認知負荷の低下という利点をまず認めています。そのうえで、スタックが事前の分解作業を省く口実に使われやすいと指摘しています。評価文の言葉では「スタックは分解の問題を生むのではなく、もともとあった問題を露わにする」。習慣として積み重ねると、巨大な変更を薄い PR に刻んだだけのものを正当化しかねない、という懸念です。代わりに勧めているのは、仕様化・分割・見積もり・デリバリーの段階から、互いに独立した小さな単位に作業を切ることです。

つまり論点は、スタックという道具の良し悪しよりも、何を解決するために使うかにあります。推進派は「レビューのボトルネックを解く仕組み」と見ています。Thoughtworks や懐疑派は「分解できていない作業を、分解したように見せる仕組み」になる危険を見ています。GitHub が GA を出した直後の号で Caution が付いたこと自体が、このすれ違いをよく表しています。

## 参考リンク（Stacked pull requests）

- Thoughtworks Technology Radar Vol.35 — Stacked pull requests: [thoughtworks.com/radar/techniques/stacked-pull-requests](https://www.thoughtworks.com/radar/techniques/stacked-pull-requests)
- GitHub Changelog — Stacked pull requests generally available（2026-10-06）: [github.blog/changelog/2026-10-06-stacked-pull-requests-generally-available](https://github.blog/changelog/2026-10-06-stacked-pull-requests-generally-available)
- InfoQ — GitHub の stacked PRs preview と Hacker News の反応: [infoq.com/news/2026/04/github-stacked-prs](https://www.infoq.com/news/2026/04/github-stacked-prs/)
- The Pragmatic Engineer — Stacked diffs（Google / Meta / Uber の歴史と採用企業）: [newsletter.pragmaticengineer.com/p/stacked-diffs](https://newsletter.pragmaticengineer.com/p/stacked-diffs)
- Julien Danjou — Twenty years of stacking commits: [julien.danjou.info/blog/twenty-years-of-stacking-commits](https://julien.danjou.info/blog/twenty-years-of-stacking-commits/)
{% endraw %}
