# field

A label, a control and its help or error text.

```ecml
<layout item_spacing.y="8.0">
    <!-- The label names its one control for screen readers; clicking it focuses or toggles the control. -->
    <field label="Name"><text_edit id="field_name" e-model="name" placeholder="Your name" width="220.0" /></field>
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

label is required and supports interpolation. direction is horizontal (default, label on the left) or vertical (label above). `label_width` sets a horizontal label's `width` (default `120.0`). `label_style.size`, `font_weight`, `color`, underline, strikethrough, truncate and `font_family` style the label with text's values; checkbox takes `label_style`.* for its text as well.

The control is always drawn, so put `e-if` on the field rather than on the control. ECML has no class: to reuse a styled field, wrap it in a component.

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
