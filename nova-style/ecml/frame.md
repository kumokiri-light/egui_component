# frame

egui's Frame: margins, fill, stroke and rounded corners around its children.

```ecml
<layout item_spacing.y="16.0">
    <!-- inner_margin sets every side; a side attribute such as inner_margin.left overrides one.
         The stroke width counts toward the margin, as in egui. -->
    <frame inner_margin="12" inner_margin.left="20" corner_radius="6"
           fill="$theme.colors.gray.l1" stroke.width="1.0" stroke.color="$theme.colors.gray.l4">
        <text>inner_margin = 12, left = 20</text>
    </frame>
    <!-- A frame keeps the parent's layout: in this row, its children also go left to right. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <frame inner_margin="8" corner_radius="4" stroke.width="1.0" stroke.color="$theme.colors.primary.l5">
            <button size="sm" variant="outline">One</button>
            <button size="sm" variant="outline">Two</button>
        </frame>
        <text size="sm" color="$theme.colors.fg.subtle">Children follow the row</text>
    </layout>
    <!-- Nest a layout to change direction or spacing. Colors take a $theme path or, with a
         colon, an expression; corner_radius.nw and friends round one corner. -->
    <frame inner_margin="12" outer_margin.left="16" corner_radius="12" corner_radius.ne="0"
           :fill="enabled ? $theme.colors.primary.l1 : $theme.colors.gray.l1">
        <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
            <switch size="sm" e-model="enabled" />
            <text>:fill follows the switch</text>
        </layout>
    </frame>
</layout>
```

## Usage

`frame` draws an `egui::Frame` around its children and accepts only Frame's fields; each defaults to `Frame::new()`: no margin, fill, stroke or rounding. `inner_margin` and `outer_margin` set every side, and `.left`, `.right`, `.top` or `.bottom` overrides one; they are integers from -128 to 127, as egui's Margin uses `i8`.

fill and `stroke.color` take a `$theme` `color` path, or with a colon an expression such as `:fill="enabled ? $theme.colors.primary.l1 : $theme.colors.gray.l1"`; `stroke.width` is a nonnegative `f32`, such as `1.0`. Every field also takes a colon expression, so a margin can come from an `i8` binding. As in egui, the stroke `width` counts toward the margin, between the outer and inner margins.

`corner_radius` rounds every corner, and `.nw`, `.ne`, `.sw` or `.se` overrides one, from 0 to 255. A frame has no layout of its own: its children keep the parent's layout, so inside a `left_to_right` row they go left to right. Nest a layout to change the direction or spacing, as `Frame::show(ui, |ui| ui.with_layout(...))` does in Rust; frame rejects layout attributes such as `main_dir`.

With an `id`, a frame reports its response to `View::response` in Rust; its rect covers the whole frame, outer margin included.

## Style fields

Each field of the component's Rust `Style` is an attribute named by its field path, applied over the preset that `size`, `variant` and `color` build. A `Stroke` is `.width` and `.color`; a `corner_radius` or margin is the whole value or one part, such as `.nw` or `.left`, and a part wins over the whole. Colors are `$theme` colors, lengths `f32`, radii `u8` and margins `i8`.

Every field also takes a colon expression. `focus_ring` is left to the theme. This tag takes:

```text
inner_margin (.left, .right, .top, .bottom)
outer_margin (.left, .right, .top, .bottom)
fill
stroke.width
stroke.color
corner_radius (.nw, .ne, .sw, .se)
```
