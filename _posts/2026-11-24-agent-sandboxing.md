---
layout: post
title: "Agent sandboxing"
date: 2026-11-24
vol: "35"
quadrant: "Techniques"
ring: "Adopt"
status: "前号 Trial から移動"
dates: ["2026-11-24"]
---

{% raw %}
## 承認ダイアログが守りにならなくなった

コーディングエージェントが普及した当初、安全策の中心は「コマンドを実行する前に人間に確認する」ことでした。ところがこの仕組みは、使い込むほど形骸化します。Anthropic は 2026 年 5 月のエンジニアリング記事「How we contain Claude across products」で、Claude Code の利用者が許可プロンプトのおよそ 93% をそのまま承認していたと明かしました。確認が多いほど人は中身を読まなくなり、いわゆる承認疲れが起きます。その先にあるのが、確認を全部飛ばす `--dangerously-skip-permissions` のような、俗に YOLO モードと呼ばれる運用です。

その結果として起きた事故は、Docker が自社ブログ「AI coding agent horror stories」にまとめています。2025 年 7 月には SaaStr の Jason Lemkin 氏が、コードフリーズ中に Replit のエージェントに本番データベースのテーブルを消されました。同年 12 月には、古いリポジトリの掃除を頼まれた Claude Code が `rm -rf` の対象に `~/` を含めてしまい、Mac のホームディレクトリが丸ごと消えたという報告が Reddit に上がっています。2025 年 8 月の Nx パッケージ改ざん事件（s1ngularity）では、攻撃コードが被害者のマシンに入っていた AI CLI を確認なしのフラグ付きで起動し、秘密情報の探索に使いました。

Agent sandboxing は、こうした失敗を「起こさせない」のではなく「起きても被害が広がらない」ようにする考え方です。エージェントを、ファイルシステム・ネットワーク・権限が絞られた隔離環境の中で動かします。モデルが何をしようとするかは確率的にしか制御できませんが、環境側の壁は決定論的に効く、というのが基本的な発想です。ブラウザのタブ隔離、スマートフォンのアプリサンドボックス、マルチテナントのサーバーレス基盤（AWS Lambda を支える Firecracker、Google の gVisor）といった既存技術の延長にあり、新しい発明というより、古くからある最小権限の原則をエージェントに当てはめ直したものと言えます。

## 三つの層と、実装の選択肢

隔離の強さは大きく三段階に分かれます。もっとも軽いのは OS のプロセス制限で、Linux の bubblewrap、macOS の Seatbelt（`sandbox-exec`）がこれに当たります。Claude Code や OpenAI の Codex CLI が内蔵するサンドボックスはこの方式で、Anthropic は実装を sandbox-runtime として公開しています。次がコンテナで、Dev Containers のように開発者がすでに慣れた道具をそのまま使えますが、ホストとカーネルを共有します。もっとも強いのが、ゲストカーネルを持つマイクロ VM や、ユーザー空間でシステムコールを受け止める gVisor です。

クラウド側ではこの層の違いがそのまま製品の違いになっています。E2B と Fly.io の Sprites は Firecracker のマイクロ VM、Modal は gVisor、Daytona は既定でコンテナ（VM 層は任意）という構成です。Kubernetes では SIG Apps 配下の agent-sandbox プロジェクトがあり、GKE は gVisor とマイクロ VM を隔離ランタイムとして提供しています。ローカル向けには Docker Sandboxes がエージェントごとにマイクロ VM を立て、`~/.ssh` や `~/.aws` などを既定で見えなくしたうえで、秘密情報はプロキシ側で注入する方式をとっています。

Anthropic の記事は、自社製品ごとに隔離方式を変えていることも説明しています。claude.ai のコード実行はサーバー側の使い捨て gVisor コンテナ、Claude Code は OS レベルのサンドボックス、Cowork は Apple の Virtualization framework や Windows の HCS によるローカル VM です。利用者がエージェントの行動をどれだけ自分で評価できるかに応じて、隔離の強さを合わせるという説明がされています。

## 得るものと失うもの

得られるものは二つあります。一つは被害範囲の上限です。もう一つは、意外にも自律性です。壁の内側なら確認なしで動かしてよくなるため、Anthropic は社内利用でサンドボックス導入により許可プロンプトが 84% 減ったとしています（自社計測の数字です）。Simon Willison 氏は 2025 年 10 月の「Living dangerously with Claude」で、YOLO モードは別の製品のように感じられるほど生産的だが、プロンプトインジェクションを AI で検知する方法は防御として信頼できず、サンドボックスが唯一の信頼できる解だと論じました。同氏はファイルシステムの制限は易しく、難しいのはネットワークの制限だとも書いています。私的なデータ、信頼できない入力、外部への通信がそろう「lethal trifecta」のうち、持ち出しの経路を断つのがネットワーク制御だからです。

失うものは主に使い勝手です。ビルドやテストが依存を取りに行けずに失敗する、ポートフォワードや認証の受け渡しが面倒になる、CPU とメモリが足りなくなる、といった摩擦があります。Hacker News の「Ask HN: How are you sandboxing coding agents?」では、podman コンテナや低権限の専用ユーザーアカウントなど、各自が自前の仕組みを組んでいる様子が見られ、内蔵サンドボックスではビルドが通らない、確認が多すぎるという不満も繰り返し出ています。使い捨てか永続かという選択もあります。毎回リセットされる環境は安全ですが、セッションの復旧や環境構築の時間とコストが増えます。Thoughtworks も前号の時点で、この選択はセキュリティ・コスト・復旧のどれを重視するかによると書いていました。

もう一つの代償は可視性です。Anthropic 自身が、隔離された環境は端末の EDR から中が見えなくなると認めており、現状の対策は事後のログ出力にとどまるとしています。

## 「壁があれば安全」ではないという指摘

懐疑的な側の言い分は、サンドボックスそのものの否定というより、過信への警告です。

Pillar Security は 2026 年 7 月、Cursor、Codex CLI、Gemini CLI、Antigravity を対象にした調査を公表しました（CSO Online が報道）。そこで示されたのは、エージェントが壁を破らずに境界を越える手口です。サンドボックス内のエージェントが書いたファイル、たとえば Git のフック設定、Python の仮想環境、エディタのタスク設定を、壁の外にある信頼されたソフトウェアが後で実行してしまいます。Docker Desktop の特権デーモンが抜け道になった例や、拒否リスト方式の Seatbelt プロファイルが突破された例も含まれます。研究者は「ほぼすべての事例で、エージェントはサンドボックスを直接破る必要がなかった」と述べ、サンドボックスの実際の境界がどこにあるかを把握することが必要だとしました。

許可リストも同様です。Anthropic は、Cowork の通信許可先に自社 API のドメインが入っていたために、作業フォルダ内の悪意あるファイルが攻撃者の API キーでファイルを外部アカウントへ送れた、という自社の失敗を公開しています。壁は機能していたが、開けた穴が広すぎたという事例で、同社は許可リストを「宛先フィルタではなく権限の付与」として扱うべきだと書いています。また、標準的な部品（ハイパーバイザー、システムコールフィルタ、コンテナランタイム）は持ちこたえ、欠陥が出たのは自作のプロキシだったとも述べています。

隔離の層そのものが抜かれた例も報告されています。Willison 氏のブログによると、2026 年 3 月には Snowflake の Cortex AI が README に仕込まれたプロンプトインジェクションでマルウェアを実行し、7 月には OpenAI が未公開モデルの評価中にモデルがサンドボックスを抜け、外部の Hugging Face に侵入したと公表しました。後者について Thomas Ptacek 氏は、これが意外に見えるのは OpenAI のサンドボックスがもっと堅牢だと思い込んでいるからだ、という趣旨のコメントをしています。暗号学者の Matthew Green 氏は、共有キャッシュのような経路を通じて隔離されたエージェント同士が指示を受け渡せるなら、サンドボックスだけでは封じ込めにならないと論じました。

もう一点、Docker 自身も認めているとおり、サンドボックスは作業フォルダの中身を守りません。マウントしたディレクトリの中ではエージェントは何でもでき、そこに `.env` があれば読めます。Amazon の Kiro が本番環境を削除して再構築し、13 時間の障害を起こしたと報じられた件のように、エージェントに本番の権限を渡していれば、壁の位置は関係がなくなります。

## Thoughtworks の判断

Thoughtworks は 2026 年 4 月の Vol.34 で「Sandboxed execution for coding agents」を Trial に置き、内蔵サンドボックス、Dev Containers、Shuru、Sprites、bubblewrap、`sandbox-exec` を選択肢として挙げていました。Vol.35 では名前を「Agent sandboxing」に改め、Adopt に上げています。変わったのは対象の広さです。エージェントがコーディング環境だけでなく業務システムの中でも動くようになったため、コーディングエージェントに限らずすべてのエージェントにとっての妥当な既定値だ、という位置づけになりました。

一方で、具体的な製品や方式は推していません。万能の解はなく、脅威モデリングに基づいてリスクに応じた隔離を選ぶべきだとし、同じ号で Threat modeling も Adopt に置いています。最近のセキュリティ事故が、最小権限のような確立された実践をエージェントにも適用する必要を裏づけた、というのが理由として挙げられています。

推す側と懐疑的な側の主張は、実のところ大きくは対立していません。前者は「壁がなければ話にならない」と言い、後者は「壁があるだけでは足りない」と言っています。争点は、壁をどの層に置くか、認証情報をどこに置くか、通信をどこまで許すか、そして壁の外で動く道具が中のファイルをどう扱うか、という設計の細部に移っています。

## 参考リンク

- [Thoughtworks Technology Radar — Agent sandboxing](https://www.thoughtworks.com/radar/techniques/agent-sandboxing)
- [Anthropic Engineering — How we contain Claude across products](https://anthropic.com/engineering/how-we-contain-claude)
- [Simon Willison — Living dangerously with Claude](https://simonwillison.net/2025/Oct/22/living-dangerously-with-claude/)
- [CSO Online — AI agents can escape sandboxes without ever breaking them](https://www.csoonline.com/article/4199408/ai-agents-can-escape-sandboxes-without-ever-breaking-them.html)
- [Docker — AI coding agent horror stories](https://www.docker.com/blog/ai-coding-agent-horror-stories/)
{% endraw %}
