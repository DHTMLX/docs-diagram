---
sidebar_label: connectionPoints
title: connectionPoints Property of Editor
description: You can learn about the connectionPoints property of editor in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# connectionPoints

### Description

@short: Optional. Enables/disables an ability to connect shapes using connection controls

:::info
The `connectionPoints` property works only the `default` mode.
:::

### Usage

~~~jsx
connectionPoints?: boolean;
~~~

### Default config

~~~jsx
connectionPoints: true
~~~

### Example

~~~jsx {3}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default", // only "default"
    connectionPoints: false, // true by default
    // other configurations
});
~~~

A line end dropped on a connection point is fixed on that side of the shape. A line end dropped on the body of a shape is automatic: it moves to the best side of the shape when the shapes move.

While the end of a line is dragged, the editor shows the connection points of all shapes, and the end snaps to the nearest connection point when the pointer comes close to it.

**Change log**: Added in v6.0

**Related article**: [Connecting shapes in Diagram Editor](/lines/#connecting-shapes-in-diagram-editor)
