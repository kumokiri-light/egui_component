# segmented_control

並んだいくつかの選択肢から 1 つを選びます。

```ecml
<layout item_spacing.y="12.0">
    <!-- The model takes the value of the chosen choice; labels support interpolation. -->
    <segmented_control e-model="filter">
        <choice value="all">All {{ total }}</choice>
        <choice value="active">Active {{ remaining }}</choice>
        <choice value="completed">Completed {{ done }}</choice>
    </segmented_control>
    <text size="sm" color="$theme.colors.fg.subtle">filter = {{ filter }}</text>
    <!-- :icon shows an icon before the text. A choice with an icon and no text shows
         the icon alone and is named by aria_label. The kinds mix in one group. -->
    <segmented_control e-model="filter" color="$theme.colors.green" animation="bouncy"
                       :disabled="!enabled">
        <choice value="all" :icon="list_checks">All</choice>
        <choice value="active" :icon="circle" aria_label="Active" />
        <choice value="completed" :icon="circle_check" aria_label="Completed" />
    </segmented_control>
</layout>
```

## 使い方

`segmented_control` は Rust の `segmented_control` コンポーネントで、`e-model` の `String` の `model` を編集します。`<choice value="...">` がそれぞれ 1 つの選択肢です。

選ぶとその `value` が `model` に書き込まれ、要素内のテキストがラベルになります。ラベルは補間に対応しています。`value` は重複できません。`choice` の規則は `select` のページを参照してください。

`e-for` で繰り返し、`e-if` で条件付きにし、`<template>` でまとめることができます。`model` がどの `value` とも一致しない場合は何も選択されません。グループ全体が 1 つの Tab 停止位置で、矢印キーで選択を移動します。

`disabled` と `:disabled` で無効にできます。

選択肢にはアイコンを付けられます。`:icon` は `.bind` で登録したアイコン（`icon::lucide::HOUSE` など）か、2 つから選ぶ `cond ? a : b` を受け取り、テキストの前に表示します。アイコンがあってテキストのない選択肢はアイコンだけの正方形になり、スクリーンリーダーが読む `aria_label` が必要です。あるパスでアイコンが `none` のときは、そのラベルをテキストとして表示します。

アイコンのみ、アイコンとテキスト、テキストのみの選択肢は 1 つのグループに混在できます。テキストのある選択肢はテキストが名前になるので `aria_label` は受け付けず、`select` の選択肢はアイコンを受け付けません。

`color` はインジケーターの色スケール（`$theme.colors.red` など、既定は primary）です。`animation` はインジケーターが新しい選択肢へ動く方法で、`smooth`、`snappy`（既定）、`bouncy`、またはすぐに移動する `none` です。どちらもコロンを付けて式を書けます。選択肢は溝の上に並び、溝は下の `track_*` フィールドで設定します。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `color` | `$theme.colors.red` などのカラースケール | `primary` | インジケーターの色。 |
| `animation` | `smooth`、`snappy`、`bouncy`、`none` | `snappy` | インジケーターが新しい選択肢へ動く方法。 |
| `disabled` | `bool` | `false` | 入力を受け付けず、薄く描く。 |

### バインディング

| 属性 | 型 | 説明 |
| --- | --- | --- |
| `e-model` | `String` | 選んだ選択肢の `value`。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `selected.palette.fill` | `$theme` の色 |
| `selected.palette.hover_fill` | `$theme` の色 |
| `selected.palette.active_fill` | `$theme` の色 |
| `selected.palette.text_color` | `$theme` の色 |
| `selected.palette.stroke.width` | 長さ（`f32`） |
| `selected.palette.stroke.color` | `$theme` の色 |
| `selected.metrics.min_height` | 長さ（`f32`） |
| `selected.metrics.inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `selected.metrics.icon_size` | 長さ（`f32`） |
| `selected.metrics.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `selected.metrics.icon_spacing` | 長さ（`f32`） |
| `selected.font.family` | 文字。補間できる。フォント名など |
| `selected.font.size` | 長さ（`f32`） |
| `selected.font.weight` | `medium` などのフォントウェイト |
| `unselected.palette.fill` | `$theme` の色 |
| `unselected.palette.hover_fill` | `$theme` の色 |
| `unselected.palette.active_fill` | `$theme` の色 |
| `unselected.palette.text_color` | `$theme` の色 |
| `unselected.palette.stroke.width` | 長さ（`f32`） |
| `unselected.palette.stroke.color` | `$theme` の色 |
| `unselected.metrics.min_height` | 長さ（`f32`） |
| `unselected.metrics.inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `unselected.metrics.icon_size` | 長さ（`f32`） |
| `unselected.metrics.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `unselected.metrics.icon_spacing` | 長さ（`f32`） |
| `unselected.font.family` | 文字。補間できる。フォント名など |
| `unselected.font.size` | 長さ（`f32`） |
| `unselected.font.weight` | `medium` などのフォントウェイト |
| `track_fill` | `$theme` の色 |
| `track_stroke.width` | 長さ（`f32`） |
| `track_stroke.color` | `$theme` の色 |
| `track_corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `track_inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `item_spacing` | 長さ（`f32`） |



## `<choice>` の属性

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `value` | 文字 | 必須 | 選ばれたときにモデルが取る値。グループ内で一意にする。 |
| `icon` | `.bind` したアイコン、または `cond ? a : b` | なし | 文字の前のアイコン。`select` では使えない。 |
| `aria_label` | 文字、補間可 | なし | アイコンだけの選択肢のスクリーンリーダー用の名前。 |


