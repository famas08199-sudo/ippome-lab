# ゼロ歩目

「知らないだけで、やってみたら良かったり楽しかったりするもの」を、ゼロ歩目（のぞいてみる）→ 一歩目（最初の1回）→ 二歩目（ちゃんと知る）の順に案内するサイトです。

- `index.html` と `_redirects` … トップに来た人を `/zero/` へ移動させる
- `zero/` … ゼロ歩目（今の入口）
  - `index.html` … テーマ一覧と7テーマの体験（`/zero/#bousai` のように # でテーマを指定できる）
  - `テーマ-1.html` が一歩目、`テーマ-2.html` が二歩目ガイド（遊ぶ：kokunai / park / museum / onsen（サウナ。#sauna でも開く） / pc / travel、暮らし：money / kakeibo / exercise / bousai / organ）
  - `z.css` … ゼロ歩目の全ページ共通のデザイン
- `lab/index.html` … 前の形の一歩目ラボ（残してある）
- `guide/index.html` … 前の形の二歩目ガイド（残してある）

ビルドは不要です。HTMLをそのまま公開します。

作成：唐沢（https://note.com/regal_squid6765
