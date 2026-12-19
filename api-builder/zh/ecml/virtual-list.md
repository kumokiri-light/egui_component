# virtual_list

只绘制可见的行，适合成千上万行的列表。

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

## 用法

`virtual_list` 只绘制外层滚动区域视口附近的行，对应 Rust 的 `virtual_list` 组件。把 `e-for` 循环放在它里面，可以直接放，也可以经过 `template`、`slot` 或 `e-if`；放在其他元素里的循环（比如循环外面包了一层 `layout`）会全部绘制。

行按 key 区分，绘制时测量高度，测量前按已测量行的平均值估算，所以行高可以各不相同。`overscan` 是 `f32`（默认 `120.0`），表示视口上下各多绘制多远；`estimated_height` 是 `f32`（默认 `24.0`），表示还没有任何行被测量时一行的高度。

`anchor`（默认 `true`）在视口上方的行高度变化时（比如在顶部插入行）保持视口内容不动，需要配合本库的 `scroll_area`。持有键盘焦点的行即使在视口外也会绘制。行从上往下排列，目前只支持纵向。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `overscan` | 长度（`f32`） | `120.0` | 视口每侧之外仍绘制多远的行。 |
| `estimated_height` | 长度（`f32`） | `24.0` | 行在测量前的高度。 |
| `anchor` | `bool` | `true` | 上方的行高度变化时，保持视口内的内容不动。 |


