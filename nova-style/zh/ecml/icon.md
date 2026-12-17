# icon

一个 Lucide 图标或任意图片，尺寸和颜色来自主题。

```ecml
<layout item_spacing.y="12.0">
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <icon :icon="heart" />
        <icon :icon="heart" color="$theme.colors.red.l6" />
        <icon :icon="settings" box_size="32.0" icon_size="24.0" />
    </layout>
    <!-- Icons are decorative unless aria_label names them. A frame adds a background. -->
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <frame fill="$theme.colors.bg.accent" corner_radius="12" inner_margin="12">
            <icon :icon="list_checks" box_size="24.0" icon_size="24.0"
                  color="$theme.colors.fg.subtle" aria_label="No todos" />
        </frame>
        <text color="$theme.colors.fg.subtle">Nothing to do yet</text>
    </layout>
</layout>
```

## 用法

`icon` 使用 Rust `icon` 组件绘制一个图像。`:icon` 必填，接受用 `.bind` 注册的图标，或 `cond ? a : b`。

`box_size` 是它占用的空间，`icon_size` 是图像本身的大小，都是 `f32`（默认为主题的 `md` 文字大小）；`color` 接受主题颜色，例如 `$theme.colors.fg.subtle`。图标默认是装饰性的，读屏器会跳过，除非用 `aria_label` 命名。

如需背景，把它包在 `frame` 里。
