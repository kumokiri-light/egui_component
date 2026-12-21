# link

アドレスを開くか handler を実行するテキスト。

```ecml
<layout item_spacing.y="12.0">
    <!-- href is required; the text between the tags is what the link shows. -->
    <layout main_dir="left_to_right" item_spacing.x="4.0" cross_align="center">
        <text>Read the</text>
        <link href="https://docs.rs/egui" open="new_tab">egui documentation</link>
    </layout>
    <!-- subtle is quieter; icon_right adds an arrow for links that leave the app. -->
    <layout main_dir="left_to_right" item_spacing.x="16.0" cross_align="center">
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="subtle">GitHub</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" :icon_right="external_link">Source</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" color="$theme.colors.green">Green</link>
    </layout>
    <!-- Button variants and sizes, still announced as links. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="solid">Solid</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="outline" size="sm">Outline</link>
        <link href="https://github.com/March-mitsuki/egui_component" open="new_tab" variant="ghost" :icon_right="external_link">Ghost</link>
    </layout>
    <!-- open="none" opens nothing: @click handles it, as a route inside the app would. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <link href="/settings" open="none" @click="increment">Settings</link>
        <text>Clicked {{ count }} times</text>
    </layout>
</layout>
```

## 使い方

`link` は Rust の `link` コンポーネントを描画します。タグの間のテキストをクリックすると（マウス、または Tab でフォーカスして Enter）`href` を開き、スクリーンリーダーにはリンクとして読まれます。

`open` は `same_tab`（既定）、`new_tab`、`none` のいずれかです。Web では `same_tab` はページを置き換え、実行中のアプリも離れてしまうため、アプリの外へのリンクには `new_tab` を使います。

ネイティブアプリではどちらもシステムのブラウザで開くため同じ動作になり、`Cmd` か `Ctrl` を押しながらクリックすると常に新しいタブで開きます。`none` は何も開かないので、代わりに `@click` でアプリ内のルーティングを処理します。

`variant` は `text`（既定）、ホバー時だけ下線が出る控えめな `subtle`、またはボタンの `solid`、`surface`、`outline`、`ghost` で、ボタンのスタイルは `size` も受け付けます。

`color` は `$theme.colors.green` のようなテーマのカラースケールで、すべての `variant` に使えます。`:icon_right` はテキストの後にアイコンを付け、`aria_label` はスクリーンリーダー向けの名前で、テキストがない場合は必須です。

`@click` はリンクを開くかどうかに関係なく実行されます。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `href` | 文字、補間可 | 必須 | 開く URL。 |
| `open` | `same_tab`、`new_tab`、`none` | `same_tab` | 開く場所。`none` なら開かず、`@click` で処理する。 |
| `variant` | `text`、`subtle`、`solid`、`surface`、`outline`、`ghost` | `text` | 見た目。後の 4 つはボタンとして描く。 |
| `size` | `xs`、`sm`、`md`、`lg` | `md` | ボタン型リンクのサイズ。 |
| `color` | `$theme.colors.green` などのカラースケール | `primary` | 色を付ける。 |
| `icon_right` | `.bind` したアイコン、または `cond ? a : b` | なし | 文字の後のアイコン。 |
| `aria_label` | 文字、補間可 | リンクの文字 | スクリーンリーダー用の名前。文字がないときは必須。 |

### イベント

| イベント | 発生するタイミング |
| --- | --- |
| `@click` | クリックされたとき。URL を開くかどうかに関係なく発生する。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `font.family` | 文字。補間できる。フォント名など |
| `font.size` | 長さ（`f32`） |
| `font.weight` | `medium` などのフォントウェイト |


