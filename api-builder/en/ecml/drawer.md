# drawer

A panel that slides in from an edge of the window.

```ecml
<layout item_spacing.y="8.0">
    <text>Name: {{ name }}</text>
    <button variant="outline" @click="open_drawer">Edit profile</button>
    <drawer e-model="drawer_open" side="right" width="360.0" aria_label="Profile">
        <!-- A #header replaces title's standard header, so aria_label names the drawer. -->
        <template #header>
            <text size="heading">Profile</text>
        </template>
        <layout item_spacing.y="8.0">
            <field label="Name"><text_edit e-model="name" /></field>
            <field label="Enabled"><switch e-model="enabled" /></field>
        </layout>
        <template #footer>
            <layout main_dir="right_to_left">
                <button @click="$close">Done</button>
            </layout>
        </template>
    </drawer>
</layout>
```

## Usage

`drawer` slides a panel in from the side with the Rust drawer component, and closes with an animation. It works like dialog: `e-model` opens it and every close request writes `false`, title or a #header with `aria_label` names it, its children are the body, which scrolls, and `<template #footer>` stays at the bottom.

`$close`, `close_on_escape`, `close_on_backdrop`, `close_aria_label`, `backdrop_color` and frame.* work as on dialog. side is left or right (default), `width` sets the panel's `width`, and `animation_duration` its slide in seconds (`0.0` turns it off).

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `title` | text, interpolated | none | Draws the standard header and names it for screen readers. |
| `aria_label` | text, interpolated | none | Screen reader name when `<template #header>` replaces the title. |
| `close_aria_label` | text | `Close` | Screen reader name of the close button. |
| `close_on_escape` | `bool` | `true` | Escape closes it. |
| `close_on_backdrop` | `bool` | `true` | A click on the backdrop closes it. |
| `backdrop_color` | `$theme` color | dim black | Color laid over the page behind it. |
| `side` | `left`, `right` | `right` | The edge it slides in from. |
| `width` | length (`f32`) | `320.0` | Width of the panel. |
| `animation_duration` | seconds (`f32`) | `0.2` | Time the slide takes; `0.0` turns it off. |

### Binding

| Attribute | Type | Description |
| --- | --- | --- |
| `e-model` | `bool` | Whether it is open; every close request writes `false`. |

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


