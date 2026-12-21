# field

A label, a control and its help or error text.

```ecml
<layout item_spacing.y="8.0">
    <!-- The label names its one control for screen readers; clicking it focuses or toggles the control. -->
    <field label="Name"><text_edit id="field_name" e-model="name" hint_text="Your name" width="220.0" /></field>
    <field label="Enabled"><switch e-model="enabled" /></field>
    <!-- A field names a segmented_control's group too. -->
    <field label="Show">
        <segmented_control e-model="filter">
            <choice value="all">All</choice>
            <choice value="active">Active</choice>
            <choice value="completed">Completed</choice>
        </segmented_control>
    </field>
    <!-- vertical puts the label above; label_style.* takes text's styling attributes. -->
    <field label="Volume: {{ volume_percent }}%" direction="vertical"
           label_style.size="sm" label_style.color="$theme.colors.fg.subtle">
        <slider e-model="volume" min="0.0" max="1.0" width="220.0" />
    </field>
</layout>
```

## Usage

`field` draws a label and one control with the Rust field component: `text_edit`, select, slider, switch, checkbox, `segmented_control` or a Rust widget. The label names the control for screen readers, like an HTML label, and clicking it focuses the control or toggles a switch or checkbox; inside a field a `segmented_control's` group gets a name too.

label is required and supports interpolation. direction is horizontal (default, label on the left) or vertical (label above). `label_width` sets a horizontal label's `width` (default `120.0`). `label_style.size`, `font.weight`, `color`, underline, strikethrough, truncate and `font.family` style the label with text's values; checkbox takes `label_style`.* for its text as well.

The control is always drawn, so put `e-if` on the field rather than on the control. ECML has no class: to reuse a styled field, wrap it in a component.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `validate` | validator name, or `alias.name` in a loop | none | Validator registered in Rust whose error the field shows. Takes no `:` form. |
| `label` | text, interpolated | required | Names the control and focuses it when clicked. |
| `direction` | `horizontal`, `vertical` | `horizontal` | Label on the left or above. |
| `label_width` | length (`f32`) | `120.0` | Width of a label on the left. |
| `label_style.size` | text sizes, as on `text` | `md` | Text size of the label. |
| `label_style.font.weight` | `thin` to `black` | the size's | Weight of the label. |
| `label_style.color` | `$theme` color | the text color | Color of the label. |
| `label_style.underline` | `bool` | `false` | Line under the label. |
| `label_style.strikethrough` | `bool` | `false` | Line through the label. |
| `label_style.truncate` | `bool` | `false` | Ends a long label with an ellipsis. |
| `label_style.font.family` | font name, as `font::set_default` takes | the default fonts | Font of the label. |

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


