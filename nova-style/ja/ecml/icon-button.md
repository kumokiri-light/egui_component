# icon_button

アイコンだけの正方形のボタン。スクリーンリーダー向けの名前を持ちます。

```ecml
<layout item_spacing.y="12.0">
    <!-- An icon_button draws only its icon, so aria_label names it for screen readers. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <icon_button :icon="plus" aria_label="Add" />
        <icon_button variant="surface" :icon="pencil" aria_label="Edit" />
        <icon_button variant="outline" :icon="settings" aria_label="Settings" />
        <icon_button variant="ghost" color="$theme.colors.red" :icon="trash" aria_label="Delete" />
    </layout>
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <icon_button size="xs" variant="outline" :icon="settings" aria_label="Settings, xs" />
        <icon_button size="sm" variant="outline" :icon="settings" aria_label="Settings, sm" />
        <icon_button size="md" variant="outline" :icon="settings" aria_label="Settings, md" />
        <icon_button size="lg" variant="outline" :icon="settings" aria_label="Settings, lg" />
    </layout>
    <!-- tooltip shows while the pointer is over it or it has keyboard focus. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <icon_button variant="outline" :icon="enabled ? sun : moon"
                     :aria_label="enabled ? 'Turn off' : 'Turn on'"
                     :tooltip="enabled ? 'Turn off' : 'Turn on'" @click="toggle_enabled" />
        <text>enabled = {{ enabled }}</text>
    </layout>
</layout>
```

## 使い方

`icon_button` は Rust の `icon_button` コンポーネントでアイコンだけを描画します。`:icon` は必須で、`.bind` で登録したアイコンか、2 つから選ぶ `cond ? a : b` を受け付けます。

ボタンに見えるテキストがないため `aria_label` も必須で、補間も使えます。`size`（`xs`、`sm`、`md`、`lg`）、`variant`（`solid`、`surface`、`outline`、`ghost`）、`color`（`$theme.colors.red` のようなカラースケール。

既定は `primary`）、`tooltip`、`@click` を受け付け、いずれもコロンを付けても使えます。`tooltip` はポインタが乗っているときやキーボードフォーカスがあるときにテキストを表示し、Escape で隠れます。`button` も `tooltip` を受け付けます。

## スタイルフィールド

コンポーネントの Rust `Style` の各フィールドは、フィールドのパスを名前とする属性になり、`size`、`variant`、`color` が作るプリセットの上に適用されます。

`Stroke` は `.width` と `.color`、`corner_radius` と余白は全体または一部（`.nw` や `.left` など）で書き、一部の指定が全体より優先されます。色は `$theme` の色、長さは `f32`、角丸は `u8`、余白は `i8` です。どのフィールドもコロンを付けて式を書けます。

`focus_ring` はテーマに任せます。このタグが受け付けるもの:

```text
width
height
icon_size
corner_radius (.nw, .ne, .sw, .se)
palette.normal_bg
palette.hover_bg
palette.active_bg
palette.text_color
palette.stroke.width
palette.stroke.color
```
