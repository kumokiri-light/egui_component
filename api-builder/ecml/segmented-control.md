# segmented_control

Picks one of a few options laid out side by side.

```ecml
<layout item_spacing.y="12.0">
    <!-- The model takes the value of the chosen choice; labels support interpolation. -->
    <segmented_control e-model="filter">
        <choice value="all">All {{ total }}</choice>
        <choice value="active">Active {{ remaining }}</choice>
        <choice value="completed">Completed {{ done }}</choice>
    </segmented_control>
    <text size="sm" color="$theme.colors.fg.subtle">filter = {{ filter }}</text>
    <!-- :icon shows an icon before the text. A choice with an icon and no text shows
         the icon alone and is named by aria_label. The kinds mix in one group. -->
    <segmented_control e-model="filter" color="$theme.colors.green" animation="bouncy"
                       :disabled="!enabled">
        <choice value="all" :icon="list_checks">All</choice>
        <choice value="active" :icon="circle" aria_label="Active" />
        <choice value="completed" :icon="circle_check" aria_label="Completed" />
    </segmented_control>
</layout>
```

## Usage

`segmented_control` edits a `String` model through `e-model` with the Rust `segmented_control` component. Each `<choice value="...">` is one option: choosing it writes its value to the model, and its text content, which supports interpolation, is its label. Values must be unique.

Choices follow the rules on the select page: they may repeat with `e-for`, branch with `e-if` and group inside `<template>`. A model matching no value selects nothing. The group is one Tab stop and the arrow keys move the selection. `disabled` and `:disabled` turn it off.

A choice may show an icon. `:icon` takes an icon registered with `.bind`, such as `icon::lucide::HOUSE`, or `cond ? a : b` choosing between two, and shows it before the text. A choice with an icon and no text shows the icon alone, as a square, and needs `aria_label`, which screen readers read; if its icon is `none` in a pass, it shows that label as text. Icon, icon-and-text and text choices mix in one group. A choice with text is named by its text, so it takes no `aria_label`, and the choices of a `select` take no icon.

`color` takes the indicator's color scale, such as `$theme.colors.red` (default: primary). `animation` sets how the indicator slides to a new choice: `smooth`, `snappy` (the default), `bouncy`, or `none` to move it at once. Both also work with a colon. The choices sit on a track, styled by the `track_*` fields below.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `color` | color scale, such as `$theme.colors.red` | `primary` | Color of the indicator. |
| `animation` | `smooth`, `snappy`, `bouncy`, `none` | `snappy` | How the indicator slides to a new choice. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |

### Binding

| Attribute | Type | Description |
| --- | --- | --- |
| `e-model` | `String` | The picked choice's `value`. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `selected.palette.fill` | `$theme` color |
| `selected.palette.hover_fill` | `$theme` color |
| `selected.palette.active_fill` | `$theme` color |
| `selected.palette.text_color` | `$theme` color |
| `selected.palette.stroke.width` | length (`f32`) |
| `selected.palette.stroke.color` | `$theme` color |
| `selected.metrics.min_height` | length (`f32`) |
| `selected.metrics.inner_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `selected.metrics.icon_size` | length (`f32`) |
| `selected.metrics.corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `selected.metrics.icon_spacing` | length (`f32`) |
| `selected.font.family` | text, interpolated, such as a font name |
| `selected.font.size` | length (`f32`) |
| `selected.font.weight` | font weight, such as `medium` |
| `unselected.palette.fill` | `$theme` color |
| `unselected.palette.hover_fill` | `$theme` color |
| `unselected.palette.active_fill` | `$theme` color |
| `unselected.palette.text_color` | `$theme` color |
| `unselected.palette.stroke.width` | length (`f32`) |
| `unselected.palette.stroke.color` | `$theme` color |
| `unselected.metrics.min_height` | length (`f32`) |
| `unselected.metrics.inner_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `unselected.metrics.icon_size` | length (`f32`) |
| `unselected.metrics.corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `unselected.metrics.icon_spacing` | length (`f32`) |
| `unselected.font.family` | text, interpolated, such as a font name |
| `unselected.font.size` | length (`f32`) |
| `unselected.font.weight` | font weight, such as `medium` |
| `track_fill` | `$theme` color |
| `track_stroke.width` | length (`f32`) |
| `track_stroke.color` | `$theme` color |
| `track_corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `track_inner_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `item_spacing` | length (`f32`) |



## Attributes of `<choice>`

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `value` | text | required | What the model takes when it is picked; unique in its group. |
| `icon` | icon bound with `.bind`, or `cond ? a : b` | none | Icon before the text; not in a `select`. |
| `aria_label` | text, interpolated | none | Screen reader name of a choice that shows only an icon. |


