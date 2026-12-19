# Conditionals

Show an element, or one of several, depending on a condition.

```ecml
<layout item_spacing.y="10.0">
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch e-model="enabled" />
        <text>Enabled</text>
    </layout>
    <text e-if="enabled">The counter is enabled.</text>
    <text e-else>Turn the switch on to count.</text>
    <text e-if="at_limit">Count reached the limit of 10.</text>
    <text e-else-if="has_count">Count: {{ count }}</text>
    <text e-else>Count is zero.</text>
    <layout main_dir="left_to_right" item_spacing.x="8.0">
        <button :disabled="!can_increment" @click="increment">Increment</button>
        <button e-if="has_count" variant="outline" @click="reset">Reset</button>
    </layout>
</layout>
```

## Usage

`e-if="name"` draws an element only while a registered `bool` is `true`; `e-else-if` and `e-else` directly follow it as siblings and form a chain that draws at most its first `true` branch. A condition is `true`, `false` or a registered `bool` name, root or `alias.name`, optionally negated with `!`, like `:disabled`; `e-if="false"` switches a branch off while you edit.

Conditions join with `&&` and `||`, where `&&` binds tighter and there are no parentheses: `e-if="editing && !saving || forced"`. Anything more, such as comparisons, belongs in a Rust `bind` getter. `e-else` is the only attribute written without a value. A hidden branch draws nothing and takes no space, and switching branches does not disturb the identity of other elements.

Outside loops a condition sees earlier edits in the same pass; inside loops it sees them on the next pass. `e-if` cannot share an element with `e-for`: nest them, and filter rows in Rust. To show several elements under one condition, wrap them in a template.
