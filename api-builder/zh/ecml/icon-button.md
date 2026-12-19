# icon_button

只有图标的方形按钮，带给读屏器的名称。

```ecml
<layout item_spacing.y="12.0">
    <!-- An icon_button draws only its icon, so aria_label names it for screen readers. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <icon_button :icon="plus" aria_label="Add" />
        <icon_button variant="surface" :icon="pencil" aria_label="Edit" />
        <icon_button variant="outline" :icon="settings" aria_label="Settings" />
        <icon_button variant="ghost" color="$theme.colors.red" :icon="trash" aria_label="Delete" />
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <icon_button size="xs" variant="outline" :icon="settings" aria_label="Settings, xs" />
        <icon_button size="sm" variant="outline" :icon="settings" aria_label="Settings, sm" />
        <icon_button size="md" variant="outline" :icon="settings" aria_label="Settings, md" />
        <icon_button size="lg" variant="outline" :icon="settings" aria_label="Settings, lg" />
    </layout>
    <!-- A <tooltip> shows while the pointer is over it or it has keyboard focus. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <tooltip :text="enabled ? 'Turn off' : 'Turn on'">
            <icon_button variant="outline" :icon="enabled ? sun : moon"
                         :aria_label="enabled ? 'Turn off' : 'Turn on'" @click="toggle_enabled" />
        </tooltip>
        <text>enabled = {{ enabled }}</text>
    </layout>
</layout>
```

## 用法

`icon_button` 使用 Rust `icon_button` 组件，只绘制一个图标。`:icon` 必填，接受用 `.bind` 注册的图标，或在两个图标之间选择的 `cond ? a : b`。`aria_label` 也必填，因为按钮没有可见文字；它支持插值。

支持 `size`（`xs`、`sm`、`md`、`lg`）、`variant`（`solid`、`surface`、`outline`、`ghost`）、`color`（色阶，例如 `$theme.colors.red`，默认 `primary`）和 `@click`，也都可以加冒号写成表达式。

把它包在 [tooltip](tooltip.md) 里，就能在悬停和获得键盘焦点时显示提示。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `icon` | 用 `.bind` 绑定的图标，或 `cond ? a : b` | 必填 | 图标。 |
| `size` | `xs`、`sm`、`md`、`lg` | `md` | 尺寸预设。 |
| `variant` | `solid`、`surface`、`outline`、`ghost` | `solid` | 外观预设。 |
| `color` | 色阶，例如 `$theme.colors.green` | `primary` | 上色。 |
| `aria_label` | 文字，可插值 | 必填 | 屏幕阅读器读出的名称。 |

### 事件

| 事件 | 触发时机 |
| --- | --- |
| `@click` | 被点击，或获得焦点时按下 Space 或 Enter。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `width` | 长度（`f32`） |
| `height` | 长度（`f32`） |
| `icon_size` | 长度（`f32`） |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `palette.fill` | `$theme` 颜色 |
| `palette.hover_fill` | `$theme` 颜色 |
| `palette.active_fill` | `$theme` 颜色 |
| `palette.text_color` | `$theme` 颜色 |
| `palette.stroke.width` | 长度（`f32`） |
| `palette.stroke.color` | `$theme` 颜色 |


