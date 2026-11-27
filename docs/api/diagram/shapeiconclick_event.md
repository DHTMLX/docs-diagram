---
sidebar_label: shapeIconClick
title: shapeIconClick Event
description: You can learn about the shapeIconClick event in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# shapeIconClick

### Description

@short: Fires on clicking an icon of the shape toolbar or choosing its command in the item actions menu

### Usage

~~~jsx
"shapeIconClick": (
    id: string,
    event: MouseEvent | null
) => void;
~~~

### Parameters

The callback of the event is called with the following parameters:

- `id` - the id of the icon. A command from the [`items`](api/diagram/toolbar_property.md) of the icon comes as `"<icon id>/<command id>"`
- `event` - a native HTML event object: `MouseEvent` for a click on the icon or on a command of the item actions menu (`Shift+F10`, the context-menu key or `Alt+Enter` on a focused item), also when `Enter` or `Space` chooses the command; `null` when the command runs by its key text inside the open menu

### Example

~~~jsx {23-39}
// initializing Diagram
const diagram = new dhx.Diagram("diagram_container", {
    select: true,
    // setting a toolbar with buttons for items
    toolbar: [
        {
            id: "add",
            content: "<i class='dxi dxi-plus-box'>"
        },
        {
            id: "download",
            content: "<i class='dxi dxi-download'></i>"
        },
        {
            id: "remove",
            content: "<i class='dxi dxi-delete-outline'>"
        }
    ]
});
// loading data
diagram.data.parse(data);

diagram.events.on("shapeIconClick", function (action) {
    const selectedId = diagram.selection.getItem().id;
    switch(action) {
        case "download":
            diagram.export.pdf();
            break;
        case "remove":
            diagram.data.remove(selectedId);
            break;
        case "add":
            diagram.data.add({
                text: "New shape",
                parent: selectedId,
            });
            break;
    }
});
~~~

**Change log**: Firing for the commands of the item actions menu, the ids of nested commands and the `null` value of `event` are added in v6.2

**Related article**: [Event handling](guides/event_handling.md)

**Related sample**: [Diagram. Configuration. Shape toolbar](https://snippet.dhtmlx.com/4if395hd)
