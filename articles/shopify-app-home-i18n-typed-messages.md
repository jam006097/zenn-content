---
title: "Shopify アプリのホームを、ライブラリなしで8言語に（訳し漏れは型で落とす）"
emoji: "🗺️"
type: "tech"
topics:
  - shopify
  - react
  - typescript
  - i18n
published: true
---

## はじめに

筆者の Shopify アプリ「[在庫わずかバッジ](https://apps.shopify.com/shopify-application-568)」は、在庫が少ない商品に「残り○点」を出すアプリです。お客様に見えるバッジは[前回](https://zenn.dev/kina006097/articles/shopify-theme-extension-default-locale)8言語にしました。今回は、マーチャントが見る2つの画面を同じ8言語にしました。

- テーマエディタの設定画面（テーマ拡張の `*.schema.json`）
- 管理画面の中のアプリのホーム（React Router ＋ Polaris）

![英語の管理画面](/images/shopify-app-home-i18n-typed-messages/home-en.png)
*英語の管理画面で開いたホーム*

## 設定画面はファイルを置くだけ

テーマ拡張の設定画面の文は `locales/<言語>.schema.json` に置きます。Shopify が管理画面の言語でファイルを選ぶので、コードは変えません。足したのは `zh-CN.schema.json` など6ファイルだけです（1ファイルの文は、今は133個）。

## アプリのホームは、管理画面の言語を locale で受け取る

埋め込みアプリを管理画面から開くと、Shopify はアプリの URL に `locale` を付けます（`ja`・`en`・`zh-TW`・`fr-CA` など）。これを loader で読み、対応する言語に寄せます。

```ts
export function resolveLanguage(locale: string | null | undefined): Language {
  if (!locale) return "en";
  if (locale.startsWith("zh")) {
    return TRADITIONAL_CHINESE.some((tag) => locale.startsWith(tag)) ? "zh-TW" : "zh-CN";
  }
  const language = locale.split("-")[0];
  return (LANGUAGES as readonly string[]).includes(language) ? (language as Language) : "en";
}
```

中国語は簡体と繁体を分けます（`zh-HK` は繁体）。`pt-BR` のように対応していない言語は英語です。

## ライブラリを入れず、英語の表を「型」にする

文は100個ほどなので、i18n のライブラリは入れませんでした。英語の文の表をそのまま型にして、ほかの言語はその型を満たすように書きます。

```ts
// app/i18n/messages/en.ts
const en = {
  pageHeading: "Low Stock Badge",
  setup: {
    notAdded: "Not showing yet",
    addButton: "Add the badge to product pages",
    // …
  },
};
export type Messages = typeof en;
```

```ts
// app/i18n/messages/ko.ts
const ko: Messages = {
  pageHeading: "재고 소량 배지",
  setup: { notAdded: "아직 표시되지 않음", addButton: "상품 페이지에 배지 추가" /* … */ },
};
```

言語の一覧も型で縛ります。`Partial` を付けないので、言語を1つ忘れても型チェックで落ちます。

```ts
const MESSAGES: Record<Language, Messages> = { en, ja, "zh-CN": zhCN, "zh-TW": zhTW, ko, fr, de, es };
```

コンポーネントは React の context から受け取ります。

```tsx
export function SetupSection() {
  const { setup } = useMessages();
  return <s-badge tone="warning">{setup.notAdded}</s-badge>;
}
```

数を差し込む文は、文字列の中に `{count}` のような印を置いて `replace` するだけです。語順が言語で違っても、印の位置を変えれば足ります。

```ts
// 英語
count: "{active} of {total} in use",
// 韓国語（全体の数が先に来る）
count: "{total}개 중 {active}개 사용 중",
```

## 読めない言語を、どう確かめるか

8言語のうち筆者が読めるのは2つです。そこで「その言語の文字で書かれているか」をテストしています（バッジの回と同じ道具）。

- 韓国語はハングル、中国語は漢字（かな・ハングルは無い）、日本語はかなか漢字
- フランス語・ドイツ語・スペイン語は、英語とも互いとも違う文

実は作業中、韓国語の文に漢字を1字打ち間違えて混ぜてしまいました。「ハングルがあるか」しか見ていなかったテストは通ってしまったので、「韓国語に漢字・かなが混ざっていない」を足し、混ぜると落ちることを確かめてから直しました。

もう1つ気づいたのは、正しく訳しても綴りが同じになる言葉です。「炎」はフランス語でもドイツ語でも「Flamme」なので、この1語だけ「互いに違う文」の確認から外しています。

## ビルドしたサーバーでも確かめる

Playwright でビルドしたサーバーを起動し、`locale=en` と、対応していない `locale=it` で開くとホームが英語になることを見ています。日本語のホームは、スクリーンショットの比較で見た目が変わっていないことを確かめました。

![韓国語の管理画面](/images/shopify-app-home-i18n-typed-messages/home-ko.png)
*韓国語の管理画面*

## まとめ

- テーマ拡張の設定画面は、`<言語>.schema.json` を置くだけ
- アプリのホームは、Shopify が付ける `locale` で言語を決める
- 文が少ないなら、英語の表を型にして `Record<Language, Messages>` で縛れば、訳し漏れは型チェックで落ちる
- 読めない言語は「その言語の文字か」で最低限を見張る。打ち間違いから見張る範囲を広げた

アプリは無料です。Shopify App Store で「在庫わずかバッジ」と検索してください。
