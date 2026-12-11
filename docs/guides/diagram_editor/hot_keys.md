---
sidebar_label: Hotkeys
title: Editor Guides - Hotkey List
description: You can learn about the Hotkeys of editor in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# Hotkey list

In this section you will find a set of standard hotkeys you can use while creating a diagram in the editor, descriptions of the actions performed by these hotkeys and key string parameters for those hotkeys that can be overridden. Apply the [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) property for managing keyboard hotkeys within the editor.

| Hotkey combination             | Description                                          | Parameter key string    |
|--------------------------------|------------------------------------------------------|-------------------------|
| `Alt+1`                        | Shows/hides Shapebar (default mode only)             | `"alt+1"`               |
| `Alt+2`                        | Shows/hides Editbar                                  | `"alt+2"`               |
| `Alt+3`                        | Shows/hides Grid Area                                | `"alt+3"`               |
| `Ctrl+Z` (Win), `CMD+Z` (macOS)| Reverts the latest action                            | `"ctrl+z"`              |
| `Ctrl+Shift+Z` (Win), `CMD+Shift+Z` (macOS)| Returns to the canceled action           | `"ctrl+shift+z"`        |
| `Ctrl+D` (Win), `CMD+D` (macOS)| Duplicates a selected element (default mode only)    | `"ctrl+d"`              |
| `Ctrl+C` (Win), `CMD+C` (macOS)| Copies a selected element (default mode only)        | `"ctrl+c"`              |
| `Ctrl+V` (Win), `CMD+V` (macOS)| Pastes a selected element (default mode only)        | `"ctrl+v"`              |
| `Ctrl+Alt+C` (Win), `CMD+Alt+C` (macOS)| Copies the style of the selected item (applicable for elements of one essence)| `"alt+ctrl+c"`       |
| `Ctrl+Alt+V` (Win), `CMD+Alt+V` (macOS)| Applies a copied style to the selected item (applicable for elements of one essence)| `"alt+ctrl+v"` |
| `Ctrl+A` (Win), `CMD+A` (macOS)| Selects all items                                    | `"ctrl+a"`              |
| `Ctrl+Shift+A` (Win), `CMD+Shift+A` (macOS)| Unselects all selected items             | `"ctrl+shift+a"`        |
| `Escape`                       | Unselects all selected items; focus stays on the item | `"escape"`              |
| `Shift+Left Click`             | Adds an item to the list of selected items           | (Not directly a `hotkeys` parameter key) |
| `Alt+Left Click`               | Unselects the selected item                          | (Not directly a `hotkeys` parameter key) |
| `Delete` (`Del`), `Backspace`  | Deletes the selected items                           | `"delete"`, `"backspace"` |
| `Arrow-Left`, `Arrow-Right`, `Arrow-Up`, `Arrow-Down`| Moves the selected items by one grid step. With nothing selected, the key keeps its browser action | `"arrowLeft"`, `"arrowRight"`, `"arrowUp"`, `"arrowDown"` |
| `Shift+Arrow-Left`, `Shift+Arrow-Right`, `Shift+Arrow-Up`, `Shift+Arrow-Down` | Moves the selected items by ten grid steps | `"shift+arrowLeft"`, `"shift+arrowRight"`, `"shift+arrowUp"`, `"shift+arrowDown"` |
| `Alt+Shift+Arrow-Left`, `Alt+Shift+Arrow-Right`, `Alt+Shift+Arrow-Up`, `Alt+Shift+Arrow-Down` | Connects the focused shape to the nearest shape in that direction; focus and selection move to that shape (default mode only, with [connection points](api/diagram_editor/editor/config/connectionpoints_property.md) on) | `"alt+shift+arrowLeft"`, `"alt+shift+arrowRight"`, `"alt+shift+arrowUp"`, `"alt+shift+arrowDown"` |
| `Ctrl+Mousewheel` (Win), `CMD+Mousewheel` (macOS)| Increases/decreases the scale value | (Not directly a `hotkeys` parameter key) |

## Navigation and selection keys

The following keys move focus and the selection in the editor. They don't depend on the [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) property and work with `hotkeys: false`.

`Tab` and `Shift+Tab` move focus between the toolbar, the shapebar, the grid area and the editbar. The toolbar, the shapebar and the grid area are one tab stop each; in the editbar, `Tab` moves through its fields.

The keys of the diagram without the editor, such as `Home` and `End`, are described in the [Keyboard navigation](accessibility.md#keyboard-navigation) section of the Accessibility guide.

### Grid area

In the grid area, the selection follows keyboard focus: the newly focused item becomes the selected item.

| Hotkey | Description |
|--------|-------------|
| `Ctrl+Arrow` (Win), `CMD+Arrow` (macOS) | Moves focus to the next item in that direction. In the default mode, focus moves to the nearest shape or line inside the same group or swimlane, and leaves the container at its edge. In the org chart mode, `Arrow-Up` and `Arrow-Down` move to the previous and next visible card; `Arrow-Right` expands a card or moves to its first child; `Arrow-Left` collapses a card or moves to its parent. In the mindmap mode, `Arrow-Up` and `Arrow-Down` move to the previous and next sibling topic on the same side, in the order they are drawn; the arrow pointing away from the root expands a topic or moves to its first child, and the arrow pointing toward the root collapses a topic or moves to its parent |
| `Ctrl+Shift+Arrow` (Win), `CMD+Shift+Arrow` (macOS) | Moves focus as `Ctrl+Arrow` does and adds the newly focused item to the selection |
| `Enter` | Expands a collapsed item. Otherwise moves focus into a group or swimlane, or to the first child of a card or topic |
| `Shift+Enter` | Collapses an expanded item. Otherwise moves focus to the group or swimlane that holds the item, or to its parent card or topic |
| `Space` | Makes the focused item the only selected item |
| `Shift+Space` | Adds the focused item to the selection |
| `F2`, `Ctrl+Enter` (Win), `CMD+Enter` (macOS) | Opens the [inline text editor](guides/inline_editing.md) of the focused item |
| `Shift+F10`, the context-menu key, `Alt+Enter` (Win), `Option+Return` (macOS) | Opens the item actions menu of the focused item: the commands of its toolbar |

### Shapebar

| Hotkey | Description |
|--------|-------------|
| `Arrow-Up`, `Arrow-Down` | Moves focus to the previous or next section header or shape |
| `Home`, `End` | Moves focus to the first or last button |
| `Enter`, `Space` | On a section header, collapses or expands the section. On a shape, adds the shape to the middle of the visible grid area; the new shape gets focus and is selected |

### Toolbar

| Hotkey | Description |
|--------|-------------|
| `Arrow-Left`, `Arrow-Right`, `Home`, `End` | Moves focus between the toolbar items, including the zoom buttons |
| `Enter`, `Space` | Opens the menu of an item and moves focus to its first command, or activates a button |
| `Arrow-Down` | Opens the menu of an item and moves focus to its first command |
| `Arrow-Up` | Opens the menu of an item and moves focus to its last command |
| `Escape` | Closes the menu and returns focus to its item |

## Inline text editor shortcuts

The following hotkeys are available when the [inline text editor](guides/inline_editing.md) is active. They cannot be configured via the `hotkeys` property.

| Hotkey | Description |
|--------|-------------|
| `F2`, `Ctrl+Enter` (Win), `CMD+Enter` (macOS) | Opens the inline text editor of the focused item. Works as an alternative to double-clicking. Applicable only to items with editable text. |
| `Shift+Enter` | Inserts a line break (`\n`) while keeping the editor open. |
| `Delete` (`Del`), `Backspace` | Deletes the character at the cursor position. Does not delete the element itself. |
| `Enter` | Confirms the current text and closes the editor. Because the editor applies changes dynamically as you type, pressing Enter marks a successful completion of editing. Focus returns to the edited item, and from a line title to its line. |
| `Escape` | Discards all unsaved changes and closes the editor, restoring the element's text to the value it had before editing began. Focus returns to the edited item, and from a line title to its line. |
