---
title: "Shopify の商品ページに「残り○点」を出す：Liquid の最小構成と本番で踏んだ4つの落とし穴"
emoji: "📦"
type: "tech"
topics:
  - shopify
  - liquid
  - javascript
  - ecommerce
published: false
---

## はじめに

在庫が少ない商品に「残り3点」と出すと、お客様は「今買わないと」と判断しやすくなります。Shopify では、この表示はテーマの Liquid だけで作れます。

ただし、数行で書ける最小構成のままだと、本番では次の4つでつまずきます。

- 在庫を追跡していない商品に、変な数が出る
- 在庫切れでも販売を続ける商品で、マイナスの数が出る
- 色やサイズを選び直しても、バッジが最初のバリエーションのまま変わらない
- マーチャントが入れた文言の全角スペースが残る

この記事では、最小構成から始めて、この4つをどう直したかを順に説明します。筆者がこの表示を Shopify アプリ「在庫わずかバッジ」として公開するまでに、実際に踏んだものです。

## 前提と準備

- Shopify のストア（開発ストアで十分です）と、Online Store 2.0 のテーマ（Dawn・Horizon など）
- Node.js 20 以上

本番のテーマを直接書き換えないよう、管理画面でテーマを複製してから、Shopify CLI で手元に取ってきます。

```bash
# Shopify CLI を入れる（テーマの取得とプレビューに使う）
npm install -g @shopify/cli

# 複製したテーマを手元に取ってくる（--store はストアの myshopify.com ドメイン）
shopify theme pull --store your-store.myshopify.com

# 手元の変更をすぐ確かめられるプレビューを起動する
shopify theme dev --store your-store.myshopify.com
```

## 最小構成

バッジはスニペットに切り出し、商品ページのセクションから呼びます。

```liquid:snippets/low-stock-badge.liquid
{%- comment -%} 受け取るもの: variant（バッジを出すバリエーション） {%- endcomment -%}
{%- assign threshold = 10 -%}
{%- assign inventory = variant.inventory_quantity -%}
{%- if inventory <= threshold -%}
  <p class="low-stock-badge">残り{{ inventory }}点</p>
{%- endif -%}
```

```liquid:sections/main-product.liquid
{%- comment -%} 商品名や価格の近くなど、バッジを出したい位置に置く {%- endcomment -%}
{%- render 'low-stock-badge', variant: product.selected_or_first_available_variant -%}
```

`product.selected_or_first_available_variant` は、URL の `?variant=` で選ばれているバリエーション、無ければ最初の在庫のあるバリエーションです。これで在庫10点以下の商品に「残り○点」が出ます。

## 落とし穴1：在庫を追跡していない商品

管理画面で「在庫を追跡する」を外した商品でも、`inventory_quantity` には追跡していたころの数などが残っていることがあります。追跡していないので、その数は実際の在庫ではありません。最小構成のままだと、この数がしきい値以下ならバッジが出てしまいます。

在庫を追跡しているかは `variant.inventory_management` で分かります。追跡していなければ空になるので、条件に足します。

## 落とし穴2：在庫切れでも販売を続ける商品

「在庫切れでも販売を続ける」をオンにした商品は、売れるたびに在庫がマイナスになります。最小構成では「残り-2点」と出ます。在庫0の商品にも「残り0点」と出ます。

売り切れの表示はテーマの役目なので、バッジは1点以上のときだけ出すことにしました。2つの落とし穴を直したスニペットは次のとおりです。

```liquid:snippets/low-stock-badge.liquid
{%- assign threshold = 10 -%}
{%- assign inventory = variant.inventory_quantity -%}
{%- comment -%}
  在庫を追跡していない商品（inventory_management が空）は数が実在庫ではないので出さない。
  0以下は売り切れ（販売を続ける設定ならマイナスにもなる）で、表示はテーマに任せる
{%- endcomment -%}
{%- if variant.inventory_management != blank and inventory > 0 and inventory <= threshold -%}
  <p class="low-stock-badge">残り{{ inventory }}点</p>
{%- endif -%}
```

## 落とし穴3：バリエーションを選び直しても変わらない

Liquid はページを返すときに一度だけ描かれます。お客様が色を「赤」から「青」に選び直しても、ページは読み込み直されないので、バッジは最初の色の在庫のままです。

そこで、ページを描くときに**全バリエーションのバッジを先に作っておき**、選び直されたら JavaScript で差し替えるようにしました。

```liquid:snippets/low-stock-badge-product.liquid
<low-stock-badge data-product-id="{{ product.id }}">
  {%- comment -%} 開いた時点のバリエーションのバッジ {%- endcomment -%}
  {%- render 'low-stock-badge', variant: product.selected_or_first_available_variant -%}
  {%- comment -%} 差し替え用。バッジが出るバリエーションの分だけ <template> に入れる {%- endcomment -%}
  {%- for variant in product.variants -%}
    {%- capture badge -%}{%- render 'low-stock-badge', variant: variant -%}{%- endcapture -%}
    {%- assign badge_text = badge | strip_html | strip -%}
    {%- if badge_text != '' -%}
      <template data-variant-id="{{ variant.id }}">{{ badge }}</template>
    {%- endif -%}
  {%- endfor -%}
</low-stock-badge>
```

選び直されたことは、テーマが出す標準のイベント `shopify:product:select` で知ります。テーマごとの独自イベントやフォームの変化を見るより、テーマの作りの違いに強いからです。

```js:assets/low-stock-badge.js
// gid://shopify/ProductVariant/123 も 123 も "123" にそろえる（イベントと Liquid で ID の形が違うため）
const numericId = (id) => String(id).split("/").pop();

class LowStockBadge extends HTMLElement {
  connectedCallback() {
    document.addEventListener("shopify:product:select", this.handleSelect);
  }

  disconnectedCallback() {
    document.removeEventListener("shopify:product:select", this.handleSelect);
  }

  handleSelect = (event) => {
    // 同じページに別の商品（おすすめ商品など）があるので、自分の商品のイベントだけを見る
    if (numericId(event.product.id) !== this.dataset.productId) return;

    // 選んだバリエーションは promise で届く。素早く選び直すと届く順が入れ替わるので、最後のものだけを使う
    const { promise } = event;
    this.latest = promise;
    promise.then(
      ({ variant }) => {
        if (promise === this.latest) this.show(variant ? numericId(variant.id) : null);
      },
      () => {}, // テーマが途中で取りやめたときは、表示を変えない
    );
  };

  show(variantId) {
    this.querySelector(":scope > .low-stock-badge")?.remove();
    const template = this.querySelector(`:scope > template[data-variant-id="${CSS.escape(String(variantId))}"]`);
    // <template> が無い＝そのバリエーションはバッジの対象外なので、消したままにする
    if (template) this.prepend(template.content.cloneNode(true));
  }
}

customElements.define("low-stock-badge", LowStockBadge);
```

外部の API を呼ばないので、選び直した瞬間に切り替わり、ページの読み込みも遅くなりません。

:::message
`shopify:product:select` を出すのは、比較的新しい版のテーマです（筆者が確かめた範囲では Dawn 15.5.0 以降、Horizon 系 4.0.0 以降）。古い版ではイベントが届かず、バッジは最初のバリエーションのままになります。
:::

トレードオフもあります。バリエーションの数だけ HTML が増えること、`product.variants` で取れるのが最初の 250 件までであることです。バリエーションの多い商品では、差し替えの対象を絞るなどの工夫が要ります。

## 落とし穴4：マーチャントが入れた文言の全角スペース

「残り」「点」の文言をテーマエディタの設定で変えられるようにすると、全角スペースだけが入力されることがあります。Shopify の `strip` は全角スペースを取り除かず、`blank` も空文字にしか当てはまりません。全角スペースを消してから空文字と比べます。

```liquid
{%- assign suffix = block.settings.suffix -%}
{%- comment -%} 空白だけの入力は未入力とみなし、既定の「点」に戻す（strip は全角スペースを残すので、先に消す） {%- endcomment -%}
{%- assign suffix_check = suffix | replace: '　', '' | strip -%}
{%- if suffix_check == '' -%}{%- assign suffix = '点' -%}{%- endif -%}
```

ちなみに、アプリのブロック（テーマアプリ拡張）として出す場合は、Shopify がスニペットの出力を `<!-- BEGIN app snippet -->` のコメントで包みます。中身が空でも出力が空になりません。上の `badge | strip_html | strip` で比べているのはこのためです。

## 数を盛らない

「残り○点」は、実際の在庫数を出すから意味があります。ランダムな数や、期限のないカウントダウンでお客様を急かす表示は、ダークパターンとして規制の議論が進んでいます。この記事のコードは Shopify の在庫数をそのまま出すだけにしています。

## コードを書かずに使いたい場合

ここまでの内容は、Shopify アプリ「[在庫わずかバッジ](https://apps.shopify.com/shopify-application-568)」として無料で公開しています。テーマのコードは書き換えず、テーマエディタでブロックを追加するだけで使えます。

- 在庫が設定した数（1〜50点）以下のときだけ「残り○点」を表示
- 色やサイズの選び直しに追従
- 文言・文字色・背景色・形をテーマエディタで変更
- Horizon 系のテーマでは、コレクションページの商品カードにも表示
- 実際の在庫数だけを表示し、外部との通信なし

掲載ページから、設定ごとの見え方をまとめたデモストアも開けます。クライアントのストアに入れる候補としても試してみてください。

## まとめ

- 「残り○点」は `variant.inventory_quantity` としきい値で出せる
- 在庫を追跡していない商品と、0以下の在庫は対象から外す
- バリエーションの選び直しには、全バリエーション分の `<template>` と `shopify:product:select` で追従する
- マーチャントの入力は、全角スペースを消してから空かどうかを見る
