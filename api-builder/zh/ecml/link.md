# link

打开网址或执行 handler 的文字。

```ecml
<layout item_spacing.y="12.0">
    <!-- href is required; the text between the tags is what the link shows. -->
    <layout main_dir="left_to_right" item_spacing.x="4.0" cross_align="center">
        <text>Read the</text>
        <link href="https://docs.rs/egui" open="new_tab">egui documentation</link>
    </layout>
    <!-- subtle is quieter; icon_right adds an arrow for links that leave the app. -->
    <layout main_dir="left_to_right" item_spacing.x="16.0" cross_align="center">
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="subtle">GitHub</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" :icon_right="external_link">Source</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" color="$theme.colors.green">Green</link>
    </layout>
    <!-- Button variants and sizes, still announced as links. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="solid">Solid</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="outline" size="sm">Outline</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="ghost" :icon_right="external_link">Ghost</link>
    </layout>
    <!-- open="none" opens nothing: @click handles it, as a route inside the app would. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <link href="/settings" open="none" @click="increment">Settings</link>
        <text>Clicked {{ count }} times</text>
    </layout>
</layout>
```

## 用法

`link` 使用 Rust `link` 组件：标签之间的文字被点击时打开 `href`（鼠标点击，或 Tab 聚焦后按 Enter），读屏器读作链接。`open` 为 `same_tab`（默认）、`new_tab` 或 `none`。

在 Web 上，`same_tab` 会替换当前页面，正在运行的应用也随之离开，所以离开应用的链接请用 `new_tab`；原生应用总是在系统浏览器里打开链接，两者效果相同；按住 `Cmd` 或 `Ctrl` 点击时总在新标签页打开。`none` 不打开任何东西，改为处理 `@click`，用于应用内的路由。

`variant` 为 `text`（默认）、`subtle`（更安静，悬停时才显示下划线），或按钮的 `solid`、`surface`、`outline`、`ghost`，按钮样式还接受 `size`；`color` 接受主题色阶，例如 `$theme.colors.green`，对所有 `variant` 都有效。

`:icon_right` 在文字后加一个图标，`aria_label` 为读屏器命名，没有文字时必填。无论是否打开链接，`@click` 都会运行。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `href` | 文字，可插值 | 必填 | 打开的 URL。 |
| `open` | `same_tab`、`new_tab`、`none` | `same_tab` | 在哪里打开；`none` 不打开，交给 `@click` 处理。 |
| `variant` | `text`、`subtle`、`solid`、`surface`、`outline`、`ghost` | `text` | 外观；后四种画成按钮。 |
| `size` | `xs`、`sm`、`md`、`lg` | `md` | 按钮样式链接的尺寸。 |
| `color` | 色阶，例如 `$theme.colors.green` | `primary` | 上色。 |
| `icon_right` | 用 `.bind` 绑定的图标，或 `cond ? a : b` | 无 | 文字后的图标。 |
| `aria_label` | 文字，可插值 | 链接文字 | 屏幕阅读器读出的名称；没有文字时必须设置。 |

### 事件

| 事件 | 触发时机 |
| --- | --- |
| `@click` | 被点击，无论是否打开 URL。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `font.family` | 文字，支持插值，比如字体名 |
| `font.size` | 长度（`f32`） |
| `font.weight` | 字重，例如 `medium` |


