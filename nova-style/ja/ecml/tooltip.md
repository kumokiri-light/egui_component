# tooltip

包んだ要素にポインタが乗っているときやキーボードフォーカスがあるときに表示する短いテキスト。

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

## 使い方

`tooltip` はちょうど 1 つの要素を包み、その位置に描画します。その要素にポインタが乗っているときやキーボードフォーカスがあるとき、Rust の `tooltip` コンポーネントが横に `text` を表示します。Escape で隠れ、ポインタが離れてフォーカスが移るまで表示されません。包まれた要素は自分の id、イベント、スクリーンリーダー向けの名前をそのまま持つので、`@click` や `View::response` はこれまでどおり使えます。

ボタン、アイコンボタン、バッジ、テキスト、Rust ウィジェット（`x-` タグ）など、どの要素でも包めます。Rust のツールチップは要素の response に付き、自身は場所を取らないため、包めるのはグループではなく 1 つの要素です。`template`、`slot`、`dialog`、`drawer` は自身の場所を持たないので包めません。`e-if` と `e-for` は中の要素ではなく `<tooltip>` に書きます。

`text` は補間に対応します。`:text` は式を受け取り、`none`（または `None` の `Option` バインディング）のときは要素にツールチップが付きません。上のスイッチがその例です。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `text` | 文字、補間可 | 必須 | 包んだ要素にホバーまたはフォーカスしている間表示する。 |


