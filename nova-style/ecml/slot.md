# slot

Where a component places the content it is given.

```ecml
import Panel from "./panel.ecml"

<layout item_spacing.y="8.0">
    <Panel title="Counter">
        <text>Count: {{ count }}</text>
        <template #footer>
            <button size="sm" @click="increment">Increment</button>
        </template>
    </Panel>
    <Panel title="Only the default slot">
        <text>The footer falls back to the slot's own content.</text>
    </Panel>
</layout>
```

## Usage

`slot` marks where a component draws content that its caller writes between its tags. Declare the `slots` in a `define Slots` block, such as default and footer, then write `<slot />` for the default slot and `<slot name="footer" />` for another. The caller's loose children fill default, and `<template #footer>` directly inside the tag fills footer.

The content belongs to the caller: it uses the caller's names, loop aliases and ids, not the component's `props`. The children of `<slot>` are its fallback, drawn when the caller fills nothing. Each slot is drawn at most once and outside the component's loops, and filling an undeclared slot is an error. Like template, slot has no area of its own; it takes name and `visible`.

## The imported file

```ecml
<!-- panel.ecml: drawn by <Panel>. The caller's content goes where each slot is. -->
define Props {
    title: String,
}
define Slots {
    default,
    footer,
}
<frame fill="$theme.colors.bg.subtle" stroke.width="1.0" stroke.color="$theme.colors.gray.l2"
       corner_radius="8" inner_margin="12">
    <layout item_spacing.y="8.0">
        <text font_weight="semi_bold">{{ title }}</text>
        <slot />
        <slot name="footer">
            <text size="xs" color="$theme.colors.fg.subtle">No footer given</text>
        </slot>
    </layout>
</frame>
```
