# layout

egui's Layout: direction, alignment, wrapping and spacing for its children.

```ecml
<layout item_spacing.y="16.0">
    <layout main_dir="left_to_right" item_spacing.x="4.0" cross_align="center">
        <text>item_spacing.x = 4</text>
        <button size="sm">A</button>
        <button size="sm">B</button>
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="24.0" cross_align="max">
        <text>cross_align = max</text>
        <button size="lg">Large</button>
        <button size="xs">Small</button>
    </layout>
    <!-- A right_to_left layout at the end of a row pushes its children to the end;
         the first one drawn is the rightmost. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <text>Title on the left</text>
        <layout main_dir="right_to_left" item_spacing.x="8.0" cross_align="center">
            <button size="sm">Last</button>
            <button size="sm" variant="outline">First</button>
        </layout>
    </layout>
    <!-- main_wrap starts a new row when the next child does not fit max_width. -->
    <layout main_dir="left_to_right" main_wrap="true" max_width="260.0" item_spacing.x="4.0">
        <button size="sm" variant="outline">egui</button>
        <button size="sm" variant="outline">immediate mode</button>
        <button size="sm" variant="outline">layout</button>
        <button size="sm" variant="outline">hot reload</button>
        <button size="sm" variant="outline">theme</button>
        <button size="sm" variant="outline">bindings</button>
    </layout>
    <!-- main_justify gives each child the whole height: text keeps its size and
         main_align="center" centers it there, while a button fills it, as in egui. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0">
        <frame stroke.width="1.0" stroke.color="$theme.colors.gray.l4" corner_radius="6">
            <layout width="160.0" height="72.0" main_justify="true" main_align="center" cross_align="center">
                <text>Centered text</text>
            </layout>
        </frame>
        <layout width="160.0" height="72.0" main_justify="true" cross_justify="true">
            <button size="sm" variant="outline">Filled button</button>
        </layout>
    </layout>
    <!-- disabled and opacity apply to every child; both take a condition. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch e-model="enabled" aria_label="Enable the group" />
        <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center"
                :disabled="!enabled" :opacity="enabled ? 1.0 : 0.5">
            <button size="sm">Save</button>
            <button size="sm" variant="outline">Discard</button>
        </layout>
    </layout>
    <!-- The parent centers a layout capped by max_width; the input inside fills it. -->
    <layout cross_align="center">
        <layout max_width="320.0">
            <text_edit e-model="name" placeholder="At most 320 points wide" />
        </layout>
    </layout>
</layout>
```

## Usage

`layout` maps directly to egui: its attributes are `egui::Layout's` fields and the `Ui` setters without `set_`. `main_dir` is `top_down` (default), `bottom_up`, `left_to_right` or `right_to_left`. A `right_to_left` layout takes the rest of a row and draws its first child at the right edge, so nesting one at the end of a row pushes buttons to the end; its Tab order runs right to left too.

`cross_align` and `main_align` are min (default), center or max. `main_wrap` starts a new row when the next child does not fit. `main_justify` and `cross_justify` give each child's slot the whole main or cross axis; as in egui, `main_align` only moves a child within a justified slot, so `main_justify` with `main_align="center"` centers a single child, not a group.

Like egui's Button, a button fills its justified slot, while text keeps its `size`. `width` and `height` set both the minimum and the maximum; `min_width` and `min_height` only grow the layout; `max_width` and `max_height` cap it, and the parent's `cross_align` places a narrower box, so a parent with `cross_align="center"` centers a content column.

`take_available_width` and `take_available_height` fill the rest of that axis. Sizes, `item_spacing.x` and `item_spacing.y` are nonnegative `f32` logical points, such as `8.0`; unspecified spacing axes inherit from the parent `Ui`. `disabled` disables every child, and opacity (`0.0` to `1.0`) fades them.

Every setting affects only the layout and its descendants; the bools, sizes, spacing and opacity also take a colon expression. Horizontal layouts start at one control's `height` and grow with content. Layout does not scroll or clip children. Only layout, frame, template, card, slot and imported components accept child elements.

With an `id`, a layout reports its response, and so the region it allocated, to `View::response` in Rust.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `main_dir` | `top_down`, `bottom_up`, `left_to_right`, `right_to_left` | `top_down` | Direction children are placed in. Takes no `:` form. |
| `main_wrap` | `bool` | `false` | Starts a new row when the next child does not fit. |
| `main_align` | `min`, `center`, `max` | `min` | Where children sit along the main axis. Takes no `:` form. |
| `main_justify` | `bool` | `false` | Gives each child's slot the whole main axis. |
| `cross_align` | `min`, `center`, `max` | `min` | Where children sit across the main axis. Takes no `:` form. |
| `cross_justify` | `bool` | `false` | Gives each child's slot the whole cross axis. |
| `width` | length (`f32`) | fits the content | Sets both the smallest and largest width. |
| `min_width` | length (`f32`) | none | Smallest width. |
| `max_width` | length (`f32`) | none | Largest width. |
| `height` | length (`f32`) | fits the content | Sets both the smallest and largest height. |
| `min_height` | length (`f32`) | none | Smallest height. |
| `max_height` | length (`f32`) | none | Largest height. |
| `take_available_width` | `bool` | `false` | Fills the rest of the width. |
| `take_available_height` | `bool` | `false` | Fills the rest of the height. |
| `item_spacing.x` | length (`f32`) | the parent's | Space between children side by side. |
| `item_spacing.y` | length (`f32`) | the parent's | Space between children one above another. |
| `disabled` | `bool` | `false` | Disables every child. |
| `opacity` | `0.0` to `1.0` | `1.0` | Fades the children. |


