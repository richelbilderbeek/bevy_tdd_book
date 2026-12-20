---
tags:
  - resources
---

# Use resources

This page is a stub.

```rust
fn main() {
    let mut app = create_default_app();
    app.add_plugins(DefaultPlugins);

    assert_eq!(get_my_value(&mut app), 0);

    app.run();
}
```
