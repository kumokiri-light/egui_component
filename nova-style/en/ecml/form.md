# form

Fields that validate together and submit once they are valid.

```ecml
<layout item_spacing.y="8.0">
    <!-- The state is the draft: fields write it as usual, and Rust validators read it. -->
    <form id="signup" @submit="sign_up" @reset="clear_signup">
        <layout item_spacing.y="8.0">
            <field label="Email" validate="email_valid">
                <text_edit e-model="email" placeholder="you@example.com" width="220.0" />
            </field>
            <field label="Password" validate="password_long">
                <text_edit e-model="password" input_type="password" width="220.0" />
            </field>
            <!-- A validator reads the whole state, so it can compare two fields. -->
            <field label="Again" validate="passwords_match">
                <text_edit e-model="password_again" input_type="password" width="220.0" />
            </field>
            <layout main_dir="left_to_right" item_spacing.x="8.0">
                <!-- $submit validates every field; @submit runs once all of them pass. -->
                <button @click="$submit">Sign up</button>
                <button variant="ghost" @click="$reset">Reset</button>
            </layout>
        </layout>
    </form>
    <text>{{ form_result }}</text>
    <button variant="outline" @click="open_rename">Rename…</button>
    <dialog e-model="rename_open" title="Rename" width="340.0">
        <form id="rename" @submit="rename">
            <field label="Name" validate="name_required">
                <text_edit e-model="name" width="180.0" />
            </field>
        </form>
        <template #footer>
            <layout main_dir="right_to_left" item_spacing.x="8.0">
                <!-- Outside its form, a button names the form by id. -->
                <button @click="$submit.rename">Save</button>
                <button variant="ghost" @click="$close">Cancel</button>
            </layout>
        </template>
    </dialog>
</layout>
```

## Usage

`form` validates its fields with the Rust form module.

The state is the draft: controls write it through `e-model` as usual, and `<field validate="name">` names a validator registered in Rust with `.validator(name, |state| ...)`, or a row's with `alias.name` inside a loop; a component receives one as a `Validator` prop, passed as `:rule="name"`, so an input component takes part in its caller's form.

A validator returns `Err` with the message to show; it reads the whole state, so it can compare two fields. A field shows its error, and its `text_edit` or select is drawn invalid, after it loses focus or after a submit attempt.

`@click="$submit"` (or any handler attribute) inside the form validates every field, and `@submit` runs once all of them pass; Enter in a single-line field submits too, unless `submit_on_enter` is `false`. `$reset` forgets the attempt and runs `@reset`, where Rust restores the draft. Outside the form, such as in a dialog's footer, a button names the form: `$submit.<id>` and `$reset.<id>`.

Forms cannot be nested.

## Attributes

Besides these, elements take `id`, `visible` and the directives `e-if`, `e-else-if`, `e-else` and `e-for`; see [Syntax](syntax.md). Each attribute also takes a colon expression, such as `:size`, unless marked otherwise.

### Properties

| Attribute | Values | Default | Description |
| --- | --- | --- | --- |
| `submit_on_enter` | `bool` | `true` | Enter in a single-line field submits. |

### Events

| Event | Fires when |
| --- | --- |
| `@submit` | Every field passed its validator after `$submit`. |
| `@reset` | `$reset` ran, to restore the draft. |


