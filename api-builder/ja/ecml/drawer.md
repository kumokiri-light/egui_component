# drawer

ウィンドウの端からスライドして現れるパネル。

```ecml
<layout item_spacing.y="8.0">
    <text>Name: {{ name }}</text>
    <button variant="outline" @click="open_drawer">Edit profile</button>
    <drawer e-model="drawer_open" side="right" width="360.0" aria_label="Profile">
        <!-- A #header replaces title's standard header, so aria_label names the drawer. -->
        <template #header>
            <text size="heading">Profile</text>
        </template>
        <layout item_spacing.y="8.0">
            <field label="Name"><text_edit e-model="name" /></field>
            <field label="Enabled"><switch e-model="enabled" /></field>
        </layout>
        <template #footer>
            <layout main_dir="right_to_left">
                <button @click="$close">Done</button>
            </layout>
        </template>
    </drawer>
</layout>
```

## 使い方

`drawer` は Rust の `drawer` コンポーネントで横からパネルをスライドさせ、閉じるときもアニメーションします。使い方は `dialog` と同じです。`e-model` で開き、閉じる要求はすべて `false` を書き込みます。

`title`、または #`header` と `aria_label` で名前を付けます。子要素はスクロールする本文で、`<template #footer>` は下端に固定されます。

`$close`、`close_on_escape`、`close_on_backdrop`、`close_aria_label`、`backdrop_color`、`frame`.* は `dialog` と同じです。

`side` は `left` か `right`（既定）、`width` はパネルの幅、`animation_duration` はスライドの秒数です（`0.0` でアニメーションなし）。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `title` | 文字、補間可 | なし | 標準のヘッダーを描き、スクリーンリーダー用の名前にする。 |
| `aria_label` | 文字、補間可 | なし | `<template #header>` でタイトルを置き換えたときのスクリーンリーダー用の名前。 |
| `close_aria_label` | 文字 | `Close` | 閉じるボタンのスクリーンリーダー用の名前。 |
| `close_on_escape` | `bool` | `true` | Escape で閉じる。 |
| `close_on_backdrop` | `bool` | `true` | 背景のクリックで閉じる。 |
| `backdrop_color` | `$theme` の色 | 半透明の黒 | 背後のページに重ねる色。 |
| `side` | `left`、`right` | `right` | スライドしてくる辺。 |
| `width` | 長さ（`f32`） | `320.0` | パネルの幅。 |
| `animation_duration` | 秒（`f32`） | `0.2` | スライドにかかる時間。`0.0` でアニメーションなし。 |

### バインディング

| 属性 | 型 | 説明 |
| --- | --- | --- |
| `e-model` | `bool` | 開いているか。閉じる要求のたびに `false` が書き込まれる。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `frame.fill` | `$theme` の色 |
| `frame.stroke.width` | 長さ（`f32`） |
| `frame.stroke.color` | `$theme` の色 |
| `frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |


