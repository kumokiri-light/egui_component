# tooltip

A short text shown while the element it wraps is hovered or keyboard-focused.

```ecml
<layout item_spacing.y="12.0">
    <!-- A tooltip wraps one element and shows while it is hovered or keyboard-focused. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <tooltip text="Settings">
            <button variant="ghost" :icon_left="settings" aria_label="Settings" />
        </tooltip>
        <tooltip text="Clicked {{ count }} times">
            <button variant="outline" @click="increment">Add one</button>
        </tooltip>
        <!-- Any element works, not only buttons. -->
        <tooltip text="New since your last visit">
            <badge variant="surface">New</badge>
        </tooltip>
    </layout>
    <!-- :text takes an expression; none leaves the element without a tooltip. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <tooltip :text="enabled ? 'Turn off' : none">
            <switch size="sm" e-model="enabled" aria_label="Enabled" />
        </tooltip>
        <text>Tooltip only while enabled</text>
    </layout>
</layout>
```

## Usage

`tooltip` wraps exactly one element and draws it in its place. While that element is hovered or has keyboard focus, the Rust `tooltip` component shows `text` next to it, and Escape hides it until the pointer leaves and focus moves away. The element keeps its own id, events and accessible name, so `@click` and `View::response` work as before.

Any element works: a button, an icon button, a badge, a text or a Rust widget (`x-` tag). The Rust tooltip attaches to the element's response and takes no space, which is why the wrapper holds one element and not a group. `template`, `slot`, `dialog` and `drawer` cannot be wrapped, since they take no place of their own. `e-if` and `e-for` go on the `<tooltip>`, not on the element inside.

`text` supports interpolation. `:text` takes an expression, and `none` (or an `Option` binding that is `None`) leaves the element without a tooltip, as in the switch above.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `text` | text, interpolated | required | Shown while the wrapped element is hovered or focused. |


