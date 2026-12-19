# scroll_area

Scrolls its children when they are larger than the room they have.

```ecml
<layout item_spacing.y="12.0">
    <!-- No frame by default; the bare with_frame adds the card frame. The id keeps the
         scroll position while you edit, and auto_shrink.x="false" spans the width.
         Inside another scroll area, such as this page, min_height keeps the height. -->
    <scroll_area id="todo_scroll" with_frame min_height="120.0" max_height="120.0" auto_shrink.x="false">
        <layout e-for="todo in todos" id="scrolled_row" main_dir="left_to_right" item_spacing.x="8.0">
            <checkbox e-model="todo.done" aria_label="{{ todo.title }}" />
            <text>{{ todo.title }}</text>
        </layout>
        <text e-for="n in todos" color="$theme.colors.fg.subtle">{{ n.title }} (again)</text>
    </scroll_area>
    <!-- scroll_axes="horizontal" scrolls a long row; inner_frame.inner_margin is the i8
         margin around the content, and auto_shrink.x="false" fills the width instead of
         fitting the content. -->
    <scroll_area scroll_axes="horizontal" inner_frame.inner_margin="4" auto_shrink.x="false">
        <layout main_dir="left_to_right" item_spacing.x="8.0">
            <button e-for="todo in todos" size="sm" variant="outline">{{ todo.title }}</button>
            <button size="sm" variant="outline">One more wide button</button>
            <button size="sm" variant="outline">And another wide button</button>
            <button size="sm" variant="outline">Scroll sideways to reach this one</button>
        </layout>
    </scroll_area>
</layout>
```

## Usage

A scrolled viewport around its children, like the Rust `scroll_area` component. By default it has no frame or padding (`ScrollAreaStyle::from_theme(ui, false)`); the bare `with_frame` uses the card frame (`ScrollAreaStyle::from_theme(ui, true)`). `scroll_axes` is vertical, horizontal or both.

`max_height` and `min_height` take `f32` and are optional, so they also take `none`; without `max_height` the area grows at most to the remaining `height`.

`auto_shrink` sets both axes and `auto_shrink.x` or `auto_shrink.y` one; they default to `true`. `inner_frame.inner_margin` sets the margin around the content as an `i8`, like frame's `inner_margin`, with `.left`, `.right`, `.top` and `.bottom` for one side; `outer_frame`.* styles the border and background (see the style fields below). Children stack top-down; nest a layout for another direction.

`stick_to_bottom` keeps the view at the bottom as the content grows, until the user scrolls up, as in a chat; inside it a `virtual_list` keeps the bottom in view. Its response keeps one `id`, so Rust code can scroll it to the bottom with `scroll_area::scroll_to_bottom(ctx, view.response("id").unwrap().id)`, for example from the handler of a button.

The scroll position follows the element's `id`, so give it an `id` to keep the position when the template changes.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `with_frame` | `true`, `false` | `false` | Draws the card frame around it. Takes no `:` form. |
| `scroll_axes` | `vertical`, `horizontal`, `both` | `vertical` | Directions it scrolls in. Takes no `:` form. |
| `max_height` | length (`f32`), or `none` | the height left | Grows at most to this height. |
| `min_height` | length (`f32`), or `none` | none | Smallest height. |
| `auto_shrink` | `bool` | `true` | Both axes shrink to fit small content. |
| `auto_shrink.x` | `bool` | `true` | The width shrinks to fit small content. |
| `auto_shrink.y` | `bool` | `true` | The height shrinks to fit small content. |
| `stick_to_bottom` | `bool` | `false` | Stays at the bottom as content grows, until the user scrolls up. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `outer_frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `outer_frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `outer_frame.fill` | `$theme` color |
| `outer_frame.stroke.width` | length (`f32`) |
| `outer_frame.stroke.color` | `$theme` color |
| `outer_frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `inner_frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `inner_frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `inner_frame.fill` | `$theme` color |
| `inner_frame.stroke.width` | length (`f32`) |
| `inner_frame.stroke.color` | `$theme` color |
| `inner_frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |


