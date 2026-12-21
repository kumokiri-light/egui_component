# checkbox

Turns one option on or off, with an optional label.

```ecml
<layout item_spacing.y="10.0">
    <checkbox e-model="enabled">Enabled</checkbox>
    <checkbox size="sm" e-model="enabled">Small: enabled = {{ enabled }}</checkbox>
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <checkbox size="lg" e-model="enabled" />
        <text>Large, without a label</text>
    </layout>
    <checkbox disabled="true" e-model="enabled">Disabled</checkbox>
    <!-- indeterminate shows a dash; it does not change the value. -->
    <checkbox e-model="enabled" :indeterminate="!enabled" color="$theme.colors.red">Mixed until checked</checkbox>
</layout>
```

## Usage

`checkbox` edits a `bool` model through `e-model` and accepts `size` (`sm`, `md`, `lg`), `color` (a color scale; default primary), `disabled` and indeterminate, and the same with a colon. indeterminate shows a dash for a partially selected group, as in HTML: it does not change the value, and a click checks the box.

Text content becomes its label and supports interpolation; without content only the box is drawn. `aria_label` names it for screen readers instead of the label, for example naming a row's box without content after its todo, as in the [Dynamic styling](dynamic-styling.md) demo. `label_style.size`, `font.weight`, `color`, underline, strikethrough and `font.family` style the text with text's values.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `size` | `sm`, `md`, `lg` | `md` | Size preset. |
| `color` | color scale | `primary` | Box color while checked. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `indeterminate` | `bool` | `false` | Shows a dash for a partly checked group; a click checks it. |
| `aria_label` | text, interpolated | the text | Screen reader name in place of the text. |
| `label_style.size` | text sizes, as on `text` | `md` | Text size of the label. |
| `label_style.font.weight` | `thin` to `black` | the size's | Weight of the label. |
| `label_style.color` | `$theme` color | the text color | Color of the label. |
| `label_style.underline` | `bool` | `false` | Line under the label. |
| `label_style.strikethrough` | `bool` | `false` | Line through the label. |
| `label_style.font.family` | font name, as `font::set_default` takes | the default fonts | Font of the label. |

### Binding

| Attribute | Type | Description |
| --- | --- | --- |
| `e-model` | `bool` | Whether it is checked. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `icon_width` | length (`f32`) |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `checked_fill` | `$theme` color |
| `stroke.width` | length (`f32`) |
| `stroke.color` | `$theme` color |
| `check_color` | `$theme` color |
| `icon_spacing` | length (`f32`) |


