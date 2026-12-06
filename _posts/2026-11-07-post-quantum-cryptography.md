---
layout: post
title: "Post-quantum cryptography"
date: 2026-11-07
vol: "35"
quadrant: "Techniques"
ring: "Adopt"
status: ""
dates: ["2026-11-07"]
---

{% raw %}
**今の暗号文を、将来解かれる前提で守る**

インターネットの鍵交換と署名は、ほぼすべて RSA と楕円曲線暗号に頼っています。これらは 1994 年に Peter Shor が示したアルゴリズムにより、十分大きな量子コンピュータで解けることが分かっています。耐量子暗号（PQC）は、格子問題やハッシュ関数など量子計算でも難しいとされる問題の上に作り直した公開鍵暗号の総称です。量子計算機の実用化を待たずに移行が議論されるのは、通信を今傍受・保存し、将来まとめて復号する「Harvest Now, Decrypt Later」が成り立つからで、Thoughtworks も鍵交換の移行が最も急ぐべき領域だとしています。

標準化は NIST が 2016 年に始めたコンペで進み、2024 年 8 月に ML-KEM（旧 Kyber）、ML-DSA（旧 Dilithium）、SLH-DSA（旧 SPHINCS+）が標準になりました。途中、最終候補の署名方式 Rainbow は 2022 年に Ward Beullens がノート PC で週末程度の計算で破り、鍵交換候補の SIKE も同年に KU Leuven の研究者が単一コア約 1 時間で破っています。新しい数学問題の安全性は時間をかけないと分からない、という教訓が後述の「ハイブリッド方式」につながりました。なお OpenSSH は標準化を待たず、2022 年 4 月の 9.0 で NTRU Prime と X25519 のハイブリッド鍵交換を既定にしており、実運用側が先行した例として挙げられます。

**どこまで使われているか**

鍵交換はすでに大規模運用に入っています。Chrome は 2024 年に X25519 と Kyber のハイブリッド鍵交換を既定で有効にし、同年中に標準版の X25519MLKEM768 へ切り替えました。Cloudflare は 2025 年の年次レポートで人間由来トラフィックの 52% が耐量子の鍵交換で守られていると報告し、2026 年には 65% 超とされています。OpenSSH は 2025 年 4 月の 10.0 で mlkem768x25519-sha256 を既定にし、Signal（PQXDH、SPQR）や Apple の iMessage（PQ3）も導入済みです。Java は JDK 24、Go は 1.24 で ML-KEM を標準ライブラリに入れました。

一方、署名と証明書は途上です。ML-DSA-44 の署名は約 2.4 KB で、ECDSA P-256 の 64 バイトとは桁が違います。TLS の証明書チェーンにそのまま入れるとハンドシェイクが十数 KB に膨らみ、往復が増えると指摘されています。Google と Cloudflare は対策として、CA が Merkle 木の根にまとめて署名する Merkle Tree Certificates（MTC）を IETF で提案しています。Chrome は MTC のみを受け入れる耐量子用ルートストアの構想を示し、従来型の X.509 に PQC 署名を載せた証明書をルートストアに加える予定はないとしています。Cloudflare も約 1,000 枚の証明書でこの実験に参加しています。つまり Web の認証については、アルゴリズムの置き換えだけでなく PKI の仕組みそのものを変える方向で進んでいます。

**トレードオフ**

得るものは、保存された通信が将来復号されるリスクの低減です。失うものは、鍵・署名サイズの増加による帯域と遅延、新しい実装の脆弱性リスク、移行コストです。Chrome がハイブリッド鍵交換を有効にした際は、ClientHello が複数パケットに分かれて一部のミドルボックスが接続を落とす問題が出ました。ML-KEM の実装でも 2023 年末、除算のタイミング差から秘密鍵を推測できる「KyberSlash」が見つかっています。

企業側の最大の障壁は、どこでどの暗号を使っているか把握できていないことだとされます。Entrust と Ponemon の 2026 年 1 月の調査では、41% が暗号資産の棚卸しができないことを最大の懸念に挙げ、暗号を切り替えやすくする「クリプトアジリティ」戦略を完全に実装済みと答えたのは 26% でした。一方で NIST は RSA と楕円曲線を 2030 年に非推奨、2035 年に禁止とする案を示し、英国 NCSC も 2035 年までの移行完了を求めています。EU も 2030 年までに高リスク領域の移行を終える道筋を示しています。ただし、この種の調査の多くは PKI や証明書管理を売るベンダーによるもので、数字の扱いには注意が必要だという見方もあります。

**割れている評価**

最大の論点は「ハイブリッドか単独か」です。Daniel J. Bernstein らは、SIKE のように新方式が突然破られうる以上、X25519 と組み合わせて片方が破られても安全なハイブリッドにすべきだとして、IETF TLS ワーキンググループで単独 ML-KEM の標準化に強く反対してきました。NSA は CNSA 2.0 で単独の ML-KEM-1024 を求める立場で、2025〜2026 年にかけて議論が続いています。現状ではハイブリッドの X25519MLKEM768 が事実上の標準として広く展開されています。

脅威の時期そのものへの懐疑もあります。オークランド大学の Peter Gutmann は講演「Why Quantum Cryptanalysis is Bollocks」で、量子コンピュータは小細工なしでは 21 より大きな数も因数分解できておらず、PQC 移行は本当に難しい課題から目をそらす「気晴らし」だと批判しました。Gutmann は Stephan Neuhaus との論文で、これまでの量子因数分解のデモは因数が近いなど特殊な数を選んだもので、同じ結果は古い家庭用コンピュータでも再現できると皮肉っています。移行を急ぐ側は、解読に必要な資源の見積もりが急速に下がっている点を挙げます。Google の研究者は 2025 年に RSA-2048 の解読に必要な量子ビットを 100 万未満と見積もり直し、2026 年 3 月には楕円曲線の解読コストをさらに下げる研究が出ました。Cloudflare はこれを受け、認証を含む完全な耐量子化の目標を 2029 年に前倒ししています。中間目標として、2026 年半ばにオリジン接続で ML-DSA による認証、2027 年半ばに訪問者接続で MTC を掲げています。

Thoughtworks は Trial を経ずに Adopt に置き、新規案件では耐量子暗号を必須にし、既存システムの移行計画を前倒しするよう求めています。理由として、各国政府が 2030〜2035 年を期限に据えていること、そして言語やインフラの最新版がネイティブに対応し、多くの場合はアップグレードと設定変更で有効にできる段階に来たことを挙げています。

**参考リンク**
- Thoughtworks Technology Radar Vol.35 — Post-quantum cryptography: [thoughtworks.com/radar/techniques/post-quantum-cryptography](https://www.thoughtworks.com/radar/techniques/post-quantum-cryptography)
- OpenSSH: Post-Quantum Cryptography: [openssh.org/pq.html](https://www.openssh.org/pq.html)
- Cloudflare: post-quantum roadmap（2029 年前倒し）: [blog.cloudflare.com/post-quantum-roadmap](https://blog.cloudflare.com/post-quantum-roadmap/)
- The Register: Peter Gutmann の量子暗号解読への批判: [theregister.com/2025/07/17/quantum_cryptanalysis_criticism](https://www.theregister.com/2025/07/17/quantum_cryptanalysis_criticism)
- D. J. Bernstein のブログ（2024-01-02、ハイブリッド方式の擁護）: [blog.cr.yp.to/20240102-hybrid.html](https://blog.cr.yp.to/20240102-hybrid.html)
{% endraw %}
