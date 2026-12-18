# navigation

サイドバーや目次のリンク。現在の項目を示します。

```ecml
<layout main_dir="left_to_right" item_spacing.x="32.0">
    <!-- Each section is a navigation on the same model, under a text heading. -->
    <layout width="200.0" item_spacing.y="16.0">
        <layout item_spacing.y="4.0">
            <text size="xs" color="$theme.colors.fg.subtle">Getting started</text>
            <navigation e-model="page" aria_label="Getting started">
                <nav_item value="introduction">Introduction</nav_item>
                <nav_item value="installation">Installation</nav_item>
            </navigation>
        </layout>
        <layout item_spacing.y="4.0">
            <text size="xs" color="$theme.colors.fg.subtle">Projects</text>
            <!-- Items repeat with e-for, as choices do. -->
            <navigation e-model="page" aria_label="Projects">
                <nav_item e-for="p in projects" :value="p.name">{{ p.name }}</nav_item>
            </navigation>
        </layout>
    </layout>
    <text>Current page: {{ page }}</text>
</layout>
```

## 使い方

`navigation` は Rust の `navigation` コンポーネントでナビゲーション項目の一覧を描画します。全体はナビゲーションのランドマークで、スクリーンリーダーは必須の `aria_label` をその名前として読み上げます。中の `<nav_item>` はそれぞれ幅いっぱいの 1 行で、テキストを名前とするリンクとして読み上げられます。

`e-model` は [select](select.md) と同じく `String` の model を受け付けます。`value` が model と等しい項目が現在の項目で、ほかの項目をクリックするとその value を書き込みます。ルーティングは model の Rust の setter で行います。`current_kind` は現在の項目の読み上げ方で、サイドバーなら `page`（既定）、目次なら `location`、手順なら `step` です。

`<nav_item>` は [select の選択肢](select.md)と同じ規則に従います。`value` または `:value`、テキストがラベル、`e-for` と `e-if`、項目をまとめる `<template>` が使えます。項目にはテキストが必要です。セクションの見出しは項目ではありません。例のように、見出しを `<text>` で書き、セクションごとに `navigation` を 1 つずつ置いて、同じ model を共有します。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `aria_label` | 文字、補間可 | 必須 | ナビゲーションランドマークの名前。 |
| `current_kind` | `page`、`location`、`step` | `page` | スクリーンリーダーが現在の項目をどう読むか。 |
| `text.size` | `text` と同じ文字サイズ | `md` | 項目の文字サイズ。 |
| `text.font_weight` | `thin`〜`black` | サイズによる | 項目の文字の太さ。 |
| `text.color` | `$theme` の色 | 文字色 | 項目の文字色。 |
| `text.font_family` | `FontManager` に登録したファミリー | 既定のフォント | 項目のフォント。 |

### バインディング

| 属性 | 型 | 説明 |
| --- | --- | --- |
| `e-model` | `String` | 現在の項目の `value`。項目をクリックするとその値が書き込まれる。 |

### スタイルフィールド

コンポーネントの Rust `Style` の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `height` | 長さ（`f32`） |
| `padding` | 長さ（`f32`） |
| `radius` | 角丸（`u8`、0〜255） |
| `selected_background` | `$theme` の色 |
| `hover_background` | `$theme` の色 |
| `selected_hover_background` | `$theme` の色 |
| `selected_color` | `$theme` の色 |



## `<nav_item>` の属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `value` | 文字 | 必須 | クリックされたときにモデルが取る値。 |


