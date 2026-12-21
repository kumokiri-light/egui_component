# button

Starts an action. Sizes, variants, colors, icons and a loading state.

```ecml
<layout item_spacing.y="12.0">
    <layout main_dir="left_to_right" item_spacing.x="8.0">
        <button>Solid</button>
        <button variant="surface">Surface</button>
        <button variant="outline">Outline</button>
        <button variant="ghost">Ghost</button>
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <button size="xs">xs</button>
        <button size="sm">sm</button>
        <button size="md">md</button>
        <button size="lg">lg</button>
        <button width="140.0">width 140</button>
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0">
        <button :disabled="!can_increment" @click="increment">Increment ({{ count }})</button>
        <button variant="outline" @click="reset">Reset</button>
        <button disabled="true">Disabled</button>
        <!-- Loading ignores clicks but keeps keyboard focus. -->
        <button variant="surface" :loading="enabled">Loading while enabled</button>
    </layout>
    <!-- Icons come from .bind(); an icon-only button needs aria_label. A <tooltip> shows on
         hover and keyboard focus. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <button variant="outline" :icon_left="enabled ? heart : heart_off">Liked: {{ enabled }}</button>
        <tooltip text="Settings">
            <button variant="ghost" :icon_left="settings" aria_label="Settings" />
        </tooltip>
    </layout>
</layout>
```

## Usage

`button` accepts `size` (`xs`, `sm`, `md`, `lg`), `variant` (`solid`, `surface`, `outline`, `ghost`), `width`, `disabled`, `loading` and `@click`. `:disabled` reads a registered `bool` and may be negated with `!`. A literal `disabled="true"` cannot be combined with `:disabled`. A `loading` button shows a spinner and ignores clicks but keeps keyboard focus; `disabled` wins when both are `true`.

`color` takes a color scale such as `$theme.colors.red` (default: primary). `size`, `variant`, `color` and `loading` also work with a colon; see [Dynamic styling](dynamic-styling.md). Labels support interpolation. `:icon_left` and `:icon_right` take an icon registered with `.bind`, such as `icon::lucide::HEART`, or `cond ? a : b` choosing between two; a button with only an icon needs `aria_label`.

`aria_label` replaces the label for screen readers and supports interpolation too, so each of many Delete buttons can be named after its row, as in the [Dynamic styling](dynamic-styling.md) demo. To show a tooltip on hover and keyboard focus, wrap the button in a [tooltip](tooltip.md).

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `size` | `xs`, `sm`, `md`, `lg` | `md` | Size preset. |
| `variant` | `solid`, `surface`, `outline`, `ghost` | `solid` | Look preset. |
| `color` | color scale, such as `$theme.colors.green` | `primary` | Colors it. |
| `icon_left` | icon bound with `.bind`, or `cond ? a : b` | none | Icon before the text. |
| `icon_right` | icon bound with `.bind`, or `cond ? a : b` | none | Icon after the text. |
| `width` | length (`f32`) | fits the content | Fixed width. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `loading` | `bool` | `false` | Shows a spinner and ignores clicks, keeping focus. |
| `spinner_side` | `start`, `end` | `start` | Which icon the loading spinner replaces. |
| `aria_label` | text, interpolated | the text | Screen reader name in place of the text; needed when it shows only an icon. |

### Events

| Event | Fires when |
| --- | --- |
| `@click` | It is clicked, or Space or Enter is pressed while it has focus. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `palette.fill` | `$theme` color |
| `palette.hover_fill` | `$theme` color |
| `palette.active_fill` | `$theme` color |
| `palette.text_color` | `$theme` color |
| `palette.stroke.width` | length (`f32`) |
| `palette.stroke.color` | `$theme` color |
| `metrics.min_height` | length (`f32`) |
| `metrics.inner_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `metrics.icon_size` | length (`f32`) |
| `metrics.corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `metrics.icon_spacing` | length (`f32`) |
| `font.family` | text, interpolated, such as a font name |
| `font.size` | length (`f32`) |
| `font.weight` | font weight, such as `medium` |
| `content_align` | `min`, `center` or `max` |


