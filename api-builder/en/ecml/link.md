# link

Text that opens an address or runs a handler.

```ecml
<layout item_spacing.y="12.0">
    <!-- href is required; the text between the tags is what the link shows. -->
    <layout main_dir="left_to_right" item_spacing.x="4.0" cross_align="center">
        <text>Read the</text>
        <link href="https://docs.rs/egui" open="new_tab">egui documentation</link>
    </layout>
    <!-- subtle is quieter; icon_right adds an arrow for links that leave the app. -->
    <layout main_dir="left_to_right" item_spacing.x="16.0" cross_align="center">
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="subtle">GitHub</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" :icon_right="external_link">Source</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" color="$theme.colors.green">Green</link>
    </layout>
    <!-- Button variants and sizes, still announced as links. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="solid">Solid</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="outline" size="sm">Outline</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="ghost" :icon_right="external_link">Ghost</link>
    </layout>
    <!-- open="none" opens nothing: @click handles it, as a route inside the app would. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <link href="/settings" open="none" @click="increment">Settings</link>
        <text>Clicked {{ count }} times</text>
    </layout>
</layout>
```

## Usage

`link` draws the Rust link component: the text between its tags opens `href` when clicked, by mouse or by Enter once Tab reaches it, and screen readers announce a link. open is `same_tab` (default), `new_tab` or `none`.

On the Web, `same_tab` replaces the page and with it the running app, so use `new_tab` for links that leave it; native apps open every link in the system browser, so both work the same there, and a click with Cmd or Ctrl held always opens a new tab. `none` opens nothing: handle `@click` instead, for a route inside the app.

`variant` is text (default) or subtle, quieter and underlined only on hover, or a button's `solid`, `surface`, `outline` or `ghost`, which also take `size`; `color` takes a theme scale such as `$theme.colors.green` for every `variant`. `:icon_right` adds an icon after the text, and `aria_label` names the link for screen readers, required when it has no text. `@click` runs whether or not the link opens.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `href` | text, interpolated | required | The URL it opens. |
| `open` | `same_tab`, `new_tab`, `none` | `same_tab` | Where it opens; `none` opens nothing, for `@click` to handle. |
| `variant` | `text`, `subtle`, `solid`, `surface`, `outline`, `ghost` | `text` | Look; the last four draw a button. |
| `size` | `xs`, `sm`, `md`, `lg` | `md` | Size of a button link. |
| `color` | color scale, such as `$theme.colors.green` | `primary` | Colors it. |
| `icon_right` | icon bound with `.bind`, or `cond ? a : b` | none | Icon after the text. |
| `aria_label` | text, interpolated | the text | Screen reader name; needed when it has no text. |

### Events

| Event | Fires when |
| --- | --- |
| `@click` | It is clicked, whether or not it opens. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `font.family` | text, interpolated, such as a font name |
| `font.size` | length (`f32`) |
| `font.weight` | font weight, such as `medium` |


