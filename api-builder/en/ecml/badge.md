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
        <badge variant="surface" font.weight="regular" corner_radius="4">Custom style</badge>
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

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `variant` | `solid`, `surface`, `outline` | `solid` | Look preset. |
| `color` | color scale, such as `$theme.colors.green` | `primary` | Colors it. |
| `icon_left` | icon bound with `.bind`, or `cond ? a : b` | none | Icon before the text. |
| `icon_right` | icon bound with `.bind`, or `cond ? a : b` | none | Icon after the text. |
| `loading` | `bool` | `false` | Shows a spinner. |
| `spinner_side` | `start`, `end` | `start` | Which icon the loading spinner replaces. |
| `aria_label` | text, interpolated | the text | Screen reader name in place of the text; needed when it shows only an icon. |

### Events

| Event | Fires when |
| --- | --- |
| `@click` | It is clicked; with it the badge is a button that Tab reaches. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `min_height` | length (`f32`) |
| `inner_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `font.family` | text, interpolated, such as a font name |
| `font.size` | length (`f32`) |
| `font.weight` | font weight, such as `medium` |
| `icon_size` | length (`f32`) |
| `icon_spacing` | length (`f32`) |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `palette.fill` | `$theme` color |
| `palette.text_color` | `$theme` color |
| `palette.stroke.width` | length (`f32`) |
| `palette.stroke.color` | `$theme` color |


