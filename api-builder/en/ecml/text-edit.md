# text_edit

A single or multiline text input bound to a String model.

```ecml
<layout item_spacing.y="8.0">
    <text_edit id="name" e-model="name" hint_text="Your name" width="260.0" />
    <text_edit e-model="name" variant="subtle" size="sm" width="260.0" hint_text="Same model, subtle" />
    <text_edit e-model="name" variant="flushed" :disabled="!enabled" width="260.0" hint_text="Enabled by the switch" />
    <text_edit e-model="name" :read_only="!enabled" color="$theme.colors.green" width="260.0"
               hint_text="Read-only while the switch is off" />
    <text_edit e-model="name" password width="260.0" hint_text="Password" />
    <text_edit e-model="name" invalid width="260.0" hint_text="Invalid" />
    <!-- multiline shows at least rows lines and grows to max_rows, then scrolls. -->
    <text_edit id="notes" e-model="notes" multiline desired_rows="2" max_rows="4" width="260.0"
               hint_text="Notes" aria_label="Notes" />
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch e-model="enabled" />
        <text>Hello, {{ name }}</text>
    </layout>
</layout>
```

## Usage

`text_edit` edits a `String` model through `e-model` and accepts `size`, `variant` (subtle, `outline`, `flushed`), `color` (a color scale such as `$theme.colors.red`), `width`, `hint_text`, `disabled`, `read_only` and `invalid`. A read-only field can be focused, selected and copied but not edited, and fires no events.

`invalid` draws the red invalid border, as on select, and tells screen readers the value is invalid. `password` hides the text and adds a show/hide toggle; `password_toggle_aria_label` localizes the toggle's screen-reader name (default "Show password"). `size`, `variant`, `color`, `disabled`, `read_only`, `invalid` and `password` also work with a colon.

Placeholders and the toggle name support interpolation. Without a `width`, a `text_edit` uses the available `width`. It also supports `@submit`, `@cancel`, `@blur` and autofocus; see Events below.

Add `multiline` for a multi-line field: `desired_rows` sets the rows shown at least (default 4) and `max_rows` how far it grows before scrolling inside (default 5, `none` for no limit); `password` and `@submit` are single-line only. `aria_label` names the field for screen readers when no `visible` label does; a `hint_text` is not a name, since it disappears once there is text.

Give editable controls an explicit `id` so focus and cursor survive template edits.

## Events

A focused `text_edit` fires one event whenever it loses focus: `@submit` for Enter, `@cancel` for Escape, and `@blur` for anything else, such as a click elsewhere or Tab. If the specific handler is not registered, `@blur` fires instead, so `@submit="save"` `@blur="save"` saves exactly once.

Handlers take no arguments and may be row handlers such as `todo.save`; they run after drawing, once per frame, and see the text typed in the same frame. A field with `@submit` keeps focus after Enter so the next entry can be typed straight away. `autofocus="true"` focuses a field when it appears: on the first show, when its `e-if` branch is chosen, or when its row is added.

Disabled fields fire no events. A `multiline` field takes no `@submit`, since Enter starts a new line; Escape still fires `@cancel`.

```ecml
<layout item_spacing.y="8.0">
    <text_edit id="event_name" e-model="name" width="300.0" hint_text="Type, then press Enter, Escape or Tab"
               @submit="submitted" @cancel="cancelled" @blur="blurred" />
    <text>{{ last_event }}</text>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch e-model="show_focus" />
        <text>Show a field with autofocus</text>
    </layout>
    <text_edit e-if="show_focus" id="autofocus" e-model="name" width="300.0" autofocus="true"
               hint_text="Focused as soon as it appears" />
</layout>
```

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `size` | `xs`, `sm`, `md`, `lg` | `md` | Size preset. |
| `variant` | `subtle`, `outline`, `flushed` | `outline` | Look preset. |
| `color` | color scale, such as `$theme.colors.green` | `primary` | Colors it. |
| `width` | length (`f32`) | the width available | Fixed width. |
| `hint_text` | text, interpolated | none | Shown while it holds nothing. |
| `disabled` | `bool` | `false` | Ignores input and draws dimmed. |
| `read_only` | `bool` | `false` | Can be focused, selected and copied, not edited; fires no events. |
| `invalid` | `bool` | `false` | Draws the invalid border and tells screen readers the value is invalid. |
| `password` | `bool` | `false` | Hides the text and adds a show button; single-line only. |
| `password_toggle_aria_label` | text, interpolated | `Show password` | Screen reader name of the show button. |
| `aria_label` | text, interpolated | none | Screen reader name; never drawn. |
| `multiline` | bare, or `true`, `false` | `false` | Several lines; Enter starts a new one. Takes no `:` form. |
| `desired_rows` | whole number from 1 | `4` | Rows a multiline field shows at least. |
| `max_rows` | whole number, or `none` | `5` | Rows a multiline field grows to before it scrolls. |
| `autofocus` | `true`, `false` | `false` | Takes focus when it appears. Takes no `:` form. |

### Binding

| Attribute | Type | Description |
| --- | --- | --- |
| `e-model` | `String` | The text, edited in place. |

### Events

| Event | Fires when |
| --- | --- |
| `@submit` | Enter is pressed; the field keeps focus. Single-line only. |
| `@cancel` | Escape is pressed. |
| `@blur` | It loses focus any other way, or by a key whose handler is not set. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `inner_margin` (`.left` `.right` `.top` `.bottom`) | margin (`i8`, -128 to 127) |
| `min_height` | length (`f32`) |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `font.family` | text, interpolated, such as a font name |
| `font.size` | length (`f32`) |
| `font.weight` | font weight, such as `medium` |
| `palette.fill` | `$theme` color |
| `palette.hover_fill` | `$theme` color |
| `palette.focus_fill` | `$theme` color |
| `palette.text_color` | `$theme` color |
| `palette.hint_text_color` | `$theme` color |
| `palette.stroke.width` | length (`f32`) |
| `palette.stroke.color` | `$theme` color |
| `palette.hover_stroke.width` | length (`f32`) |
| `palette.hover_stroke.color` | `$theme` color |
| `palette.focus_stroke.width` | length (`f32`) |
| `palette.focus_stroke.color` | `$theme` color |
| `palette.invalid_stroke.width` | length (`f32`) |
| `palette.invalid_stroke.color` | `$theme` color |
| `password_toggle_style.width` | length (`f32`) |
| `password_toggle_style.height` | length (`f32`) |
| `password_toggle_style.icon_size` | length (`f32`) |
| `password_toggle_style.corner_radius` (`.nw` `.ne` `.sw` `.se`) | radius (`u8`, 0 to 255) |
| `password_toggle_style.palette.fill` | `$theme` color |
| `password_toggle_style.palette.hover_fill` | `$theme` color |
| `password_toggle_style.palette.active_fill` | `$theme` color |
| `password_toggle_style.palette.text_color` | `$theme` color |
| `password_toggle_style.palette.stroke.width` | length (`f32`) |
| `password_toggle_style.palette.stroke.color` | `$theme` color |


