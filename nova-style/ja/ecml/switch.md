# switch

設定をその場でオン・オフします。

```ecml
<layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
    <switch size="sm" e-model="enabled" />
    <switch e-model="enabled" />
    <switch size="lg" e-model="enabled" />
    <switch color="$theme.colors.green" e-model="enabled" />
    <switch disabled="true" e-model="enabled" />
    <text>enabled = {{ enabled }}</text>
</layout>
```

## 使い方

`switch` は `e-model` で `bool` の `model` を編集し、`size`（`sm`、`md`、`lg`）、`color`（`$theme.colors.green` のようなカラースケール。既定は `primary`）、`disabled` を受け付け、いずれもコロンを付けても使えます。

`switch` はテキストを描画しないので、`aria_label` でスクリーンリーダー向けの名前を付けてください。補間も使えます。

## スタイルフィールド

コンポーネントの Rust `Style` の各フィールドは、フィールドのパスを名前とする属性になり、`size`、`variant`、`color` が作るプリセットの上に適用されます。

`Stroke` は `.width` と `.color`、`corner_radius` と余白は全体または一部（`.nw` や `.left` など）で書き、一部の指定が全体より優先されます。色は `$theme` の色、長さは `f32`、角丸は `u8`、余白は `i8` です。どのフィールドもコロンを付けて式を書けます。

`focus_ring` はテーマに任せます。このタグが受け付けるもの:

```text
height
width
on_bg
off_bg
knob_color
```
