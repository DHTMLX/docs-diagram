---
sidebar_label: lineEndPreview
title: lineEndPreview Property of Editor
description: Use the lineEndPreview property of the DHTMLX Diagram Editor to draw a line in its final look or as a straight segment while its end is dragged.
---

# lineEndPreview

### Description

@short: Optional. Defines how a line is drawn while one of its ends is dragged

:::info
The `lineEndPreview` property works only in the `default` mode.
:::

### Usage

~~~jsx
lineEndPreview?: "final" | "straight";
~~~

### Parameters

- `"final"` - (default) the line is drawn the way it will look after the drop: with its connection type and, when the end is over a shape, with its path around the other shapes
- `"straight"` - the line is drawn as a straight segment from its other end to the pointer. Use this value for large diagrams

### Default config

~~~jsx
lineEndPreview: "final"
~~~

### Example

~~~jsx {3}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default", // only "default"
    lineEndPreview: "straight", // "final" by default
    // other configurations
});
~~~

The property applies both to a new line drawn from a connection point and to the end of an existing line dragged to another shape. In both cases, the line is connected only on the drop.

**Change log**: Added in v6.2

**Related article**: [Connecting shapes in Diagram Editor](/lines/#connecting-shapes-in-diagram-editor)
