---
sidebar_label: shapeToolbar
title: shapeToolbar Property of Editor
description: You can learn about the shapeToolbar property of editor in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# shapeToolbar

### Description

@short: Optional. Defines which controls should be shown in the personal toolbar of diagram items

### Usage

~~~jsx
shapeToolbar?: boolean | array;
~~~

### Parameters

As an array, the `shapeToolbar` property can include:

- a *boolean* value - to show/hide the default toolbar
- string values with the names of the toolbar controls. The sequence the values are put in the array defines the order the controls will be displayed in the toolbar. A value that isn't a control of the current mode is skipped. Each control is shown only for the items listed next to it. The available values are:
    - in the default mode:
        - `"copy"` - shapes, groups and swimlanes, except for items inside a group or a swimlane
        - `"connect"` - shapes, when [connection points](api/diagram_editor/editor/config/connectionpoints_property.md) are on
        - `"remove"` - any item, except for a line with a selected point
        - `"removePoint"` - a line with a selected point
        - `"addLineTitle"` - a line without a selected point
        - `"lineTitleAutoPositionEnable"`, `"lineTitleAutoPositionDisable"` - a line title with the auto position off or on
        - `"addRowLast"`, `"addColumnLast"` - swimlanes
        - `"alignHorizontalLeft"`, `"alignHorizontalCenter"`, `"alignHorizontalRight"`, `"alignHorizontalDistribute"`, `"alignVerticalTop"`, `"alignVerticalMiddle"`, `"alignVerticalBottom"`, `"alignVerticalDistribute"` - several selected items
    - in the org chart mode:
        - `"add"` - shapes, except for assistants and partners
        - `"menu"` - shapes, except for assistants and partners. Opens the menu of the shape: Add partner, Add assistant, Align children vertically or horizontally (for a shape with children) and Delete (for any shape except the root one)
        - `"remove"` - assistants, partners and several selected items
    - in the mindmap mode:
        - `"add"` - shapes, except for the root one
        - `"addLeft"`, `"addRight"` - the root shape
        - `"remove"` - shapes, except for the root one, and several selected items
- a set of icon objects. Each icon object can have the following properties:
    - `id: string` -  (required) the id of an icon. Note that using the default names of the toolbar controls as ids of new controls is prohibited
    - `content: string` - (required) the content of the icon. It can contain an HTML element with the name of the icon class
    - `check: function` - (optional) checks whether the icon should be applied to the shape. The function takes a shape object and returns *true*, if the icon will be rendered for this shape
    - `css: function` - (optional) the function which returns the name(s) of CSS class(es) that should be applied to the shape
    - `tooltip: string | function` - (optional) a tooltip which appears on hovering over the icon. The text is also the accessible name of the icon and its label in the item actions menu, so set it for every icon. A function is called each time the text is used and returns the text, so the text can follow a later `setLocale()` call
    - `items: function` - (optional) a function that returns the commands the item actions menu shows as a submenu of the icon. The menu opens on `Shift+F10`, the context-menu key or `Alt+Enter` on a focused item. The function is called with the item object each time the menu opens for one item, and returns an array of Suite Menu item objects (`id`, `value`, `icon`, `hotkey`, `type: "separator"`). With several selected items or an empty array, the icon is an ordinary command. A chosen command fires the [`shapeIconClick`](api/diagram/shapeiconclick_event.md) event of the diagram with the `"<icon id>/<command id>"` id, and a command from the `items` of a command adds its own id in the same way, at any depth
    - `hotkey: string | function` - (optional) the key text that the item actions menu shows beside the command. A function is called each time the menu opens. The editor doesn't bind the key, so bind it in your code

In the item actions menu, the built-in `"connect"` control shows `Alt+Shift+Arrow` as its key text while [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) are on, and the Menu control of the org chart mode lists the commands of the card menu as a submenu.

### Example

~~~jsx title="Setting the property as a boolean value"
const editor = new dhx.DiagramEditor("editor_container", {
    type: "org",
    shapeToolbar: false, // true by default
});
~~~

~~~jsx title="Setting the property as an array of icon names or icon objects"
const editor = new dhx.DiagramEditor("editor_container", {
    type: "org",
    shapeToolbar: [
        "add",
        // adding a custom "download" control
        {
            id: "download",
            content: "<i class='dxi dxi-download'></i>",
            tooltip: "Download to PDF"
        },
        {
            id: "remove",
            content: "<i class='dxi dxi-delete-outline'>",
            check: item => item.parent,
            css: () => "dhx_diagram_toolbar__icon--remove",
            tooltip: "Remove"
        }
    ]
});
~~~

### Redefining the default toolbar for certain items

You may need to provide some items with a specific toolbar controls, while other items will have the default one. In this case you should enable the default toolbar by specifying the *true* value in the `shapeToolbar` array and add the necessary icon object that will contain a check function defining what shape the icon will be applied for.

~~~jsx title="Setting the download icon for items with the start type"
const editor = new dhx.DiagramEditor("editor_container", {
    shapeToolbar:
    [
        true,
        {
            id: "download",
            content: "<i class='dxi dxi-download'></i>",
            tooltip: "Download to PDF",
            check: item => item.type === "start"
        }
    ]
});
~~~

**Change log:**

- The `tooltip` parameter of the icon object is added in v5.0
- The `items` and `hotkey` parameters of the icon object and the function value of `tooltip` are added in v6.2

**Related article**: [Grid Area](guides/diagram_editor/grid_area.md#configuring-the-toolbar-of-an-item)

**Relate sample**: [Diagram Editor. Org chart mode. Shape toolbar configuration](https://snippet.dhtmlx.com/b2agwets)
