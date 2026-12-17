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
    <!-- tooltip shows while the pointer is over it or it has keyboard focus. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <icon_button variant="outline" :icon="enabled ? sun : moon"
                     :aria_label="enabled ? 'Turn off' : 'Turn on'"
                     :tooltip="enabled ? 'Turn off' : 'Turn on'" @click="toggle_enabled" />
        <text>enabled = {{ enabled }}</text>
    </layout>
</layout>
```

## 用法

`icon_button` 使用 Rust `icon_button` 组件，只绘制一个图标。`:icon` 必填，接受用 `.bind` 注册的图标，或在两个图标之间选择的 `cond ? a : b`。`aria_label` 也必填，因为按钮没有可见文字；它支持插值。

支持 `size`（`xs`、`sm`、`md`、`lg`）、`variant`（`solid`、`surface`、`outline`、`ghost`）、`color`（色阶，例如 `$theme.colors.red`，默认 `primary`）、`tooltip` 和 `@click`，也都可以加冒号写成表达式。

`tooltip` 会在鼠标悬停或按钮获得键盘焦点时显示文字，按 `Esc` 隐藏；`button` 也支持 `tooltip`。

## 样式字段

组件 Rust `Style` 的每个字段都是一个属性，属性名就是字段路径，在 `size`、`variant` 和 `color` 构造的预设之上生效。`Stroke` 写成 `.width` 和 `.color`；`corner_radius` 和边距可以写整体，也可以写单个部分（如 `.nw`、`.left`），单个部分优先于整体。

颜色是 `$theme` 颜色，长度为 `f32`，圆角为 `u8`，边距为 `i8`。每个字段也都可以加冒号写表达式。`focus_ring` 交给主题设置。这个标签接受：

```text
width
height
icon_size
corner_radius (.nw, .ne, .sw, .se)
palette.normal_bg
palette.hover_bg
palette.active_bg
palette.text_color
palette.stroke.width
palette.stroke.color
```
