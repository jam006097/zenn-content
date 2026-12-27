---
title: "Shopify アプリの Liquid を Vitest でテストする：liquidjs と本物の差を埋める"
emoji: "🧪"
type: "tech"
topics:
  - shopify
  - liquid
  - vitest
  - typescript
  - testing
published: true
---

## はじめに

Shopify のテーマアプリ拡張（Theme App Extension）の Liquid は、ストアで開いてみるまで結果が分かりません。条件分岐が増えると、在庫・設定値・ロケールの組み合わせを手で確かめるのは現実的ではなくなります。

筆者は Shopify アプリ「[在庫わずかバッジ](https://apps.shopify.com/shopify-application-568)」のブロックを、Node.js 上の Liquid 実装 [liquidjs](https://liquidjs.com/) と Vitest でテストしています。この記事では、その作り方と、**liquidjs と本物の Shopify の違い**をどう埋めたかを説明します。違いを放置すると、テストは通るのに本番では違う結果になるからです。

## 準備

```bash
# Node.js 20 以上を前提に、テストの道具を入れる
mkdir liquid-test && cd liquid-test
npm init -y
npm install -D vitest liquidjs typescript
```

## ブロックを描く道具

ブロックのファイルには、Shopify だけが解釈するタグ（`{% schema %}` など）があるので、描く前に取り除きます。スニペット（`{% render %}`）は拡張の `snippets/` から読むようにします。

```ts:render-block.ts
import { readFileSync, existsSync } from "fs";
import { basename, resolve } from "path";
import { Liquid, type FS } from "liquidjs";

const extensionDir = resolve(__dirname, "extensions/low-stock-badge");

// Shopify はアプリのスニペットの出力をコメントで包む（何も出さないときも）。
// liquidjs は包まないので、読むときに同じコメントを足して本番に合わせる
const appSnippetFs: FS = {
  readFileSync: (file) =>
    `<!-- BEGIN app snippet: ${basename(file, ".liquid")} -->` + readFileSync(file, "utf-8") + "<!-- END app snippet -->",
  readFile: async (file) => appSnippetFs.readFileSync(file),
  existsSync,
  exists: async (file) => existsSync(file),
  resolve: (root, file, ext) => resolve(root, file + ext),
};

export function createEngine(translations: Record<string, Record<string, string>>): Liquid {
  const engine = new Liquid({ root: resolve(extensionDir, "snippets"), extname: ".liquid", fs: appSnippetFs });

  // 翻訳フィルタ | t: を再現する。キーが無ければ Shopify と同じく "translation missing" を返し、定義漏れを見つける
  engine.registerFilter("t", (key: string, ...pairs: [string, unknown][]) => {
    const [group, name] = key.split(".");
    const template = translations[group]?.[name];
    if (template === undefined) return `translation missing: ${key}`;
    return pairs.reduce((text, [placeholder, value]) => text.replaceAll(`{{ ${placeholder} }}`, String(value)), template);
  });

  // Shopify の strip は ASCII の空白しか取り除かない（全角スペースは残る）。liquidjs は全角も取り除くので差し替える
  engine.registerFilter("strip", (value: unknown) =>
    String(value ?? "").replace(/^[\t\n\v\f\r \0]+|[\t\n\v\f\r \0]+$/g, ""),
  );
  return engine;
}

// {% schema %} は Shopify だけが解釈するので、描く前に取り除く
export function readBlock(name: string): string {
  return readFileSync(resolve(extensionDir, "blocks", `${name}.liquid`), "utf-8").replace(
    /\{%-?\s*schema\s*-?%\}[\s\S]*?\{%-?\s*endschema\s*-?%\}/g,
    "",
  );
}
```

## テストを書く

ブロックが読むオブジェクト（`product`・`block.settings`）を、テストの側で組み立てて渡します。

```ts:low_stock_badge.test.ts
import { describe, expect, it } from "vitest";
import { createEngine, readBlock } from "./render-block";

const engine = createEngine({ badge: { low_stock: "残り{{ count }}点" } });

// 在庫と在庫追跡の有無だけを変えて、ブロックを描く
async function render(inventory: number, tracked = true): Promise<string> {
  const variant = { id: 1, inventory_quantity: inventory, inventory_management: tracked ? "shopify" : null };
  return engine.parseAndRender(readBlock("low_stock_badge"), {
    product: { id: 9, selected_or_first_available_variant: variant, variants: [variant] },
    block: { settings: { threshold: 10 } },
  });
}

describe("在庫わずかバッジ", () => {
  it("在庫5・追跡あり → 表示する", async () => {
    expect(await render(5)).toContain("残り5点");
  });

  it("在庫0 → 表示しない", async () => {
    expect(await render(0)).not.toContain('class="low-stock-badge');
  });

  it("在庫5・追跡なし → 表示しない", async () => {
    expect(await render(5, false)).not.toContain("残り5点");
  });
});
```

```bash
npx vitest run
```

## liquidjs と Shopify の違い

テストを書き進めると、liquidjs と Shopify（Ruby の Liquid）の違いに何度か当たりました。筆者が実際に当たったものです。

| 処理 | Shopify | liquidjs | 対応 |
| --- | --- | --- | --- |
| `strip` | 全角スペースを残す | 全角スペースも取り除く | テストでフィルタを差し替える |
| `blank` | 空文字だけ | 空白だけの文字列も含む | 実装では `!= ''` で比べる |
| アプリのスニペットの出力 | コメントで包まれる | 包まれない | テストで同じコメントを足す |
| color 設定の値 | 色のオブジェクト | 文字列 | 実装で `append: ''` して文字列にしてから比べる |
| グローバル（`request` など） | スニペットの中でも読める | 読めない | テストで `globals` に渡す |

方針は「**テストを本番に合わせる**」と「**どちらでも同じ結果になる書き方を実装で選ぶ**」の2つです。たとえば `blank` は、テストを合わせるより、実装で `!= ''` を使う方が確実です。

特に、スニペットの出力がコメントで包まれる点は、本番でしか気づけませんでした。「スニペットが何も出さなければ空」という前提で書いた分岐が、本番では常に「空ではない」になっていたのです。テストの道具で同じコメントを足してからは、出力を `strip_html | strip` してから比べる実装に直し、テストで守れるようになりました。

## テストが嘘をつく形に気をつける

テストで渡すオブジェクトは、本番でそのオブジェクトが本当にあるかまでは確かめてくれません。筆者は以前、商品一覧ページのブロックのテストで `product` を渡していました。テストは通りましたが、本番の一覧ページのセクションにはグローバルな `product` が無く、ブロックは一度も描画されていませんでした。

ブロックがどのページで、どのオブジェクトを受け取るかは、Shopify のドキュメントと本物のストアで確かめてから、テストの入力に写すようにしています。

## 本物のストアでしか確かめられないもの

liquidjs では確かめられないもの（テーマエディタが保存する値、テーマごとの HTML、ブラウザが計算した色）は、Playwright で開発ストアを開いて確かめています。設定値ごとに非公開のテーマを用意し、`?preview_theme_id=` で開くと、公開中のテーマに触れずに済みます。

```ts:low-stock-badge.spec.ts
import { test, expect } from "@playwright/test";

test("在庫5の商品にバッジが出る", async ({ page }) => {
  // 公開中のテーマではなく、テスト用の非公開テーマで開く
  await page.goto(`https://your-store.myshopify.com/products/low-stock-5?preview_theme_id=${process.env.THEME_ID}`);
  await expect(page.locator(".low-stock-badge")).toHaveText("残り5点");
});
```

ユニットテストは条件の組み合わせを速く確かめ、E2E は「本物の Shopify で本当にそうなるか」を少数だけ確かめる、という分担です。

## まとめ

- テーマアプリ拡張の Liquid は、liquidjs と Vitest で描いて確かめられる
- liquidjs と Shopify の違い（`strip`・`blank`・スニペットのコメント など）は、テストを本番に合わせるか、どちらでも同じになる書き方で埋める
- 違いを見つけたら、その書き方を落とすテストも足しておくと、同じところで二度つまずかない
- テストの入力が本番に本当にあるかは、ドキュメントと本物のストアで確かめる
- 本物でしか分からないものは、非公開テーマと `preview_theme_id` を使った E2E で少数だけ確かめる
