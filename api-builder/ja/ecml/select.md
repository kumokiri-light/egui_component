# select

コントロールの下に開くリストから 1 つを選びます。

```ecml
<layout item_spacing.y="12.0">
    <!-- Static choices: the model takes the chosen value, the trigger shows its label. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <select e-model="filter" size="sm" width="180.0">
            <choice value="all">All</choice>
            <choice value="active">Active</choice>
            <choice value="completed">Completed</choice>
        </select>
        <text size="sm" color="$theme.colors.fg.subtle">filter = {{ filter }}</text>
    </layout>
    <!-- e-for repeats a choice per row and :value takes the row's value, like <option v-for>.
         picked_project is an Option<String> model: None shows the placeholder. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <select e-model="picked_project" hint_text="Pick a project" width="240.0" :invalid="!has_picked_project">
            <choice e-for="p in projects" :value="p.name">{{ p.name }} ({{ p.open }} open)</choice>
        </select>
        <button size="sm" variant="ghost" :disabled="!has_picked_project" @click="clear_picked_project">Clear</button>
    </layout>
</layout>
```

## 使い方

`select` は Rust の `select` コンポーネントで、`e-model` の `String` または `Option<String>` の `model` を編集します。選択肢は `segmented_control` と同じく `<choice>` で書きます。

`value` は選んだときに書き込まれる値で、テキストがラベルです。`choice` は `Vue` の `<option v-for>` のように `e-for` で繰り返し、`:value` でその行の値を使えます。`e-if` で条件付きにしたり、`<template>` でまとめたりもできます。

トリガーには選んだ選択肢のラベルが表示され、`model` がどの選択肢とも一致しないか `None` のときは `hint_text` が表示されます。

`size`、`color`、`width`、`popup_max_height` で見た目を、`disabled` と `invalid` で状態を設定し、`aria_label` でスクリーンリーダー向けの名前を付けます。定数の `value` の重複は読み込み時にエラーになります。

ループで生じた重複は描画時に報告され、最初のものだけが残ります。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `size` | `xs`、`sm`、`md`、`lg` | `md` | サイズのプリセット。 |
| `color` | `$theme.colors.green` などのカラースケール | `primary` | 色を付ける。 |
| `width` | 長さ（`f32`） | 内容に合わせる | 固定幅。 |
| `popup_max_height` | 長さ（`f32`） | `200.0` | この高さを超えるとポップアップがスクロールする。 |
| `hint_text` | 文字、補間可 | なし | 何も入っていないときに表示する。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |
| `invalid` | `bool` | `false` | 無効な値の枠線を描き、スクリーンリーダーに値が無効だと伝える。 |
| `aria_label` | 文字、補間可 | なし | スクリーンリーダー用の名前。描画はされない。 |

### バインディング

| 属性 | 型 | 説明 |
| --- | --- | --- |
| `e-model` | `String` または `Option<String>` | 選んだ選択肢の `value`。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `min_height` | 長さ（`f32`） |
| `inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `font.family` | 文字。補間できる。フォント名など |
| `font.size` | 長さ（`f32`） |
| `font.weight` | `medium` などのフォントウェイト |
| `icon_size` | 長さ（`f32`） |
| `icon_spacing` | 長さ（`f32`） |
| `palette.fill` | `$theme` の色 |
| `palette.hover_fill` | `$theme` の色 |
| `palette.focus_fill` | `$theme` の色 |
| `palette.text_color` | `$theme` の色 |
| `palette.hint_text_color` | `$theme` の色 |
| `palette.stroke.width` | 長さ（`f32`） |
| `palette.stroke.color` | `$theme` の色 |
| `palette.hover_stroke.width` | 長さ（`f32`） |
| `palette.hover_stroke.color` | `$theme` の色 |
| `palette.focus_stroke.width` | 長さ（`f32`） |
| `palette.focus_stroke.color` | `$theme` の色 |
| `palette.invalid_stroke.width` | 長さ（`f32`） |
| `palette.invalid_stroke.color` | `$theme` の色 |
| `arrow_icon_size` | 長さ（`f32`） |
| `arrow_icon_color` | `$theme` の色 |
| `popup_gap` | 長さ（`f32`） |
| `popup_frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `popup_frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `popup_frame.fill` | `$theme` の色 |
| `popup_frame.stroke.width` | 長さ（`f32`） |
| `popup_frame.stroke.color` | `$theme` の色 |
| `popup_frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `item_hover_fill` | `$theme` の色 |
| `item_corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |



## `<choice>` の属性

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `value` | 文字 | 必須 | 選ばれたときにモデルが取る値。グループ内で一意にする。 |
| `icon` | `.bind` したアイコン、または `cond ? a : b` | なし | 文字の前のアイコン。`select` では使えない。 |
| `aria_label` | 文字、補間可 | なし | アイコンだけの選択肢のスクリーンリーダー用の名前。 |


