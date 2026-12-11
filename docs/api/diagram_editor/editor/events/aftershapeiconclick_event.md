---
sidebar_label: afterShapeIconClick
title: afterShapeIconClick Event of Editor
description: You can learn about the afterShapeIconClick event of editor in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# afterShapeIconClick

### Description

@short: Fires after clicking a control in the per-item toolbar

### Usage

~~~jsx
"afterShapeIconClick": (
    iconId: string,
    shape: object
) => void;
~~~

### Parameters

The callback of the event is called with the following parameters:

- `iconId` - the id of the toolbar control: one of the [`shapeToolbar`](api/diagram_editor/editor/config/shapetoolbar_property.md) values of the current mode, or the id of a custom icon. In the org chart mode, a command of the shape menu comes with its own id: `"addPartner"`, `"addAssistant"`, `"vertical"`, `"horizontal"` or `"remove"`
- `shape` - an object with the item configuration. In the default mode, the last selected item, or an array of the items the control acted on when no item stays selected, for example after `"remove"`

:::info
For handling the inner Diagram Editor events you can use the `on()` method.
:::

### Example

~~~jsx {6-11}
// initializing Diagram Editor
const editor = new dhx.DiagramEditor("editor_container");
// loading data
editor.parse(data);

// attaching a handler to the event
editor.events.on("afterShapeIconClick", (iconId, shape) => {
    console.log(`
        You've clicked the ${iconId} toolbar control of the shape ${shape.id}
    `);
});
~~~

**Change log**: Added in v3.1
