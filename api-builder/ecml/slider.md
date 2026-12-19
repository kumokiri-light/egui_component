# slider

Picks a number from a range by dragging.

```ecml
<layout item_spacing.y="12.0">
    <!-- min and max are f32, so write 0.0 rather than 0. step is the arrow-key increment. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <slider id="volume" e-model="volume" min="0.0" max="1.0" step="0.05" width="200.0" aria_label="Volume" />
        <text>Volume: {{ volume_percent }}%</text>
    </layout>
    <!-- The same model; the switch disables this one. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <slider e-model="volume" min="0.0" max="1.0" :disabled="!enabled" aria_label="Volume, second slider" />
        <switch size="sm" e-model="enabled" aria_label="Enabled" />
    </layout>
</layout>
```

## Usage

`slider` edits an `f32` model through `e-model` with the Rust slider component. min and max are required and form its range, like egui's `Slider::new`; they are `f32`, so write `0.0` rather than 0. step is the arrow-key increment (dragging is not snapped to it), `width` sets its `width`, and `disabled` and `aria_label` work as on other controls.

A slider fires no events: like switch, it only writes its model, so show the value with text interpolation. A constant max that is not greater than min is a load error; a bound range like that is reported while drawing, and the slider stops responding.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `min` | `f32` | required | Smallest value. |
| `max` | `f32` | required | Largest value; greater than `min`. |
| `step` | `f32` above 0 | none | Amount an arrow key moves it; dragging is not snapped. |
| `width` | length (`f32`) | `160.0` | Width. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `aria_label` | text, interpolated | none | Screen reader name; never drawn. |

### Binding

| Attribute | Type | Description |
| --- | --- | --- |
| `e-model` | `f32` | The value, written as the user drags. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `height` | length (`f32`) |
| `track_height` | length (`f32`) |
| `thumb_radius` | length (`f32`) |
| `track_fill` | `$theme` color |
| `fill` | `$theme` color |
| `thumb_fill` | `$theme` color |
| `thumb_stroke.width` | length (`f32`) |
| `thumb_stroke.color` | `$theme` color |


