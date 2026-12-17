# field

ラベル、コントロール、ヘルプまたはエラーのテキスト。

```ecml
<layout item_spacing.y="8.0">
    <!-- The label names its one control for screen readers; clicking it focuses or toggles the control. -->
    <field label="Name"><text_edit id="field_name" e-model="name" placeholder="Your name" width="220.0" /></field>
    <field label="Enabled"><switch e-model="enabled" /></field>
    <!-- A field names a segmented_control's group too. -->
    <field label="Show">
        <segmented_control e-model="filter">
            <choice value="all">All</choice>
            <choice value="active">Active</choice>
            <choice value="completed">Completed</choice>
        </segmented_control>
    </field>
    <!-- vertical puts the label above; label_style.* takes text's styling attributes. -->
    <field label="Volume: {{ volume_percent }}%" direction="vertical"
           label_style.size="sm" label_style.color="$theme.colors.fg.subtle">
        <slider e-model="volume" min="0.0" max="1.0" width="220.0" />
    </field>
</layout>
```

## 使い方

`field` は Rust の `field` コンポーネントで、ラベルと 1 つのコントロールを描画します。コントロールは `text_edit`、`select`、`slider`、`switch`、`checkbox`、`segmented_control`、または Rust ウィジェットです。

ラベルは HTML の `label` と同じくスクリーンリーダー向けにコントロールの名前になり、クリックするとコントロールにフォーカスするか、`switch` や `checkbox` を切り替えます。`field` の中の `segmented_control` はグループにも名前が付きます。

`label` は必須で、補間に対応します。`direction` は `horizontal`（既定、ラベルが左）か `vertical`（ラベルが上）です。`label_width` は横向きのラベルの幅です（既定 `120.0`）。

`label_style.size`、`font_weight`、`color`、`underline`、`strikethrough`、`truncate`、`font_family` は `text` と同じ値でラベルのスタイルを設定します。`checkbox` も `label_style`.* で自分のテキストを設定できます。

コントロールは常に描画されるので、`e-if` はコントロールではなく `field` に書きます。ECML に `class` はありません。スタイル付きの `field` を再利用するには、コンポーネントにまとめます。

## スタイルフィールド

コンポーネントの Rust `Style` の各フィールドは、フィールドのパスを名前とする属性になり、`size`、`variant`、`color` が作るプリセットの上に適用されます。

`Stroke` は `.width` と `.color`、`corner_radius` と余白は全体または一部（`.nw` や `.left` など）で書き、一部の指定が全体より優先されます。色は `$theme` の色、長さは `f32`、角丸は `u8`、余白は `i8` です。どのフィールドもコロンを付けて式を書けます。

`focus_ring` はテーマに任せます。このタグが受け付けるもの:

```text
frame.inner_margin (.left, .right, .top, .bottom)
frame.outer_margin (.left, .right, .top, .bottom)
frame.fill
frame.stroke.width
frame.stroke.color
frame.corner_radius (.nw, .ne, .sw, .se)
```
