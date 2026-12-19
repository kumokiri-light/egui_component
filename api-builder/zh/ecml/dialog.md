# dialog

盖在页面上的模态窗口，由 bool model 控制打开。

```ecml
<layout item_spacing.y="8.0">
    <text>Count: {{ count }}</text>
    <button variant="outline" @click="open_dialog">Reset the count…</button>
    <!-- e-model opens it; Escape, a backdrop click, the close button and $close write false. -->
    <dialog e-model="dialog_open" title="Reset the count?" width="320.0">
        <text>The count goes back to 0.</text>
        <template #footer>
            <layout main_dir="right_to_left" item_spacing.x="8.0">
                <button color="$theme.colors.red" @click="reset_and_close">Reset</button>
                <!-- $close closes the dialog this button is drawn in. -->
                <button variant="ghost" @click="$close">Cancel</button>
            </layout>
        </template>
    </dialog>
</layout>
```

## 用法

`dialog` 使用 Rust `dialog` 组件绘制居中的模态框。`e-model` 接收打开它的 `bool`；每种关闭请求（Escape、点击遮罩、标题栏的关闭按钮或 `$close`）都会给它写入 `false`，所以 setter 忽略 `false` 就能让对话框保持打开，例如还有未保存的修改时。

`title` 绘制标准标题栏，并为读屏器命名对话框；`close_aria_label` 为关闭按钮命名。子元素是 `body`，对话框达到屏幕高度时它会滚动；`<template #footer>` 放操作按钮；`<template #header>` 取代 `title`，这时用 `aria_label` 为对话框命名。

`@click="$close"`（或任何处理器属性）会关闭它所在的对话框，`$close` 也可以传给 `fn()` 属性。

`width` 和 `height` 设置尺寸（`none` 表示随内容），`close_on_escape` 和 `close_on_backdrop`（默认 `true`）可以关闭这两种方式，`backdrop_color` 和 `frame`.*（`frame` 的属性）设置样式。它在所写位置不占空间。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | 文字，可插值 | 无 | 绘制标准标题栏，并作为屏幕阅读器读出的名称。 |
| `aria_label` | 文字，可插值 | 无 | 用 `<template #header>` 替换标题时，屏幕阅读器读出的名称。 |
| `close_aria_label` | 文字 | `Close` | 关闭按钮给屏幕阅读器读出的名称。 |
| `close_on_escape` | `bool` | `true` | 按 Escape 关闭。 |
| `close_on_backdrop` | `bool` | `true` | 点击遮罩关闭。 |
| `backdrop_color` | `$theme` 颜色 | 半透明黑色 | 盖在后方页面上的颜色。 |
| `width` | 长度（`f32`），或 `none` | `400.0` | 宽度；`none` 按内容决定。 |
| `height` | 长度（`f32`），或 `none` | 按内容决定 | 高度。 |

### 绑定

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `e-model` | `bool` | 是否打开；每次请求关闭都会写入 `false`。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `frame.fill` | `$theme` 颜色 |
| `frame.stroke.width` | 长度（`f32`） |
| `frame.stroke.color` | `$theme` 颜色 |
| `frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |


