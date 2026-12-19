# progress

A bar that shows how much of a task is done.

```ecml
<layout item_spacing.y="12.0">
    <!-- value is an f32 from 0.0 to 1.0; Rust computes the ratio. -->
    <text size="sm">{{ done }} of {{ total }} todos done</text>
    <progress :value="done_ratio" aria_label="Completed todos" />
    <progress value="0.35" width="200.0" height="4.0" aria_label="Upload" />
    <!-- Without value the bar is indeterminate. -->
    <progress width="200.0" aria_label="Loading" />
</layout>
```

## Usage

`progress` draws a bar with the Rust progress component. value is an `f32` from `0.0` to `1.0`, a literal or a binding; Rust computes the ratio. Without value the bar is indeterminate and animates. Like egui's ProgressBar it fills the available `width`; `width` caps it and `height` sets its thickness. `aria_label` names the bar for screen readers, which read it with the percentage.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `value` | `0.0` to `1.0` | none | Share filled; without it the bar animates an unknown amount. |
| `width` | length (`f32`) | the width available | Width. |
| `height` | length (`f32`) | `4.0` | Thickness. |
| `aria_label` | text, interpolated | none | Screen reader name, read with the percentage. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `track_fill` | `$theme` color |
| `fill` | `$theme` color |


