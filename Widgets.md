# Windows
Windows are the foundations of Your widgets. A widget CANNOT exist without a window.
## Widget Window
The most popular option, the Widget Window stays floating on-top, closes itself on ESC click and resizes to fit content by default. Its class name is `WidgetWindow` and its included in the main file. -todo-
| Function | Purpose | Arguments |
|---|---|---|
| `set_size()` | Sets the size. | int width, int height |
| `set_window_pos()` | Sets the position. | int x, int y |
| `snap_window()` | Snaps the window, ex. top left. | str whereX, str whereY |
| `run()` | Runs the window eg. creates it | none |
| `close()` | Closes/destroys the window | none |
| `apply_css()` | Applies CSS from the argument | str css |
| `apply_css_file()` | Applies CSS from a file path | str path |
| `add()` | Adds a widget | object widget |

# Widgets
The building blocks of Your creations, Widgets are buttons, labels, separators... basically everything!
## Button
You click it and stuff happens. Also supports scrolling!
| Function | Purpose | Arguments |
|---|---|---|
| `set_size()` | Sets the size of the button. | int width, int height |
| `set_label()` | Sets the button's label. | str label |

*Overrides - define a function with the same name to get effects! Information gets passed in as arguments*
| Name | Effect | Information |
|---|---|---|
| `on_click()` | Runs code on **left** click. | none |
| `on_click_right()` | Runs code on **right** click. | none|
| `on_click_middle()` | Runs code on **middle/scroll** click. | none |
| `on_scroll_up()` | Runs code on **up** scroll. | none|
| `on_scroll_down()` | Runs code on **down** scroll. | none |
| `on_scroll_left()` | Runs code on **left** scroll. | none|
| `on_scroll_right()` | Runs code on **right** scroll. | none|

Example:
```python
class MyButton(Button):
    def __init__(self, label: str):
        Button.__init__(self, label)
    
    def on_click(self):
        print("Pressed!")
    
    def on_click_right(self):
        print("Right click!")
    
    def on_click_middle(self):
        print("Middle click!")
    
    def on_scroll_down(self):
        print("Scrolled down!")
    
    def on_scroll_up(self):
        print("Scrolled up!")
```

## Label
It shows text. -todo-

## Seperator
Used for separating other Widgets.
| Function | Purpose | Arguments |
|---|---|---|
| `set_size()` | Sets the size. | int width, int height |
| `set_orientation()` | Sets the orientation. | [Gtk.Orientation](https://docs.gtk.org/gtk4/enum.Orientation.html#members) orientation |