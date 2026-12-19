# scroll_area

子要素が収まらないときにスクロールします。

```ecml
<layout item_spacing.y="12.0">
    <!-- No frame by default; the bare with_frame adds the card frame. The id keeps the
         scroll position while you edit, and auto_shrink.x="false" spans the width.
         Inside another scroll area, such as this page, min_height keeps the height. -->
    <scroll_area id="todo_scroll" with_frame min_height="120.0" max_height="120.0" auto_shrink.x="false">
        <layout e-for="todo in todos" id="scrolled_row" main_dir="left_to_right" item_spacing.x="8.0">
            <checkbox e-model="todo.done" aria_label="{{ todo.title }}" />
            <text>{{ todo.title }}</text>
        </layout>
        <text e-for="n in todos" color="$theme.colors.fg.subtle">{{ n.title }} (again)</text>
    </scroll_area>
    <!-- scroll_axes="horizontal" scrolls a long row; inner_frame.inner_margin is the i8
         margin around the content, and auto_shrink.x="false" fills the width instead of
         fitting the content. -->
    <scroll_area scroll_axes="horizontal" inner_frame.inner_margin="4" auto_shrink.x="false">
        <layout main_dir="left_to_right" item_spacing.x="8.0">
            <button e-for="todo in todos" size="sm" variant="outline">{{ todo.title }}</button>
            <button size="sm" variant="outline">One more wide button</button>
            <button size="sm" variant="outline">And another wide button</button>
            <button size="sm" variant="outline">Scroll sideways to reach this one</button>
        </layout>
    </scroll_area>
</layout>
```

## 使い方

子要素を囲むスクロール領域で、Rust の `scroll_area` コンポーネントに対応します。既定では枠も余白もありません（`ScrollAreaStyle::from_theme(ui, false)`）。`with_frame` だけを書くとカードの枠を使います（`ScrollAreaStyle::from_theme(ui, true)`）。

`scroll_axes` は `vertical`、`horizontal`、`both` のいずれかです。`max_height` と `min_height` は `f32` の省略可能な属性なので、`none` も書けます。`max_height` を書かないと、残りの高さまで広がります。

`auto_shrink` は両方向を、`auto_shrink.x` と `auto_shrink.y` は片方向を設定し、既定はどちらも `true` です。

`inner_frame.inner_margin` は `frame` の `inner_margin` と同じく `i8` で内容の周りの余白を設定し、`.left`、`.right`、`.top`、`.bottom` で片側を設定します。

`outer_frame`.* は枠と背景を設定します（下のスタイルのフィールドを参照）。子要素は上から下に並びます。別の向きにするには中に `layout` を書きます。`stick_to_bottom` は、ユーザーが上にスクロールするまで、内容が伸びても表示を一番下に保ちます。チャットに向いています。

中の `virtual_list` は一番下を表示し続けます。`Response` は毎フレーム同じ `id` なので、Rust のコードから `scroll_area::scroll_to_bottom(ctx, view.response("id").unwrap().id)` で一番下にスクロールできます。

たとえばボタンのハンドラから呼びます。スクロール位置は要素の `id` に従うので、`id` を付けるとテンプレートを変更しても位置が保たれます。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `with_frame` | `true`、`false` | `false` | 周りにカードの枠を描く。 `:` 形式は使えない。 |
| `scroll_axes` | `vertical`、`horizontal`、`both` | `vertical` | スクロールする方向。 `:` 形式は使えない。 |
| `max_height` | 長さ（`f32`）、または `none` | 残りの高さ | この高さまで伸びる。 |
| `min_height` | 長さ（`f32`）、または `none` | なし | 最小の高さ。 |
| `auto_shrink` | `bool` | `true` | 内容が少ないときに両方向を縮める。 |
| `auto_shrink.x` | `bool` | `true` | 内容が少ないときに幅を縮める。 |
| `auto_shrink.y` | `bool` | `true` | 内容が少ないときに高さを縮める。 |
| `stick_to_bottom` | `bool` | `false` | 内容が増えても、ユーザーが上にスクロールするまで一番下に留まる。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `outer_frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `outer_frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `outer_frame.fill` | `$theme` の色 |
| `outer_frame.stroke.width` | 長さ（`f32`） |
| `outer_frame.stroke.color` | `$theme` の色 |
| `outer_frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `inner_frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `inner_frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | 余白（`i8`、-128〜127） |
| `inner_frame.fill` | `$theme` の色 |
| `inner_frame.stroke.width` | 長さ（`f32`） |
| `inner_frame.stroke.color` | `$theme` の色 |
| `inner_frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |


