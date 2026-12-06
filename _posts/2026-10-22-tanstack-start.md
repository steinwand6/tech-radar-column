---
layout: post
title: "TanStack Start"
date: 2026-10-22
vol: "34"
quadrant: "Languages & Frameworks"
ring: "Assess"
status: ""
dates: ["2026-10-22"]
---

{% raw %}
**「Next.js の暗黙の振る舞いに疲れた」という声から**

React でサーバーサイドレンダリング（SSR）をやろうとすると、ここ数年は Next.js がほぼ唯一の現実的な選択肢でした。State of JavaScript 2025 でも Next.js はメタフレームワーク部門で利用率を伸ばし続けています。ところが同じ調査で、Next.js の満足度は下がり続けており、首位の Astro との満足度の差は 39 ポイントに開いたと報告されています。調査側は「機能が多い分、学習曲線と開発体験が犠牲になっている」と分析しています。App Router 以降の `"use client"` / `"use server"` ディレクティブ、何層にも重なったキャッシュ、サーバーコンポーネントとクライアントコンポーネントの境界の分かりにくさが、不満の中心として繰り返し挙がってきました。

TanStack Start は、この「暗黙の規約が多すぎる」という不満に対する一つの回答として出てきたフルスタックフレームワークです。作者は React Query（現 TanStack Query）で知られる Tanner Linsley で、TanStack ブランドのもとでテーブル、仮想リスト、フォーム、そしてルーター（TanStack Router）を順に積み上げてきました。Start はその TanStack Router を土台に、SSR、ストリーミング、サーバー関数、デプロイ用アダプタを足したもので、React と Solid に対応しています。

設計の特徴は「クライアントファースト」と「型安全」です。Next.js が「サーバーが基本で、必要なところだけクライアントにする」発想なのに対し、Start は普通の React アプリとして書き始めて、必要な部分に SSR やサーバー関数を足していく作りになっています。ルート定義、ローダー、サーバー関数の入出力、`<Link>` の遷移先パスやパラメータまでがコンパイル時に型チェックされるため、存在しないパスへのリンクや、ローダーが返す形と画面が期待する形のずれをビルド時に検出できます。

**ビルド基盤をめぐる変遷**

Start は短期間で土台が大きく変わってきました。初期のアルファ版は SolidStart と同じく Vinxi（Nitro・H3・Vite を束ねたサーバー基盤）の上に作られていましたが、v1.121.0 で「devinxi」ブランチが main にマージされ、Vite を直接使う構成に切り替わりました。パッケージ名も `@tanstack/react-start` のようにフレームワーク別に分かれました。LogRocket は、この時期に TanStack Start で起きていた分かりにくいエラーの多くがこの移行による破壊的変更に起因すると解説し、移行理由は公式には明言されていないと書いています。その後 1.0 が安定版として公開され、2026 年には React Server Components（RSC）対応にも取り組んでいます。アルファ・ベータ期に飛び込んだ利用者ほど、この変化の影響を強く受けたことになります。

**誰が何のために使っているか**

公開されている移行事例は、比較的小さなチームが Next.js から乗り換えた話が中心です。

Inngest は 2026 年 1 月、ダッシュボードを Next.js から TanStack Start に移した経緯を公開しました。動機は開発体験で、少人数で何でもやるチームにとって Next.js の認知負荷が高すぎたこと、そしてローカル開発で初回ページ表示に「最低 10〜12 秒」かかっていたことを挙げています。Next.js のアップグレードや Turbopack を 2 回試しても数秒しか縮まらなかったそうです。移行後は初回表示がほぼ 2〜3 秒以内になり、移行作業はエンジニア 1 人が AI の補助を受けて数週間だったと報告しています。一方で、当時の Start はまだリリース候補版で、サーバー用コードとクライアント用コードが誤ってバンドルされる問題に遭遇し、「dev モードを信用せず、早めに何度もビルドせよ」と書いています。本番でしか確かめにくい連携フローで即座にロールバックした場面もあったそうです。

Tightknit は 2026 年 4 月、本番アプリを Next.js から TanStack Start + Cloudflare Workers に移した事例を公開しています。こちらの動機は Vercel への依存で、トラフィックが増えたときの料金とロックインを懸念していました。Cloudflare が Workers 上で TanStack Start を公式にサポートしていたことが決め手になったといいます。代わりに失ったのは Vercel の `vercel/og` による OG 画像生成で、別の Worker で代替したものの、筆者自身が「その場しのぎ」と書いています。キャッシュの仕組みを学び直す必要があったことも挙げています。

AI チャットサービスの T3.chat も Next.js から移行したと伝えられており、もともと Next.js の機能をほとんど使っていなかったことが理由とされます。ただし、バンドルの問題の解決に 1 週間ほどかかったという話も出ています。

**逆方向の移行と、ベンチマークが示すもの**

TanStack Start から Next.js へ戻った事例もあります。LLM Gateway は 2025 年 7 月の changelog で、古いアルファ版の TanStack Start から Next.js へ移行したと報告しました。理由は CPU・メモリ使用量のスパイク、レンダリングの不安定さ、SEO の弱さで、Lighthouse の Performance が 85 から 100、SEO が 80 から 100、Speed Index が 2.4 秒から 1.1 秒に改善したとしています。アルファ版時代の話であることには注意が必要ですが、「ルーティング・レイアウト・デプロイのメンタルモデルは Next.js のほうが単純だった」という評価は、Start を推す側の主張とちょうど逆になっています。

LogRocket が 2026 年 6 月に公開した比較記事では、同じダッシュボードを Next.js 16 と TanStack Start（RSC 有効）で作り比べています。クライアントに送る JavaScript は Start が gzip 後 116KB で Next.js の 193KB より約 4 割少なく、本番ビルドは 1.3 秒対 5.1 秒で約 4 倍速かったそうです。Start の型付きローダーと `router.invalidate()` によるキャッシュ無効化の単純さも評価されています。その一方で、初期セットアップは Next.js が約 3 分、Start が約 8 分、コード量は Start のほうが多く、サーバーとクライアントの境界を間違えたときのエラーメッセージは Next.js のほうが親切だったとしています。結論は「コンテンツ中心で RSC を本番で使うなら現時点では Next.js が安全、操作の多い SPA 型のアプリなら Start が合う。Start の RSC はまだ早い」というものでした。

**得るものと失うもの**

ここまでの事例を並べると、トレードオフはかなりはっきりしています。Start を選ぶと、明示的な設定とルート単位の型安全、Vite による速い開発ループ、Vercel 以外へのデプロイのしやすさが手に入ります。逆に、Next.js が既定で用意しているもの（画像最適化、OG 画像生成、成熟した RSC、豊富な解説記事と採用実績）を自分で補う必要が出てきます。「暗黙が少ない」ことは、裏返せば書くことが増えるということで、LogRocket の比較でコード量とセットアップ時間が増えていたのはその表れです。また、ここ 1〜2 年で土台が Vinxi から Vite へ変わり、RSC 対応も進行中と、変化の速さそのものがリスクだと見る向きもあります。

エコシステムの信頼性という点では、2026 年 5 月 11 日に起きた npm サプライチェーン攻撃も話題になりました。TanStack の事後報告によれば、攻撃者は `pull_request_target` ワークフローの欠陥、フォークからの GitHub Actions キャッシュ汚染、ランナーのメモリからの OIDC トークン抽出を組み合わせ、約 6 分間で 42 個の `@tanstack/*` パッケージに 84 の悪意あるバージョンを公開しました。StepSecurity の研究者が 20 分あまりで検知し、該当バージョンは削除されています。Snyk は、正規の OIDC トークンと SLSA 来歴付きで公開されてしまった点を重く見て解説しています。フレームワークの設計とは別の問題ですが、依存先として TanStack を選ぶかどうかの議論ではこの件が引き合いに出されるようになりました。

**Thoughtworks の判断**

Thoughtworks は Vol.34（2026 年 4 月）で TanStack Start を Languages & Frameworks の Assess に新規で載せました。評価文では、Next.js と同様に SSR やキャッシュを備えつつ、サーバー関数・ローダー・ルーティングにまたがるコンパイル時の型安全によって、壊れたリンクやデータ形状の食い違いを減らせる点を挙げています。明示的な設定を好むため素の React に近い感覚で書け、SSR を段階的に足せることも利点とし、Next.js の強い既定値は内部に詳しくないチームにとって予期しない挙動の原因になりうる、と対比しています。TanStack エコシステム全体が大きく成熟したことにも触れています。

リングは Trial ではなく Assess です。公開されている移行事例の多くがアルファ・ベータ・RC 期のものであり、安定版での長期運用の報告はまだ少ないという状況とも重なります。同じ号では React 本体と Svelte が Adopt に置かれており、TanStack Start の blip ページには関連項目として 2021 年 4 月に Trial で載った Next.js が挙げられています。State of JS 2025 でも TanStack Start は正式な選択肢に入っていなかったにもかかわらず回答者の自由記述で挙げられ、主催者は「来年の正式ランキングで強い存在感を示すだろう」とコメントしています。

## 参考リンク

- Thoughtworks Technology Radar: TanStack Start — [thoughtworks.com/radar/languages-and-frameworks/tanstack-start](https://www.thoughtworks.com/radar/languages-and-frameworks/tanstack-start)
- Inngest: Migrating off Next.js to TanStack Start — [inngest.com/blog/migrating-off-nextjs-tanstack-start](https://www.inngest.com/blog/migrating-off-nextjs-tanstack-start)
- LogRocket: TanStack Start RSC vs Next.js RSC — [blog.logrocket.com/tanstack-start-rsc-vs-next-js-rsc-performance-dx-production-readiness](https://blog.logrocket.com/tanstack-start-rsc-vs-next-js-rsc-performance-dx-production-readiness/)
- LLM Gateway: Next.js migration（TanStack Start からの逆移行） — [llmgateway.io/changelog/nextjs-migration](https://llmgateway.io/changelog/nextjs-migration)
- TanStack: npm supply chain compromise postmortem — [tanstack.com/blog/npm-supply-chain-compromise-postmortem](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem)
{% endraw %}
