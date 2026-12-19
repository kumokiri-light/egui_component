# card

関連する内容をまとめるサーフェス。

```ecml
<layout item_spacing.y="16.0">
    <!-- In a vertical parent a card spans the width. Its children stack top-down;
         nest a layout for spacing or another direction. -->
    <card size="sm">
        <layout item_spacing.y="8.0">
            <text font_weight="semi_bold">size = sm</text>
            <text size="sm" color="$theme.colors.fg.subtle">The theme sets the padding, corner radius, background and border.</text>
        </layout>
    </card>
    <!-- In a row a card fits its content; :size picks the size from state. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <card :size="enabled ? 'lg' : 'sm'">
            <text>:size follows the switch</text>
        </card>
        <switch size="sm" e-model="enabled" aria_label="Large card" />
    </layout>
</layout>
```

## 使い方

`card` は Rust の `card` コンポーネントのテーマ付きフレームで子要素を囲みます。余白、角丸、背景、枠線はテーマで決まります。`size` は `sm`、`md`（既定）、`lg` で、コロンを付けると `:size="enabled ? 'lg' : 'sm'"` のような式も使えます。

`card` は子要素を上から下に並べます。間隔や別の方向が必要なら中に `layout` を入れ子にします。ブロック要素のように、縦方向の親の中では利用できる幅いっぱいに広がり、横方向の行の中では内容に合わせた幅になります。

`id` を付けた `card` は `response` を Rust 側の `View::response` に渡し、その `rect` はカード全体です。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `size` | `sm`、`md`、`lg` | `md` | 余白と角丸のプリセット。 |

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


