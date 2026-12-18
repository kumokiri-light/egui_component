# navigation

Sidebar and outline links, with the current one marked.

```ecml
<layout main_dir="left_to_right" item_spacing.x="32.0">
    <!-- Each section is a navigation on the same model, under a text heading. -->
    <layout width="200.0" item_spacing.y="16.0">
        <layout item_spacing.y="4.0">
            <text size="xs" color="$theme.colors.fg.subtle">Getting started</text>
            <navigation e-model="page" aria_label="Getting started">
                <nav_item value="introduction">Introduction</nav_item>
                <nav_item value="installation">Installation</nav_item>
            </navigation>
        </layout>
        <layout item_spacing.y="4.0">
            <text size="xs" color="$theme.colors.fg.subtle">Projects</text>
            <!-- Items repeat with e-for, as choices do. -->
            <navigation e-model="page" aria_label="Projects">
                <nav_item e-for="p in projects" :value="p.name">{{ p.name }}</nav_item>
            </navigation>
        </layout>
    </layout>
    <text>Current page: {{ page }}</text>
</layout>
```

## Usage

`navigation` draws a list of navigation items with the Rust navigation component, as a navigation landmark that screen readers announce by its required `aria_label`. Each `<nav_item>` inside it is one full-width row, read as a link named by its text.

`e-model` takes a `String` model, as on [select](select.md). The current item is the one whose `value` equals the model, and clicking another item writes its value, so routing happens in the model's Rust setter. `current_kind` says how the current item is announced: `page` (the default) for a sidebar, `location` for a table of contents, or `step` for the steps of a process.

`<nav_item>` follows the same rules as [select's choices](select.md): `value` or `:value`, its text as the label, `e-for` and `e-if`, and `<template>` to group items; an item needs text. Section headings are not items: write a `<text>` heading and one `navigation` per section, all on the same model, as in the example.

## Style fields

Each field of the component's Rust `Style` is an attribute named by its field path. Colors are `$theme` colors, lengths `f32` and `radius` a `u8`. The item text takes `<text>`'s attributes under `text.`: `text.size`, `text.font_weight`, `text.color` and `text.font_family`.

Every field also takes a colon expression. `focus_ring` is left to the theme. This tag takes:

```text
height
padding
radius
selected_background
hover_background
selected_hover_background
selected_color
```
