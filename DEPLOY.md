# EKIZONA トップページ 手動デプロイ手順（コードを編集 から貼り付け）

このリポジトリの `deploy/` ディレクトリに、EKIZONAトップページ用のLiquidファイル一式を
Shopifyのパス構造そのまま（`assets/` `snippets/` `sections/` `templates/`）で用意しています。
Shopify CLIは使わず、**管理画面の「テーマ > コードを編集」から手動で1ファイルずつ貼り付けて**反映してください。

---

## 0. 前提

- 公開中のテーマは直接編集しません。**必ず「複製」した開発用テーマに対して作業してください。**
- `deploy/` 配下のファイルはこのリポジトリの一部であり、Shopifyへは自動送信されません。中身をコピーして管理画面に貼り付ける作業が必要です。

## 1. 開発用テーマを複製する

1. Shopify管理画面 → **オンラインストア > テーマ** を開く
2. 現在「公開中」のテーマのカード右上「…」→ **複製** をクリック
3. 複製後にできた新しいテーマ（例：「(公開テーマ名) のコピー」）の名前を分かりやすく変更（例：`EKIZONA-dev-20260706`）
4. 以降の作業は **すべてこの複製テーマに対して** 行う（公開中テーマのカードには触れない）
5. 複製テーマのカード「…」→ **コードを編集** を開く（以降の手順で使う画面）

---

## 2. 貼り付け手順（この順番を厳守）

依存関係の都合上、**必ず以下の順番**で作業してください。

### Step 1: `assets/ekz-base.css`

1. 「コードを編集」画面 → 左メニュー **Assets** の「…」→ **新しいアセットを追加** → 「空のファイルを作成」
2. ファイル名: `ekz-base.css`
3. このリポジトリの `deploy/assets/ekz-base.css` の中身を全選択してコピーし、貼り付け
4. 保存

### Step 2: `snippets/ekz-eye.liquid`

1. 左メニュー **Snippets** の「…」→ **新しいスニペットを追加**
2. ファイル名: `ekz-eye`（拡張子`.liquid`は自動付与）
3. `deploy/snippets/ekz-eye.liquid` の中身を貼り付けて保存

### Step 3: `layout/theme.liquid` への追記（新規作成ではない）

既存の `layout/theme.liquid` を開き、`</head>` タグを探します。**その直前**に、
`deploy/layout/theme.liquid.insert.liquid` の中身（下記と同一）を貼り付けて保存してください。

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@500;700;800;900&family=Zen+Kaku+Gothic+New:wght@500;700;900&family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">
{{ 'ekz-base.css' | asset_url | stylesheet_tag }}
```

挿入イメージ（例。実際の既存コードはテーマにより異なります。目印は `</head>` のみ）：

```html
  ...（既存のtheme.liquidのhead内の最後の行）...
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Archivo:wght@500;700;800;900&family=Zen+Kaku+Gothic+New:wght@500;700;900&family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">
  {{ 'ekz-base.css' | asset_url | stylesheet_tag }}
</head>
```

※ 既存テーマがすでにGoogle Fontsの`Archivo`/`Zen Kaku Gothic New`/`Noto Sans JP`を読み込んでいる場合は重複するので、
既存の`<link>`と見比べて重複分は追加しないでください。

### Step 4: `sections/*.liquid`（11ファイル）

左メニュー **Sections** の「…」→ **新しいセクションを追加** で、以下の順にファイルを作成し、
`deploy/sections/` の対応ファイルの中身をそのまま貼り付けます（ファイル名は拡張子`.liquid`を除いた部分）。

1. `ekz-announcement`
2. `ekz-header`
3. `ekz-hero`
4. `ekz-products`
5. `ekz-size-guide`
6. `ekz-first-guide`
7. `ekz-news`
8. `ekz-support-cards`
9. `ekz-banners`
10. `ekz-line-cta`
11. `ekz-footer`

### Step 5: `templates/index.json`

1. 左メニュー **Templates** から `index.json`（トップページテンプレート）を開く
2. **既存の中身を全選択して削除し**、`deploy/templates/index.json` の中身に置き換えて保存
   - これにより、上記11セクションが reference.html と同じ順番・同じデモ文言で配置されます
   - 既存のトップページに独自セクションがあった場合は上書きされるため、事前に既存 `index.json` の内容をバックアップしておくことを推奨します

---

## 3. 保存後の確認

1. 複製テーマのカード「…」→ **プレビュー** を開く
2. デスクトップ幅・380px幅の両方で reference.html と見比べる
3. ブラウザのデベロッパーツールでコンソールエラーが出ていないか確認
4. 可能であれば **テーマチェック**（Shopify CLIが使える環境がある場合は `shopify theme check`）でLiquidエラーがないか確認

---

## 4. 実装後にあなたが行うこと（カスタマイザー設定）

複製テーマの「カスタマイズ」から、以下を設定してください。

- **ekz-products セクション**: 各商品ブロックの「商品」フィールドに実際の商品を割り当てる（現状はタグ文言・説明文のみ投入済みで、商品自体は未割り当て）
- **ekz-news セクション**: 「表示するブログ」にお知らせ用ブログを割り当てる
  - お知らせ用のブログがなければ、管理画面の **オンラインストア > ブログ記事 > ブログを管理** から「お知らせ」ブログを新規作成することを推奨します
- **ekz-header / ekz-footer セクション**: グローバルナビ・フッターリンクの「link_list」に、実際のメニュー（利用規約・プライバシーポリシー・特商法表記等のページを作成した上で）を割り当てる
  - reference.htmlのアンカーリンク（`#products` `#size` `#guide` `#news` `#support` `#line`）と同じ動きにしたい場合は、ナビゲーションのリンクURLを `/#products` のように設定してください
- **LINE URL / Instagram URL**: `ekz-header` `ekz-line-cta` `ekz-footer` `ekz-banners` 内のLINE公式アカウントURL・InstagramのURLを実際の値に差し替える
- 上記確認後、問題なければ **手動で** このテーマを「公開」する（自動公開は行っていません）

---

## 5. reference.html との差異リスト（Shopifyの制約により変更した箇所）

- **ヒーローの視線追従スクリプト**: reference.htmlは`id="heroEye"`固定のグローバルスクリプトでしたが、セクションが複数配置され得るため`section.id`でユニーク化した`<script>`をセクション内に埋め込む方式に変更しています。見た目・動作は同一です。
- **商品価格表記**: reference.htmlは「¥1,280〜」のように「〜」（起点価格）表記でしたが、実装では`product.price | money`を使うため、商品に複数バリアントがあり価格差がある場合は「〜」が付きません。最安値を「〜」付きで出したい場合は`product.price_min`への変更を検討してください（商品ごとに単一価格なら差異なし）。
- **お知らせの日付フォーマット**: `%Y年%-m月%-d日`を使用しています。ご利用のShopify環境のLiquidエンジンで`%-m`（ゼロ埋めなし月）が正しく表示されない場合、`%Y年%m月%d日`（ゼロ埋めあり）への変更が必要になることがあります。
- **お知らせの表示件数**: 割り当てたブログの記事が0件の場合、reference.htmlのような3件固定表示ではなく「記事を作成してください」という案内文を表示します。
- **アンカーリンク（`#products`等）**: ヘッダー・フッターのメニューは`link_list`（Shopifyナビゲーション）でカスタマイザーから設定する仕様のため、reference.html同様のページ内アンカーにするには、ナビゲーション側のリンクURLを手動で`/#products`等に設定する必要があります（初期状態では未設定＝ナビ非表示）。
- **フォント読み込み**: 既存テーマがすでに独自のWebフォント（本文書体等）を読み込んでいる場合、Google Fontsの追加読み込みと二重読み込みになる可能性があります。Step 3の注記を参照してください。
- **セクション間の余白**: 既存テーマのグローバルCSS（`main`や`section`要素へのデフォルト余白等）によっては、reference.html（単体HTML）と比べてセクション間の縦の余白が微妙に異なる場合があります。プレビューで確認し、必要なら各セクションの`{% stylesheet %}`内の`padding`値を微調整してください。
