# badge

A short label for a status or a count. Variants, colors, icons and a loading state.

```ecml
<layout item_spacing.y="12.0">
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge>Solid</badge>
        <badge variant="surface">Surface</badge>
        <badge variant="outline">Outline</badge>
    </layout>
    <!-- color takes a color scale; the text supports interpolation. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge color="$theme.colors.green" :icon_left="circle_check">Done</badge>
        <badge variant="surface" color="$theme.colors.red">{{ count }} errors</badge>
        <badge variant="outline" color="$theme.colors.orange" :icon_right="list_checks">Review</badge>
    </layout>
    <!-- An icon-only badge needs aria_label. loading shows a spinner on spinner_side. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge variant="surface" :icon_left="heart" aria_label="Favorite" />
        <badge variant="outline" :loading="enabled">Syncing</badge>
        <badge variant="outline" :loading="enabled" spinner_side="end">Uploading</badge>
        <badge variant="surface" font_weight="regular" corner_radius="4">Custom style</badge>
    </layout>
    <!-- @click makes a badge a button that Tab reaches. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <badge variant="outline" @click="increment">Clicked {{ count }} times</badge>
    </layout>
</layout>
```

## Usage

`badge` draws a small rounded label with the Rust badge component; its text is the tag's content and supports interpolation. A badge only shows something unless `@click` handles it; then, as an avatar, it is a button that Tab reaches and screen readers read as one.

`variant` is `solid`, `surface` or `outline` (default `solid`), and `color` takes a color scale such as `$theme.colors.green` (default: primary). `:icon_left` and `:icon_right` take an icon registered with `.bind`, or `cond ? a : b` choosing between two; a badge with only an icon needs `aria_label`.

`loading` shows a spinner in the badge, at the start or, with `spinner_side="end"`, at the end. `aria_label` replaces the text for screen readers and supports interpolation. `variant`, `color`, `loading`, `spinner_side` and `aria_label` also work with a colon; see [Dynamic styling](dynamic-styling.md).

## Style fields

Each field of the component's Rust `Style` is an attribute named by its field path, applied over the preset that `variant` and `color` build. A `Stroke` is `.width` and `.color`; a `corner_radius` is the whole value or one part, such as `.nw`, and a part wins over the whole. Colors are `$theme` colors, lengths `f32`, radii `u8`, and a font weight is a name as on `<text>`, such as `medium` or `bold`.

Every field also takes a colon expression. This tag takes:

```text
height
padding_x
text_size
font_weight
icon_size
gap
corner_radius (.nw, .ne, .sw, .se)
palette.fill
palette.text_color
palette.stroke.width
palette.stroke.color
```
