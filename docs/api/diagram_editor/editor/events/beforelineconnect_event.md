---
sidebar_label: beforeLineConnect
title: beforeLineConnect Event of Editor
description: You can learn about the beforeLineConnect event of editor in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# beforeLineConnect

### Description

@short: Fires before an end of a line is connected to a shape

:::info
The event works only in the default mode of Diagram Editor.
:::

### Usage

~~~jsx
"beforeLineConnect": ({
    id: string | number,
    isNew: boolean,
    end: "from" | "to",
    shapeId: string | number,
    side?: string,
    from: string | number,
    fromSide?: string,
    to?: string | number,
    toSide?: string,
    previousShapeId?: string | number,
    previousSide?: string,
    event?: MouseEvent | KeyboardEvent
}) => boolean | void;
~~~

### Parameters

The callback of the event is called with an object with the following parameters:

  - `id` - the id of the line. A new line gets this id when it is added
  - `isNew` - `true` for a new line, `false` for an existing one
  - `end` - the end of the line that is being connected: `"from"` for the start, `"to"` for the end
  - `shapeId` - the id of the shape the end is being connected to. It is the same as `from` or `to`, depending on `end`
  - `side` - (optional) the side of the shape the end is being connected to: `"top"`, `"right"`, `"bottom"`, `"left"`, `"center"` or `"auto"`. The `"auto"` value means that the diagram picks the side itself. The parameter isn't set when the `lineSides` parameter of the [`lineConfig`](api/diagram_editor/editor/config/lineconfig_property.md) property is `"sticky"` and the diagram picks the side
  - `from` - the id of the shape at the start of the line
  - `fromSide` - (optional) the side of the shape at the start of the line, the same values as for `side`
  - `to` - (optional) the id of the shape at the end of the line. It isn't set when a new line starts from a connection point
  - `toSide` - (optional) the side of the shape at the end of the line, the same values as for `side`
  - `previousShapeId` - (optional) the id of the shape the end was connected to. It is set only for an existing line
  - `previousSide` - (optional) the side of the shape the end was connected to. It is set only for an existing line
  - `event` - (optional) the pointer or keyboard event that connects the line. It isn't set while the end of a line is dragged and when a side is chosen in the Editbar

The `from`, `fromSide`, `to` and `toSide` parameters describe the line as it will be after the connection.

### Returns

The callback returns `false` to forbid the connection; otherwise, `true`

### Details

The event fires when:

- a connection point of a shape is pressed to start a new line. The object has no `to` and `toSide` parameters. If the callback returns `false`, the line isn't started
- the end of a new or an existing line is dragged to a connection point or to the body of a shape. The event fires once each time the end comes to a new place, and fires again when the end comes back. A forbidden connection point doesn't attract the end, and a forbidden shape isn't highlighted. If the end is dropped where the connection is forbidden, a new line isn't added and an existing line keeps its ends
- two shapes are connected via the `"connect"` control of the toolbar of a shape or from the keyboard. If the callback returns `false`, the line isn't added
- a side is chosen in the [**Line ends**](api/diagram_editor/editbar/complex_controls/lineends.md) control of the Editbar. If the callback returns `false`, the control returns to the previous side

The event doesn't fire when lines are added or changed via the data API, by undo and redo, or when data is loaded.

:::info
For handling the inner Diagram Editor events you can use the `on()` method.
:::

### Example

~~~jsx {6-14}
// initializing Diagram Editor
const editor = new dhx.DiagramEditor("editor_container");
// loading data
editor.parse(data);

// forbidding connections to the center point of shapes
editor.events.on("beforeLineConnect", ({ side }) => {
    if (side === "center") return false;
});

// forbidding lines that end at the shapes with the custom "closed" property
editor.events.on("beforeLineConnect", ({ end, shapeId }) => {
    if (end === "to" && editor.diagram.data.getItem(shapeId).closed) return false;
});
~~~

**Change log**: Added in v6.2

**Related API**:

- [`afterLineConnect`](api/diagram_editor/editor/events/afterlineconnect_event.md)

**Related article**: [Restricting connections](/lines/#restricting-connections)

:::caution TODO: related sample
Add the **Related sample** link to the line connect events sample after it is published on snippet.dhtmlx.com.
:::
