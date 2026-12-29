# Functions

This appendix contains functions that are useful in testing.

- [get_all_components_names](#get_all_components_names)
- [print_all_components_names](#print_all_components_names)
- [set_mouse_position](#set_mouse_position)

## get_all_components_names

```rust
fn get_all_components_names(app: &App) -> Vec<String> {
    use std::str::FromStr;

    let mut v: Vec<String> = Vec::new();
    for c in app.world().components().iter() {
        v.push(String::from_str(c.name()).unwrap());
    }
    return v;
}
```

## print_all_components_names

```rust
fn print_all_components_names(app: &App) {
    for c in app.world().components().iter() {
        println!("{}", c.name())
    }
}
```

## set_mouse_position

Sets the mouse cursor to an absolute position in the window.
This differs from sending a `MouseMotion`, which is a relative movement.

```rust
fn set_mouse_position(app: &mut App, position: Vec2) {
    let mut query = app.world_mut().query::<&mut Window>();
    let mut window = query.single_mut(app.world_mut()).unwrap();
    window.set_cursor_position(Some(position));
}
```

To read the position back:

```rust
fn get_mouse_position(app: &mut App) -> Option<Vec2> {
    let mut query = app.world_mut().query::<&Window>();
    query.single(app.world()).unwrap().cursor_position()
}
```

These functions need a `Window`,
which a test can add by using the `WindowPlugin`:

```rust
fn test_can_set_mouse_position() {
    let mut app = App::new();
    app.add_plugins(WindowPlugin::default());
    app.update();
    assert_eq!(get_mouse_position(&mut app), None);
    set_mouse_position(&mut app, Vec2::new(100.0, 200.0));
    assert_eq!(get_mouse_position(&mut app), Some(Vec2::new(100.0, 200.0)));
}
```

Thanks to `faervan` for suggesting `Window::set_cursor_position`.
