# scroll_area

子元素超出可用空间时滚动显示。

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

## 用法

包住子元素的滚动区域，对应 Rust 的 `scroll_area` 组件。默认没有外框和内边距（`ScrollAreaStyle::from_theme(ui, false)`）；只写 `with_frame` 时使用卡片外框（`ScrollAreaStyle::from_theme(ui, true)`）。`scroll_axes` 可以是 `vertical`、`horizontal` 或 `both`。

`max_height` 和 `min_height` 是 `f32` 类型的可选属性，因此也可以写 `none`；不写 `max_height` 时，最多占满剩余的高度。`auto_shrink` 同时设置两个方向，`auto_shrink.x` 和 `auto_shrink.y` 设置单个方向，默认都是 `true`。

`inner_frame.inner_margin` 以 `i8` 设置内容四周的边距，规则与 `frame` 的 `inner_margin` 相同，`.left`、`.right`、`.top`、`.bottom` 设置单边；`outer_frame`.* 设置边框和背景（见下方的样式字段）。

子元素从上往下排列，需要其他方向时在里面写 `layout`。`stick_to_bottom` 让视口在内容变高时停在底部，直到用户往上滚动，适合聊天；它里面的 `virtual_list` 会保持底部在视口内。

它的 `Response` 每帧保持同一个 `id`，所以 Rust 代码可以用 `scroll_area::scroll_to_bottom(ctx, view.response("id").unwrap().id)` 让它滚到底部，比如在按钮的 handler 里。

滚动位置跟随元素的 `id`，所以给它一个 `id`，修改模板时滚动位置也能保留。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `with_frame` | `true`、`false` | `false` | 在外面画卡片边框。 不支持 `:` 写法。 |
| `scroll_axes` | `vertical`、`horizontal`、`both` | `vertical` | 滚动方向。 不支持 `:` 写法。 |
| `max_height` | 长度（`f32`），或 `none` | 剩余高度 | 最多长到这个高度。 |
| `min_height` | 长度（`f32`），或 `none` | 无 | 最小高度。 |
| `auto_shrink` | `bool` | `true` | 两个方向在内容较少时都收缩。 |
| `auto_shrink.x` | `bool` | `true` | 内容较少时宽度收缩。 |
| `auto_shrink.y` | `bool` | `true` | 内容较少时高度收缩。 |
| `stick_to_bottom` | `bool` | `false` | 内容增加时保持在底部，直到用户向上滚动。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `outer_frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `outer_frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `outer_frame.fill` | `$theme` 颜色 |
| `outer_frame.stroke.width` | 长度（`f32`） |
| `outer_frame.stroke.color` | `$theme` 颜色 |
| `outer_frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `inner_frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `inner_frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `inner_frame.fill` | `$theme` 颜色 |
| `inner_frame.stroke.width` | 长度（`f32`） |
| `inner_frame.stroke.color` | `$theme` 颜色 |
| `inner_frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |


