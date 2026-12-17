# template

要素をまとめるだけで、それ自体は何も描画しません。

```ecml
<layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
    <switch e-model="enabled" />
    <template e-if="enabled">
        <button size="sm" :disabled="!can_increment" @click="increment">Increment</button>
        <button size="sm" variant="outline" @click="reset">Reset</button>
        <text>{{ count }}</text>
    </template>
    <text e-else>Turn the switch on: three controls join this row.</text>
</layout>
```

## 使い方

`template` はレイアウトを作らずに要素をまとめます。子要素は親に直接描画され、親の方向と間隔を引き継ぐため、横方向の `layout` の中の `template` は子要素を同じ行に並べたままにします。

`e-if`、`e-else-if`、`e-else`、`e-for` を複数の要素にまとめて適用するときに使います。受け付けるのは `id` とこれらのディレクティブだけで、テキストは書けません。`template` はルートにもでき、1 つのファイルで複数のトップレベル要素を描画できます。

コンポーネントのタグの直下に書いた `<template #name>` は、そのコンポーネントの `name` という `slot` を埋めます（`slot` を参照）。HTML の同名の要素と違い、中身は常に描画されます。<> の省略記法はありません。
