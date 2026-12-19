# separator

A thin line between groups of content.

```ecml
<layout item_spacing.y="12.0">
    <text>Above</text>
    <!-- In a top_down layout the line runs across, the full available width by default. -->
    <separator />
    <text>Between</text>
    <!-- ratio sets the length as a share of the available length, from 0 to 1. -->
    <separator ratio="0.5" />
    <!-- In a row the line runs top to bottom. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <text>Left</text>
        <separator />
        <text>Right</text>
    </layout>
</layout>
```

## Usage

`separator` draws a line across the parent's main axis with the Rust separator component: horizontal in a `top_down` layout, vertical in a row. ratio, an `f32` from `0.0` to `1.0` (default `1.0`), sets its length as a share of the available length. A separator takes no children.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `ratio` | `0.0` to `1.0` | `1.0` | Length as a share of the space available. |


