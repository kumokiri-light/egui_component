# 动态样式

属性可以写常量，也可以加冒号写成绘制时求值的表达式。

```ecml
<layout item_spacing.y="12.0">
    <!-- Constant values: a word, or a $theme path that mirrors the Rust Theme fields. -->
    <text color="$theme.colors.primary.l6" underline="true">A constant theme color with an underline</text>
    <!-- :attr takes cond ? value : value; words are quoted and conditions may use !, && and ||. -->
    <layout e-for="todo in todos" id="styled_row" main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <checkbox e-model="todo.done" aria_label="{{ todo.title }}" />
        <text :color="todo.done ? $theme.colors.gray.l6 : $theme.colors.fg.base"
              :strikethrough="todo.done">{{ todo.title }}</text>
        <!-- Shown while the pointer or keyboard focus is in this row; visible keeps the space. -->
        <button size="sm" variant="ghost" aria_label="Delete {{ todo.title }}"
                :visible="$contains_pointer.styled_row || $contains_focus.styled_row"
                @click="todo.remove">Delete</button>
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch size="sm" e-model="enabled" />
        <button :variant="enabled ? 'solid' : 'outline'" color="$theme.colors.red">Follows the switch</button>
        <!-- Conditions chain: the first true one picks the value. -->
        <button :variant="!enabled ? 'ghost' : at_limit ? 'surface' : 'solid'"
                :size="enabled ? 'md' : 'sm'">Chained</button>
    </layout>
    <!-- Numbers are Rust literals of the egui field's type (f32 needs 8.0); a binding must
         have that type too. Rust computes indent as an i8; the template only uses it. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <button size="sm" variant="outline" @click="increment">Indent more</button>
        <button size="sm" variant="ghost" @click="reset">Reset</button>
        <frame :inner_margin.left="indent" inner_margin.right="8" inner_margin.top="4" inner_margin.bottom="4"
               corner_radius="4" fill="$theme.colors.gray.l1">
            <text>inner_margin.left = {{ indent }}</text>
        </frame>
    </layout>
    <!-- Style fields: any field of the component's Rust Style, by its field path, over the
         preset. A part such as corner_radius.ne wins over the whole corner_radius. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <button metrics.min_height="40.0" metrics.inner_margin.left="20" metrics.inner_margin.right="20" metrics.corner_radius="20" metrics.corner_radius.ne="4"
                palette.fill="$theme.colors.orange.l5"
                :palette.hover_fill="enabled ? $theme.colors.orange.l6 : $theme.colors.gray.l6"
                palette.text_color="$theme.colors.orange.foreground">Pill button</button>
        <switch e-model="enabled" width="48.0" height="24.0" on_fill="$theme.colors.green.l6" />
        <card frame.inner_margin="6" frame.fill="$theme.colors.blue.l1">
            <text size="sm">card frame.*</text>
        </card>
    </layout>
    <!-- Text attributes take quoted text in an expression; it may interpolate with {{ }}. -->
    <text_edit e-model="name" width="260.0" :disabled="!enabled"
               :hint_text="enabled ? 'Type your name' : 'Turn the switch on to type'" />
</layout>
```

## 用法

样式属性可以写常量，也可以加冒号写表达式。常量是一个单词，如 `variant="ghost"`，或一个主题路径，如 `color="$theme.colors.gray.l6"`。

`$theme` 是保留关键字，它的路径与 Rust 的 `Theme` 字段一致（`$theme.colors.<色阶>.<foreground|l0..l9>`、`$theme.colors.<bg|fg>.<base|subtle|accent>`，需要整个色阶时用 `$theme.colors.<色阶>`），在编译模板时检查，不做反射。

在 :属性 中，单词要加引号，并可以用 `cond ? 值 : 值` 选择，其中 `cond` 与 `e-if` 的条件相同：`true`、`false` 或已注册的 `bool`，可以用 `!` 取反，并用 `&&` 和 `||` 连接。

条件可以连写，如 `:variant="a ? 'solid' : b ? 'surface' : 'ghost'"`，取第一个为真的分支。`:strikethrough` 这类 `bool` 属性直接写条件。

`width`、`item_spacing.y`、`inner_margin` 这类数值属性接受与 egui 字段类型一致的 Rust 字面量：`f32` 字段要写 `8.0` 而不是 8，边距接受 4 或 `4_i8` 这样的 `i8` 整数，写了后缀就必须匹配。

加冒号时还可以写类型完全一致的 binding，例如 `:inner_margin.left="indent"`，其中 `indent` 注册为 `i8`；这样由 Rust 计算数值，模板直接使用。binding 的值超出 egui 允许的范围（例如负的宽度）时会被截断并报告。

文字属性（`hint_text`、`aria_label`、`password_toggle_aria_label`，以及带字体的标签上的 `font.family`）接受带引号的文字，插值方式与 `text` 元素相同，例如 `:hint_text="enabled ? 'Your name' : 'Typing is off'"`；引号内的单引号写成 `\'`。

不支持算术、比较和函数调用，这些计算放在 Rust 的 `bind` getter 里。同一元素上的常量属性和对应的 :属性 不能同时使用。

条件也可以写 `$contains_pointer.<id>`：鼠标在该元素上时为真，对应 egui 的 `contains_pointer()`，所以鼠标在其中的子按钮上也算。它读取该元素上一帧的区域，因此前面的元素也可以依赖后面的元素，只是晚一帧。

`id` 在当前位置必须对应唯一的元素：要么在循环外，要么在同一行里。`$contains_focus.<id>` 在键盘焦点位于该元素内的控件上时为真，类似 CSS 的 `:focus-within`。

悬停时才显示的控件可以写 `:visible="$contains_pointer.row || $contains_focus.row"`，这样 Tab 也能到达它：焦点进入这一行的第一个控件时它就会显示，再按一次 Tab 就会落到它上面。

所有元素都支持 `visible` 或 `:visible`：为 `false` 时仍占位置，但不绘制也不响应，而 `e-if` 会直接移除元素。依赖 `hover` 的变化不要让被 `hover` 的元素移动（用 `visible` 而不是 `e-if`，并保持尺寸不变），否则它会离开鼠标，导致每帧来回闪烁。
