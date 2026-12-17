# card

A surface that groups related content.

```ecml
<layout item_spacing.y="16.0">
    <!-- In a vertical parent a card spans the width. Its children stack top-down;
         nest a layout for spacing or another direction. -->
    <card size="sm">
        <layout item_spacing.y="8.0">
            <text font_weight="semi_bold">size = sm</text>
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

## Style fields

Each field of the component's Rust `Style` is an attribute named by its field path, applied over the preset that `size`, `variant` and `color` build. A `Stroke` is `.width` and `.color`; a `corner_radius` or margin is the whole value or one part, such as `.nw` or `.left`, and a part wins over the whole. Colors are `$theme` colors, lengths `f32`, radii `u8` and margins `i8`.

Every field also takes a colon expression. `focus_ring` is left to the theme. This tag takes:

```text
frame.inner_margin (.left, .right, .top, .bottom)
frame.outer_margin (.left, .right, .top, .bottom)
frame.fill
frame.stroke.width
frame.stroke.color
frame.corner_radius (.nw, .ne, .sw, .se)
```
