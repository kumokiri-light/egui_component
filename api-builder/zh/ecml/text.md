# text

带尺寸、字重、颜色和插值的文字。

```ecml
<layout item_spacing.y="8.0">
    <text size="heading">A heading</text>
    <!-- Theme text sizes, a weight and a theme color. -->
    <text size="sm" font_weight="semi_bold" color="$theme.colors.fg.subtle">Small, semi-bold and subtle</text>
    <text truncate="true" selectable="false">One row only: with truncate, a line too long for the available width is cut with an ellipsis instead of wrapping onto the next row of the layout, so the rows below it never move when the text changes.</text>
    <text>Hello, {{ name }}! The count is {{ count }}.</text>
    <text>Escaped: &lt;layout&gt; &amp; &quot;quotes&quot;</text>
    <!-- Events make text clickable and not selectable. -->
    <text @double_click="increment">Double-click me: {{ count }}</text>
    <!-- Comments are allowed inside elements. -->
</layout>
```

## 用法

`text` 的 `size` 接受主题字号（`xxs`、`xs`、`sm`、`md`、`lg`、`xl`，默认 `md`）或 `heading`（大号加粗的预设）。

`font_weight` 接受 `thin`、`extra_light`、`light`、`regular`、`medium`、`semi_bold`、`bold`、`extra_bold` 或 `black`，会覆盖预设的字重。`font_family` 是字体名，和 `font::set_default` 用的一样，没加载的字体用默认字体绘制。

双花括号插值可以显示任意已注册的 `model` 或 binding。文本首尾的空白会被去除，内部空白保留。`color` 接受主题颜色，例如 `$theme.colors.gray.l6`（默认为文本颜色）；`underline` 和 `strikethrough` 用文本颜色画一条 1 点宽的线。

`truncate="true"` 让文字保持一行，超出部分以省略号结尾。文字默认可以选中，`selectable="false"` 可以关闭。这些属性也都可以加冒号写成表达式，例如 `:size`、`:truncate`，见[动态样式](dynamic-styling.md)。

`@click` 和 `@double_click` 执行 handler，对应 egui 的 `clicked()` 和 `double_clicked()`；与浏览器一样，双击的第二次点击也会触发 `@click`，并且先于 `@double_click`。

带事件的 `text` 可以点击但永远不能选中文字，因此不能再写 `selectable`。它可以用 Tab 获得焦点，按 Space 或 Enter 触发 `@click`；双击没有对应的键盘操作，请另外提供入口，比如一个按钮。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `size` | `xxs`、`xs`、`sm`、`md`、`lg`、`xl`、`heading` | `md` | 文字大小；`heading` 是大号粗体预设。 |
| `font_weight` | `thin` 到 `black`，例如 `medium` | 随字号 | 文字字重。 |
| `color` | `$theme` 颜色 | 文字颜色 | 文字颜色。 |
| `underline` | `bool` | `false` | 文字下划线。 |
| `strikethrough` | `bool` | `false` | 文字删除线。 |
| `truncate` | `bool` | `false` | 保持在一行，超出部分以省略号结尾。 |
| `font_family` | 字体名，同 `font::set_default` | 默认字体 | 字体族。 |
| `selectable` | `bool` | `true` | 可以选中和复制；带事件的文字始终不可选。 |

### 事件

| 事件 | 触发时机 |
| --- | --- |
| `@click` | 被点击，或获得焦点时按下 Space 或 Enter。 |
| `@double_click` | 被双击，在第二次点击的 `@click` 之后触发。 |


