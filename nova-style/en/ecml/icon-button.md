# icon_button

A square button with only an icon and a name for screen readers.

```ecml
<layout item_spacing.y="12.0">
    <!-- An icon_button draws only its icon, so aria_label names it for screen readers. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <icon_button :icon="plus" aria_label="Add" />
        <icon_button variant="surface" :icon="pencil" aria_label="Edit" />
        <icon_button variant="outline" :icon="settings" aria_label="Settings" />
        <icon_button variant="ghost" color="$theme.colors.red" :icon="trash" aria_label="Delete" />
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <icon_button size="xs" variant="outline" :icon="settings" aria_label="Settings, xs" />
        <icon_button size="sm" variant="outline" :icon="settings" aria_label="Settings, sm" />
        <icon_button size="md" variant="outline" :icon="settings" aria_label="Settings, md" />
        <icon_button size="lg" variant="outline" :icon="settings" aria_label="Settings, lg" />
    </layout>
    <!-- tooltip shows while the pointer is over it or it has keyboard focus. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <icon_button variant="outline" :icon="enabled ? sun : moon"
                     :aria_label="enabled ? 'Turn off' : 'Turn on'"
                     :tooltip="enabled ? 'Turn off' : 'Turn on'" @click="toggle_enabled" />
        <text>enabled = {{ enabled }}</text>
    </layout>
</layout>
```

## Usage

`icon_button` draws only an icon with the Rust `icon_button` component. `:icon` is required and takes an icon registered with `.bind`, or `cond ? a : b` choosing between two. `aria_label` is required too, since the button has no `visible` text; it supports interpolation.

It accepts `size` (`xs`, `sm`, `md`, `lg`), `variant` (`solid`, `surface`, `outline`, `ghost`), `color` (a color scale such as `$theme.colors.red`; default primary), `tooltip` and `@click`, and the same with a colon. `tooltip` shows its text while the button is hovered or has keyboard focus, and Escape hides it; button takes `tooltip` too.

## Style fields

Each field of the component's Rust `Style` is an attribute named by its field path, applied over the preset that `size`, `variant` and `color` build. A `Stroke` is `.width` and `.color`; a `corner_radius` or margin is the whole value or one part, such as `.nw` or `.left`, and a part wins over the whole. Colors are `$theme` colors, lengths `f32`, radii `u8` and margins `i8`.

Every field also takes a colon expression. `focus_ring` is left to the theme. This tag takes:

```text
width
height
icon_size
corner_radius (.nw, .ne, .sw, .se)
palette.normal_bg
palette.hover_bg
palette.active_bg
palette.text_color
palette.stroke.width
palette.stroke.color
```
