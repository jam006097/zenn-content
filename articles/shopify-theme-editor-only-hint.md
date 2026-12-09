---
title: "Shopify のアプリブロックで「なぜ出ないか」をテーマエディタにだけ出す"
emoji: "🔎"
type: "tech"
topics:
  - shopify
  - liquid
  - themeappextension
  - vitest
published: true
published_at: "2027-02-03 08:00"
---

## はじめに

テーマアプリ拡張（Theme App Extension）のブロックは、条件に当てはまらないと何も描きません。お客様にはそれで正しいのですが、マーチャントからは「ブロックを置いたのに出ない」に見えます。設定で対象を絞り込めるようにすると、「なぜこの商品には出ないのか」を、設定した本人が後で忘れることもあります。

筆者のアプリ「[在庫わずかバッジ](https://apps.shopify.com/shopify-application-568)」では、出ない理由を **テーマエディタのプレビューにだけ** 出すようにしました。この記事では、その書き方と、Liquid で踏んだ3つの落とし穴を説明します。

![テーマエディタのプレビューに出た理由の枠](/images/shopify-theme-editor-only-hint/editor-reason-tag.png)
*テーマエディタでは、バッジの位置に理由が出ます（開発ストアは英語なので英語の文です）*

![同じ商品をストアで開いた画面](/images/shopify-theme-editor-only-hint/storefront-hidden.png)
*お客様が見るストアには何も出ません*

## なぜ設定欄ではなくプレビューなのか

ブロックの設定欄に出る説明文（schema の `info`）は、どの商品を開いても同じ固定の文です。商品ごとに変わる「この商品が外れた理由」は書けません。

一方、プレビューに描かれるのはブロックの Liquid そのものなので、商品ごとの事情を出せます。Liquid には、テーマエディタで開いているときだけ `true` になる `request.design_mode` があり、これで出し分けます。

設定欄には「出ない商品にはプレビューに理由を出します」という案内だけを置きました。どこを見れば分かるかを、アプリ独自の約束ごととして覚えてもらわなくて済むようにするためです。

## 出ない理由を出す

バッジを描くスニペットの `if` に、`request.design_mode` の分岐を足します。

```liquid:snippets/low_stock_badge_content.liquid
{% if variant.inventory_management != blank
  and inventory > 0
  and inventory <= threshold
  and continue_selling_hidden == false %}
  {%- comment -%} お客様に見せるバッジ（今までどおり） {%- endcomment -%}
  <p class="low-stock-badge">{{ badge_text }}</p>
{% elsif request.design_mode %}
  {%- comment -%} テーマエディタの中だけ。上から順に、当てはまった理由を1つ出す {%- endcomment -%}
  {% if variant.inventory_management == blank %}
    {% assign reason_text = 'editor.reason_untracked' | t %}
  {% elsif inventory <= 0 %}
    {% assign reason_text = 'editor.reason_sold_out' | t %}
  {% elsif inventory > threshold %}
    {% assign reason_text = 'editor.reason_above_threshold' | t: count: inventory, threshold: threshold %}
  {% else %}
    {% assign reason_text = 'editor.reason_continue_selling' | t %}
  {% endif %}
  <p class="low-stock-badge-reason">{{ reason_text }}</p>
{% endif %}
```

理由の文は、お客様向けの翻訳ファイル（`locales/ja.default.json` など）の `editor.*` に置きました。テーマエディタのプレビューはストアフロントの描画なので、マーチャント向けの文でもここから引きます。

バリエーション（色やサイズ）の切り替えに追従させるため、バリエーションごとのバッジは `<template>` に用意して JavaScript で差し替えています。理由も同じ `<template>` に入れると、テーマエディタで色を選び直したときに理由も切り替わります。

## 落とし穴1：スニペットは値を返せない

コレクションやタグでの絞り込みは商品ごとの判定なので、別のスニペットに切り出しました。ところが Liquid のスニペットは関数のように値を返せず、変数も呼び出し元に戻りません。そこで、理由を **文字として出力** させ、呼び出し側で `capture` します。

```liquid:snippets/low_stock_badge_product.liquid
{%- capture excluded_reason -%}
  {%- render 'low_stock_badge_targeting', product: product, settings: settings -%}
{%- endcapture -%}
{%- comment -%}
  Shopify はアプリのスニペットの出力を、空でも <!-- BEGIN app snippet --> のコメントで包む。
  そのままでは空にならないので、タグを除いてから比べる
{%- endcomment -%}
{%- assign excluded_reason = excluded_reason | strip_html | strip -%}
{%- if excluded_reason != '' -%}
  …外れた商品。テーマエディタなら理由を出す…
{%- endif -%}
```

コメントで包まれることはドキュメントには書かれておらず、ストアフロントの HTML を見て分かりました。

## 落とし穴2：strip_html は中身の < > も消す

外れた理由がタグのときは、どのタグに当たったかも渡したくなります。`tag:no-badge` のように出力しましたが、タグ名に `<b>` が入っていると、コメントを消すための `strip_html` がタグ名の一部まで消してしまいました。

スニペットの中で `url_encode` してから出力し、受け取った側で戻します。

```liquid
{%- comment -%} 出す側：< > を %3C %3E にして、strip_html に消されないようにする {%- endcomment -%}
{%- assign reason = raw_tag | url_encode | prepend: 'tag:' -%}

{%- comment -%} 受け取る側：戻してから、HTML に入れるのでエスケープする {%- endcomment -%}
{%- assign excluded_tag = excluded_reason | remove_first: 'tag:' | url_decode | escape -%}
```

この不具合は、`<b>` を含むタグのテストを書いた時点で見つかりました。

## 落とし穴3：t フィルタが値をエスケープするか分からない

マーチャントが入力したタグ名やコレクション名は、HTML に入れる前にエスケープが要ります。ところが `t` フィルタが差し込む値を自動でエスケープするかは、ドキュメントからは読み取れませんでした。自分で `escape` してから渡すと、もし `t` もエスケープしていたら二重になります。

そこで、目印の文字を差し込んでから、自分でエスケープした値に置き換えます。目印には記号を含めないので、`t` がエスケープしてもしなくても結果が同じです。

```liquid
{%- assign reason_text = 'editor.reason_tag' | t: tag: 'ZAIKO_TAG' | replace: 'ZAIKO_TAG', excluded_tag -%}
```

## テスト：お客様に出ないことを先に固める

この機能で一番まずいのは、理由の枠がお客様に見えてしまうことです。そこで「テーマエディタの外では、どの理由でも何も出さない」テストを最初に書き、実装の前から通ることを確かめてから進めました。liquidjs では `request` をグローバル変数として渡します。

```ts:low_stock_badge.test.ts
it("テーマエディタの外では、どの理由でも何も出さない", async () => {
  for (const { name, options } of cases) {
    // designMode を渡さない＝お客様が見るストア
    const html = await renderProductBlock(options);
    expect(html, name).not.toContain("low-stock-badge-reason");
  }
});
```

```ts:render-block.ts
// request は Shopify のグローバルなオブジェクトで、render したスニペットの中からも読める。
// liquidjs では parseAndRender の第3引数の globals に渡す
engine.parseAndRender(template, context, {
  globals: { request: { design_mode: designMode } },
});
```

実装の前から通るテストは、何も確かめていないおそれがあります。`{% elsif request.design_mode %}` を `{% elsif true %}` にわざと書き換え、このテストが落ちることも確かめました。開発ストアの E2E（Playwright）でも、お客様の画面に理由の枠が無いことを見ています。

## まとめ

- 商品ごとの「なぜ出ないか」は、設定欄ではなくプレビューに `request.design_mode` で出す
- スニペットの結果は `capture` して `strip_html | strip` で比べる。中身に < > が入りうる値は `url_encode` して渡す
- マーチャントの入力は、目印を `t` に通してから、自分でエスケープした値に置き換える
- 「お客様には出ない」をテストで先に固めてから作る
