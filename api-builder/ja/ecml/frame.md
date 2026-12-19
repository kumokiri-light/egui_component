# frame

egui の Frame：子要素の周りの余白、塗り、線、角丸。

```ecml
<layout item_spacing.y="16.0">
    <!-- inner_margin sets every side; a side attribute such as inner_margin.left overrides one.
         The stroke width counts toward the margin, as in egui. -->
    <frame inner_margin="12" inner_margin.left="20" corner_radius="6"
           fill="$theme.colors.gray.l1" stroke.width="1.0" stroke.color="$theme.colors.gray.l4">
        <text>inner_margin = 12, left = 20</text>
    </frame>
    <!-- A frame keeps the parent's layout: in this row, its children also go left to right. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <frame inner_margin="8" corner_radius="4" stroke.width="1.0" stroke.color="$theme.colors.primary.l5">
            <button size="sm" variant="outline">One</button>
            <button size="sm" variant="outline">Two</button>
        </frame>
        <text size="sm" color="$theme.colors.fg.subtle">Children follow the row</text>
    </layout>
    <!-- Nest a layout to change direction or spacing. Colors take a $theme path or, with a
         colon, an expression; corner_radius.nw and friends round one corner. -->
    <frame inner_margin="12" outer_margin.left="16" corner_radius="12" corner_radius.ne="0"
           :fill="enabled ? $theme.colors.primary.l1 : $theme.colors.gray.l1">
        <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
            <switch size="sm" e-model="enabled" />
            <text>:fill follows the switch</text>
        </layout>
    </frame>
</layout>
```

## 使い方

`frame` は `egui::Frame` で子要素を囲み、`Frame` のフィールドだけを受け付けます。各フィールドの既定値は `Frame::new()` と同じで、余白・塗り・枠線・角丸はありません。

`inner_margin` と `outer_margin` は 4 辺すべてを設定し、`.left`、`.right`、`.top`、`.bottom` で 1 辺ずつ上書きできます。egui の `Margin` が `i8` を使うため、値は -128 から 127 の整数です。

`fill` と `stroke.color` には `$theme` の色のパスを書き、コロンを付けると `:fill="enabled ? $theme.colors.primary.l1 : $theme.colors.gray.l1"` のような式も使えます。

`stroke.width` は `1.0` のような 0 以上の `f32` です。各フィールドはコロン付きの式も受け付けるので、余白を `i8` の binding から設定できます。egui と同じく、枠線の幅は外側と内側の余白の間に入り、余白に含まれます。

`corner_radius` は 4 隅すべての角丸を設定し、`.nw`、`.ne`、`.sw`、`.se` で 1 隅ずつ上書きできます（0 から 255）。`frame` は自分のレイアウトを持たず、子要素は親のレイアウトを引き継ぐので、`left_to_right` の行の中では左から右に並びます。

方向や間隔を変えるには、Rust で `Frame::show(ui, |ui| ui.with_layout(...))` と書くのと同じように中に `layout` を入れ子にします。`frame` は `main_dir` などのレイアウト属性を受け付けません。

`id` を付けた `frame` は `response` を Rust 側の `View::response` に渡し、その `rect` は外側の余白を含むフレーム全体です。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `outer_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `fill` | `$theme` の色 |
| `stroke.width` | 長さ（`f32`） |
| `stroke.color` | `$theme` の色 |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |


