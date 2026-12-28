---
sidebar_label: afterLineConnect
title: afterLineConnect Event of Editor
description: You can learn about the afterLineConnect event of editor in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# afterLineConnect

### Description

@short: Fires after an end of a line is connected to a shape

:::info
The event works only in the default mode of Diagram Editor.
:::

### Usage

~~~jsx
"afterLineConnect": ({
    id: string | number,
    isNew: boolean,
    end: "from" | "to",
    shapeId: string | number,
    side?: string,
    from: string | number,
    fromSide?: string,
    to: string | number,
    toSide?: string,
    previousShapeId?: string | number,
    previousSide?: string,
    event?: MouseEvent | KeyboardEvent
}) => void;
~~~

### Parameters

The callback of the event is called with an object with the following parameters:

  - `id` - the id of the line
  - `isNew` - `true` for a new line, `false` for an existing one
  - `end` - the end of the line that has been connected: `"from"` for the start, `"to"` for the end
  - `shapeId` - the id of the shape the end has been connected to. It is the same as `from` or `to`, depending on `end`
  - `side` - (optional) the side of the shape the end has been connected to: `"top"`, `"right"`, `"bottom"`, `"left"`, `"center"` or `"auto"`. The `"auto"` value means that the diagram picks the side itself. The parameter isn't set when the `lineSides` parameter of the [`lineConfig`](api/diagram_editor/editor/config/lineconfig_property.md) property is `"sticky"` and the diagram picks the side
  - `from` - the id of the shape at the start of the line
  - `fromSide` - (optional) the side of the shape at the start of the line, the same values as for `side`
  - `to` - the id of the shape at the end of the line
  - `toSide` - (optional) the side of the shape at the end of the line, the same values as for `side`
  - `previousShapeId` - (optional) the id of the shape the end was connected to. It is set only for an existing line
  - `previousSide` - (optional) the side of the shape the end was connected to. It is set only for an existing line
  - `event` - (optional) the pointer or keyboard event that has connected the line. It isn't set when a side is chosen in the Editbar

### Details

The event fires after a new line is added or after an end of an existing line is connected to another shape or side: by dragging, via the `"connect"` control of the toolbar of a shape, from the keyboard, or in the [**Line ends**](api/diagram_editor/editbar/complex_controls/lineends.md) control of the Editbar.

The event doesn't fire when:

- the connection is forbidden by the [`beforeLineConnect`](api/diagram_editor/editor/events/beforelineconnect_event.md) event
- the end of a line is dropped where it was connected, as nothing changes
- lines are added or changed via the data API, by undo and redo, or when data is loaded

:::info
For handling the inner Diagram Editor events you can use the `on()` method.
:::

### Example

~~~jsx {6-9}
// initializing Diagram Editor
const editor = new dhx.DiagramEditor("editor_container");
// loading data
editor.parse(data);

// attaching a handler to the event
editor.events.on("afterLineConnect", ({ id, end, shapeId, side }) => {
    console.log(`The "${end}" end of the line ${id} is connected to ${shapeId}, side: ${side}`);
});
~~~

**Change log**: Added in v6.2

**Related API**:

- [`beforeLineConnect`](api/diagram_editor/editor/events/beforelineconnect_event.md)

**Related article**: [Restricting connections](/lines/#restricting-connections)

:::caution TODO: related sample
Add the **Related sample** link to the line connect events sample after it is published on snippet.dhtmlx.com.
:::
