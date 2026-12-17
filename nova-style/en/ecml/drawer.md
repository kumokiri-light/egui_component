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
