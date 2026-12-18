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

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `aria_label` | text, interpolated | required | Name of the navigation landmark. |
| `current_kind` | `page`, `location`, `step` | `page` | How screen readers announce the current item. |
| `text.size` | text sizes, as on `text` | `md` | Text size of the items. |
| `text.font_weight` | `thin` to `black` | the size's | Weight of the items' text. |
| `text.color` | `$theme` color | the text color | Color of the items' text. |
| `text.font_family` | family registered with `FontManager` | the default | Font of the items. |

### Binding

| Attribute | Type | Description |
| --- | --- | --- |
| `e-model` | `String` | The current item's `value`; clicking an item writes its value. |

### Style fields

Each field of the component's Rust `Style` is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `height` | length (`f32`) |
| `padding` | length (`f32`) |
| `radius` | radius (`u8`, 0 to 255) |
| `selected_background` | `$theme` color |
| `hover_background` | `$theme` color |
| `selected_hover_background` | `$theme` color |
| `selected_color` | `$theme` color |



## Attributes of `<nav_item>`

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `value` | text | required | What the model takes when the item is clicked. |


