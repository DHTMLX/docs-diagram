---
sidebar_label: toolbar
title: toolbar Property
description: You can learn about the toolbar property in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# toolbar

### Description

@short: Optional. An array of icon objects which sets a toolbar with buttons for items

### Usage

~~~jsx
toolbar?: [
    {
        id: string,
        content: string,
        check?: function,
        css?: function,
        tooltip?: string | function,
        items?: function,
        hotkey?: string | function
    },
    {...} // other icon objects
];
~~~

### Parameters

The `toolbar` array includes a set of icon objects. Each icon object can have the following parameters:

- `id` - (required) the id of the icon
- `content` - (required) the content of the icon. It can contain an HTML element with the name of the icon class
- `check` - (optional) checks whether the icon should be applied to the item. The function takes an item object and returns *true*, if the icon will be rendered for this item
- `css` - (optional) the function which returns the name(s) of CSS class(es) that should be applied to the item
- `tooltip` - (optional) a tooltip which appears on hovering over the icon. The text is also the accessible name of the icon and its label in the item actions menu, so set it for every icon. A function is called each time the text is used and returns the text, so the text can follow a later `setLocale()` call
- `items` - (optional) a function that returns the commands the item actions menu shows as a submenu of the icon. The menu opens on `Shift+F10`, the context-menu key or `Alt+Enter` on a focused item. The function is called with the item object each time the menu opens for one item, and returns an array of Suite Menu item objects (`id`, `value`, `icon`, `hotkey`, `type: "separator"`). With several selected items or an empty array, the icon is an ordinary command. A chosen command fires the [`shapeIconClick`](api/diagram/shapeiconclick_event.md) event with the `"<icon id>/<command id>"` id, and a command from the `items` of a command adds its own id in the same way, at any depth. A click on the icon fires the event with the icon id
- `hotkey` - (optional) the key text that the item actions menu shows beside the command. A function is called each time the menu opens. The diagram doesn't bind the key, so bind it in your code. Inside the open menu, the key text of a command at the first level of the menu, such as `"Ctrl+D"`, also runs the command

### Example

~~~jsx
const diagram = new dhx.Diagram("diagram_container", {
    type: "org",
    select: true,
    // setting a toolbar with buttons for items
    toolbar: [
        {
            id: "add",
            content: "<i class='dxi dxi-plus-box'>",
            check: item => !item.assistant && !item.partner,
            tooltip: "Add new shape"
        },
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

~~~jsx title="Adding a submenu to the item actions menu"
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    select: true,
    toolbar: [
        {
            id: "status",
            content: "<i class='dxi dxi-flag'></i>",
            tooltip: "Status",
            items: item => [
                { id: "approved", value: "Approved" },
                { id: "rejected", value: "Rejected" }
            ]
        }
    ]
});

diagram.events.on("shapeIconClick", id => {
    if (id === "status/approved") {
        // mark the selected shape as approved
    }
});
~~~

~~~jsx title="Showing a key text in the item actions menu"
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    select: true,
    toolbar: [
        {
            id: "duplicate",
            content: "<i class='dxi dxi-copy'></i>",
            tooltip: "Duplicate",
            hotkey: "Ctrl+D" // shown beside the command in the item actions menu
        }
    ]
});

const duplicate = () => {
    const item = diagram.selection.getItem();
    if (item) {
        diagram.data.add({ type: item.type, text: item.text, x: item.x + 20, y: item.y + 20 });
    }
};

diagram.events.on("shapeIconClick", id => {
    if (id === "duplicate") duplicate();
});

// the diagram doesn't bind the key, so bind it in your code
document.getElementById("diagram_container").addEventListener("keydown", event => {
    if (event.ctrlKey && event.key === "d") {
        event.preventDefault();
        duplicate();
    }
});
~~~

**Change log**:

- The `tooltip` parameter is added in v5.0
- The `items` and `hotkey` parameters and the function value of `tooltip` are added in v6.2

**Related articles**:

- [Setting toolbar for shapes](guides/diagram/configuration.md#setting-toolbar-for-shapes)
- [Default icons](https://docs.dhtmlx.com/suite/helpers/icon/)

**Related sample**: [Diagram. Configuration. Shape toolbar](https://snippet.dhtmlx.com/4if395hd)
