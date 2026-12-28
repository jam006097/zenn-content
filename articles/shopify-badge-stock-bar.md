---
title: "Shopify のテーマ拡張に在庫バーを足したら、テストは通ったのに shopify app dev で落ちた"
emoji: "📊"
type: "tech"
topics:
  - shopify
  - liquid
  - css
  - vitest
published: true
published_at: "2027-03-03 08:00"
---

## はじめに

筆者の Shopify アプリ「[在庫わずかバッジ](https://apps.shopify.com/shopify-application-568)」は、在庫が少ない商品に「残り○点」を出すアプリです。今回、文言の下に残りの在庫を表す短いバー（在庫バー）を出せるようにしました。

![在庫バーの見え方の表](/images/shopify-badge-stock-bar/variations.png)
*在庫が減るほど短くなります。目立たせる表示（白抜き）では白いバーになります*

作り自体は小さいのですが、途中で2つつまずきました。

1. テストの Liquid と Shopify の Liquid で、割り算の結果が違った
2. ユニットテストもテーマの検査も通ったのに、`shopify app dev` が設定欄の数の上限で止まった

## 長さは Liquid で計算する

バーの長さは「在庫 ÷ バッジを表示する在庫数」です。バッジが出るのは在庫が 1〜しきい値のときだけなので、% にすると必ず 1〜100 に収まり、上限を抑える処理は要りません。

```liquid
{% assign stock_bar_width = inventory | times: 100 | divided_by: threshold | floor %}

<p class="low-stock-badge">
  {{ badge_text }}
  {%- if settings.show_stock_bar -%}
    <span class="low-stock-badge__bar" aria-hidden="true">
      <span class="low-stock-badge__bar-track">
        <span class="low-stock-badge__bar-fill" style="width: {{ stock_bar_width }}%"></span>
      </span>
    </span>
  {%- endif -%}
</p>
```

先に 100 を掛けてから割ります。先に割ると「3 ÷ 10」が整数の割り算で 0 になり、いつも 0% になってしまいます。

数は文言（残り3点）にあるので、バーは `aria-hidden` にして読み上げません。

### テストでは 33.333…% になった

このアプリでは、Liquid を [liquidjs](https://liquidjs.com/) で描いて Vitest で確かめています。1/3 のときに 33% を期待したテストが、`width: 33.333333333333336%` で落ちました。

Shopify の `divided_by` は、整数同士なら結果も整数（切り捨て）です。一方、テストで使っている liquidjs は小数を返しました。`| floor` を付けて、どちらでも同じ結果になるようにしています。テストを先に書いていたので、本番に出す前に気づけました。

## 色は currentColor で、設定を増やさない

バーの色の設定は足していません。中身は `currentColor`（その場所の文字色）、溝は文字色を薄くした色です。

```css
.low-stock-badge__bar { display: block; line-height: 0; margin-top: 0.35em; }

.low-stock-badge__bar-track {
  display: inline-block;
  width: 10em;
  height: 0.4em;
  border-radius: 999px;
  overflow: hidden;
  background-color: rgba(127, 127, 127, 0.25);
  background-color: color-mix(in srgb, currentColor 20%, transparent);
}

.low-stock-badge__bar-fill { display: block; height: 100%; background-color: currentColor; }
```

マーチャントが文字色を青にすればバーも青になります。在庫がさらに減ったときの白抜きの表示では文字が白なので、バーも白になります。「残りわずかで色が変わる」を、新しい設定なしで実現できました。

`color-mix()` を知らないブラウザは2行目を無視して、1行目の灰色を使います。

溝を `inline-block` にしたのもポイントです。`inline-block` は文字と同じく `text-align` に従うので、テーマが中央寄せでも、バッジの寄せの設定を右にしても、文言と同じ位置に並びます。

![開発ストアの商品ページ](/images/shopify-badge-stock-bar/storefront.png)
*中央寄せのテーマでも、バーが文言と一緒に中央に並ぶ*

## 設定欄の見出しは6個まで

一番のつまずきはここでした。最初は設定欄に「在庫バー」の見出し（`header`）を新しく足しました。ユニットテストも `shopify theme check` も通ったのに、`shopify app dev` を起動すると止まりました。

```
[blocks/low_stock_badge_card.liquid] Invalid tag 'schema': settings: must have a maximum of 6 for non-interactive settings
```

Shopify は、1つのブロックの「入力欄でない設定」（`header` と `paragraph`）を6個までしか受け付けません。商品カード用のブロックは説明文が1つ多く、ちょうど6個あったところに7個目を足していました。

見出しは足さずに、今ある「アイコンと動き」を「アイコン・動き・在庫バー」に変えて、その下に置きました。

同じことを繰り返さないように、この上限をテストにしています。

```ts
it.each(["low_stock_badge", "low_stock_badge_card"] as BlockName[])(
  "BS2: %s の見出し・説明文は6個まで",
  (block) => {
    const nonInteractive = blockSchema(block).settings.filter(
      (s) => s.type === "header" || s.type === "paragraph",
    );
    expect(nonInteractive.length).toBeLessThanOrEqual(6);
  },
);
```

見出しを1つ足した状態に戻すと、商品カード用のブロックでこのテストが落ちることも確かめました。

## 本物のブラウザで測る

最後に、開発ストアの本物の商品ページを Playwright で開き、描かれた大きさを測っています。在庫5・しきい値10なら、中身はちょうど溝の半分です。

```ts
expect(bar.ratio).toBeCloseTo(0.5, 2);                    // 在庫5 ÷ しきい値10
expect(bar.fillColor).toBe(bar.textColor);                 // 文字色
expect(Math.abs(bar.leftGap - bar.rightGap)).toBeLessThan(2); // 中央寄せ
```

## まとめ

- 長さは Liquid で「掛けてから割る」。テストの liquidjs と Shopify の割り算の違いは `| floor` で揃える
- 色は `currentColor` と `color-mix()` で、設定を増やさずに文字色や白抜きに合わせる
- ブロックの `header`・`paragraph` は6個まで。テストやテーマの検査では見つからないので、決まりをテストにしておく

在庫バーは初期設定ではオフなので、入れているストアの表示は変わりません。アプリは無料です。Shopify App Store で「在庫わずかバッジ」と検索してください。
