---
sidebar_label: Hotkeys
title: Editor Guides - Hotkey List
description: You can learn about the Hotkeys of editor in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# Hotkey list

In this section you will find a set of standard hotkeys you can use while creating a diagram in the editor, descriptions of the actions performed by these hotkeys and key string parameters for those hotkeys that can be overridden. Apply the [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) property for managing keyboard hotkeys within the editor.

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

## Navigation and selection keys

The following keys move focus and the selection in the editor. They don't depend on the [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) property and work with `hotkeys: false`.

`Tab` and `Shift+Tab` move focus between the toolbar, the shapebar, the grid area and the editbar. The toolbar, the shapebar and the grid area are one tab stop each; in the editbar, `Tab` moves through its fields.

The keys of the diagram without the editor, such as `Home` and `End`, are described in the [Keyboard navigation](accessibility.md#keyboard-navigation) section of the Accessibility guide.

### Grid area

In the grid area, the selection follows keyboard focus: the newly focused item becomes the selected item.

| Hotkey | Description |
|--------|-------------|
| <kbd>Ctrl</kbd> + arrow keys (Win), <kbd>Cmd</kbd> + arrow keys (macOS) | Moves focus to the next item in that direction. In the default mode, focus moves to the nearest shape or line inside the same group or swimlane, and leaves the container at its edge. In the org chart mode, <kbd>Arrow-Up</kbd> and <kbd>Arrow-Down</kbd> move to the previous and next visible card; <kbd>Arrow-Right</kbd> expands a card or moves to its first child; <kbd>Arrow-Left</kbd> collapses a card or moves to its parent. In the mindmap mode, <kbd>Arrow-Up</kbd> and <kbd>Arrow-Down</kbd> move to the previous and next sibling topic on the same side, in the order they are drawn; the arrow pointing away from the root expands a topic or moves to its first child, and the arrow pointing toward the root collapses a topic or moves to its parent |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + arrow keys (Win), <kbd>Cmd</kbd> + <kbd>Shift</kbd> + arrow keys (macOS) | Moves focus as <kbd>Ctrl</kbd> + arrow keys does and adds the newly focused item to the selection |
| <kbd>Enter</kbd> | Expands a collapsed item. Otherwise moves focus into a group or swimlane, or to the first child of a card or topic |
| <kbd>Shift</kbd> + <kbd>Enter</kbd> | Collapses an expanded item. Otherwise moves focus to the group or swimlane that holds the item, or to its parent card or topic |
| <kbd>Space</kbd> | Makes the focused item the only selected item |
| <kbd>Shift</kbd> + <kbd>Space</kbd> | Adds the focused item to the selection |
| <kbd>F2</kbd>, <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (Win), <kbd>Cmd</kbd> + <kbd>Enter</kbd> (macOS) | Opens the [inline text editor](guides/inline_editing.md) of the focused item |
| <kbd>Shift</kbd> + <kbd>F10</kbd>, the context-menu key, <kbd>Alt</kbd> + <kbd>Enter</kbd> (Win), <kbd>Option</kbd> + <kbd>Return</kbd> (macOS) | Opens the item actions menu of the focused item: the commands of its toolbar |

### Shapebar

| Hotkey | Description |
|--------|-------------|
| <kbd>Arrow-Up</kbd>, <kbd>Arrow-Down</kbd> | Moves focus to the previous or next section header or shape |
| <kbd>Home</kbd>, <kbd>End</kbd> | Moves focus to the first or last button |
| <kbd>Enter</kbd>, <kbd>Space</kbd> | On a section header, collapses or expands the section. On a shape, adds the shape to the middle of the visible grid area; the new shape gets focus and is selected |

### Toolbar

| Hotkey | Description |
|--------|-------------|
| <kbd>Arrow-Left</kbd>, <kbd>Arrow-Right</kbd>, <kbd>Home</kbd>, <kbd>End</kbd> | Moves focus between the toolbar items, including the zoom buttons |
| <kbd>Enter</kbd>, <kbd>Space</kbd> | Opens the menu of an item and moves focus to its first command, or activates a button |
| <kbd>Arrow-Down</kbd> | Opens the menu of an item and moves focus to its first command |
| <kbd>Arrow-Up</kbd> | Opens the menu of an item and moves focus to its last command |
| <kbd>Escape</kbd> | Closes the menu and returns focus to its item |

## Inline text editor shortcuts

The following hotkeys are available when the [inline text editor](guides/inline_editing.md) is active. They cannot be configured via the `hotkeys` property.

| Hotkey | Description |
|--------|-------------|
| <kbd>F2</kbd>, <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (Win), <kbd>Cmd</kbd> + <kbd>Enter</kbd> (macOS) | Opens the inline text editor of the focused item. Works as an alternative to double-clicking. Applicable only to items with editable text. |
| <kbd>Shift</kbd> + <kbd>Enter</kbd> | Inserts a line break (`\n`) while keeping the editor open. |
| <kbd>Delete</kbd> (<kbd>Del</kbd>), <kbd>Backspace</kbd> | Deletes the character at the cursor position. Does not delete the element itself. |
| <kbd>Enter</kbd> | Confirms the current text and closes the editor. Because the editor applies changes dynamically as you type, pressing Enter marks a successful completion of editing. Focus returns to the edited item, and from a line title to its line. |
| <kbd>Escape</kbd> | Discards all unsaved changes and closes the editor, restoring the element's text to the value it had before editing began. Focus returns to the edited item, and from a line title to its line. |
