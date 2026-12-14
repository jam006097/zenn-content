---
title: "Shopify のテーマ拡張で「動くバッジ」を作るときの3つの配慮"
emoji: "🫧"
type: "tech"
topics:
  - shopify
  - css
  - accessibility
  - liquid
  - vitest
published: true
published_at: "2027-02-17 08:00"
---

## はじめに

筆者の Shopify アプリ「[在庫わずかバッジ](https://apps.shopify.com/shopify-application-568)」は、在庫が少ない商品に「残り○点」を出すだけのアプリです。今回、バッジの前に付けるアイコンと、パルス・点滅・揺れの「動き」を選べるようにしました。

![アイコン5種類を3つの形で並べた表](/images/shopify-badge-motion-reduced-motion/icons.png)
*アイコンは文字色で描くので、どの形・色にも合います*

![動きの途中のコマ](/images/shopify-badge-motion-reduced-motion/motion.png)
*左からパルス・点滅・揺れ*

似たアプリの多くは、バッジがずっと点滅したり揺れたりします。目立ちますが、動きで酔う人や、集中を乱される人もいます。この記事では、動きを足すときに決めた3つの配慮と、それをテストで固めた方法を説明します。

1. 動きを控えたい人には、そもそも動きを定義しない
2. 初期設定では約4秒で止める
3. 「なぜ動かないのか」をテーマエディタで教える

## Liquid は class を付けるだけ

動きそのものは CSS の `@keyframes` で書き、Liquid はブロックの設定に応じて class を足すだけにしました。

```liquid:snippets/low_stock_badge_content.liquid
{% if animated %}
  {% assign badge_class = badge_class | append: ' low-stock-badge--animate-' | append: animation %}
  {% if settings.animation_duration == 'loop' %}
    {% assign badge_class = badge_class | append: ' low-stock-badge--animate-loop' %}
  {% endif %}
{% endif %}
```

設定の初期値はどれも「なし」です。すでにバッジを置いているストアの表示は、HTML も含めて変わりません。

## 配慮1：動きを控えたい人には定義しない

OS で「視差効果を減らす」（Windows は「アニメーション効果」をオフ）を選んだ人のブラウザでは、`prefers-reduced-motion: reduce` になります。

よくある書き方は「動きを書いて、`reduce` のときに `animation: none` で打ち消す」ですが、逆にしました。アニメーションを `no-preference`（特に希望なし）の中にだけ書きます。

```css:assets/low-stock-badge.css
@media (prefers-reduced-motion: no-preference) {
  .low-stock-badge--animate-pulse:is(.low-stock-badge--pill, .low-stock-badge--urgent) {
    animation: zaiko-low-stock-badge-pulse 1.2s ease-in-out 3;
  }

  @keyframes zaiko-low-stock-badge-pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.08); }
  }
}
```

打ち消す方式だと、あとから足した動きで打ち消しを書き忘れても気づけません。定義する側を囲っておけば、書き忘れようがありません。

`@keyframes` の名前はページ全体で共通です。テーマの `pulse` とぶつからないよう、アプリ名の接頭辞を付けています。

## 配慮2：初期設定では約4秒で止める

アクセシビリティの指針 WCAG 2.2.2 では、自動で5秒を超えて動き続けるものには、止める手段が要るとされています。止めるボタンを付ける代わりに、回数を決めて止めました。パルスは 1.2 秒 × 3 回、点滅は 1 秒 × 4 回で、どれも約4秒です。

「ずっと動かしたい」マーチャントもいるので、設定「動く長さ」で選べるようにしました。回数だけを上書きします。

```css:assets/low-stock-badge.css
/* 上の3つより後に書き、回数だけを上書きする */
.low-stock-badge--animate-loop:is(.low-stock-badge--pill, .low-stock-badge--urgent) {
  animation-iteration-count: infinite;
}
```

セレクタの強さが同じなので、後に書いた方が勝ちます。このルールも `no-preference` の中にあるので、「ずっと」を選んでも、動きを控えたい人には動きません。

## 配慮3：「なぜ動かないのか」をテーマエディタで教える

ここが一番の落とし穴でした。マーチャント自身の Mac が「視差効果を減らす」になっていると、テーマエディタで何度設定を変えてもバッジは動きません。不具合に見え、原因を探すのに時間がかかります。

困るのは、端末の設定が Liquid では分からないことです。Liquid は Shopify のサーバーで HTML を作るので、見ている人の端末のことは知りません。そこで役割を分けました。

```liquid:snippets/low_stock_badge_product.liquid
{%- if request.design_mode -%}
  {%- if settings.animation == 'pulse' or settings.animation == 'blink' or settings.animation == 'shake' -%}
    <template data-reduced-motion-notice>{{ 'editor.reduced_motion' | t }}</template>
  {%- endif -%}
{%- endif -%}
```

`request.design_mode` はテーマエディタの中だけ `true` です。お客様のページにはこの `<template>` 自体が出ません。表示するかどうかは、ブラウザで動く JS が決めます。

```js:assets/low-stock-badge.js
noteReducedMotion() {
  const notice = this.querySelector(":scope > template[data-reduced-motion-notice]");
  if (!notice) return;
  if (!window.matchMedia?.("(prefers-reduced-motion: reduce)").matches) return;
  if (document.querySelector(".low-stock-badge-motion-notice")) return; // 1ページに1つ

  const note = document.createElement("p");
  note.className = "low-stock-badge-motion-notice";
  note.textContent = notice.content.textContent.trim();
  this.append(note);
}
```

![テーマエディタの中だけに出る案内](/images/shopify-badge-motion-reduced-motion/reduced-motion-notice.png)
*減らす設定の端末で、テーマエディタの中だけに出る案内*

設定欄の説明（schema の `info`）にも同じことを書きました。設定を選ぶ段階で気づけるようにするためです。

![設定欄の説明](/images/shopify-badge-motion-reduced-motion/theme-editor-motion-info.png)

## 決まりをテストで固める

「5秒以内に止める」「動きを控えたい人には動かさない」は、あとで誰かが `infinite` に変えると簡単に崩れます。そこでテストにしました。

CSS は文字列として読み、`animation:` の「長さ × 回数」が5秒以内で、`infinite` が無いことを確かめます（Vitest）。

```ts
for (const declaration of declarations) {
  expect(declaration).not.toMatch(/infinite/);
  const duration = declaration.match(/(\d*\.?\d+)(m?s)\b/);
  const count = declaration.match(/(?:^|\s)(\d+)(?:\s|$)/);
  const seconds = Number(duration![1]) / (duration![2] === "ms" ? 1000 : 1);
  expect(seconds * Number(count![1])).toBeLessThanOrEqual(5);
}
```

JS のテストを動かす jsdom には `matchMedia` がありません。テストの中で「減らす設定の端末」を作って差し替えます。

```ts
function useReducedMotion(reduce: boolean) {
  window.matchMedia = ((query: string) => ({
    matches: reduce && query.includes("prefers-reduced-motion: reduce"),
    media: query,
  })) as unknown as typeof window.matchMedia;
}
```

本物のブラウザでは Playwright で開発ストアを開き、動いているアニメーションの名前と長さを読みます。減らす設定は `emulateMedia` で再現できます。

```ts
const [first] = await badge.evaluate((el) => el.getAnimations().map((a) => ({
  name: (a as CSSAnimation).animationName,
  endTime: a.effect?.getComputedTiming().endTime,
})));
expect(first.endTime).toBeLessThanOrEqual(5000);

await page.emulateMedia({ reducedMotion: "reduce" });
await page.reload();
expect(await badge.evaluate((el) => getComputedStyle(el).animationName)).toBe("none");
```

## つまずいたこと：横幅いっぱいの箱は拡大の中心がずれる

文字だけのバッジは `<p>` で、横幅いっぱいの箱です。これをそのまま `scale` すると、箱の中心（画面の真ん中あたり）を軸に広がり、左に寄った文字が横にずれて見えます。

そこで、アイコンか動きがあるときだけ中身を `<span>`（`inline-flex`）で包み、文字だけの表示ではその span を動かすようにしました。背景つきのピル型は `inline-block` で文字の幅しかないので、`<p>` ごと動かします。

## まとめ

- 動きは `@media (prefers-reduced-motion: no-preference)` の中にだけ書く
- 初期設定は回数を決めて約4秒で止め、「ずっと」は選んだときだけ
- 端末の設定で動かないことは、テーマエディタの中だけで教える（Liquid は文を用意し、JS が `matchMedia` で見る）
- 決まりはテストで固める

アプリは無料で公開しています。気になった方は Shopify App Store で「在庫わずかバッジ」（英語では Low Stock Badge）と検索してみてください。
