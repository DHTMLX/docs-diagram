---
sidebar_label: hotkeys
title: hotkeys Property of Editor
description: You can learn about the hotkeys property of editor in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# hotkeys

### Description

@short: Optional. Allows managing keyboard shortcuts (hotkeys) for various actions within the editor

You can completely disable all hotkeys, disable specific combinations, or override their behavior with your custom functions.

:::note
Please note that enabling or disabling default hotkeys will also affect their visibility as tooltips or labels in the editor's Toolbar.
:::

### Usage

~~~jsx
hotkeys?:
    | boolean
    | {
        [key: string]: false | ((event: KeyboardEvent) => void);
      };
~~~

### Parameters

- `hotkeys: boolean` - if set to *false*, all the standard hotkeys will be disabled. If set to *true*, all the standard hotkeys are enabled
- `hotkeys: object` - an object where the keys correspond to the hotkey names (e.g., `"ctrl+c"`, `"delete"`), and the values define their behavior in the following way:
	- `false` - disables the specified hotkey
	- `(event: KeyboardEvent) => void` - defines a custom function that will be executed when this hotkey is pressed. The function receives a `KeyboardEvent` object as an argument

### Example

- disabling all the hotkeys

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    hotkeys: false,
});
~~~

- disabling specific hotkeys (`Ctrl+C` and `Ctrl+V` in the following example)

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    hotkeys: {
        "ctrl+c": false,
        "ctrl+v": false
    },
});
~~~

- overriding the hotkey behavior

~~~jsx
let editor = null;

editor = new dhx.DiagramEditor("editor_container", {
    hotkeys: {
        // Overrides the "delete" key to remove selected elements
        "delete": () => editor.diagram.data.remove(editor.diagram.selection.getIds()),
        // Adds a custom hotkey "Ctrl+F"
        "ctrl+f": () => console.log("custom search"),
    },
});
~~~

### Description

The table below describes the actions performed by standard hotkeys and provides key string parameters for those hotkeys that can be overridden:

#### Hotkeys Table

| Hotkey combination             | Description                                          | Parameter key string    |
|--------------------------------|------------------------------------------------------|-------------------------|
| <kbd>Alt</kbd> + <kbd>1</kbd>                        | Shows/hides Shapebar (default mode only)             | `"alt+1"`               |
| <kbd>Alt</kbd> + <kbd>2</kbd>                        | Shows/hides Editbar                                  | `"alt+2"`               |
| <kbd>Alt</kbd> + <kbd>3</kbd>                        | Shows/hides Grid Area                                | `"alt+3"`               |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> (Win), <kbd>Cmd</kbd> + <kbd>Z</kbd> (macOS)| Reverts the latest action                            | `"ctrl+z"`              |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> (Win), <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> (macOS)| Returns to the canceled action           | `"ctrl+shift+z"`        |
| <kbd>Ctrl</kbd> + <kbd>D</kbd> (Win), <kbd>Cmd</kbd> + <kbd>D</kbd> (macOS)| Duplicates a selected element (default mode only)    | `"ctrl+d"`              |
| <kbd>Ctrl</kbd> + <kbd>C</kbd> (Win), <kbd>Cmd</kbd> + <kbd>C</kbd> (macOS)| Copies a selected element (default mode only)        | `"ctrl+c"`              |
| <kbd>Ctrl</kbd> + <kbd>V</kbd> (Win), <kbd>Cmd</kbd> + <kbd>V</kbd> (macOS)| Pastes a selected element (default mode only)        | `"ctrl+v"`              |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>C</kbd> (Win), <kbd>Cmd</kbd> + <kbd>Alt</kbd> + <kbd>C</kbd> (macOS)| Copies the style of the selected item (applicable for elements of one essence)| `"alt+ctrl+c"`       |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>V</kbd> (Win), <kbd>Cmd</kbd> + <kbd>Alt</kbd> + <kbd>V</kbd> (macOS)| Applies a copied style to the selected item (applicable for elements of one essence)| `"alt+ctrl+v"` |
| <kbd>Ctrl</kbd> + <kbd>A</kbd> (Win), <kbd>Cmd</kbd> + <kbd>A</kbd> (macOS)| Selects all items                                    | `"ctrl+a"`              |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>A</kbd> (Win), <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>A</kbd> (macOS)| Unselects all selected items             | `"ctrl+shift+a"`        |
| <kbd>Escape</kbd>                       | Unselects all selected items; focus stays on the item | `"escape"`              |
| <kbd>Shift</kbd> + left click             | Adds an item to the list of selected items           | (Not directly a `hotkeys` parameter key) |
| <kbd>Alt</kbd> + left click               | Unselects the selected item                          | (Not directly a `hotkeys` parameter key) |
| <kbd>Delete</kbd> (<kbd>Del</kbd>), <kbd>Backspace</kbd>  | Deletes the selected items                           | `"delete"`, `"backspace"` |
| <kbd>Arrow-Left</kbd>, <kbd>Arrow-Right</kbd>, <kbd>Arrow-Up</kbd>, <kbd>Arrow-Down</kbd>| Moves the selected items by one grid step. With nothing selected, the key keeps its browser action | `"arrowLeft"`, `"arrowRight"`, `"arrowUp"`, `"arrowDown"` |
| <kbd>Shift</kbd> + <kbd>Arrow-Left</kbd>, <kbd>Shift</kbd> + <kbd>Arrow-Right</kbd>, <kbd>Shift</kbd> + <kbd>Arrow-Up</kbd>, <kbd>Shift</kbd> + <kbd>Arrow-Down</kbd> | Moves the selected items by ten grid steps | `"shift+arrowLeft"`, `"shift+arrowRight"`, `"shift+arrowUp"`, `"shift+arrowDown"` |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>Arrow-Left</kbd>, <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>Arrow-Right</kbd>, <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>Arrow-Up</kbd>, <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>Arrow-Down</kbd> | Connects the focused shape to the nearest shape in that direction; focus and selection move to that shape (default mode only, with [connection points](api/diagram_editor/editor/config/connectionpoints_property.md) on) | `"alt+shift+arrowLeft"`, `"alt+shift+arrowRight"`, `"alt+shift+arrowUp"`, `"alt+shift+arrowDown"` |
| <kbd>Ctrl</kbd> + mouse wheel (Win), <kbd>Cmd</kbd> + mouse wheel (macOS)| Increases/decreases the scale value | (Not directly a `hotkeys` parameter key) |

:::note
The keys that move focus, select the focused item, open the inline text editor and open the item actions menu belong to the diagram. They aren't keys of the `hotkeys` object and work with `hotkeys: false`. See the [Hotkey list](guides/diagram_editor/hot_keys.md#navigation-and-selection-keys).
:::

**Change log**:

- The `hotkeys` property is added in v6.1
- The `"escape"`, `"shift+arrowLeft"`, `"shift+arrowRight"`, `"shift+arrowUp"`, `"shift+arrowDown"`, `"alt+shift+arrowLeft"`, `"alt+shift+arrowRight"`, `"alt+shift+arrowUp"` and `"alt+shift+arrowDown"` hotkeys are added in v6.2

**Related sample**:

- [Diagram Editor. Managing hotkeys' adding, modifying and disabling via API](https://snippet.dhtmlx.com/8ads5dq8)