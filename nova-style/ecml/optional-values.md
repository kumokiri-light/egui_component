# Optional values

A binding that returns None leaves an optional attribute unset.

```ecml
<layout item_spacing.y="12.0">
    <!-- none leaves an optional attribute unset, as if it were not written. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <switch size="sm" e-model="enabled" aria_label="Enabled" />
        <button :icon_left="enabled ? heart : none" :width="enabled ? none : 200.0">Like</button>
    </layout>
    <!-- next_todo is an Option<String>: without an open todo, the button has no tooltip. -->
    <tooltip :text="next_todo">
        <button variant="outline">Hover for the next open todo</button>
    </tooltip>
    <!-- A progress without a value is indeterminate. -->
    <progress :value="enabled ? done_ratio : none" aria_label="Done" />
</layout>
```

## Usage

`Some` attributes are optional in Rust as well: button's `icon_left`, `icon_right` and `width`, tooltip's `text`, the controls' `aria_label`, `text_edit's` `placeholder` and `width`, and progress's value. In a `:attribute` these also take `none`, a reserved word that leaves the attribute unset as if it were not written, as in `:icon_left="loading ? none : save_icon"`.

The constant `aria_label="none"` is still the text "`none`". A `.bind` getter may return an `Option` of any value type; `None` leaves the attribute unset too. Optional attributes accept `Option` bindings, and a plain value is used as `Some`.

Required attributes, text interpolation and conditions such as `e-if` reject `Option` bindings: what to show without a value, or whether it counts as `true`, is decided in the Rust getter. A writable `Option<String>` model is accepted only by select's `e-model`.

## In Rust

```rust
// An Option binding: None leaves the attribute unset, like none in a template.
.bind("next_todo", |s| s.todos.iter().find(|t| !t.done).map(|t| t.title.clone()))
```
