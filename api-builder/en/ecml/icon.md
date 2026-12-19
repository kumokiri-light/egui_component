# icon

A Lucide icon or any image, sized and colored by the theme.

```ecml
<layout item_spacing.y="12.0">
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <icon :icon="heart" />
        <icon :icon="heart" color="$theme.colors.red.l6" />
        <icon :icon="settings" box_size="32.0" icon_size="24.0" />
    </layout>
    <!-- Icons are decorative unless aria_label names them. A frame adds a background. -->
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <frame fill="$theme.colors.bg.accent" corner_radius="12" inner_margin="12">
            <icon :icon="list_checks" box_size="24.0" icon_size="24.0"
                  color="$theme.colors.fg.subtle" aria_label="No todos" />
        </frame>
        <text color="$theme.colors.fg.subtle">Nothing to do yet</text>
    </layout>
</layout>
```

## Usage

`icon` draws an image with the Rust icon component. `:icon` is required and takes an icon registered with `.bind`, or `cond ? a : b`. `box_size` is the space it takes and `icon_size` the drawn image, both `f32` (default: the theme's `md` text `size`); `color` takes a theme `color` such as `$theme.colors.fg.subtle`. An icon is decorative and skipped by screen readers unless `aria_label` names it.

To give it a background, wrap it in a frame.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `icon` | icon bound with `.bind`, or `cond ? a : b` | required | The image. |
| `box_size` | length (`f32`) | the theme's `md` text size | Space it takes. |
| `icon_size` | length (`f32`) | the theme's `md` text size | Size of the drawn image. |
| `color` | `$theme` color | the text color | Tint of the image. |
| `aria_label` | text, interpolated | none | Screen reader name; without it the icon is skipped as decoration. |


