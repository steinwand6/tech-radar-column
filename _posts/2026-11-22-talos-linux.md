---
layout: post
title: "Talos Linux"
date: 2026-11-22
vol: "35"
quadrant: "Platforms"
ring: "Trial"
status: ""
dates: ["2026-11-06", "2026-11-22"]
---

{% raw %}
<p class="edition">2026-11-06 配信（Vol.35 / Platforms / Trial）</p>

## 「Kubernetes ノードに汎用 OS は要るのか」という問いから

Kubernetes を自前のサーバーで動かすチームは、長いあいだ Ubuntu や CentOS のような汎用ディストリビューションの上に kubelet を載せてきました。汎用 OS には SSH、パッケージマネージャ、シェル、cron などがひととおり揃っていて、何かあればログインして直せます。ただその便利さの裏で、ノードごとに手作業の差分がたまる（構成ドリフト）、使っていないパッケージがそのまま攻撃対象になる、OS の更新と Kubernetes の更新を別々に管理しなければならない、といった問題を抱えることになります。

この問題に早くから取り組んだのが CoreOS です。CoreOS Container Linux は「コンテナを動かすためだけの最小 OS」を掲げましたが、2018 年に Red Hat に買収され、2020 年 5 月に EOL を迎えました。その後は Fedora CoreOS、RHEL CoreOS、Kinvolk（のちに Microsoft が買収）によるフォーク Flatcar Container Linux に分かれています。AWS の Bottlerocket や Google の Container-Optimized OS も同じ系譜の製品です。

Talos Linux はこの流れのなかで、Sidero Labs の創業者 Andrew Rynhard が始めたプロジェクトです。Sidero Labs によると、Rynhard はもともと CoreOS を熱心に使っていたものの、Talos は CoreOS とカーネル以外のコードを共有しておらず、「Kubernetes を第一原理にして PID 1 から書き直した」と説明しています。

## 何がそんなに違うのか

Talos には SSH もシェルもパッケージマネージャもありません。Sidero Labs の技術エバンジェリストだった Justin Garrison の記事によると、ユーザーランドのバイナリは 12 個しかなく、init は Go で書かれた machined です。ノードの設定は YAML の machine config を `talosctl` から mTLS で保護された gRPC API に適用して行い、OS はその宣言された状態に収束します。ルートファイルシステムは SquashFS で読み取り専用、アップグレードはイメージを丸ごと差し替える方式です。GPU ドライバや Tailscale のように追加機能が必要な場合は「system extensions」という仕組みで組み込みます。

Thoughtworks は Vol.35 の評価文で、これを Immutable servers（2013 年から Adopt）の考え方に沿ったもの、つまり各ノードを置き換え可能なアプライアンスとして扱う方式と位置づけています。そのうえで、汎用ディストリビューションで起きがちな攻撃対象の広さと構成ドリフトを減らせる点を評価しています。

## 誰が使っているか

採用事例は Sidero Labs 自身が公開しているものが中心で、独立した第三者による事例は多くない点は割り引いて読む必要があります。そのうえで挙げると、Nokia の NESC チームは Talos をプラットフォーム横断の Kubernetes OS に標準化し、1 年で利用規模が 1 万コアから 13 万コアに増え、320 クラスタを運用していると紹介されています。パブリッククラウドの Civo はベアメタルのプロビジョニングを自動化し、データセンターへの出向きと構成ドリフトをなくしたとしています。SaaS の Mynewsdesk は Hetzner のベアメタルに Talos で移行し、インフラ費用を年 18 万ドル（約 90%）削減したという事例があり、ゲームサーバー基盤の Hathora は EKS のコストを理由にベアメタル 8 割・クラウド 2 割の構成に移りました。アドテクの Tremor Video（現 Nexxen）は低レイテンシ用途で Kubespray から Talos に移っています。

Thoughtworks 自身も、AI クラウドプラットフォーム向けに大規模なベアメタル群の上で自前の Kubernetes を Talos で運用し、コントロールプレーンの構築が容易だったと書いています。共通しているのは「マネージド Kubernetes を使わずに、自分でノードを持つ」組織だという点です。最近では GPU を抱えた AI 基盤やエッジでの採用がよく話題になります。Hacker News では、Hetzner や自宅のホームラボで使って満足しているという声も目立ちます。

## 得るものと失うもの

得られるのは、ノードがどれも同じ状態にあるという確かさです。HN のあるユーザーは、PXE ブートと `talosctl reset` で 1 台ずつクリーンインストールし直す運用を挙げ、「いつでもマシンを入れ直せる、置き換えられると分かっている安心感」を語っています。数千台規模で Talos と Alpine の両方を運用しているという別のユーザーは、Alpine のイメージ作成パイプラインは Talos のそれより桁違いに複雑で、「柔軟さのために複雑さを払っている」と比べていました。

失うのは、ノードに入って直接いじる自由です。障害時にシェルで調べる習慣があるチームにとって、これは運用文化そのものを変えることになります。Sidero Labs も公式ブログで「SSH が無いことは最も議論を呼ぶ点」と認め、SSH でのその場の修正を「時速 110km で走りながらボンネットを開けてエンジンを調整するようなもの」にたとえて、意図的な設計だと説明しています。実際には `talosctl` のログ・dmesg・ファイル閲覧 API や、`kubectl debug`、kubectl-node-shell のような特権 Pod で代わりをすることになります。

また Talos は Kubernetes 専用です。ノード上で Kubernetes 以外のものを動かしたい用途には向かず、Sidero Labs も「Kubernetes のためだけのもの」と明言しています。Thoughtworks も、ほとんどの組織は Amazon EKS のようなマネージドサービスを使ってノード OS に触れないので、Talos が関係するのは主に自分でノードを運用するチームだと範囲を絞っています。2022 年の HN でも「EKS/AKS/GKE ではなく Talos を選ぶべき場面は？」という質問があり、Rynhard は「単一クラウドに全面依存しているなら意味は薄いが、マルチクラウド・オンプレ・エッジにまたがるなら一貫性が得られる」と答えています。

## Talos Linux（続き）

## 懐疑的な声

批判は大きく 3 つに分かれます。1 つ目は、宣伝の仕方への疑問です。2024 年に HN で話題になった「Talos Linux にはバイナリが 12 個しかない」という記事には、「init が 400 行未満というが、import しているモジュールを含めればリポジトリ全体で 35 万行の Go がある」「バイナリの数は意味のある指標ではない。十分に枯れていない独自の万能 API サービスより、ls や wc がある方がいい」という指摘が寄せられました。小さく見せていても、その複雑さは API サーバー側に移っているだけだという見方です。

2 つ目は、エコシステムとの摩擦です。2022 年には「SSH が無いことを理由に AWS Marketplace への掲載を断られた」という話が HN に投稿されました。既存のツールや審査基準が「SSH でログインできる OS」を前提にしていることを示す例です。導入のつまずきを訴える声もあり、「1 年近く検討しているがインストールできず、友人も結局 Ubuntu と k3s にした」という書き込みもありました。過去には Talos 0.12 で bootkube ベースのセルフホスト型コントロールプレーンのサポートを打ち切るなど、移行を強いる変更もありました。

3 つ目は、最も新しい論点である所有者の変化です。2026 年 9 月、不動産管理ソフトの Yardi Systems が Sidero Labs を買収しました。Yardi はもともと Talos を本番で使う顧客でした。Sidero 側は Talos を MPL-2.0 のまま維持し、独立した会社として運営を続けると表明しています。さらに Talos にネイティブのハイパーバイザを加え、VM や単体のコンテナも扱えるようにする計画も明らかにしました（日本語報道によると 10 月の TalosCon でアルファ、12 月に GA の予定）。HN のスレッドでは「本番 12 ノードで満足している、このまま続いてほしい」という声がある一方で、「KubeVirt を一級市民にする方向ではなく、なぜ独自に VM を足すのか」「Kubernetes とハイパーバイザの混成には気が進まない」「イメージ配布を自社の Image Factory に限定して ghcr をやめたのは、よくある囲い込みの準備では」といった警戒も並びました。Sidero の営業責任者がスレッドに現れて「自力の成長だけでは得られない後ろ盾を得るための買収だ」と説明しています。Thoughtworks も評価文の最後で、新しいオーナーの方向性を注視すべきだと添えています。

## 代替との比較

似た立ち位置の OS は、どこまで踏み込むかの度合いで並べると分かりやすくなります。Flatcar は CoreOS の直系で、systemd と SSH を残しており、Kubernetes 以外のコンテナホストにも使える最も汎用寄りの選択肢です。ただし比較記事のなかには、自動更新で「いずれノードが再起動する」前提のクラスタ設計が要ると指摘するものもあります。Bottlerocket は AWS 製で、A/B パーティションによる更新と、システム用・ワークロード用に containerd を 2 つ動かす分離設計を持っていますが、ツールやドキュメントは EKS/ECS を前提にしています。Talos はこれらよりさらに踏み込み、SSH も systemd も捨てて API だけで管理する方式です。比較記事の大まかな結論は、「EKS 中心なら Bottlerocket、柔軟な従来型ホストが欲しいなら Flatcar、ベアメタルを含む複数環境で API 管理の最小ノード OS が欲しいなら Talos」というものです。Bottlerocket と Flatcar は Thoughtworks の評価文でも同種の選択肢として名前が挙がっています。

Thoughtworks が今回 Trial に置いた理由は、自社チームが大規模なベアメタル AI 基盤で実際に運用して良い結果を得たことです。一方で Adopt にしなかったのは、対象がマネージドサービスを使わない一部のチームに限られること、そして買収直後で今後の方向性が不透明なことが理由だと読み取れます。ベアメタル回帰や GPU クラスタの自前運用が増えるなかで、「ノード OS をアプライアンスとして扱う」という考え方がどこまで主流になるかは、Talos の今後とあわせて評価が分かれているところです。

## 参考リンク（Talos Linux）

- Thoughtworks Technology Radar Vol.35 — Talos Linux: [thoughtworks.com/radar/platforms/talos-linux](https://www.thoughtworks.com/radar/platforms/talos-linux)
- Talos Linux 公式サイト: [talos.dev](https://www.talos.dev/)
- Hacker News「There are only 12 binaries in Talos Linux」: [news.ycombinator.com/item?id=39594355](https://news.ycombinator.com/item?id=39594355)
- Hacker News「Sidero Labs (Talos Linux) Joins Yardi」: [news.ycombinator.com/item?id=49699204](https://news.ycombinator.com/item?id=49699204)
- Sidero Labs「How Nokia runs one of the world's largest private clouds on Talos Linux」: [siderolabs.com](https://www.siderolabs.com/case-studies/how-nokia-runs-one-of-the-worlds-largest-private-clouds-on-talos-linux)
- Container-Optimized Linux Distributions Compared（Flatcar / Bottlerocket / Talos / Fedora CoreOS）: [dev.to](https://dev.to/matheus_releaserun/container-optimized-linux-distributions-compared-flatcar-bottlerocket-talos-and-fedora-coreos-4fj2)

<p class="edition">2026-11-22 配信（Vol.35 / Platforms / Trial）</p>

## 「OS の面倒を見たくない」から生まれた OS

Kubernetes を自前のサーバーで動かすチームは、クラスタの手前にもう一つ管理対象を抱えています。ノードの Linux です。パッケージの更新、SSH 鍵の管理、CIS ベンチマークに沿った設定、年次のセキュリティ監査。どれもアプリケーションの価値には直結しないのに、手を抜くとノードごとに設定がずれていきます。Talos Linux はこの層をなくすことを狙って作られたディストリビューションです。

InfoQ（2025 年 10 月）の記事によると、開発元の Sidero Labs は、エンタープライズ OS の長いセキュリティ監査への不満から出発し、「Kubernetes を動かすのが目的なら、OS のことは気にしなくて済むべきだ」という結論に至ったと説明しています。母体の Talos Systems は Steve Francis と Andrew Rynhard が 2019 年に立ち上げた会社で、のちに Sidero Labs に改名しました。

設計はかなり割り切っています。カーネルは必要な部分だけにし、ユーザーランドは Go で書き直し、kubelet を動かすのに要るものしか入れていません。InfoQ の記事によると同梱バイナリは 12 個で、SSH もシェルもパッケージマネージャもありません。ノードの操作は `talosctl` から mTLS で保護された gRPC API を叩く形に限られ、設定は YAML で宣言し、アップグレードは OS イメージを丸ごと差し替えます。ノードは「ログインして直すサーバー」ではなく「差し替える家電」として扱われます。

コンテナ専用 OS という考え方自体は新しくありません。CoreOS Container Linux がその代表で、2018 年に Red Hat が CoreOS を買収した後は、Kinvolk が互換の Flatcar Container Linux を引き継ぎました。AWS は 2020 年に Bottlerocket を出しています。Talos はこの流れの中で、SSH まで外して Kubernetes 専用に絞り込んだ点が際立っています。


## 誰が使っているか

公開されている大規模事例は、ほとんどが自社でハードウェアを持つ組織のものです。Sidero Labs が公開した事例では、Nokia の社内クラウドチームが Talos を全プラットフォーム共通の Kubernetes 用 OS に定め、320 クラスタ・13 万コア・5 万 5000 以上の Pod を運用しているとされています。ベアメタルと OpenStack 上の VM の両方で使っているそうです。

フランス国鉄 SNCF の Thomas Comtet 氏は TalosCon 2025 で事例を発表しました。OpenStack をプライベートクラウドの土台にし、その上の Kubernetes ノードに Talos を使っています。InfoQ のインタビューでは、チームのメンバーは OS の専門家ではなく Kubernetes の専門家で、最初から安全な状態で使える点が採用理由だったと語っています。The New Stack の記事では、SNCF のチームが Red Hat OpenShift から Talos への切り替えを「24 時間以内」で済ませたという発言も紹介されています。一方で Comtet 氏は、技術よりも組織の問題のほうが難しかったとも話しています。スクリプトとチケットで運用してきた既存チームを再教育する代わりに、新しいクラウドネイティブチームを作って両者を並存させたそうです。

このほか、Sidero のサイトにはシンガポール取引所、製造業のエッジ機器を扱う CrossnoKaye、ゲームサーバー基盤の Hathora などの事例が並んでいます。ただし、いずれもベンダー自身が公開した事例で、数字は割り引いて読む必要があります。Thoughtworks の評価文では、自社のチームが AI クラウド基盤向けの大規模なベアメタル群で、自前の Kubernetes を Talos 上で動かした経験が採用判断の根拠になっています。

もう一つの広がり方がホームラボです。InfoQ の記事によると、愛好家が自宅で Talos を使い込み、それを職場に持ち込むボトムアップの普及が起きていて、Sidero はそうしたコミュニティのメンバーを採用してもいるそうです。


## 得るものと失うもの

得るものははっきりしています。攻撃対象が小さくなり、ノード間の設定のずれ（構成ドリフト）が起きにくくなり、障害時はノードを作り直せば済みます。2024 年に多くの Linux サーバーに影響した OpenSSH の脆弱性 regreSSHion（CVE-2024-6387）について、OneUptime の解説記事は「そもそも sshd が無いので Talos には影響がなかった」と書いています。ほかにも、ビルドごとの SBOM、再現可能ビルド、Trusted Boot などが規制対応の材料として挙げられています。

失うものは、慣れた「Linux マシン」としての自由です。G2 のユーザーレビューでは、シェルが無いせいでトラブルシュートが直感的でない、標準的な Linux 環境を前提にしたワークロードを載せにくい、従来の Linux に慣れた人には学習曲線が急だ、という声が目立ちます。Hacker News で Kairos（エッジ向けの別のイミュータブル OS）を扱ったスレッドでは、Talos を好意的に見ているユーザーでさえ「サポートされた道から外れると途端に扱いにくい。想定外のケースは GitHub Discussions に書いてリリースを待つしかない」と述べていました。構成がまちまちなベアメタル機は、検証の行き届いたクラウド環境より難しいという指摘もあります。別のユーザーは、起動のたびに sda/sdb のデバイス名が入れ替わり、インストール用 USB を上書きしてしまったと報告しています。

Sidero Labs 自身の比較記事も、Flatcar のような自動アップグレードや更新チャネルの仕組みは Talos に無いと認めています。また、マネージド Kubernetes（EKS や GKE）を使うチームにとっては、そもそもノード OS を選ぶ場面がほとんどありません。Thoughtworks も、Talos が意味を持つのは主に自前でノードを運用するチームだと書いています。


## 世間の評価と Thoughtworks の判断

Talos を推す人の言い分は、Hacker News のあるユーザーの「多くの人が欲しいのは管理すべき Linux マシンではなく Kubernetes のノードだ」という一言にほぼ集約されます。別のスレッドで最上位に付いたコメントは、Ubuntu 上の Kubernetes で悩まされた問題が Talos では起きなかったと書き、Sidero の有償サポートを高く評価していました。ただ、同じスレッドの反論の多くは Talos ではなく「ホームラボに Kubernetes は過剰ではないか」という点に向いていました。Talos の評価は、Kubernetes を採用すること自体への評価と切り離しにくい面があります。

比較の軸はおおむね決まっています。複数の比較記事が共通して挙げる目安は、ノードを自分で所有し構成ドリフトをなくしたいなら Talos、EKS 中心の AWS 環境なら Bottlerocket（ECS にも対応し、バイナリは 250 個以上）、SSH や従来の Linux の道具を残したいなら Flatcar、というものです。

商業面の論点もあります。Talos 本体は MPL-2.0 のオープンソースですが、フリート管理ツールの Omni は Business Source License 1.1 で、本番利用には商用ライセンスが必要です（2030 年に MPL-2.0 へ移行する条項付き）。2026 年 9 月には、不動産管理ソフト大手の Yardi が Sidero Labs を買収しました。Yardi はもともと Talos を本番環境で使っていたユーザーです。Steve Francis 氏はオープンソースへのコミットメントは「この買収で変わることはない」と述べ、Sidero は Yardi 傘下の独立企業として運営を続けるとしています。同時に、VM も扱える Talos Hypervisor を発表し、一般提供は 2026 年 12 月の予定です。

Thoughtworks は Vol.35 で Talos を Platforms の Trial に新規で置きました。理由として、攻撃対象の縮小、構成ドリフトの抑止、ノードの使い捨て化と、ベアメタルでの自社の実践経験を挙げています。比較対象として Bottlerocket と Flatcar にも触れています。一方で、Yardi による買収に言及し、MPL-2.0 のままとはいえ新しいオーナーが今後どう舵を取るかは見守るべきだという注記も付けています。

### 参考リンク

- Thoughtworks Technology Radar Vol.35 — Talos Linux: [thoughtworks.com](https://www.thoughtworks.com/radar/platforms/talos-linux)
- Talos Linux 公式: [talos.dev](https://www.talos.dev/)
- InfoQ「SNCF の Kubernetes 基盤と Talos」(2025-10): [infoq.com](https://www.infoq.com/news/2025/10/sncf-kubernetes-talosos)
- Hacker News（Kairos スレッドでの Talos 比較・不満）: [news.ycombinator.com](https://news.ycombinator.com/item?id=45436148)
- Yardi による Sidero Labs 買収報道 (2026-09): [pulse2.com](https://pulse2.com/yardi-acquires-sidero-labs-to-expand-secure-kubernetes-and-virtualization-infrastructure/)
{% endraw %}
