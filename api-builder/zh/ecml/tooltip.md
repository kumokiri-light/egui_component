# tooltip

包裹的元素被悬停或获得键盘焦点时显示的一小段文字。

```ecml
<layout item_spacing.y="12.0">
    <!-- A tooltip wraps one element and shows while it is hovered or keyboard-focused. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <tooltip text="Settings">
            <button variant="ghost" :icon_left="settings" aria_label="Settings" />
        </tooltip>
        <tooltip text="Clicked {{ count }} times">
            <button variant="outline" @click="increment">Add one</button>
        </tooltip>
        <!-- Any element works, not only buttons. -->
        <tooltip text="New since your last visit">
            <badge variant="surface">New</badge>
        </tooltip>
    </layout>
    <!-- :text takes an expression; none leaves the element without a tooltip. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <tooltip :text="enabled ? 'Turn off' : none">
            <switch size="sm" e-model="enabled" aria_label="Enabled" />
        </tooltip>
        <text>Tooltip only while enabled</text>
    </layout>
</layout>
```

## 用法

`tooltip` 正好包裹一个元素，并在原位置绘制它。这个元素被鼠标悬停或获得键盘焦点时，Rust `tooltip` 组件会在旁边显示 `text`；按 `Esc` 隐藏，直到鼠标移开、焦点离开。被包裹的元素保留自己的 id、事件和读屏名称，所以 `@click` 和 `View::response` 照常可用。

任何元素都可以包裹：按钮、图标按钮、徽章、文字，或 Rust 控件（`x-` 标签）。Rust 的 tooltip 附着在元素的 response 上，自身不占位置，所以它只包一个元素，不能包一组。`template`、`slot`、`dialog` 和 `drawer` 自身不占位置，不能被包裹。`e-if` 和 `e-for` 写在 `<tooltip>` 上，不写在里面的元素上。

`text` 支持插值。`:text` 接受表达式，值为 `none`（或值为 `None` 的 `Option` 绑定）时元素没有提示，例如上面的开关。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | 文字，可插值 | 必填 | 包裹的元素被悬停或聚焦时显示。 |


