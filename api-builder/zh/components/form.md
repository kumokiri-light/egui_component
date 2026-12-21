# Form

会校验的字段，带提交、重置和会被读出的错误信息。

表单是一套能配合任何输入控件的系统：记录哪些字段被碰过、校验它们，并在所有字段都通过时报告提交。

```rust
pub fn preview(ui: &mut egui::Ui) {
    ui.set_width(320.0);
    let vertical = FieldStyle {
        direction: FieldDirection::Vertical,
        ..FieldStyle::builder().build(ui)
    };
    let full_width = TextEditStyle {
        width: Some(ui.available_width()),
        ..TextEditStyle::builder().build(ui)
    };
    with_state(ui, (String::new(), String::new()), |ui, (name, email)| {
        let result = Form::new("signup").show(ui, |form, ui| {
            form.field("name", name)
                .validate(|name| {
                    if name.trim().is_empty() {
                        Err("Enter your name".into())
                    } else {
                        Ok(())
                    }
                })
                .show(ui, |ui, name, invalid| {
                    Field::new("Name")
                        .style(vertical.clone())
                        .show(ui, |ui| {
                            ui.add(TextEdit::singleline(name).style(full_width.clone()).invalid(invalid))
                        })
                        .inner
                });
            form.field("email", email)
                .validate(|email| {
                    if email.contains('@') {
                        Ok(())
                    } else {
                        Err("Enter an email address".into())
                    }
                })
                .show(ui, |ui, email, invalid| {
                    Field::new("Email")
                        .style(vertical.clone())
                        .show(ui, |ui| {
                            let input = TextEdit::singleline(email)
                                .style(full_width.clone())
                                .hint_text("you@example.com")
                                .invalid(invalid);
                            ui.add(input)
                        })
                        .inner
                });
            ui.horizontal(|ui| {
                if ui.add(Button::new("Sign up")).clicked() {
                    form.request_submit();
                }
                let outline = ButtonStyle::builder().variant(ButtonVariant::Outline).build(ui);
                if ui.add(Button::new("Reset").style(outline)).clicked() {
                    form.request_reset();
                }
            });
        });
        if result.submitted {
            Toast::new(ToastKind::Success, format!("Welcome, {name}")).show(ui.ctx());
        }
        if result.reset_requested {
            name.clear();
            email.clear();
        }
    });
}
```

[查看详情](../docs/form.md)

> 示例里的 `with_state` 是 gallery 的辅助函数，用来在帧之间保存一个值，实际应用里这个值放在你自己的状态里。
