---
title: "Shopify のテーマ拡張、既定のロケールが日本語だとフランス語のストアに日本語が出る"
emoji: "🌐"
type: "tech"
topics:
  - shopify
  - liquid
  - i18n
  - vitest
published: true
---

## はじめに

筆者の Shopify アプリ「[在庫わずかバッジ](https://apps.shopify.com/shopify-application-568)」は、在庫が少ない商品に「残り○点」を出すアプリです。日本のストア向けに作ったので、翻訳ファイルは日本語を既定（`ja.default.json`）にしていました。

対応する言語を増やそうと調べたところ、この「既定」の選び方に落とし穴がありました。

## 既定のファイルは「フォールバック」でもある

テーマ拡張の翻訳ファイルは `locales/<言語>.json` に置き、1つだけ名前に `.default` を付けます。Shopify は、ストアの言語のファイルがあればそれを、無ければ **既定のファイル** を使います。

つまり既定を日本語にすると、ファイルを用意していない言語（たとえばフランス語）のストアには「残り3点」と日本語が出ます。設定画面の `*.schema.json` も同じで、管理画面がフランス語の人には日本語の設定欄が出ます。

直し方はファイル名の入れ替えだけです。日本語のストアは `ja.json` を使うので、表示は変わりません。

| 前 | 後 |
|---|---|
| `ja.default.json`・`en.json` | `en.default.json`・`ja.json` |
| `ja.default.schema.json`・`en.schema.json` | `en.default.schema.json`・`ja.schema.json` |

そのうえで、中国語（簡体・繁体）・韓国語・フランス語・ドイツ語・スペイン語のファイルを足しました。

![言語ごとのバッジ](/images/shopify-theme-extension-default-locale/languages.png)
*最後のイタリア語はファイルが無いので、既定の英語になる*

## テストの描画にもフォールバックを入れる

このアプリは Liquid を liquidjs で描いて Vitest で確かめています。まず「ファイルの無い言語のストアでは英語」というテストを書いたところ、`translation missing: it.badge.low_stock` で落ちました。テストの側に、Shopify と同じ「無ければ既定」の仕組みが無かったからです。

```ts
const storefrontFiles = readdirSync(localeDir).filter(
  (file) => file.endsWith(".json") && !file.endsWith(".schema.json"),
);
export const locales = Object.fromEntries(
  storefrontFiles.map((file) => [
    file.replace(/(\.default)?\.json$/, ""),
    JSON.parse(readFileSync(resolve(localeDir, file), "utf-8")),
  ]),
);
export const defaultLocale = storefrontFiles
  .find((file) => file.endsWith(".default.json"))!
  .replace(/\.default\.json$/, "");

/** Shopify と同じく、ストアの言語のファイルが無ければ既定のファイルを使う */
export function translationsFor(locale: string) {
  return locales[locale] ?? locales[defaultLocale];
}
```

描画を本番に合わせると、テストは「残り3点」で落ちるようになりました。これが本当の Red です。ファイル名を入れ替えて Green になりました。フォルダのファイルを全部読むので、言語を足してもテストの道具は直さなくて済みます。

## 読めない言語を、どうテストするか

8言語のうち、筆者が読めるのは2つだけです。文言そのものをテストに書くと、言い回しを直すたびに壊れます。そこで「その言語の文字で書かれているか」だけを見ることにしました。

```ts
const hangul = /\p{Script=Hangul}/u;
const kana = /[\p{Script=Hiragana}\p{Script=Katakana}]/u;
const han = /\p{Script=Han}/u;

expect(text("ko")).toMatch(hangul);          // 韓国語はハングル
expect(text("zh-CN")).toMatch(han);          // 中国語は漢字で
expect(text("zh-CN")).not.toMatch(kana);     // かなは無い
// 欧州の言語は、英語とも互いとも違う文
expect(new Set(["fr", "de", "es"].map(text)).size).toBe(3);
```

韓国語を英語のまま残す、簡体を繁体のファイルに写す、フランス語をドイツ語のファイルに写す、の3つをわざと起こして、どれも落ちることを確かめました。言い回しの自然さまでは見られませんが、「訳し忘れ」と「ファイルの取り違え」は防げます。

ほかに、どの言語のファイルも既定と同じキーを持つこと、`{{ count }}` などの差し込む値の名前が揃っていることもテストしています。

## 数で形が変わらない言い方にする

スペイン語の「Solo quedan 3」は、1のときに「queda」に変わります。Shopify の翻訳は複数形の書き分け（`one`・`other`）もできますが、今回は「Unidades restantes: 3」のように、数で形が変わらない言い方を選びました。ポーランド語やロシア語のように数で形が大きく変わる言語は、今回は入れていません。

## 本物のストアでも確かめる

最後に、開発ストアでフランス語を公開し、Playwright で `/fr/` の商品ページを開いて確かめています。ページの `Shopify.locale` が `fr` であることと、バッジが `fr.json` の文言であることを見ます。

## まとめ

- テーマ拡張の `.default` の翻訳ファイルは、対応していない言語のフォールバックでもある。海外のストアにも入りうるなら英語にしておく
- テストの描画にも同じフォールバックを入れると、本当の理由で落ちる Red が書ける
- 読めない言語は「その言語の文字で書かれているか」で最低限を見張れる

アプリは無料です。Shopify App Store で「在庫わずかバッジ」と検索してください。
