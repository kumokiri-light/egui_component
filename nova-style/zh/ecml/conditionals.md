# 条件渲染

按条件显示一个元素，或在几个元素中选一个。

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

## 用法

`e-if="名称"` 只在已注册的 `bool` 为真时绘制元素；`e-else-if` 和 `e-else` 作为兄弟元素紧跟其后，组成一条分支链，最多绘制第一个为真的分支。

条件可以是 `true`、`false` 或已注册的 `bool` 名称（根名称或 `alias.name`），可以用 `!` 取反，规则与 `:disabled` 相同；编辑时可以用 `e-if="false"` 临时关闭一个分支。

多个条件可以用 `&&` 和 `||` 连接，`&&` 优先级更高，不支持括号，例如 `e-if="editing && !saving || forced"`。比较等更复杂的判断放在 Rust 的 `bind` getter 里。`e-else` 是唯一不写值的属性。

隐藏的分支不绘制、不占空间，切换分支也不会影响其他元素的身份。在循环外，条件在同一个 pass 就能看到前面的编辑；在循环内，要到下一个 pass 才能看到。`e-if` 不能和 `e-for` 写在同一个元素上，应拆成两层，按行过滤放在 Rust 中。

要用一个条件控制多个元素时，用 `template` 包起来。
