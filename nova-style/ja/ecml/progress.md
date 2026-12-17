# progress

タスクの進み具合を示すバー。

```ecml
<layout item_spacing.y="12.0">
    <!-- value is an f32 from 0.0 to 1.0; Rust computes the ratio. -->
    <text size="sm">{{ done }} of {{ total }} todos done</text>
    <progress :value="done_ratio" aria_label="Completed todos" />
    <progress value="0.35" width="200.0" height="4.0" aria_label="Upload" />
    <!-- Without value the bar is indeterminate. -->
    <progress width="200.0" aria_label="Loading" />
</layout>
```

## 使い方

`progress` は Rust の `progress` コンポーネントでバーを描画します。`value` は `0.0` から `1.0` の `f32` で、リテラルかバインディングです。比率は Rust で計算します。`value` がない場合は不確定のバーになり、アニメーションします。

egui の `ProgressBar` と同じく利用できる幅いっぱいに広がり、`width` で幅を制限し、`height` で太さを決めます。`aria_label` はスクリーンリーダー向けの名前を付け、パーセンテージと一緒に読み上げられます。

## スタイルフィールド

コンポーネントの Rust `Style` の各フィールドは、フィールドのパスを名前とする属性になり、`size`、`variant`、`color` が作るプリセットの上に適用されます。

`Stroke` は `.width` と `.color`、`corner_radius` と余白は全体または一部（`.nw` や `.left` など）で書き、一部の指定が全体より優先されます。色は `$theme` の色、長さは `f32`、角丸は `u8`、余白は `i8` です。どのフィールドもコロンを付けて式を書けます。

`focus_ring` はテーマに任せます。このタグが受け付けるもの:

```text
track_color
fill_color
```
