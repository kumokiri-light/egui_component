# icon

Lucide アイコンや任意の画像。サイズと色はテーマから。

```ecml
<layout item_spacing.y="12.0">
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <icon :icon="heart" />
        <icon :icon="heart" color="$theme.colors.red.l6" />
        <icon :icon="settings" box_size="32.0" icon_size="24.0" />
    </layout>
    <!-- Icons are decorative unless aria_label names them. A frame adds a background. -->
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <frame fill="$theme.colors.bg.accent" corner_radius="12" inner_margin="12">
            <icon :icon="list_checks" box_size="24.0" icon_size="24.0"
                  color="$theme.colors.fg.subtle" aria_label="No todos" />
        </frame>
        <text color="$theme.colors.fg.subtle">Nothing to do yet</text>
    </layout>
</layout>
```

## 使い方

`icon` は Rust の `icon` コンポーネントで画像を描画します。`:icon` は必須で、`.bind` で登録したアイコンか `cond ? a : b` を受け付けます。

`box_size` は占める領域、`icon_size` は描画する画像の大きさで、どちらも `f32` です（既定はテーマの `md` テキストサイズ）。`color` は `$theme.colors.fg.subtle` のようなテーマカラーを受け付けます。

`aria_label` で名前を付けない限り、アイコンは装飾として扱われ、スクリーンリーダーには読まれません。背景を付けるには `frame` で囲みます。

## 属性

これらのほか、要素は `id`、`visible` とディレクティブ `e-if`、`e-else-if`、`e-else`、`e-for` を受け付ける。[構文](syntax.md)を参照。特に記載がなければ、どの属性も `:size` のようなコロン式を受け付ける。

### 基本の属性

| 属性 | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `icon` | `.bind` したアイコン、または `cond ? a : b` | 必須 | 画像。 |
| `box_size` | 長さ（`f32`） | テーマの `md` の文字サイズ | 占める大きさ。 |
| `icon_size` | 長さ（`f32`） | テーマの `md` の文字サイズ | 描く画像のサイズ。 |
| `color` | `$theme` の色 | 文字色 | 画像の色。 |
| `aria_label` | 文字、補間可 | なし | スクリーンリーダー用の名前。なければ装飾として読み飛ばされる。 |


