# dialog

A modal window over the page, opened by a bool model.

```ecml
<layout item_spacing.y="8.0">
    <text>Count: {{ count }}</text>
    <button variant="outline" @click="open_dialog">Reset the count…</button>
    <!-- e-model opens it; Escape, a backdrop click, the close button and $close write false. -->
    <dialog e-model="dialog_open" title="Reset the count?" width="320.0">
        <text>The count goes back to 0.</text>
        <template #footer>
            <layout main_dir="right_to_left" item_spacing.x="8.0">
                <button color="$theme.colors.red" @click="reset_and_close">Reset</button>
                <!-- $close closes the dialog this button is drawn in. -->
                <button variant="ghost" @click="$close">Cancel</button>
            </layout>
        </template>
    </dialog>
</layout>
```

## Usage

`dialog` draws a centered modal with the Rust dialog component. `e-model` takes the `bool` that opens it; every request to close (Escape, a backdrop click, the header's close button, or `$close`) writes `false` to it, so a setter that ignores `false` keeps the dialog open, for example while there are unsaved changes.

title draws the standard header and names the dialog for screen readers; `close_aria_label` names its close button. Its children are the body, which scrolls when the dialog reaches the screen `height`, and `<template #footer>` holds the actions; `<template #header>` replaces title, and then `aria_label` names the dialog.

`@click="$close"` (or any handler attribute) closes the dialog it is drawn in, and `$close` can be passed to a `fn()` prop. `width` and `height` set its `size` (`none` fits the content), `close_on_escape` and `close_on_backdrop` (default `true`) turn those off, and `backdrop_color` and frame.* (frame's attributes) style it. It takes no space where it is written.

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
| `width` | length (`f32`), or `none` | `400.0` | Width; `none` fits the content. |
| `height` | length (`f32`), or `none` | fits the content | Height. |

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


