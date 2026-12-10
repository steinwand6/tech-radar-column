---
layout: post
title: "Browser-based component testing"
date: 2026-11-04
vol: "34"
quadrant: "Techniques"
ring: "Trial"
status: ""
dates: ["2026-11-04"]
---

{% raw %}
## 「速いが嘘をつく」テスト環境への反省

フロントエンドのコンポーネントテストは、長いあいだ「ブラウザを使わずにブラウザの振る舞いを確かめる」という少し奇妙なやり方で書かれてきました。主役は jsdom です。Node.js の中で DOM API を再現するライブラリで、Jest の既定環境として普及し、React Testing Library と組み合わせるのがここ 10 年ほどの定番でした。実ブラウザを立ち上げないので速く、CI にもそのまま載ります。

一方で、jsdom はあくまで模倣です。レイアウト計算をしないので要素の大きさや位置は取れず、ResizeObserver や IntersectionObserver のような API は存在しないか、テスト側でスタブを書く必要があります。CSS の効き方、フォーカス移動、ポインタイベントの細部も実ブラウザとは違います。その結果、「jsdom では通るのに本番では壊れる」というズレが生まれます。MSW の作者として知られる Artem Zakharchenko は Epic Web Dev の記事「Why I Won't Use JSDOM」で、jsdom を「Node.js で動き、ブラウザのふりをし、結局どちらでもないもの」と評しました。グローバルオブジェクトにパッチを当てる設計や、`fetch is not defined` のような標準 API との食い違いも問題として挙げています。

Browser-based component testing は、こうした不満から出てきたやり方です。E2E のようにアプリ全体を起動するのではなく、コンポーネント単体を本物の Chromium・Firefox・WebKit の中でマウントしてテストします。


## 振り子は一度逆に振れていた

これは古くて新しい話でもあります。Angular は長年 Karma を使い、実ブラウザでユニットテストを動かしていました。ただ起動が重く、設定も煩雑で、テストが不安定になりがちでした。その反動で jsdom ベースの Jest が広まります。Karma はその後 deprecated になり、Angular 21 では Vitest が新規プロジェクトの既定ランナーになりました。

Thoughtworks 自身もこの流れの中にいました。2024 年 10 月号で Adopt に置いた「Component testing」の blip では、ブラウザテストは遅く不安定でデバッグしにくいので、コンポーネントテストには使うべきではない、jsdom などを使ってメモリ上で大量に回すべきだ、と書いています。わずか 1 年半後の Vol.34 で、同じ Thoughtworks が「以前はブラウザベースのツールに反対してきたが、状況は大きく改善した」と立場を改めたことになります。評価文によると、Playwright などを使ったブラウザ上のコンポーネントテストは今や現実的で、むしろ望ましいことも多いそうです。性能面の不利はトレードオフに見合う程度まで小さくなり、フレーキーさも減り、jsdom のような模倣環境より得られる価値が大きいとしています。


## 道具がそろった 2025 年

立場を変えた背景には、ツールの成熟があります。2022 年ごろから Cypress と Playwright がそれぞれコンポーネントテスト機能を出しましたが、Playwright 版は今も experimental のままで、API の破壊的変更もあり得ると明記されています。

流れを決めたのは Vitest の Browser Mode です。Vitest は Vite と設定やプラグインを共有するテストランナーで、Browser Mode では Playwright か WebdriverIO を「プロバイダー」としてテストを実ブラウザ内で動かします。2025 年 10 月の Vitest 4.0 で experimental の扱いが外れ、`toMatchScreenshot` による画像比較（ビジュアルリグレッション）、Playwright Trace の出力、VS Code からのデバッグにも対応しました。VoidZero の発表では、Vitest の週間ダウンロード数は 1 年で 700 万から 1,700 万に増えています。InfoQ によると、React Testing Library の作者 Kent C. Dodds は、Testing Library 相当の API が Vitest にネイティブに実装されたことを受けて、「RTL をアンインストールする人を見てこれほど嬉しいことはない」と発言しています。

エコシステムの側でも採用が進んでいます。Storybook 9 はコンポーネントテストの中心を Vitest アドオンに切り替えました。Story をそのまま Vitest のテストに変換し、既定では Playwright の Chromium 上で Browser Mode を使って実行します。デザインシステムや UI ライブラリのチームは、Story を書くだけで実ブラウザでのインタラクションテストやアクセシビリティチェックまで回せるようになりました。Nuxt UI の大規模なテストスイートを Browser Mode に移しても、ローカルでは 27 秒ほどで終わったという登壇報告も紹介されています。

## 得るものと失うもの

得るのは忠実さです。レイアウトやスクロール、フォーカス、ネイティブイベント、ブラウザ固有の API が、本番と同じエンジンで評価されます。jsdom 向けに書いていたスタブやポリフィルが要らなくなり、テストコードは素直になります。Vitest や Playwright は要素が現れるまで自動で再試行するロケーターを持っているので、非同期 UI のテストで待ち時間を手で調整する必要も減ります。

失うのは速さと手軽さです。グロービスの技術者が Zenn に書いた検証記事は、各所の報告値をまとめています。最小ケースでは Browser Mode が 95ms、jsdom が 75ms と差は小さいものの、初回起動には 5〜10 秒のオーバーヘッドがあるとされます。約 1,200 件のテストを 4 ブラウザで並列に回すと 17 分かかり、jsdom より 30〜40% 遅いという報告もあります。Playwright の issue には、13 件のテストに 1〜1.5 分かかったという声も上がっています。CI ではブラウザのバイナリを入れる手順が増え、Vitest 4 からはプロバイダーが別パッケージになったので依存も増えます。手元では安定していたのに CI ランナーでだけ断続的に落ちる、という事例も報告されています。純粋なロジックや状態遷移のテストまでブラウザに載せると、得るものがないまま遅くなるだけです。


## 推す声と慎重な声

推進派の主張ははっきりしています。テストは実行環境に近いほど価値が高く、模倣環境で通ることにはそれほど意味がない、というものです。Zakharchenko や Kent C. Dodds の Epic Web Dev はワークショップの名前を「Sunsetting JSDOM（jsdom の幕引き）」とし、移行を積極的に勧めています。Vitest チームも、Browser Mode を jsdom や happy-dom の置き換えとして位置付けています。

慎重な声も少なくありません。前述の Zenn 記事は、筆者自身は jsdom で大きな落とし穴に遭ったことはないと書いたうえで、全面移行を急ぐ必要はないと結論づけています。軽いユニットテストは jsdom で速く回し、重要なハッピーパスだけを実ブラウザで確かめる「ハイブリッド運用」を勧めています。2026 年 4 月のあるブログは、Playwright の CT が experimental のまま放置気味であることを挙げ、複数フレームワークにまたがる大規模なコンポーネントテストではフレームワークネイティブな Vitest や Jest に寄せ、Playwright は E2E に使うほうが安全だと主張しています。導入事例を紹介する記事の多くも同じく、「DOM に強く依存するものはブラウザ、それ以外は jsdom」という二層構成を落とし所にしています。

Thoughtworks がこれを Adopt ではなく Trial に置いたのは、この揺れを反映していると読めます。評価文は「多くの場合は望ましい」と書いており、すべてのテストを移せとは言っていません。2024 年に「使うべきではない」と書いた技法を自ら見直した点は、テストのピラミッドの形が道具の進化によって変わりつつあることを示す一例として、業界でも注目されています。

## 参考リンク（Browser-based component testing）

- Thoughtworks Technology Radar: Browser-based component testing — [thoughtworks.com/radar/techniques/browser-based-component-testing](https://www.thoughtworks.com/radar/techniques/browser-based-component-testing)
- Vitest 4.0 リリースブログ（Browser Mode の stable 化） — [vitest.dev/blog/vitest-4](https://vitest.dev/blog/vitest-4)
- Why I Won't Use JSDOM（Artem Zakharchenko, Epic Web Dev） — [epicweb.dev/why-i-won-t-use-jsdom](https://www.epicweb.dev/why-i-won-t-use-jsdom)
- JSDOMを使ったReact Testing Library等のテストが時代遅れかも知れないので調べてみた（GLOBIS, Zenn） — [zenn.dev/globis/articles/d98ea21ce0b887](https://zenn.dev/globis/articles/d98ea21ce0b887)
- Vitest Introduces Browser Mode as Alternative to JSDOM（InfoQ） — [infoq.com/news/2025/06/vitest-browser-mode-jsdom](https://www.infoq.com/news/2025/06/vitest-browser-mode-jsdom)
{% endraw %}
