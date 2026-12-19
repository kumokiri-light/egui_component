# separator

内容のグループを区切る細い線。

```ecml
<layout item_spacing.y="12.0">
    <text>Above</text>
    <!-- In a top_down layout the line runs across, the full available width by default. -->
    <separator />
    <text>Between</text>
    <!-- ratio sets the length as a share of the available length, from 0 to 1. -->
    <separator ratio="0.5" />
    <!-- In a row the line runs top to bottom. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <text>Left</text>
        <separator />
        <text>Right</text>
    </layout>
</layout>
```

## 使い方

`separator` は Rust の `separator` コンポーネントで親の主軸に沿って線を引きます。`top_down` のレイアウトでは横線、横方向の行では縦線になります。`ratio` は `0.0` から `1.0`（既定 `1.0`）の `f32` で、利用できる長さに対する割合で線の長さを決めます。

`separator` は子要素を持てません。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `ratio` | `0.0`〜`1.0` | `1.0` | 使える空間に対する長さの割合。 |


