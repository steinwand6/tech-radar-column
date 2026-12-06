---
layout: post
title: "Apple container"
date: 2026-12-05
vol: "35"
quadrant: "Tools"
ring: "Assess"
status: ""
dates: ["2026-12-05"]
---

{% raw %}
Mac で Linux コンテナを動かすとき、長いあいだ前提になってきたのは「1 台の Linux VM を立て、その中に全部のコンテナを詰め込む」という構成でした。macOS のカーネルには Linux の namespace も cgroup も無いので、Docker Desktop も Colima も Podman も Rancher Desktop も、裏では Linux VM を 1 つ起動し、コンテナはその VM のカーネルを共有します。この構成には昔から決まった不満がありました。VM にあらかじめ割り当てたメモリがコンテナを動かしていない間も居座ること、ホストとのファイル共有が遅いこと、そしてコンテナ同士の隔離が結局は共有カーネル頼みであることです。2021 年に Docker Desktop が一定規模以上の企業に対して有償化されると、ライセンスを避けたい開発者が Colima、Lima、Rancher Desktop、Podman へ流れましたが、「共有 VM」という構造そのものは変わりませんでした。

Apple container は、この構造を OS ベンダー自身が作り直そうとしたものです。2025 年 6 月の WWDC で、Swift 製のパッケージ「Containerization」と、その上に作られた CLI「container」が Apache 2.0 ライセンスで公開されました。1 年後の 2026 年 6 月 9 日、WWDC 2026 に合わせてバージョン 1.0.0 が出ています。

## コンテナ 1 つに VM 1 つ

設計の中心は、コンテナごとに専用の軽量 VM を起動することです。macOS の Virtualization framework の上で、最小構成の Linux カーネルと、vminitd という静的リンクされた init プロセスだけを持つ VM が立ち上がり、その中でコンテナのプロセスが動きます。DevClass の解説によれば、この VM には coreutils も libc も動的ライブラリも入っておらず、攻撃面を削ることが意図されています。イメージは OCI 互換なので Docker Hub のイメージがそのまま動き、ビルドしたイメージは通常のレジストリに push できます。x86_64 のバイナリは Rosetta で実行されます。コンテナはそれぞれ固有の IP アドレスを持ち、Hacker News では「Kubernetes の Pod に近いモデルだ」という指摘がありました。

この方式自体は新発明ではありません。サーバー側では Kata Containers や Firecracker が同じ「コンテナ単位のマイクロ VM」を以前から採っており、Hacker News の最初のスレッド（2025 年 6 月、769 ポイント・409 コメント）でも、その系譜に連なるものだという整理がされていました。違いは、それが開発者のノート PC 向けに、Apple の公式メンテナンスで出てきたという点です。

1.0 では「container machine」というコマンドも加わりました。使い捨てのコンテナではなく永続する Linux 環境を作り、macOS のユーザー名とホームディレクトリをそのまま Linux 側に見せる機能です。The Register の Tim Anderson 氏はこれを「WSL 風のもの」と紹介し、Ubuntu 24.04 のイメージに VS Code のリモート接続をつないで試用した結果を報告しています。

## 誰が何に使っているか

Thoughtworks が挙げる用途は 2 つです。1 つは Docker Desktop のライセンスを避けつつ、Colima のような共有 VM 型より軽い選択肢として使うこと。もう 1 つはローカルでの Testcontainers 実行です。container には Docker API が無いため、コミュニティ製の Socktainer（Swift と Vapor で書かれた、Docker Engine API 互換の REST API を Unix ソケットで提供するデーモン）を挟みます。Socktainer の公式チュートリアルは、環境変数でソケットを指し、Ryuk を無効化して `mvn test` を走らせる手順を載せています。Red Hat 系の Podman Desktop も 2025 年 9 月、Florent Benoit 氏による Apple Container 拡張をテクノロジープレビューとして公開しました。これも Socktainer 経由で、コンテナやイメージの一覧・ログ表示・停止や削除を Podman Desktop の画面から行うものです。

もう 1 つ目立つのが、AI コーディングエージェントの隔離環境としての利用です。Futurum Group の Mitch Ashley 氏は Cloud Native Now の記事で、セキュリティ境界が共有カーネルからハイパーバイザーへ移ることを評価し、AI が生成したコードを開発者のマシンで走らせるチームにとって「コンテナ 1 つに VM 1 つ」はより防御しやすい方式だと述べています。実際、agentkernel や container-mcp のように、macOS 26 以降では Apple container をバックエンドに使い、それ以外では Docker や Podman に切り替えるエージェント向けツールが出てきています。ただし、採用規模を示す独立した統計は見当たらず、現時点で確認できるのは個人や小さなツールの事例が中心です。

## 得るものと失うもの

得るものは隔離とメモリの扱いです。コンテナランタイムにバグがあっても、別のコンテナとの境界はハイパーバイザーが守ります。メモリは固定枠を先取りせず必要に応じて割り当てられ、コンテナを止めればホストに戻ります。Hacker News では、Podman のワークロードを移したら RAM とストレージの使用量が減ったという報告もありました。

一方で、失うものもはっきりしています。最も多い不満は Compose が無いことです。Cloud Native Now によれば、GitHub のコミュニティで最も活発な話題が Compose 対応で、150 件を超える返信が付いているものの、Apple から時期は示されていません。Container-Compose のような第三者製の橋渡しはありますが、対応する機能が無いフィールドは警告を出して読み飛ばす作りで、ワークフローの中核を Apple 以外のツールに頼ること自体を弱点とする声があります。

性能面も一方的ではありません。同記事が引く独立ベンチマークでは、メモリスループットは Docker Desktop を約 33% 上回る一方、コールドスタートは Docker Desktop のほうが約 4 倍速く、npm install のように小さなファイルを大量に扱う I/O も遅れるとされています。コンテナごとにカーネルとページキャッシュを持つことについては、Hacker News で「12 個のコンテナなら 12 個のカーネルか」という問いが出され、オーバーヘッドは無視できないという意見と、削ぎ落とした VM カーネルなら 40MB 程度で済むという見積もりが並びました。

メモリについても留保があります。The Register は技術概要を引いて、VM が動いている間は一度確保したメモリをホストに返せず、取り戻すには VM を再起動するしかないと指摘しています。常駐させる container machine ではこれが効いてきます。同じ記事は、ホームディレクトリが既定で読み書き可能な状態でマウントされるため、Linux 側で動いた悪意あるパッケージが macOS の `.ssh` を読めてしまう点も挙げています（`--home-mount` で変更可能）。

動作環境も狭く、Apple silicon と macOS 26 が事実上の前提です。macOS 15 では vmnet の制約でコンテナ間通信ができず、メンテナーは macOS 26 で再現しない問題には対応しない方針を示しています。Intel Mac は対象外です。

## 世間での位置づけ

比較対象として必ず名前が挙がるのは OrbStack です。OrbStack の開発者 kdrag0n 氏は Hacker News で、OrbStack は Virtualization framework ではなく独自の仮想化スタックを使っており、動的にメモリを解放できる点が強みだと説明しています。利用者の側には「OrbStack との差をほとんど感じない」という声と、年額 96 ドルの料金や将来の値上げを気にして Apple の無償ツールに期待する声の両方があります。影響を受けるのは OrbStack より Docker Desktop だろう、という見方もありました。

Docker Desktop については、CLI・Compose・GUI を含めた使い勝手が利用者をつなぎとめるという意見があり、Apple のツールはスタックのより低い層にあるので直接は競合しないという見方もあります。Docker 自身はエージェント向けにマイクロ VM ベースの Docker Sandboxes を打ち出しており、「VM で隔離する」という方向性では同じ結論に向かっています。Podman 陣営からは、公開当初に別の角度の不満が出ました。Podman のアーキテクト Brent Baude 氏らは、Linux 6.13 系カーネルで Rosetta が異常終了する問題が直らず、Podman のベースイメージを古い Fedora に据え置かざるを得ないと述べています。

Thoughtworks は Vol.35 でこれを Assess に置きました。評価文は、コンテナ単位の VM によるハイパーバイザーレベルの隔離と、停止時にメモリが macOS に戻ることを利点として挙げ、Colima のような共有 VM 型より軽く、Docker Desktop のライセンスを避けられる選択肢だとしています。そのうえで、Socktainer と組み合わせれば高速な起動と厳密なリソース制限が欲しいローカルの Testcontainers 環境に向くこと、container machine が永続的な Linux 環境を提供することに触れています。用途を絞った書き方であり、Docker Desktop の全面的な置き換えとしては扱っていません。Cloud Native Now の結論もほぼ同じで、単一コンテナの用途やハードウェアレベルの隔離が欲しいチームは今から試せるが、複数サービスを組み合わせる開発環境は Compose 対応を待つ段階だとまとめています。

## 参考リンク

- [Thoughtworks Technology Radar: Apple container](https://www.thoughtworks.com/radar/tools/apple-container)
- [apple/container（GitHub）](https://github.com/apple/container)
- [Cloud Native Now: Apple Ships Stable 1.0 of its Native Container Tool for macOS](https://cloudnativenow.com/features/apple-ships-stable-1-0-of-its-native-container-tool-for-macos/)
- [The Register: Apple gives Mac devs a WSL-ish thing to call their own](https://theregister.com/devops/2026/06/11/apple-gives-mac-devs-a-wsl-ish-thing-to-call-their-own/5254153)
- [Hacker News: Containerization is a Swift package for running Linux containers on macOS](https://news.ycombinator.com/item?id=44229348)
{% endraw %}
