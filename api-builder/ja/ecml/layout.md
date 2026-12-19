# layout

egui の Layout：子要素の方向、揃え、折り返し、間隔。

```ecml
<layout item_spacing.y="16.0">
    <layout main_dir="left_to_right" item_spacing.x="4.0" cross_align="center">
        <text>item_spacing.x = 4</text>
        <button size="sm">A</button>
        <button size="sm">B</button>
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="24.0" cross_align="max">
        <text>cross_align = max</text>
        <button size="lg">Large</button>
        <button size="xs">Small</button>
    </layout>
    <!-- A right_to_left layout at the end of a row pushes its children to the end;
         the first one drawn is the rightmost. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <text>Title on the left</text>
        <layout main_dir="right_to_left" item_spacing.x="8.0" cross_align="center">
            <button size="sm">Last</button>
            <button size="sm" variant="outline">First</button>
        </layout>
    </layout>
    <!-- main_wrap starts a new row when the next child does not fit max_width. -->
    <layout main_dir="left_to_right" main_wrap="true" max_width="260.0" item_spacing.x="4.0">
        <button size="sm" variant="outline">egui</button>
        <button size="sm" variant="outline">immediate mode</button>
        <button size="sm" variant="outline">layout</button>
        <button size="sm" variant="outline">hot reload</button>
        <button size="sm" variant="outline">theme</button>
        <button size="sm" variant="outline">bindings</button>
    </layout>
    <!-- main_justify gives each child the whole height: text keeps its size and
         main_align="center" centers it there, while a button fills it, as in egui. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0">
        <frame stroke.width="1.0" stroke.color="$theme.colors.gray.l4" corner_radius="6">
            <layout width="160.0" height="72.0" main_justify="true" main_align="center" cross_align="center">
                <text>Centered text</text>
            </layout>
        </frame>
        <layout width="160.0" height="72.0" main_justify="true" cross_justify="true">
            <button size="sm" variant="outline">Filled button</button>
        </layout>
    </layout>
    <!-- disabled and opacity apply to every child; both take a condition. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch e-model="enabled" aria_label="Enable the group" />
        <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center"
                :disabled="!enabled" :opacity="enabled ? 1.0 : 0.5">
            <button size="sm">Save</button>
            <button size="sm" variant="outline">Discard</button>
        </layout>
    </layout>
    <!-- The parent centers a layout capped by max_width; the input inside fills it. -->
    <layout cross_align="center">
        <layout max_width="320.0">
            <text_edit e-model="name" placeholder="At most 320 points wide" />
        </layout>
    </layout>
</layout>
```

## 使い方

`layout` は egui に直接対応します。属性は `egui::Layout` のフィールドと、`set_` を除いた `Ui` の setter です。`main_dir` は `top_down`（既定）、`bottom_up`、`left_to_right`、`right_to_left` です。

`right_to_left` のレイアウトは行の残りを使い、最初の子要素を右端に描くので、行の末尾に入れ子にするとボタンを行末に寄せられます。Tab の順序も右から左になります。`cross_align` と `main_align` は `min`（既定）、`center`、`max` です。

`main_wrap` は次の子要素が収まらないときに新しい行を始めます。`main_justify` と `cross_justify` は各子要素の枠を主軸または交差軸いっぱいに広げます。

egui と同じく `main_align` は `justify` された枠の中で子要素を動かすだけなので、`main_justify` と `main_align="center"` で 1 つの子要素は中央に置けますが、グループは中央に置けません。

egui の `Button` と同じく、ボタンは `justify` された枠いっぱいに広がり、テキストは自分のサイズを保ちます。

`width` と `height` は最小値と最大値の両方を設定し、`min_width` と `min_height` はレイアウトを広げるだけで、`max_width` と `max_height` は上限を決めます。

狭くなった領域の位置は親の `cross_align` で決まるので、親に `cross_align="center"` を書くとコンテンツの列を中央に置けます。`take_available_width` と `take_available_height` はその軸の残りを埋めます。

サイズと `item_spacing.x`、`item_spacing.y` は `8.0` のような 0 以上の `f32` の論理ポイントで、指定しない間隔の軸は親の `Ui` を継承します。`disabled` はすべての子要素を無効にし、`opacity`（`0.0` から `1.0`）は子要素を薄くします。

どの設定もそのレイアウトと子孫にだけ影響し、`bool`、サイズ、間隔、`opacity` はコロン付きの式も受け付けます。横方向のレイアウトはコントロール 1 つ分の高さから始まり、内容に合わせて伸びます。`layout` は子要素をスクロールやクリップしません。

子要素を持てるのは `layout`、`frame`、`template`、`card`、`slot`、読み込んだコンポーネントだけです。`id` を付けた `layout` は、`response`（割り当てられた領域を含む）を Rust 側の `View::response` に渡します。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `main_dir` | `top_down`、`bottom_up`、`left_to_right`、`right_to_left` | `top_down` | 子を並べる方向。 `:` 形式は使えない。 |
| `main_wrap` | `bool` | `false` | 次の子が入らないときに折り返す。 |
| `main_align` | `min`、`center`、`max` | `min` | 主軸での子の位置。 `:` 形式は使えない。 |
| `main_justify` | `bool` | `false` | 各子の枠を主軸いっぱいにする。 |
| `cross_align` | `min`、`center`、`max` | `min` | 交差軸での子の位置。 `:` 形式は使えない。 |
| `cross_justify` | `bool` | `false` | 各子の枠を交差軸いっぱいにする。 |
| `width` | 長さ（`f32`） | 内容に合わせる | 最小と最大の幅を両方設定する。 |
| `min_width` | 長さ（`f32`） | なし | 最小の幅。 |
| `max_width` | 長さ（`f32`） | なし | 最大の幅。 |
| `height` | 長さ（`f32`） | 内容に合わせる | 最小と最大の高さを両方設定する。 |
| `min_height` | 長さ（`f32`） | なし | 最小の高さ。 |
| `max_height` | 長さ（`f32`） | なし | 最大の高さ。 |
| `take_available_width` | `bool` | `false` | 残りの幅いっぱいに広がる。 |
| `take_available_height` | `bool` | `false` | 残りの高さいっぱいに広がる。 |
| `item_spacing.x` | 長さ（`f32`） | 親から継承 | 横に並ぶ子の間隔。 |
| `item_spacing.y` | 長さ（`f32`） | 親から継承 | 縦に並ぶ子の間隔。 |
| `disabled` | `bool` | `false` | すべての子を無効にする。 |
| `opacity` | `0.0`〜`1.0` | `1.0` | 子の不透明度。 |


