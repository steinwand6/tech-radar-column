---
layout: post
title: "Ignoring durability in agent workflows"
date: 2026-10-28
vol: "34"
quadrant: "Techniques"
ring: "Caution"
status: ""
dates: ["2026-10-28"]
---

{% raw %}
**「途中で落ちたら最初からやり直し」を前提にしないために**

LLM エージェントは、1 回答えて終わるチャットボットから、モデルとツールを何十回も呼び出しながら数分から数日かけてタスクを進めるものへと変わってきました。それにつれて、分散システムでは昔からある問題がまた表に出てきています。途中でプロセスが落ちたとき、どこまで進んでいたかを誰が覚えているのか、という問題です。Thoughtworks は Vol.34（2026 年 4 月）で「Ignoring durability in agent workflows」を Caution に置き、この問題を無視して本番に出すことを、多くのチームで見られたアンチパターンとして名指ししました。評価文はこうしたシステムについて「開発環境では動くが本番では失敗する」と書いています。

このブリップが指しているのは技術そのものではなく、避けるべき振る舞いです。対になる技術は durable execution（永続実行）です。各ステップの結果をジャーナルに記録しておき、障害のあと再起動したときは、完了済みのステップを実行し直さず記録から結果を返します。こうして処理を中断した地点から再開させます。

**Azure から Uber、そしてエージェントへ**

durable execution の考え方はエージェントより古く、来歴はかなりはっきりしています。Temporal の共同創業者 Samar Abbas は Microsoft 時代に Durable Task Framework を作り、これが後に Azure Durable Functions の基盤になりました。その後 Abbas と Maxim Fateev は Uber で再び組んでワークフローエンジン Cadence を作り、Uber は 2017 年にこれをオープンソース化しています。二人が 2019 年に Cadence をもとに立ち上げたのが Temporal です。当初の主な用途は、決済、注文処理、インフラのプロビジョニングのように、途中で失敗すると後始末が難しい業務フローでした。

エージェントの文脈で再び注目されたのは、エージェントのループがまさに「外部呼び出しが多く、時間が長く、副作用がある」処理だからです。Temporal の公式ブログは、Web 版の OpenAI Codex が Temporal の上に作られていると紹介しています。報道では Temporal の最大の顧客は OpenAI だとされ、Replit も顧客として名前が挙がっています。資金調達もこの流れをよく表しています。Temporal は 2026 年 2 月に a16z 主導で 3 億ドル（評価額 50 億ドル）、9 月には Lightspeed 主導で 5.5 億ドル（評価額 125.5 億ドル）を調達し、どちらの発表でもエージェント需要を理由に挙げています。

**フレームワーク内蔵か、専用ランタイムか**

いまの選択肢は大きく 2 層に分かれます。1 つ目はエージェントフレームワークに組み込まれた永続化で、LangGraph のチェックポイント機能や、Pydantic AI の Temporal 連携・DBOS 連携がこれにあたります。2 つ目は独立した durable execution 基盤で、Temporal のほかに Restate、Golem、Inngest、そして Postgres をバックエンドにしたライブラリ型の DBOS があります。クラウド各社も参入しています。AWS は 2025 年 12 月に、最長 1 年動かせる Lambda durable functions を発表しました。Cloudflare Workflows や Vercel の Workflow も、長時間動く耐久性のあるエージェント向けとして打ち出されています。

Thoughtworks の推奨は段階的です。まずエージェントフレームワークが備える durable execution から始め、ワークフローが重要になったり複雑になったりした段階で専用プラットフォームに移るべきだ、としています。関連ブリップとして、LangGraph と Pydantic AI は Trial、Temporal（2022 年 3 月）・Restate・Golem は Assess に置かれています。

**得るものと払うもの**

得るものははっきりしています。Restate の Giselle van Dongen は 2026 年 6 月のブログで、こんな例を挙げています。あるツールが API 呼び出し、メール送信、DB 書き込みの 3 つを行う途中でプロセスが落ちると、チェックポイントからの再開では 3 つとも実行し直されてしまいます。数日かかる人間の承認待ちも、プロセスを起動したまま待つ必要がなくなります。LLM の呼び出しは 1 回ごとに料金がかかり、やり直すと結果も変わります。そのため「全部やり直せばいい」という従来のバッチ処理の考え方が通じにくい、という指摘は Inngest をはじめ複数のベンダーがしています。

払うものも小さくありません。Temporal について最もよく聞かれる不満は、決定性の制約です。ワークフロー本体は、再生（replay）したときに同じ結果を出す決定的なコードでなければならず、非決定的な処理は「アクティビティ」として外に出す必要があります。この境界が慣れないうちは分かりにくいという声は多くあります。比較記事ではほかに、サーバーとワーカー群を自前で運用するか Temporal Cloud に料金を払うかという運用の負担や、LLM の大きなペイロードのせいでイベント履歴がサイズ上限に近づく問題も挙げられています。Inngest はステップ単位の課金なので、リトライやファンアウトで請求されるステップ数が膨らみやすい点が注意点とされます。Restate は単一バイナリで運用が軽い一方、エコシステムがまだ若いと評されています。

**懐疑論：本当に初日から必要か**

推す側の主張は、Temporal 関連のカンファレンスや記事で繰り返されている「数分以上動くエージェントにとって、durable execution はもはや前提条件だ」というものです。ただし、この種の主張の多くはベンダー自身の発信です。

懐疑的な側の代表例は、2026 年 7 月に Hackernoon に載った「You Don't Need Temporal Yet」です。筆者の Nossa Iyamu は、2,030 件のリードを処理するバッチが 1,244 件目で落ちたという経験を書いています。最初からやり直した結果、約 19 ドル分の LLM 呼び出しに二重に料金がかかり、6 人の見込み客に同じメールを 2 回送ってしまいました。それでも結論は「専用基盤を買え」ではありません。SQLite のステップログと冪等キーで作った約 150 行の仕組みで十分だった、というものです。一方で同じ記事は、自作で踏んだ落とし穴も率直に書いています。ループのインデックスをステップキーにしたため、ある企業のキャッシュが別の企業のリードに紐づいてしまったこと。デプロイでステップの順序が変わり、実行中だったランとずれたこと。そのうえで、マシンが丸ごと失われても耐えたいとき、日単位の承認待ちが必要なとき、多数のワーカーへのファンアウトが必要なときには、Temporal や Inngest に移るべきだとしています。

Hacker News でも、DBOS の Show HN（2025 年 1 月）には「数百行の Python で自作した」「NATS で足りるし、どのみちコードは冪等にしなければならない」といったコメントが付きました。

逆の方向からの批判もあります。先の Restate のブログは、LangGraph、Google ADK、Mastra が採用しているチェックポイント方式は本番に耐える水準に届いていないと主張しています。理由として挙げているのは、二重クリックなどで同じセッションに同時に書き込まれるのを防げないこと、障害が起きたこと自体を検知できないことです。これは、Thoughtworks の「まずはフレームワーク内蔵の仕組みから」という推奨とは温度差がある主張です。

長時間動き副作用を持つエージェントには何らかの耐久性が要る、という点にはほとんど異論がなく、Thoughtworks の Caution もこの点を突いています。意見が割れているのは手段と時期です。自前のステップログで済ませるか、フレームワークのチェックポイントに任せるか、最初から専用ランタイムに乗せるか、その線引きはまだ定まっていません。

## 参考リンク

- Thoughtworks Technology Radar「Ignoring durability in agent workflows」— [thoughtworks.com/radar/techniques/ignoring-durability-in-agent-workflows](https://www.thoughtworks.com/radar/techniques/ignoring-durability-in-agent-workflows)
- Temporal「Building resilient Workflows: from Azure to Cadence to Temporal」— [temporal.io/blog/building-resilient-workflows-from-azure-to-cadence-to-temporal](https://temporal.io/blog/building-resilient-workflows-from-azure-to-cadence-to-temporal)
- Hackernoon「You Don't Need Temporal Yet: Durable Execution for AI Agents in 150 Lines」(2026-07) — [hackernoon.com/you-dont-need-temporal-yet-durable-execution-for-ai-agents-in-150-lines](https://hackernoon.com/you-dont-need-temporal-yet-durable-execution-for-ai-agents-in-150-lines)
- Restate「Agent checkpointing is far from production-grade resiliency」(2026-06) — [restate.dev/blog/why-checkpointing-is-not-production-grade-durable-execution](https://www.restate.dev/blog/why-checkpointing-is-not-production-grade-durable-execution)
- Particula「Durable execution for AI agents（Temporal / Inngest / Restate 比較）」— [particula.tech/blog/durable-execution-ai-agents-temporal-inngest-restate](https://particula.tech/blog/durable-execution-ai-agents-temporal-inngest-restate)
{% endraw %}
