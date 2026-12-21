# text

Text with a size, weight, color and interpolated values.

```ecml
<layout item_spacing.y="8.0">
    <text size="heading">A heading</text>
    <!-- Theme text sizes, a weight and a theme color. -->
    <text size="sm" font_weight="semi_bold" color="$theme.colors.fg.subtle">Small, semi-bold and subtle</text>
    <text truncate="true" selectable="false">One row only: with truncate, a line too long for the available width is cut with an ellipsis instead of wrapping onto the next row of the layout, so the rows below it never move when the text changes.</text>
    <text>Hello, {{ name }}! The count is {{ count }}.</text>
    <text>Escaped: &lt;layout&gt; &amp; &quot;quotes&quot;</text>
    <!-- Events make text clickable and not selectable. -->
    <text @double_click="increment">Double-click me: {{ count }}</text>
    <!-- Comments are allowed inside elements. -->
</layout>
```

## Usage

`text` accepts `size`: a theme text `size` (xxs, `xs`, `sm`, `md`, `lg`, xl; default `md`) or heading, the large bold preset. `font_weight` takes thin, `extra_light`, light, regular, medium, `semi_bold`, bold, `extra_bold` or black, and overrides the preset's weight. `font_family` names a font, as `font::set_default` takes; an unknown one draws in the default fonts.

Double-brace interpolation displays any registered model or binding. Leading and trailing whitespace is trimmed; whitespace inside the text is preserved. `color` takes a theme `color` such as `$theme.colors.gray.l6` (default: the text `color`), and underline and strikethrough draw a 1-point line in the text `color`. `truncate="true"` keeps the text on one row and ends it with an ellipsis.

Text is selectable by default; `selectable="false"` turns that off. All of these also work with a colon, such as `:size` or `:truncate`; see [Dynamic styling](dynamic-styling.md). `@click` and `@double_click` run a handler, following egui's `clicked()` and `double_clicked()`; the second click of a double click also fires `@click`, as in browsers, before `@double_click`.

Text with an event is clickable and never selectable, so it rejects selectable. Tab can focus it so Space or Enter fires `@click`; a double click has no keyboard equivalent, so offer another way, such as a button.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `size` | `xxs`, `xs`, `sm`, `md`, `lg`, `xl`, `heading` | `md` | Text size; `heading` is the large bold preset. |
| `font_weight` | `thin` to `black`, such as `medium` | the size's | Weight of the text. |
| `color` | `$theme` color | the text color | Text color. |
| `underline` | `bool` | `false` | Line under the text. |
| `strikethrough` | `bool` | `false` | Line through the text. |
| `truncate` | `bool` | `false` | Keeps it on one line and ends it with an ellipsis. |
| `font_family` | font name, as `font::set_default` takes | the default fonts | Font family. |
| `selectable` | `bool` | `true` | Can be selected and copied; text with an event never is. |

### Events

| Event | Fires when |
| --- | --- |
| `@click` | It is clicked, or Space or Enter is pressed while it has focus. |
| `@double_click` | It is double-clicked, after `@click` for the second click. |


