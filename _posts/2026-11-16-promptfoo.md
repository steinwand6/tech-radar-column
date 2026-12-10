---
layout: post
title: "Promptfoo"
date: 2026-11-16
vol: "35"
quadrant: "Languages & Frameworks"
ring: "Trial"
status: ""
dates: ["2026-11-16"]
---

{% raw %}
## 「プロンプトを直したら、別のケースが壊れた」をどう防ぐか

LLM をアプリに組み込むと、プロンプトを一行変えたり、モデルを新しい版に替えたりしただけで、以前は正しく答えていた質問の答えがおかしくなることがあります。出力が毎回変わり、正解も一つに決まらないので、従来の単体テストの書き方がそのまま当てはまりません。2023 年初めの多くのチームは、Playground や Gradio・Streamlit の画面に出力を並べて目で比べていました。Promptfoo は、この「目視で比べる」作業をコマンドラインとテストに置き換えるために生まれたツールです。

作者の Ian Webster 氏は、Discord の AI アシスタント Clyde の開発に関わっていました。AI Engineer World's Fair 2024 の講演では、数億人規模のユーザーに向けた機能の品質を確かめるために、凝った指標より「出力が小文字で始まっているか」のような安くて単純な判定を大量に回すほうが役立った、という経験を語っています。2023 年 5 月の Show HN で、同氏は Promptfoo を「複数のプロンプトと変数を設定し、出力の before / after を並べて比べる CLI」と紹介しました。そこでは「GPT-3.5 から GPT-4 に替える価値があるか」を確かめる、といった使い方が例に挙がっています。

## YAML で書くテストと、攻撃を自動で作るレッドチーミング

Promptfoo は TypeScript で書かれ、`npx promptfoo` で動きます。YAML ファイルにプロンプト、対象モデル、テストケース、期待する条件（assertion）を書く形式です。条件には文字列の一致や正規表現のほか、別の LLM に採点させる `llm-rubric` もあります。同じテストを OpenAI、Anthropic、Google などのモデルに同時に流せるので、モデル間の比較にも使えます。Simon Willison 氏は 2025 年 4 月のブログでこのツールを試し、「オープンソースの選択肢の中でおそらく最も成熟している」と評しました。結果がローカルの SQLite に保存され、自前のツールで直接調べられる点も好意的に書いています。

その後、Promptfoo の重心は品質の評価からセキュリティへ移りました。アプリの目的と気にするリスク（プロンプトインジェクション、情報漏えい、有害な出力など）を設定すると、Promptfoo が攻撃用の入力を生成し、ジェイルブレイクなどの手法を重ねて投げ、応答を採点します。今号の Thoughtworks の評価文が Trial に置いた理由として挙げるのも、主にこの部分です。同社は、ドメイン固有の安全ルールを持つ本番の対話アシスタントでこれを使い、人手で行っていた攻撃の試行を繰り返し実行できるテストにできたと書いています。また、エージェントのツール呼び出しを含む評価や、CI でのゲート（基準を満たさなければリリースを止める仕組み）にも使えると述べています。

## 広がり方と、OpenAI による買収

プロジェクトは 2024 年に会社になりました。共同創業者は Michael D'Angelo 氏で、Andreessen Horowitz と Insight Partners が出資しています。2026 年 3 月 9 日、OpenAI が Promptfoo の買収を発表しました。Promptfoo 側の発表では、これまでの利用者は 35 万人超、月間アクティブは約 13 万人、Fortune 500 の 25% 超のチームが使っているとされています。ただし、これらは企業自身の発表の数字です。Anthropic が公開している開発者向け教材「Prompt Evaluations」でも、モデルに採点させる評価の章で Promptfoo が使われています。採用の広がりは、特定のモデルベンダーに縛られない点に支えられてきたと言えます。

この買収が、評価を割る最大の論点になりました。Hacker News の買収スレッドで、D'Angelo 氏は「同じライセンスで公開を続け、複数のプロバイダへの対応も続ける」と答え、既存ユーザーからは「業界標準を作った」という祝福が寄せられました。一方で懸念も出ています。競合の Repello AI は、OpenAI のモデルを監査する企業が「監査される側が所有するツール」に頼ることになると指摘しました。MIT ライセンスはロードマップの方向までは守らない、とも書いています。ただし Repello は競合製品を売る立場です。また同じ記事は、買収後 2 か月の時点で製品の質は目に見えて落ちていないことも認めています。買収直後の Ask HN には「Promptfoo が OpenAI に買われた今、MCP の開発者は何でテストしているのか」という質問も立ちました。

Thoughtworks の評価文も、OpenAI 傘下になった後も MIT ライセンスでモデル非依存であることを確認しています。そのうえで、高度な攻撃シミュレーションの一部はホスト型サービスに依存するため、どのデータが組織の外に出るかを確認するよう注意しています。実際に公式ドキュメントでは、攻撃用入力の生成は既定で Promptfoo のリモートサービスを使います。`PROMPTFOO_DISABLE_REDTEAM_REMOTE_GENERATION` で手元での生成に切り替えられますが、その場合は「攻撃入力の質が下がる可能性がある」と明記されています。

## YAML という選択と、向かない場面

設計そのものへの批判もあります。2024 年の Hacker News スレッド「Why is promptfoo so popular?」では、「`type: equals` で等価演算子を YAML で再定義している」「設定駆動のアプローチは他の分野では結局コードで書く方式に負けてきた」と、LangFuse などと比べて不満を述べる投稿がありました。これに対して、Rails のコードベースで使っているという開発者は、RAGAS や DeepEval は Python 製で、ホスト型 SaaS は導入に何か月もかかるので、オープンソースの JavaScript 製ツールは事実上これしかなかった、と答えています。宣言的な YAML は差分レビューしやすく、言語を問わず CI に組み込める反面、複雑なロジックを書くと設定ファイルの中にコードが混ざっていきます。この表裏が、評価の分かれ目になっています。

守備範囲の限界も指摘されています。Promptfoo は本番前のテストツールで、運用中の本番エンドポイントに届くプロンプトインジェクションを検知・遮断するものではありません。Thoughtworks も、本番での制御はステートフルなガードレールに任せ、Promptfoo はそのガードレールが機能しているかを確かめる役割だ、と役割分担を書いています。また、買収スレッドでは別の開発者が「eval はモデルが悪い答えを返したことは教えてくれるが、エージェントがその答えをそのままシェルコマンドに流すことは教えてくれない」と述べ、コード側を静的に解析する必要性を訴えていました。

## 代替との位置関係

比較記事では、似た目的のツールとの棲み分けがおおむね次のように整理されています。NVIDIA の garak は、既知の攻撃を集めた大量のプローブでモデルのエンドポイントを広く走査するスキャナです。回帰テストや CI の仕組みは弱いとされます。Microsoft の PyRIT は、複数ターンにわたる独自の攻撃キャンペーンを Python で組み立てるためのフレームワークです。柔軟ですが、準備に手間がかかります。Confident AI の DeepEval と DeepTeam は、pytest に近い書き方で Python チームに馴染みます。その中で Promptfoo は、アプリ全体を対象に、評価とレッドチーミングを同じ設定ファイルと CI に載せられる点で差別化されています。garak で定期的に広く走査し、PyRIT で深掘りし、Promptfoo を日々の回帰テストに使う、という併用を勧める記事も複数あります。

Thoughtworks は 2023 年 9 月の Vol.29 で、Promptfoo をプロンプトのテストツールとして Assess に載せました。3 年後の今号では、自社のプロジェクトで評価・CI ゲート・レッドチーミングまで使い込んだ経験をもとに、Trial に引き上げています。評価文が勧めているのは主にレッドチーミングの用途です。そのうえで、買収後の中立性と、データの社外送信という二つの留保を同時に記している点が、今号の位置付けをよく表しています。

## 参考リンク

- Thoughtworks Technology Radar Vol.35 — Promptfoo: [thoughtworks.com/radar/languages-and-frameworks/promptfoo](https://www.thoughtworks.com/radar/languages-and-frameworks/promptfoo)
- Promptfoo「Promptfoo is joining OpenAI」: [promptfoo.dev/blog/promptfoo-joining-openai](https://www.promptfoo.dev/blog/promptfoo-joining-openai/)
- Simon Willison「Exploring Promptfoo」: [simonwillison.net/2025/Apr/24/exploring-promptfoo](https://simonwillison.net/2025/Apr/24/exploring-promptfoo/)
- Hacker News「Why is promptfoo so popular?」: [news.ycombinator.com/item?id=41084332](https://news.ycombinator.com/item?id=41084332)
- Repello AI「Promptfoo alternatives」: [repello.ai/blog/promptfoo-alternatives](https://repello.ai/blog/promptfoo-alternatives)
{% endraw %}
