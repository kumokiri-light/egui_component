# text_edit

绑定到 String model 的单行或多行输入框。

```ecml
<layout item_spacing.y="8.0">
    <text_edit id="name" e-model="name" hint_text="Your name" width="260.0" />
    <text_edit e-model="name" variant="subtle" size="sm" width="260.0" hint_text="Same model, subtle" />
    <text_edit e-model="name" variant="flushed" :disabled="!enabled" width="260.0" hint_text="Enabled by the switch" />
    <text_edit e-model="name" :read_only="!enabled" color="$theme.colors.green" width="260.0"
               hint_text="Read-only while the switch is off" />
    <text_edit e-model="name" password width="260.0" hint_text="Password" />
    <text_edit e-model="name" invalid width="260.0" hint_text="Invalid" />
    <!-- multiline shows at least rows lines and grows to max_rows, then scrolls. -->
    <text_edit id="notes" e-model="notes" multiline desired_rows="2" max_rows="4" width="260.0"
               hint_text="Notes" aria_label="Notes" />
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch e-model="enabled" />
        <text>Hello, {{ name }}</text>
    </layout>
</layout>
```

## 用法

`text_edit` 通过 `e-model` 编辑 `String` `model`，支持 `size`、`variant`（`subtle`、`outline`、`flushed`）、`color`（色阶，例如 `$theme.colors.red`）、`width`、`hint_text`、`disabled`、`read_only` 和 `invalid`。

只读的输入框可以获得焦点、选中和复制，但不能编辑，也不触发事件。`invalid` 与 `select` 一样画出红色的无效边框，并告诉读屏器当前值无效。

`password` 会隐藏文字并加上显示/隐藏切换按钮；`password_toggle_aria_label` 用于本地化这个按钮的读屏器名称（默认 "`Show` `password`"）。

`size`、`variant`、`color`、`disabled`、`read_only`、`invalid` 和 `password` 也可以加冒号写成表达式。`hint_text` 和切换按钮的名称支持插值。未指定 `width` 时会占满可用宽度。

还支持 `@submit`、`@cancel`、`@blur` 和 `autofocus`，见下方的"事件"。

加上 `multiline` 即为多行输入框：`desired_rows` 设置至少显示的行数（默认 4），`max_rows` 设置最多长到几行，超过后在框内滚动（默认 5，写 `none` 表示不限）；`password` 和 `@submit` 只用于单行。

没有可见标签时，用 `aria_label` 为输入框提供读屏器读出的名称；`hint_text` 不能代替名称，因为输入内容后它就不再显示。可编辑控件应设置显式 `id`，这样修改模板后焦点和光标仍能保留。

## 事件

有焦点的 `text_edit` 每次失去焦点时触发一个事件：按 Enter 触发 `@submit`，按 `Esc` 触发 `@cancel`，其他原因（如点击别处或按 Tab）触发 `@blur`。

没有注册对应的专用事件时改为触发 `@blur`，所以 `@submit="save"` `@blur="save"` 只会保存一次。handler 没有参数，也可以是 `todo.save` 这样的行 handler；它们在绘制结束后执行，每帧最多一次，能读到同一帧输入的文字。

带 `@submit` 的输入框按 Enter 后保持焦点，可以直接输入下一条。`autofocus="true"` 让输入框在出现时获得焦点：首次显示、`e-if` 切换到它所在的分支，或它所在的行被新增时。禁用的输入框不触发事件。

多行输入框不接受 `@submit`，因为 Enter 用于换行；Escape 仍会触发 `@cancel`。

```ecml
<layout item_spacing.y="8.0">
    <text_edit id="event_name" e-model="name" width="300.0" hint_text="Type, then press Enter, Escape or Tab"
               @submit="submitted" @cancel="cancelled" @blur="blurred" />
    <text>{{ last_event }}</text>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch e-model="show_focus" />
        <text>Show a field with autofocus</text>
    </layout>
    <text_edit e-if="show_focus" id="autofocus" e-model="name" width="300.0" autofocus="true"
               hint_text="Focused as soon as it appears" />
</layout>
```

## 属性

除了下面这些，元素还接受 `id`、`visible` 以及指令 `e-if`、`e-else-if`、`e-else` 和 `e-for`，见[语法](syntax.md)。除非另有标注，每个属性也接受冒号表达式，例如 `:size`。

### 基本属性

| 属性 | 取值 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `size` | `xs`、`sm`、`md`、`lg` | `md` | 尺寸预设。 |
| `variant` | `subtle`、`outline`、`flushed` | `outline` | 外观预设。 |
| `color` | 色阶，例如 `$theme.colors.green` | `primary` | 上色。 |
| `width` | 长度（`f32`） | 可用宽度 | 固定宽度。 |
| `hint_text` | 文字，可插值 | 无 | 没有内容时显示。 |
| `disabled` | `bool` | `false` | 不响应输入，并画成变暗的样子。 |
| `read_only` | `bool` | `false` | 可以聚焦、选中和复制，但不能编辑；不触发事件。 |
| `invalid` | `bool` | `false` | 画出无效边框，并告诉屏幕阅读器值无效。 |
| `password` | `bool` | `false` | 隐藏文字并加上显示按钮；仅单行。 |
| `password_toggle_aria_label` | 文字，可插值 | `Show password` | 显示按钮给屏幕阅读器读出的名称。 |
| `aria_label` | 文字，可插值 | 无 | 屏幕阅读器读出的名称；不会画出来。 |
| `multiline` | 只写属性名，或 `true`、`false` | `false` | 多行；Enter 换行。 不支持 `:` 写法。 |
| `desired_rows` | 从 1 起的整数 | `4` | 多行输入框至少显示的行数。 |
| `max_rows` | 整数，或 `none` | `5` | 多行输入框开始滚动前最多长到的行数。 |
| `autofocus` | `true`、`false` | `false` | 出现时获得焦点。 不支持 `:` 写法。 |

### 绑定

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `e-model` | `String` | 文字，原地编辑。 |

### 事件

| 事件 | 触发时机 |
| --- | --- |
| `@submit` | 按下 Enter；输入框保持焦点。仅单行。 |
| `@cancel` | 按下 Escape。 |
| `@blur` | 以其他方式失去焦点，或按下的键没有对应的处理函数。 |

### 样式字段

组件 Rust 样式结构体（如 `ButtonStyle`）的每个字段都是一个属性，名称就是字段路径。它覆盖在 `size`、`variant` 和 `color` 生成的预设之上，也接受冒号表达式。`corner_radius` 或边距写整体时设置所有边，写 `.nw`、`.left` 这样的部分时只覆盖那一边。`focus_ring` 交给主题。

| 字段 | 类型 |
| --- | --- |
| `inner_margin` (`.left` `.right` `.top` `.bottom`) | 边距（`i8`，-128 到 127） |
| `min_height` | 长度（`f32`） |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `font.family` | 文字，支持插值，比如字体名 |
| `font.size` | 长度（`f32`） |
| `font.weight` | 字重，例如 `medium` |
| `palette.fill` | `$theme` 颜色 |
| `palette.hover_fill` | `$theme` 颜色 |
| `palette.focus_fill` | `$theme` 颜色 |
| `palette.text_color` | `$theme` 颜色 |
| `palette.hint_text_color` | `$theme` 颜色 |
| `palette.stroke.width` | 长度（`f32`） |
| `palette.stroke.color` | `$theme` 颜色 |
| `palette.hover_stroke.width` | 长度（`f32`） |
| `palette.hover_stroke.color` | `$theme` 颜色 |
| `palette.focus_stroke.width` | 长度（`f32`） |
| `palette.focus_stroke.color` | `$theme` 颜色 |
| `palette.invalid_stroke.width` | 长度（`f32`） |
| `palette.invalid_stroke.color` | `$theme` 颜色 |
| `password_toggle_style.width` | 长度（`f32`） |
| `password_toggle_style.height` | 长度（`f32`） |
| `password_toggle_style.icon_size` | 长度（`f32`） |
| `password_toggle_style.corner_radius` (`.nw` `.ne` `.sw` `.se`) | 圆角（`u8`，0 到 255） |
| `password_toggle_style.palette.fill` | `$theme` 颜色 |
| `password_toggle_style.palette.hover_fill` | `$theme` 颜色 |
| `password_toggle_style.palette.active_fill` | `$theme` 颜色 |
| `password_toggle_style.palette.text_color` | `$theme` 颜色 |
| `password_toggle_style.palette.stroke.width` | 长度（`f32`） |
| `password_toggle_style.palette.stroke.color` | `$theme` 颜色 |


