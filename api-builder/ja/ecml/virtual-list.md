# virtual_list

見えている行だけを描画します。数千行のリスト向け。

```ecml
<!-- A virtual_list draws only the rows of its e-for loop that are near the view of the
     scroll area around it. There are 10,000 rows here; scroll and only about twenty are
     drawn. Rows may differ in height: each is measured when it is drawn. -->
<scroll_area id="rows_scroll" with_frame min_height="240.0" max_height="240.0" auto_shrink.x="false">
    <virtual_list>
        <layout e-for="row in rows" id="row">
            <text>Row {{ row.number }}</text>
            <text e-if="row.detailed" color="$theme.colors.fg.subtle">Every fourth row has a second line.</text>
        </layout>
    </virtual_list>
</scroll_area>
```

## 使い方

`virtual_list` は外側のスクロール領域の表示範囲付近にある行だけを描画し、Rust の `virtual_list` コンポーネントに対応します。`e-for` のループを中に置きます。直接でも、`template`、`slot`、`e-if` を経由してもかまいません。

別の要素の中のループ（ループを `layout` で囲んだ場合など）はすべて描画されます。行はキーで区別され、描画時に高さを測り、測るまでは測った行の平均で見積もるので、行の高さは異なってもかまいません。

`overscan` は `f32`（既定 `120.0`）で、表示範囲の上下にどこまで余分に描画するかを決めます。`estimated_height` は `f32`（既定 `24.0`）で、どの行もまだ測っていないときの行の高さです。

`anchor`（既定 `true`）は、上の行の高さが変わったとき（先頭に行を挿入したときなど）に表示中の内容を動かさないようにします。本ライブラリの `scroll_area` が必要です。キーボードフォーカスを持つ行は表示範囲外でも描画されます。行は上から下に並び、縦方向のみ対応しています。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `overscan` | 長さ（`f32`） | `120.0` | 表示範囲の各端からどこまで先の行を描くか。 |
| `estimated_height` | 長さ（`f32`） | `24.0` | 測る前の行の高さ。 |
| `anchor` | `bool` | `true` | 上の行の高さが変わっても、表示中の内容を動かさない。 |


