# 省略可能な値

None を返すバインディングは、省略可能な属性を未設定のままにします。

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

## 使い方

Rust 側でも省略可能な属性があります。`button` の `icon_left`、`icon_right`、`width`、`tooltip` の `text`、各コントロールの `aria_label`、`text_edit` の `placeholder` と `width`、`progress` の `value` です。

これらを : 付きの式で書くときは `none` も使えます。`none` は予約語で、属性を書かなかったのと同じく未設定にします。例：`:icon_left="loading ? none : save_icon"`。定数の `aria_label="none"` は文字列 "`none`" のままです。

`.bind` の getter は任意の値型の `Option` を返せ、`None` も属性を未設定にします。省略可能な属性は `Option` バインディングを受け付け、通常の値は `Some` として扱われます。

必須の属性、テキストへの埋め込み、`e-if` などの条件は `Option` バインディングを受け付けません。値がないときに何を表示するか、真とみなすかどうかは Rust の getter で決めます。

書き込み可能な `Option<String>` モデルは `select` の `e-model` だけが受け付けます。

## Rust 側

```rust
// An Option binding: None leaves the attribute unset, like none in a template.
.bind("next_todo", |s| s.todos.iter().find(|t| !t.done).map(|t| t.title.clone()))
```
