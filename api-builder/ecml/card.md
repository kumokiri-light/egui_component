# card

A surface that groups related content.

```ecml
<layout item_spacing.y="16.0">
    <!-- In a vertical parent a card spans the width. Its children stack top-down;
         nest a layout for spacing or another direction. -->
    <card size="sm">
        <layout item_spacing.y="8.0">
            <text font.weight="semi_bold">size = sm</text>
            <text size="sm" color="$theme.colors.fg.subtle">The theme sets the padding, corner radius, background and border.</text>
        </layout>
    </card>
    <!-- In a row a card fits its content; :size picks the size from state. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <card :size="enabled ? 'lg' : 'sm'">
            <text>:size follows the switch</text>
        </card>
        <switch size="sm" e-model="enabled" aria_label="Large card" />
    </layout>
</layout>
```

## Usage

`card` wraps its children in the Rust card component's themed frame: the theme sets its padding, corner radius, background and border. `size` is `sm`, `md` (default) or `lg`, or with a colon an expression such as `:size="enabled ? 'lg' : 'sm'"`. A card stacks its children top-down; nest a layout for spacing or another direction.

Like a block element, a card in a vertical parent spans the available `width`, and in a row it fits its content. With an `id`, a card reports its response to `View::response` in Rust; its rect covers the whole card.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `size` | `sm`, `md`, `lg` | `md` | Padding and rounding preset. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `frame.fill` | `$theme` color |
| `frame.stroke.width` | length (`f32`) |
| `frame.stroke.color` | `$theme` color |
| `frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |


