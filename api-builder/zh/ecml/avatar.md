# avatar

圆形里的图片、首字母或图标。

```ecml
<layout item_spacing.y="12.0">
    <!-- url loads an image; until it does, or without one, the first letter of name. -->
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <avatar image="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" size="sm" />
        <avatar image="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" />
        <avatar image="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" size="lg" />
        <avatar name="Ada" />
        <avatar name="Grace" fill="$theme.colors.green.l3" text_color="$theme.colors.green.foreground" />
    </layout>
    <!-- @click makes it a button, named by name for screen readers. -->
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <avatar name="Linus" @click="increment" />
        <text>Clicked {{ count }} times</text>
    </layout>
</layout>
```

## 用法

`avatar` 使用 Rust `avatar` 组件绘制一个人的圆形头像。`name` 必填：它是读屏器读出的名称；`image` 加载完成之前，或图片加载失败时，显示它的首字母。

`image` 可选，接受 egui 加载器能读取的任意图片 `URI`，例如启用 `egui_extras` 的 `http` feature 后的 `https://`。`size` 为 `sm`、`md` 或 `lg`（默认 `md`），`fill` 和 `text_color` 接受主题颜色。

`avatar` 默认是图像；用 `@click` 处理点击后，它成为一个按钮，可以用 Tab 聚焦。所有属性也都可以加冒号，所以列表的每一行可以显示自己的头像和名字。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `name` | 文字，可插值 | 必填 | 屏幕阅读器读出的名称；图片加载前显示它的首字母。 |
| `image` | 文字，可插值 | 无 | egui 加载器读取的图片 URI。 |
| `size` | `sm`、`md`、`lg` | `md` | 尺寸预设。 |

### 事件

| 事件 | 触发时机 |
| --- | --- |
| `@click` | 被点击；有它时 avatar 成为 Tab 能聚焦的按钮。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `fill` | `$theme` 颜色 |
| `text_color` | `$theme` 颜色 |


