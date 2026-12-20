# avatar

A picture, initials or an icon in a circle.

```ecml
<layout item_spacing.y="12.0">
    <!-- url loads an image; until it does, or without one, the first letter of name. -->
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <avatar image="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" size="sm" />
        <avatar image="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" />
        <avatar image="https://avatars.githubusercontent.com/u/67355676?v=4" name="March-mitsuki" size="lg" />
        <avatar name="Ada" />
        <avatar name="Grace" fill="$theme.colors.green.l3" text_color="$theme.colors.green.foreground" />
    </layout>
    <!-- @click makes it a button, named by name for screen readers. -->
    <layout main_dir="left_to_right" item_spacing.x="12.0" cross_align="center">
        <avatar name="Linus" @click="increment" />
        <text>Clicked {{ count }} times</text>
    </layout>
</layout>
```

## Usage

`avatar` draws a round picture of a person with the Rust avatar component. name is required: it is what screen readers announce, and its first letter is drawn until `image` loads, or in place of an image that does not. `image` is optional and takes any image URI egui's loaders read, such as `https://` with `egui_extras'` http feature.

`size` is `sm`, `md` or `lg` (default `md`), and `fill` and `text_color` take theme colors. An avatar is an image unless `@click` handles it; then it is a button that Tab reaches. All attributes also work with a colon, so a list can give each row its own picture and name.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `name` | text, interpolated | required | Read by screen readers; its first letter is drawn until the image loads. |
| `image` | text, interpolated | none | Image URI that egui's loaders read. |
| `size` | `sm`, `md`, `lg` | `md` | Size preset. |

### Events

| Event | Fires when |
| --- | --- |
| `@click` | It is clicked; with it the avatar is a button that Tab reaches. |

### Style fields

Each field of the component's Rust style struct (such as `ButtonStyle`) is an attribute named by its path. It applies over the preset that `size`, `variant` and `color` build, and also takes a colon expression. A `corner_radius` or margin sets every side, and a part such as `.nw` or `.left` overrides one. `focus_ring` is left to the theme.

| Field | Type |
| --- | --- |
| `fill` | `$theme` color |
| `text_color` | `$theme` color |


