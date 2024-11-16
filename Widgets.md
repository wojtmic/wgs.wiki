# Windows
Windows are the foundations of Your widgets. A widget CANNOT exist without a window.
## Widget Window
The most popular option, the Widget Window stays floating on-top, closes itself on <ESC> click and resizes to fit content by default. Its class name is `WidgetWindow` and its included in the main file. -todo-
| Function | Purpose | Arguments |
|---|---|---|
| `set_size()` | Sets the size. | int width, int height |
| `set_window_pos()` | Sets the position. | int x, int y |
| `snap_window()` | Snaps the window, ex. top left. | str whereX, str whereY |
| `run()` | Runs the window eg. creates it | none |
| `close()` | Closes/destroys the window | none |
| `apply_css()` | Applies CSS from the argument | str css |
| `apply_css_file()` | Applies CSS from a file path | str path |

# Widgets
The building blocks of Your creations, Widgets are buttons, labels, separators... basically everything!
## Button
You click it. -todo-

## Label
It shows text. -todo-

## Seperator
Used for separating other Widgets.
| Function | Purpose | Arguments |
|---|---|---|
| `set_size()` | Sets the size. | int width, int height |
| `set_orientation()` | Sets the orientation. | [Gtk.Orientation](https://docs.gtk.org/gtk4/enum.Orientation.html#members) orientation |