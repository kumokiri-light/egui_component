# badge

状態や件数を示す短いラベル。バリアント、色、アイコン、読み込み中の表示。

```ecml
<layout item_spacing.y="12.0">
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge>Solid</badge>
        <badge variant="surface">Surface</badge>
        <badge variant="outline">Outline</badge>
    </layout>
    <!-- color takes a color scale; the text supports interpolation. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge color="$theme.colors.green" :icon_left="circle_check">Done</badge>
        <badge variant="surface" color="$theme.colors.red">{{ count }} errors</badge>
        <badge variant="outline" color="$theme.colors.orange" :icon_right="list_checks">Review</badge>
    </layout>
    <!-- An icon-only badge needs aria_label. loading shows a spinner on spinner_side. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge variant="surface" :icon_left="heart" aria_label="Favorite" />
        <badge variant="outline" :loading="enabled">Syncing</badge>
        <badge variant="outline" :loading="enabled" spinner_side="end">Uploading</badge>
        <badge variant="surface" font.weight="regular" corner_radius="4">Custom style</badge>
    </layout>
    <!-- @click makes a badge a button that Tab reaches. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge variant="outline" @click="increment">Clicked {{ count }} times</badge>
    </layout>
</layout>
```

## 使い方

`badge` は Rust の `badge` コンポーネントで小さな角丸のラベルを描画します。テキストはタグの中身で、補間に対応しています。バッジは通常は表示だけのものですが、`@click` を書くと avatar と同じくボタンになり、Tab で移動でき、スクリーンリーダーもボタンとして読み上げます。

`variant` は `solid`、`surface`、`outline` のいずれか（既定は `solid`）、`color` は `$theme.colors.green` のようなカラースケールを受け付けます（既定は `primary`）。`:icon_left` と `:icon_right` は、`.bind` で登録したアイコンか、2 つから選ぶ `cond ? a : b` を受け付けます。アイコンだけのバッジには `aria_label` が必要です。

`loading` はバッジの中にスピナーを表示します。既定では先頭、`spinner_side="end"` なら末尾です。`aria_label` はスクリーンリーダー向けの名前としてテキストを置き換え、補間も使えます。`variant`、`color`、`loading`、`spinner_side`、`aria_label` はコロンを付けても使えます。[動的スタイル](dynamic-styling.md)を参照してください。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `variant` | `solid`、`surface`、`outline` | `solid` | 見た目のプリセット。 |
| `color` | `$theme.colors.green` などのカラースケール | `primary` | 色を付ける。 |
| `icon_left` | `.bind` したアイコン、または `cond ? a : b` | なし | 文字の前のアイコン。 |
| `icon_right` | `.bind` したアイコン、または `cond ? a : b` | なし | 文字の後のアイコン。 |
| `loading` | `bool` | `false` | スピナーを表示する。 |
| `spinner_side` | `start`、`end` | `start` | 読み込みスピナーが置き換えるアイコンの側。 |
| `aria_label` | 文字、補間可 | badge の文字 | 文字の代わりにスクリーンリーダーが読む名前。アイコンだけのときは必須。 |

### イベント

| イベント | 発生するタイミング |
| --- | --- |
| `@click` | クリックされたとき。これがあると badge は Tab で移動できるボタンになる。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `min_height` | 長さ（`f32`） |
| `inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `font.family` | 文字。補間できる。フォント名など |
| `font.size` | 長さ（`f32`） |
| `font.weight` | `medium` などのフォントウェイト |
| `icon_size` | 長さ（`f32`） |
| `icon_spacing` | 長さ（`f32`） |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `palette.fill` | `$theme` の色 |
| `palette.text_color` | `$theme` の色 |
| `palette.stroke.width` | 長さ（`f32`） |
| `palette.stroke.color` | `$theme` の色 |


