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
    <!-- A <tooltip> shows while the pointer is over it or it has keyboard focus. -->
    <layout main_dir="left_to_right" item_spacing.x="8.0" cross_align="center">
        <tooltip :text="enabled ? 'Turn off' : 'Turn on'">
            <icon_button variant="outline" :icon="enabled ? sun : moon"
                         :aria_label="enabled ? 'Turn off' : 'Turn on'" @click="toggle_enabled" />
        </tooltip>
        <text>enabled = {{ enabled }}</text>
    </layout>
</layout>
```

## 使い方

`icon_button` は Rust の `icon_button` コンポーネントでアイコンだけを描画します。`:icon` は必須で、`.bind` で登録したアイコンか、2 つから選ぶ `cond ? a : b` を受け付けます。

ボタンに見えるテキストがないため `aria_label` も必須で、補間も使えます。`size`（`xs`、`sm`、`md`、`lg`）、`variant`（`solid`、`surface`、`outline`、`ghost`）、`color`（`$theme.colors.red` のようなカラースケール。

既定は `primary`）、`@click` を受け付け、いずれもコロンを付けても使えます。ポインタが乗ったときやキーボードフォーカスがあるときに名前を表示するには、[tooltip](tooltip.md) で包みます。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `icon` | `.bind` したアイコン、または `cond ? a : b` | 必須 | アイコン。 |
| `size` | `xs`、`sm`、`md`、`lg` | `md` | サイズのプリセット。 |
| `variant` | `solid`、`surface`、`outline`、`ghost` | `solid` | 見た目のプリセット。 |
| `color` | `$theme.colors.green` などのカラースケール | `primary` | 色を付ける。 |
| `aria_label` | 文字、補間可 | 必須 | スクリーンリーダー用の名前。 |

### イベント

| イベント | 発生するタイミング |
| --- | --- |
| `@click` | クリックされたとき、またはフォーカス中に Space か Enter が押されたとき。 |

### スタイルフィールド

コンポーネントの Rust スタイル構造体（`ButtonStyle` など）の各フィールドは、そのパスを名前とする属性になる。`size`、`variant`、`color` が作るプリセットの上に適用され、コロン式も使える。`corner_radius` や余白は全体を指定すると全辺に、`.nw` や `.left` のような部分を指定するとその辺だけに効く。`focus_ring` はテーマに任せる。

| フィールド | 型 |
| --- | --- |
| `width` | 長さ（`f32`） |
| `height` | 長さ（`f32`） |
| `icon_size` | 長さ（`f32`） |
| `corner_radius` (`.nw` `.ne` `.sw` `.se`) | 角丸（`u8`、0〜255） |
| `palette.fill` | `$theme` の色 |
| `palette.hover_fill` | `$theme` の色 |
| `palette.active_fill` | `$theme` の色 |
| `palette.text_color` | `$theme` の色 |
| `palette.stroke.width` | 長さ（`f32`） |
| `palette.stroke.color` | `$theme` の色 |


