# Radar コラム

Thoughtworks Technology Radar の blip を 1 日 1 本、「業界でどう扱われているか」の視点で解説した記事を Jekyll + GitHub Pages で公開する。記事は毎朝の Claude Routine が追加する。

## 構造

- `_posts/YYYY-MM-DD-<slug>.md` — 記事。1 本 1 ファイル。ファイル名の `<slug>` が技術の ID で、配信済みの判定にも使う
- `index.html` — 一覧。リング・象限・未読で絞り込める。既読状態はブラウザの localStorage に保存
- `_layouts/` `assets/` — 見た目

## 記事の形式

```
---
layout: post
title: "技術名"
date: YYYY-MM-DD
vol: "35"
quadrant: "Techniques" | "Tools" | "Platforms" | "Languages & Frameworks"
ring: "Adopt" | "Trial" | "Assess" | "Caution"
status: "新規" | "前号 Trial から移動" | ""
dates: ["YYYY-MM-DD"]
---

{% raw %}
本文（Markdown。見出しは ## から。末尾に「## 参考リンク」）
{% endraw %}
```

本文は `{% raw %}` 〜 `{% endraw %}` で囲む。GitHub Actions の `${{ }}` のような記法が Liquid として解釈されるのを防ぐため。

## slug の決め方

技術名を小文字にし、括弧内を除き、英数字以外を `-` に置き換え、前後の `-` を取る。
例: `Open Data Contract Standard（ODCS）` → `open-data-contract-standard`、`MCP by default` → `mcp-by-default`
