# dialog

ページの上に重なるモーダルウィンドウ。bool の model で開きます。

```ecml
<layout item_spacing.y="8.0">
    <text>Count: {{ count }}</text>
    <button variant="outline" @click="open_dialog">Reset the count…</button>
    <!-- e-model opens it; Escape, a backdrop click, the close button and $close write false. -->
    <dialog e-model="dialog_open" title="Reset the count?" width="320.0">
        <text>The count goes back to 0.</text>
        <template #footer>
            <layout main_dir="right_to_left" item_spacing.x="8.0">
                <button color="$theme.colors.red" @click="reset_and_close">Reset</button>
                <!-- $close closes the dialog this button is drawn in. -->
                <button variant="ghost" @click="$close">Cancel</button>
            </layout>
        </template>
    </dialog>
</layout>
```

## 使い方

`dialog` は Rust の `dialog` コンポーネントで中央にモーダルを描画します。`e-model` は開閉を表す `bool` を受け取ります。

閉じる要求（Escape、背景のクリック、ヘッダーの閉じるボタン、`$close`）はすべてそこに `false` を書き込むので、`false` を無視する setter でダイアログを開いたままにできます（未保存の変更があるときなど）。

`title` は標準のヘッダーを描画し、スクリーンリーダー向けにダイアログの名前になります。`close_aria_label` は閉じるボタンの名前です。子要素は本文で、ダイアログが画面の高さに達するとスクロールします。`<template #footer>` には操作ボタンを置きます。

`<template #header>` は `title` の代わりになり、そのときは `aria_label` でダイアログに名前を付けます。`@click="$close"`（または任意のハンドラー属性）は描画されているダイアログを閉じ、`$close` は `fn()` プロパティにも渡せます。

`width` と `height` はサイズ（`none` で内容に合わせる）、`close_on_escape` と `close_on_backdrop`（既定 `true`）はそれぞれの閉じ方を無効にし、`backdrop_color` と `frame`.*（`frame` の属性）でスタイルを設定します。

書かれた位置には場所を取りません。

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
| `width` | 長さ（`f32`）、または `none` | `400.0` | 幅。`none` なら内容に合わせる。 |
| `height` | 長さ（`f32`）、または `none` | 内容に合わせる | 高さ。 |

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


