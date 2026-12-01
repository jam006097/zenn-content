---
title: "Admin API を使わない Shopify アプリ：スコープ空・Theme App Extension だけで作る設計とトレードオフ"
emoji: "🪶"
type: "tech"
topics:
  - shopify
  - liquid
  - reactrouter
  - architecture
published: true
published_at: "2026-12-09 08:00"
---

## はじめに

Shopify アプリというと、Admin API で商品や注文を読み書きするサーバーを思い浮かべるかもしれません。ですが、ストアフロントに何かを表示するだけのアプリなら、Admin API を一度も呼ばずに作れます。

筆者のアプリ「[在庫わずかバッジ](https://apps.shopify.com/shopify-application-568)」は、要求するアクセススコープが空です。在庫の数は、テーマアプリ拡張（Theme App Extension）の Liquid がページを描くときに読みます。

この記事では、この設計で何ができて何ができないかを、実際の設定とコードで説明します。

## 全体の形

```mermaid
flowchart LR
  subgraph Shopify
    T[テーマアプリ拡張<br>Liquid・JS・CSS] --> S[ストアフロント]
    A[管理画面のアプリのホーム]
  end
  V[サーバー<br>OAuth・Webhook] --- A
```

- **表示はすべてテーマアプリ拡張**です。Liquid の `variant.inventory_quantity` で在庫を読み、Shopify の CDN から配信されます。お客様のアクセスは、筆者のサーバーに一度も届きません
- **サーバーの役目は2つだけ**です。インストール時の認証と、必須の Webhook（アンインストールと、個人データの開示・削除の依頼）の受信です

## スコープを空にする

`shopify.app.toml` でスコープを空にします。

```toml:shopify.app.toml
[access_scopes]
# 在庫は Liquid がページを描くときに読むので、Admin API の権限は要らない
scopes = ""

[network_access]
# ストアフロントから外部と通信しないことの申告（公開アプリは申告が必須）
allowed_sources = []
```

スコープが空だと、インストール画面でマーチャントに求める権限がほとんど無くなります。「このアプリは何を読むのか」という不安が減り、審査で権限の理由を説明する手間も減ります。

## 権限なしで、ブロックが置かれているかを知る

アプリのホームで「バッジがテーマに追加済みか」を出したくなります。テーマのファイルを読むには `read_themes` が要りますが、App Bridge の `shopify.app.extensions()` を使えば、権限なしで公開中のテーマの設置状況が取れます。

```ts:app/routes/app._index.tsx
// 公開中のテーマに、このアプリのブロックが置かれているか（Admin API も read_themes も使わない）
const extensions = await shopify.app.extensions();
const active = extensions.some(
  (extension) =>
    extension.type === "theme_app_extension" &&
    extension.activations.some(
      // handle はブロックのファイル名（low_stock_badge.liquid）
      (block) => "handle" in block && block.handle === "low_stock_badge" && "status" in block && block.status === "active",
    ),
);
```

ブロックの追加も、テーマを書き換えずにできます。テーマエディタを、ブロックを置いた状態で開くリンク（App block deep link）を作るだけです。保存するのはマーチャント自身なので、アプリがテーマを勝手に変えることはありません。

```ts
// 商品ページの商品情報セクションにブロックを置いた状態で、テーマエディタを開く
const url =
  `https://${shop}/admin/themes/current/editor?template=product` +
  `&addAppBlockId=${apiKey}/low_stock_badge&target=mainSection`;
```

## この設計の良いところ

- **速い**：外部への通信が無く、ページの読み込みにほとんど影響しません
- **安い**：サーバーに来るのはインストールと Webhook だけです。お客様の数が増えても、サーバーの負荷は増えません
- **守るものが少ない**：顧客・注文のデータを持たないので、漏れて困るものがありません。保存しているのはストアのドメインとセッションだけです

## できないこと（トレードオフ）

一方で、Admin API もサーバーの処理も無いので、できないことがはっきりあります。

- **商品ごとの設定**：「この商品だけ出さない」といった設定は、メタフィールドを書く権限か、設定を持つサーバーが要ります。今はブロックを置いたテンプレートの全商品に同じ規則で出します
- **ロケーション別の在庫**：Liquid で読めるのは全ロケーションの合計です
- **テーマに置き場所が無い場所**：アプリブロックを受け入れない場所（Dawn の商品カードなど）には出せません。全ページに JavaScript を差し込むアプリ埋め込みを使えば出せますが、テーマごとの HTML の違いに追従し続けることになります
- **分析**：表示回数や購入への効果を測るには、イベントを貯める仕組みが要ります

筆者は「速い・安い・持たない」を優先して、これらを後回しにしました。必要になったら、その機能のぶんだけスコープを足す方針です。

## 権限が無くても求められること

スコープが空でも、公開アプリとしての要件は免除されません。必須の Webhook の実装や、IP 許可リストの設定、ストアフロントの通信先の申告などは、ほかのアプリと同じく対応しています。

## まとめ

- ストアフロントに表示するだけなら、テーマアプリ拡張の Liquid で完結し、Admin API は要らない
- 設置状況は `shopify.app.extensions()`、ブロックの追加はテーマエディタへのリンクで、権限なしに作れる
- 代わりに、商品ごとの設定・ロケーション別の在庫・分析はできない。必要になったぶんだけ権限を足す

表示の中身（Liquid とバリエーションの切り替え）は「[Shopify の商品ページに「残り○点」を出す](https://zenn.dev/kina006097/articles/shopify-low-stock-badge-liquid)」で書いています。
