# button

触发一个操作。尺寸、变体、颜色、图标和加载状态。

```ecml
<layout item_spacing.y="12.0">
    <layout main_dir="left_to_right" item_spacing.x="8.0">
        <button>Solid</button>
        <button variant="surface">Surface</button>
        <button variant="outline">Outline</button>
        <button variant="ghost">Ghost</button>
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <button size="xs">xs</button>
        <button size="sm">sm</button>
        <button size="md">md</button>
        <button size="lg">lg</button>
        <button width="140.0">width 140</button>
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0">
        <button :disabled="!can_increment" @click="increment">Increment ({{ count }})</button>
        <button variant="outline" @click="reset">Reset</button>
        <button disabled="true">Disabled</button>
        <!-- Loading ignores clicks but keeps keyboard focus. -->
        <button variant="surface" :loading="enabled">Loading while enabled</button>
    </layout>
    <!-- Icons come from .bind(); an icon-only button needs aria_label. A <tooltip> shows on
         hover and keyboard focus. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <button variant="outline" :icon_left="enabled ? heart : heart_off">Liked: {{ enabled }}</button>
        <tooltip text="Settings">
            <button variant="ghost" :icon_left="settings" aria_label="Settings" />
        </tooltip>
    </layout>
</layout>
```

## 用法

`button` 支持 `size`（`xs`、`sm`、`md`、`lg`）、`variant`（`solid`、`surface`、`outline`、`ghost`）、`width`、`disabled`、`loading` 和 `@click`。`:disabled` 读取已注册的 `bool`，可以用 `!` 取反。

字面量 `disabled="true"` 不能与 `:disabled` 同时使用。`loading` 的按钮显示加载图标、不响应点击，但保留键盘焦点；与 `disabled` 同时为真时以 `disabled` 为准。`color` 接受一个色阶，例如 `$theme.colors.red`（默认 `primary`）。

`size`、`variant`、`color` 和 `loading` 也可以加冒号写成表达式，见[动态样式](dynamic-styling.md)。按钮文字支持插值。

`:icon_left` 和 `:icon_right` 接受用 `.bind` 注册的图标（例如 `icon::lucide::HEART`），或在两个图标之间选择的 `cond ? a : b`；只有图标的按钮必须写 `aria_label`。

`aria_label` 会替代按钮文字作为读屏器读出的名称，同样支持插值，因此多个 Delete 按钮可以分别按所在行命名，见[动态样式](dynamic-styling.md)的示例。要在悬停和获得键盘焦点时显示提示，把按钮包在 [tooltip](tooltip.md) 里。

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `size` | `xs`、`sm`、`md`、`lg` | `md` | 尺寸预设。 |
| `variant` | `solid`、`surface`、`outline`、`ghost` | `solid` | 外观预设。 |
| `color` | 色阶，例如 `$theme.colors.green` | `primary` | 上色。 |
| `icon_left` | 用 `.bind` 绑定的图标，或 `cond ? a : b` | 无 | 文字前的图标。 |
| `icon_right` | 用 `.bind` 绑定的图标，或 `cond ? a : b` | 无 | 文字后的图标。 |
| `width` | 长度（`f32`） | 按内容决定 | 固定宽度。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `loading` | `bool` | `false` | 显示转圈并忽略点击，保留焦点。 |
| `spinner_side` | `start`、`end` | `start` | 加载转圈替换哪一侧的图标。 |
| `aria_label` | 文字，可插值 | 按钮文字 | 代替文字给屏幕阅读器读出的名称；只显示图标时必须设置。 |

### 事件

| 事件 | 触发时机 |
| --- | --- |
| `@click` | 被点击，或获得焦点时按下 Space 或 Enter。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `palette.fill` | `$theme` 颜色 |
| `palette.hover_fill` | `$theme` 颜色 |
| `palette.active_fill` | `$theme` 颜色 |
| `palette.text_color` | `$theme` 颜色 |
| `palette.stroke.width` | 长度（`f32`） |
| `palette.stroke.color` | `$theme` 颜色 |
| `metrics.min_height` | 长度（`f32`） |
| `metrics.inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `metrics.icon_size` | 长度（`f32`） |
| `metrics.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `metrics.icon_spacing` | 长度（`f32`） |
| `font.family` | 文字，支持插值，比如字体名 |
| `font.size` | 长度（`f32`） |
| `font.weight` | 字重，例如 `medium` |
| `content_align` | `min`、`center` 或 `max` |


