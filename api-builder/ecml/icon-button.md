# icon_button

A square button with only an icon and a name for screen readers.

```ecml
<layout item_spacing.y="12.0">
    <!-- An icon_button draws only its icon, so aria_label names it for screen readers. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <icon_button :icon="plus" aria_label="Add" />
        <icon_button variant="surface" :icon="pencil" aria_label="Edit" />
        <icon_button variant="outline" :icon="settings" aria_label="Settings" />
        <icon_button variant="ghost" color="$theme.colors.red" :icon="trash" aria_label="Delete" />
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <icon_button size="xs" variant="outline" :icon="settings" aria_label="Settings, xs" />
        <icon_button size="sm" variant="outline" :icon="settings" aria_label="Settings, sm" />
        <icon_button size="md" variant="outline" :icon="settings" aria_label="Settings, md" />
        <icon_button size="lg" variant="outline" :icon="settings" aria_label="Settings, lg" />
    </layout>
    <!-- A <tooltip> shows while the pointer is over it or it has keyboard focus. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <tooltip :text="enabled ? 'Turn off' : 'Turn on'">
            <icon_button variant="outline" :icon="enabled ? sun : moon"
                         :aria_label="enabled ? 'Turn off' : 'Turn on'" @click="toggle_enabled" />
        </tooltip>
        <text>enabled = {{ enabled }}</text>
    </layout>
</layout>
```

## Usage

`icon_button` draws only an icon with the Rust `icon_button` component. `:icon` is required and takes an icon registered with `.bind`, or `cond ? a : b` choosing between two. `aria_label` is required too, since the button has no `visible` text; it supports interpolation.

It accepts `size` (`xs`, `sm`, `md`, `lg`), `variant` (`solid`, `surface`, `outline`, `ghost`), `color` (a color scale such as `$theme.colors.red`; default primary) and `@click`, and the same with a colon. Wrap it in a [tooltip](tooltip.md) to show its name on hover and keyboard focus.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `icon` | icon bound with `.bind`, or `cond ? a : b` | required | The icon. |
| `size` | `xs`, `sm`, `md`, `lg` | `md` | Size preset. |
| `variant` | `solid`, `surface`, `outline`, `ghost` | `solid` | Look preset. |
| `color` | color scale, such as `$theme.colors.green` | `primary` | Colors it. |
| `aria_label` | text, interpolated | required | Screen reader name. |

### Events

| Event | Fires when |
| --- | --- |
| `@click` | It is clicked, or Space or Enter is pressed while it has focus. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `width` | length (`f32`) |
| `height` | length (`f32`) |
| `icon_size` | length (`f32`) |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `palette.fill` | `$theme` color |
| `palette.hover_fill` | `$theme` color |
| `palette.active_fill` | `$theme` color |
| `palette.text_color` | `$theme` color |
| `palette.stroke.width` | length (`f32`) |
| `palette.stroke.color` | `$theme` color |


