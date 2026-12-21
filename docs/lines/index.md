---
sidebar_label: Lines
title: Lines
description: You can learn about Lines in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# Lines

## Overview

The look and feel of the lines which connect shapes is defined by the mode you initialize a diagram in: [default](#lines-in-the-default-mode), [org chart](#lines-in-the-org-chart-mode), [mindmap](#lines-in-the-mindmap-mode) or [PERT](#links-in-the-pert-mode).

### Lines in the default mode

In the default mode of Diagram, various shapes can be connected by ["straight" (by default) or "elbow"](lines/configuration_properties.md) lines in the necessary sequence to make up a scheme of a particular process.

Elbow lines [go around the shapes](#routing-lines-around-shapes) in their way, and their ends can [follow the shapes automatically](#fixed-and-automatic-line-ends) when the shapes move.

To add text to a line in the default mode of Diagram/Diagram Editor, use the `text` property of the [lineTitle](/line_titles/) object.

<iframe src="https://snippet.dhtmlx.com/e6zm6wh1?mode=result" frameborder="0" class="snippet_iframe" width="100%" height="650"></iframe>

### Lines in the org chart mode

The org chart mode of Diagram represents an organizational chart that contains a set of shapes connected by ["elbow" lines](lines/configuration_properties.md) in a hierarchical order.

<iframe src="https://snippet.dhtmlx.com/98tzmzpg?mode=result" frameborder="0" class="snippet_iframe" width="100%" height="650"></iframe>

You can define the vertical direction of connecting shapes for the parent shape via the `dir: "vertical"` configuration attribute of the shape object.

### Lines in the mindmap mode

The mindmap mode of Diagram is used to render one more kind of a hierarchical diagram. The shapes are connected by ["curved" lines](lines/configuration_properties.md) and arranged around a central shape.

<iframe src="https://snippet.dhtmlx.com/lo1vm0e8?mode=result" frameborder="0" class="snippet_iframe" width="100%" height="650"></iframe>

The mode is useful when you need to represent a core topic or idea surrounded by the branches of the subtopics.

The arrangement of child shapes relative to the root shape is defined automatically by the main algorithm.
To change the default direction of the child shapes, use the [`typeConfig`](api/diagram/typeconfig_property.md) configuration property on initialization of the diagram.

### Links in the PERT mode

The PERT mode of Diagram is intended for rendering sequences of tasks and projects, and connections between them. The `"task"`, `"milestone"` and `"project"` types of shapes are connected by the [`"links"` connectors](lines/configuration_properties.md#properties-specific-for-links-in-the-pert-mode).

<iframe src="https://snippet.dhtmlx.com/4h5fi7xd?mode=result" frameborder="0" class="snippet_iframe" width="100%" height="650"></iframe>


## Setting connections between shapes

To connect shapes in Diagram, you can use one of the following two ways:

- **using line objects**

You need to specify separate objects that will describe the logic of connecting shapes. For example:

~~~jsx
const data = [
    // shapes
    { id: "1", text: "Chairman & CEO" },
    { id: "2", text: "Manager" },
    { id: "3", text: "Technical Director" },
    { id: "4", text: "Manager" },
    { id: "5", text: "Technical Director" },
    // connectors
    { "id": "1-2", "from": "1", "to": "2", "type": "dash" },
    { "id": "1-3", "from": "1", "to": "3", "type": "dash" },
    { "id": "1-4", "from": "1", "to": "4", "type": "line" },
    { "id": "1-5", "from": "1", "to": "5", "type": "line" }
];
~~~

The `type` property in the line object lets you set an individual type for each line.

:::note
See [the full list of configuration properties of a line object](lines/configuration_properties.md).
:::

- **using the `"parent"` attribute**

:::note
This way does not work in the default mode of Diagram/Diagram Editor.
:::

You can specify the `parent` property in the configuration object of the shape and set the id of its parent shape as the value:

~~~jsx
const data = [
    // shapes
    { id: "1", text: "Chairman & CEO" },
    { id: "2", text: "Manager", parent: "1" },
    { id: "3", text: "Technical Director", parent: "1" },
    { id: "4", text: "Manager", parent: "1" },
    { id: "5", text: "Technical Director", parent: "1" }
];
~~~

In this case, all the connectors will have the same type.

### Setting the default line type

You can set a common type for all the connector lines of the diagram via the `lineType` parameter of the [`lineConfig`](api/diagram/lineconfig_property.md) property of the diagram config object:

~~~jsx
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    lineConfig: {
        lineType: "dash" // "dash" | "line"
    }
});
diagram.data.parse(data);
~~~

The value of the `lineType` parameter is applied, if the [line object](lines/configuration_properties.md) doesn't contain the `type` property.

### Setting the connection type of the line

You can specify the connection type for lines of the diagram via the `connectType` parameter of the [`lineConfig`](api/diagram/lineconfig_property.md) property of the diagram config object. It provides the following types:

- `"elbow"` (the default type for the default and org chart Diagram modes)
- `"straight"`
- `"curved"` (the default type for the mindmap Diagram mode). Note that the `"curved"` type of the connector line is used only in the mindmap Diagram mode

~~~jsx
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    lineConfig: {
        connectType: "straight" // "elbow" | "straight" for the default mode
    }
});
diagram.data.parse(data);
~~~

The value of the `connectType` parameter is applied, if the [line object](lines/configuration_properties.md) doesn't contain the `connectType` property.

## Routing lines around shapes

In the default mode of Diagram, an elbow line that would cross a shape goes around it. While searching for a path, the diagram also keeps a line from running over other lines and crossing them, and leads the lines that start from the same shape through one shared trunk. The path is rebuilt each time the shapes move, so the diagram stays readable while you change it.

:::caution TODO: screenshot
Two shapes connected by an elbow line, with a third shape placed between them. The line leaves the first shape, goes around the shape in the middle and enters the second shape. Save as `/img/lines/routing_around_shapes.png`.
:::

The routing is enabled by default. To keep the path with a single turn, as in the versions before v6.2, set the `lineRouting` parameter of the [`lineConfig`](api/diagram/lineconfig_property.md) property to `"simple"`:

~~~jsx {4}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    lineConfig: {
        lineRouting: "simple" // "avoidShapes" by default
    }
});
diagram.data.parse(data);
~~~

:::note
The routing doesn't change the path of lines with `connectType: "straight"`, lines attached to rotated shapes and lines with [custom points](lines/configuration_properties.md#properties-specific-for-the-default-mode).
:::

## Fixed and automatic line ends

In the default mode of Diagram, each end of a line is either fixed or automatic:

- a **fixed** end has a side in the `fromSide` or `toSide` property of the [line object](lines/configuration_properties.md#properties-specific-for-the-default-mode), for example, `"right"`. The line always leaves or enters the shape on this side
- an **automatic** end has the `"auto"` value. The diagram picks the side that gives the shortest path with the fewest bends, and picks it again whenever the shapes move. The picked side isn't written into the data, so the line is saved with `"auto"`

~~~jsx {6,8}
const data = [
    { id: "a", x: 0, y: 0, text: "A" },
    { id: "b", x: 300, y: 200, text: "B" },
    { id: "c", x: 0, y: 400, text: "C" },
    // both ends are automatic
    { id: "a-b", type: "line", from: "a", to: "b", fromSide: "auto", toSide: "auto" },
    // the start is fixed on the left side, the end is automatic
    { id: "b-c", type: "line", from: "b", to: "c", fromSide: "left", toSide: "auto" }
];
~~~

A line end without the `fromSide` or `toSide` property works as an automatic end, and the line data stays without a side. To keep the behavior of the versions before v6.2, where the diagram picks the side once and writes it into the line, set the `lineSides` parameter of the [`lineConfig`](api/diagram/lineconfig_property.md) property to `"sticky"`:

~~~jsx {4}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    lineConfig: {
        lineSides: "sticky" // "auto" by default
    }
});
diagram.data.parse(data);
~~~

:::info
A line with an automatic end builds its whole path automatically, so its [custom points](lines/configuration_properties.md#properties-specific-for-the-default-mode) aren't used. Fix both ends of the line to shape it by custom points.
:::

## Connecting shapes in Diagram Editor

In the default mode of Diagram Editor, the place where you drop the end of a line defines the kind of the end:

- drop the end on a **connection point** to fix it on that side of the shape
- drop the end on the **body of a shape** to make it automatic. The whole shape is highlighted while the end is over it

:::caution TODO: screenshot
The editor while the end of a new line is dragged over the middle of a shape: the whole shape is outlined, no connection point is highlighted. Save as `/img/lines/connect_to_shape_body.png`.
:::

While you drag the end of a new or an existing line, the editor shows the connection points of all shapes, and the end snaps to the nearest connection point when the pointer comes close to it. The line is drawn the way it will look after the drop, so you can see its path before you release the pointer. The line is connected only on the drop:

- a new line is added to the diagram only if you drop its end on a shape. If you drop it on an empty place, no line is added
- an existing line keeps its connection if you drop its end on an empty place

:::caution TODO: screenshot
The editor while the end of an existing line is dragged near a shape: the connection points of all shapes are shown, the end has snapped to the nearest connection point and the line is drawn around a shape in its way. Save as `/img/lines/drag_line_end.png`.
:::

:::tip
In large diagrams, you can draw the dragged line as a straight segment from its other end to the pointer. Set the [`lineEndPreview`](api/diagram_editor/editor/config/lineendpreview_property.md) property to `"straight"` for that.
:::

### Line end handles

The handles at the ends of a selected line show the state of each end:

- a **green hollow** handle marks an automatic end that can be moved
- a **green filled** handle marks an end fixed on a side of the shape that can be moved
- a **red** handle marks a [locked](#locking-line-ends) end. It can't be moved, and the pointer turns into the *not-allowed* cursor over it

:::caution TODO: screenshot
A selected line with a fixed start (green filled handle) and a locked automatic end (red handle). Save as `/img/lines/line_end_handles.png`.
:::

You can also set the ends of a selected line in the Editbar via the [**Line ends**](api/diagram_editor/editbar/complex_controls/lineends.md) control. A new side rebuilds the path of the line.

When you drag a bend of a line to shape it manually, the automatic ends of the line are fixed on the sides they have at this moment, so the line keeps the shape you give it. To let the editor lay the line out again, set both ends to **Auto** in the Editbar.

Each drag of a line end or a bend is a single step in the history of changes, so one **Undo** returns the whole line to the state before the drag.

:::note
If the `lineSides` parameter of the [`lineConfig`](api/diagram_editor/editor/config/lineconfig_property.md) property is set to `"sticky"`, a line end can be connected only by dropping it on a connection point.
:::

### Locking line ends

To keep an end of a line attached to its shape, lock it via the `fromLocked` or `toLocked` property of the [line object](lines/configuration_properties.md#properties-specific-for-the-default-mode):

~~~jsx {8}
const data = [
    { id: "a", x: 0, y: 0, text: "A" },
    { id: "b", x: 300, y: 200, text: "B" },
    {
        id: "a-b", type: "line",
        from: "a", to: "b",
        fromSide: "right", toSide: "auto",
        fromLocked: true // the start of the line can't be moved in the editor
    }
];
~~~

A locked end can't be dragged to another shape or connection point, and its side can't be changed in the Editbar. The end still follows its shape when the shape moves, and the diagram still picks the best side for a locked automatic end.

Users can lock and unlock the ends of a selected line via the pin buttons of the [**Line ends**](api/diagram_editor/editbar/complex_controls/lineends.md) control in the Editbar.
