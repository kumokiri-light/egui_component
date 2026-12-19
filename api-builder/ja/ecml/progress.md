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

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `value` | `0.0`〜`1.0` | なし | 埋まる割合。なければ量のわからない進行をアニメーションで示す。 |
| `width` | 長さ（`f32`） | 使える幅 | 幅。 |
| `height` | 長さ（`f32`） | `4.0` | 太さ。 |
| `aria_label` | 文字、補間可 | なし | スクリーンリーダー用の名前。割合と一緒に読まれる。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `track_fill` | `$theme` の色 |
| `fill` | `$theme` の色 |


