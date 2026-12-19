# switch

Turns a setting on or off at once.

```ecml
<layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
    <switch size="sm" e-model="enabled" />
    <switch e-model="enabled" />
    <switch size="lg" e-model="enabled" />
    <switch color="$theme.colors.green" e-model="enabled" />
    <switch disabled="true" e-model="enabled" />
    <text>enabled = {{ enabled }}</text>
</layout>
```

## Usage

`switch` edits a `bool` model through `e-model` and accepts `size` (`sm`, `md`, `lg`), `color` (a color scale such as `$theme.colors.green`; default primary), `disabled`, and the same with a colon. A switch draws no text, so name it for screen readers with `aria_label`, which supports interpolation.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `size` | `sm`, `md`, `lg` | `md` | Size preset. |
| `color` | color scale, such as `$theme.colors.green` | `primary` | Track color while on. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `aria_label` | text, interpolated | none | Screen reader name; a switch draws no text, so give it one. |

### Binding

| Attribute | Type | Description |
| --- | --- | --- |
| `e-model` | `bool` | Whether it is on. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `height` | length (`f32`) |
| `width` | length (`f32`) |
| `on_fill` | `$theme` color |
| `off_fill` | `$theme` color |
| `knob_color` | `$theme` color |


