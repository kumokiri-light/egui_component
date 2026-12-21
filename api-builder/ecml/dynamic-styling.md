# Dynamic styling

Attributes take constants or, with a colon, expressions chosen while drawing.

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

## Usage

Styling attributes take a constant or, with a colon, an expression. A constant is a word, as in `variant="ghost"`, or a theme path, as in `color="$theme.colors.gray.l6"`.

`$theme` is reserved: its paths mirror the Rust `Theme` fields (`$theme.colors.<scale>.<foreground|l0..l9>`, `$theme.colors.<bg|fg>.<base|subtle|accent>`, and `$theme.colors.<scale>` where a whole scale is wanted) and are checked when the template compiles; nothing is reflected.

In a `:attribute`, words are quoted and the value can be chosen with `cond ? value : value`, where cond is a condition as in `e-if`: `true`, `false` or registered bools, optionally negated with `!`, joined with `&&` and `||`. Conditions chain, as in `:variant="a ? 'solid' : b ? 'surface' : 'ghost'"`, and the first `true` one wins. Bool attributes such as `:strikethrough` take a condition directly.

Numeric attributes such as `width`, `item_spacing.y` and `inner_margin` take a Rust literal of the egui field's type: `f32` fields need `8.0` rather than 8, and margins take `i8` integers such as 4 or `4_i8`, where a suffix must match.

With a colon they also take a binding of exactly that type, as in `:inner_margin.left="indent"` with indent registered as `i8`, so Rust computes a value and the template uses it. A binding outside the range egui allows, such as a negative `width`, is clamped and reported.

Text attributes (`hint_text`, `aria_label`, `password_toggle_aria_label`, and `font.family` on any tag with a font) take quoted text, interpolated as in a text element, as in `:hint_text="enabled ? 'Your name' : 'Typing is off'"`; write `\'` for a quote inside. There is no arithmetic, comparison or function call: compute in a Rust `bind` getter. A constant and its `:attribute` cannot be combined on one element.

Conditions may also be `$contains_pointer.<id>`: `true` while the pointer is over that element, as egui's `contains_pointer()`, so a child button still counts. It reads the element's area from the last frame, so an element may follow a later one, a frame late. The `id` must name one element here: one outside loops, or one in the same loop row.

`$contains_focus.<id>` is `true` while keyboard focus is on a control inside that element, like CSS `:focus-within`. Write `:visible="$contains_pointer.row || $contains_focus.row"` for a control shown on hover, so Tab reaches it too: focusing the row's first control shows it, and the next Tab lands on it.

Every element also takes `visible` or `:visible`: when `false` it keeps its space but is not drawn and does not respond, unlike `e-if`, which removes it. Hover-driven changes should not move the hovered element (use `visible` rather than `e-if`, and keep sizes fixed), or it can leave the pointer and flicker every frame.
