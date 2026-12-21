# select

Picks one option from a list that opens below the control.

```ecml
<layout item_spacing.y="12.0">
    <!-- Static choices: the model takes the chosen value, the trigger shows its label. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <select e-model="filter" size="sm" width="180.0">
            <choice value="all">All</choice>
            <choice value="active">Active</choice>
            <choice value="completed">Completed</choice>
        </select>
        <text size="sm" color="$theme.colors.fg.subtle">filter = {{ filter }}</text>
    </layout>
    <!-- e-for repeats a choice per row and :value takes the row's value, like <option v-for>.
         picked_project is an Option<String> model: None shows the placeholder. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <select e-model="picked_project" hint_text="Pick a project" width="240.0" :invalid="!has_picked_project">
            <choice e-for="p in projects" :value="p.name">{{ p.name }} ({{ p.open }} open)</choice>
        </select>
        <button size="sm" variant="ghost" :disabled="!has_picked_project" @click="clear_picked_project">Clear</button>
    </layout>
</layout>
```

## Usage

`select` edits a `String` or `Option<String>` model through `e-model` with the Rust select component. Its options are `<choice>` elements, as in `segmented_control`: value is what choosing writes, and the text is the label. A `choice` may repeat with `e-for` and take its value from the row with `:value`, as with Vue's `<option v-for>`, branch with `e-if`, and group inside `<template>`.

The trigger shows the chosen label, or `hint_text` when the model matches no `choice` or is `None`. `size`, `color`, `width` and `popup_max_height` style it; `disabled` and `invalid` set its state, and `aria_label` names it for screen readers. Constant duplicate values are load errors; duplicates from loops are reported while drawing, and only the first is kept.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `size` | `xs`, `sm`, `md`, `lg` | `md` | Size preset. |
| `color` | color scale, such as `$theme.colors.green` | `primary` | Colors it. |
| `width` | length (`f32`) | fits the content | Fixed width. |
| `popup_max_height` | length (`f32`) | `200.0` | The popup scrolls past this height. |
| `hint_text` | text, interpolated | none | Shown while it holds nothing. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `invalid` | `bool` | `false` | Draws the invalid border and tells screen readers the value is invalid. |
| `aria_label` | text, interpolated | none | Screen reader name; never drawn. |

### Binding

| Attribute | Type | Description |
| --- | --- | --- |
| `e-model` | `String` or `Option<String>` | The picked choice's `value`. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `min_height` | length (`f32`) |
| `inner_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `font.family` | text, interpolated, such as a font name |
| `font.size` | length (`f32`) |
| `font.weight` | font weight, such as `medium` |
| `icon_size` | length (`f32`) |
| `icon_spacing` | length (`f32`) |
| `palette.fill` | `$theme` color |
| `palette.hover_fill` | `$theme` color |
| `palette.focus_fill` | `$theme` color |
| `palette.text_color` | `$theme` color |
| `palette.hint_text_color` | `$theme` color |
| `palette.stroke.width` | length (`f32`) |
| `palette.stroke.color` | `$theme` color |
| `palette.hover_stroke.width` | length (`f32`) |
| `palette.hover_stroke.color` | `$theme` color |
| `palette.focus_stroke.width` | length (`f32`) |
| `palette.focus_stroke.color` | `$theme` color |
| `palette.invalid_stroke.width` | length (`f32`) |
| `palette.invalid_stroke.color` | `$theme` color |
| `arrow_icon_size` | length (`f32`) |
| `arrow_icon_color` | `$theme` color |
| `popup_gap` | length (`f32`) |
| `popup_frame.inner_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `popup_frame.outer_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `popup_frame.fill` | `$theme` color |
| `popup_frame.stroke.width` | length (`f32`) |
| `popup_frame.stroke.color` | `$theme` color |
| `popup_frame.corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `item_hover_fill` | `$theme` color |
| `item_corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |



## Attributes of `<choice>`

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `value` | text | required | What the model takes when it is picked; unique in its group. |
| `icon` | icon bound with `.bind`, or `cond ? a : b` | none | Icon before the text; not in a `select`. |
| `aria_label` | text, interpolated | none | Screen reader name of a choice that shows only an icon. |


