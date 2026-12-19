# 条件付き描画

条件によって要素を表示したり、いくつかの中から 1 つを選んだりします。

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

## 使い方

`e-if="名前"` は、登録された `bool` が `true` のときだけ要素を描画します。`e-else-if` と `e-else` は兄弟要素としてその直後に書き、最初に `true` になった分岐だけを描画するチェーンを作ります。

条件は `true`、`false`、または登録済みの `bool` の名前（ルートの名前または `alias.name`）で、`:disabled` と同じく ! で否定できます。編集中は `e-if="false"` で分岐を一時的に無効にできます。

条件は `&&` と `||` でつなげられ、`&&` のほうが優先され、括弧はありません。例：`e-if="editing && !saving || forced"`。比較などそれ以上の判定は Rust の `bind` getter に書きます。`e-else` は値を書かない唯一の属性です。

非表示の分岐は描画されず場所も取らず、分岐を切り替えても他の要素の `ID` には影響しません。ループの外では同じ pass の前の編集が条件に反映され、ループの中では次の pass で反映されます。`e-if` は `e-for` と同じ要素には書けません。

2 階層に分け、行の絞り込みは Rust で行います。複数の要素を 1 つの条件で切り替えるには `template` で囲みます。
