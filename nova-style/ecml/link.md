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
