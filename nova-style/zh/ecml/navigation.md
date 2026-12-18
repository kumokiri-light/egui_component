# navigation

侧边栏和目录里的链接，标出当前所在的一项。

```ecml
<layout main_dir="left_to_right" item_spacing.x="32.0">
    <!-- Each section is a navigation on the same model, under a text heading. -->
    <layout width="200.0" item_spacing.y="16.0">
        <layout item_spacing.y="4.0">
            <text size="xs" color="$theme.colors.fg.subtle">Getting started</text>
            <navigation e-model="page" aria_label="Getting started">
                <nav_item value="introduction">Introduction</nav_item>
                <nav_item value="installation">Installation</nav_item>
            </navigation>
        </layout>
        <layout item_spacing.y="4.0">
            <text size="xs" color="$theme.colors.fg.subtle">Projects</text>
            <!-- Items repeat with e-for, as choices do. -->
            <navigation e-model="page" aria_label="Projects">
                <nav_item e-for="p in projects" :value="p.name">{{ p.name }}</nav_item>
            </navigation>
        </layout>
    </layout>
    <text>Current page: {{ page }}</text>
</layout>
```

## 用法

`navigation` 使用 Rust `navigation` 组件绘制一组导航项，整体是一个导航地标，读屏器按必填的 `aria_label` 读出它的名称。里面每个 `<nav_item>` 是一整行，读作链接，名称是它的文字。

`e-model` 和 [select](select.md) 一样接受 `String` model。`value` 等于 model 的那一项是当前项，点击其他项会写入它的 value，所以路由在 model 的 Rust setter 里处理。`current_kind` 决定当前项怎么读出：`page`（默认）用于侧边栏，`location` 用于目录，`step` 用于流程中的步骤。

`<nav_item>` 遵循和 [select 的选项](select.md)相同的规则：`value` 或 `:value`，文字是标签，可以写 `e-for` 和 `e-if`，也可以用 `<template>` 分组；导航项必须有文字。分组标题不是导航项：像示例那样，标题写成 `<text>`，每组写一个 `navigation`，几组共用同一个 model。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `aria_label` | 文字，可插值 | 必填 | 导航地标的名称。 |
| `current_kind` | `page`、`location`、`step` | `page` | 屏幕阅读器如何读出当前项。 |
| `text.size` | 字号，同 `text` | `md` | 导航项的文字大小。 |
| `text.font_weight` | `thin` 到 `black` | 随字号 | 导航项文字的字重。 |
| `text.color` | `$theme` 颜色 | 文字颜色 | 导航项文字的颜色。 |
| `text.font_family` | 在 `FontManager` 注册的字体族 | 默认字体 | 导航项的字体。 |

### 绑定

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `e-model` | `String` | 当前项的 `value`；点击某项时写入它的值。 |

### 样式字段

组件 Rust `Style` 的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `height` | 长度（`f32`） |
| `padding` | 长度（`f32`） |
| `radius` | 圆角（`u8`，0 到 255） |
| `selected_background` | `$theme` 颜色 |
| `hover_background` | `$theme` 颜色 |
| `selected_hover_background` | `$theme` 颜色 |
| `selected_color` | `$theme` 颜色 |



## `<nav_item>` 的属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `value` | 文字 | 必填 | 点击时 model 取的值。 |


