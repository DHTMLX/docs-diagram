---
sidebar_label: autoplacement
title: autoplacement Property of Editor
description: You can learn about the autoplacement property of editor in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# autoplacement

### Description

@short: Optional. An object with configuration settings for auto-placement of shapes

:::info
The `autoplacement` property works only in the default mode of the editor and only for shapes. It does not work if you use groups or swimlanes.
:::

### Usage

~~~ts
autoplacement?: {
    mode?: "direct" | "edges", // "direct" by default
    graphPadding?: number, // 200 by default
    placeMode?: "orthogonal" | "radial", // "orthogonal" by default
    itemPadding?: number, // 20 by default
    levelPadding?: number // 20 by default
};
~~~

### Parameters

The `autoplacement` object has the following parameters:

- `mode` - (optional) the mode of connecting shapes, `"direct"` (by default) or `"edges"`
- `graphPadding` - (optional) sets the distance between unconnected diagrams, *200* by default
- `placeMode` - (optional) sets the mode of placement of shapes, `"orthogonal"` (by default) or `"radial"`
- `itemPadding` - (optional) minimal padding between items (the minimal value is *1*), *20* by default
- `levelPadding` - (optional) minimal padding between hierarchy levels (the minimal value is *1*), *20* by default

### Default config

~~~jsx
autoplacement: {
    mode: "direct",
    graphPadding: 200,
    placeMode: "orthogonal",
    itemPadding: 20,
    levelPadding: 20
}
~~~

### Example

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    autoplacement: {
        placeMode: "radial",
        mode: "direct",
        itemPadding: 10,
        levelPadding: 10,
        graphPadding: 100
    }
});

editor.parse(data);
~~~

## Modes of connecting shapes

### "direct" mode

Connector lines with no arrows are aligned "from center to center". They are straight and diagonal. Autoplacement sets `connectType: "straight"` for all lines.

![](/img/direct_mode.png)

### "edges" mode

Connector lines are aligned "from side to side". A straight line with both ends at the centers of shapes, for example, after the `"direct"` mode, becomes an elbow line. Other lines keep their `connectType`.

:::info
To add arrows to the lines, specify `forwardArrow: "filled"` or `backArrow: "filled"` in the configuration of a [line object](lines/configuration_properties.md).
:::

The connector lines in the `"edges"` mode can be:

- either straight (if you set the `connectType: "straight"` property of a [line object](lines/configuration_properties.md))

![](/img/edges_straight_mode.png)

- or 90-degree curved (if you set the `connectType: "elbow"` property of a [line object](lines/configuration_properties.md))

![](/img/edges_mode.png)

## Modes of placement of shapes

### "orthogonal" mode

Shapes are arranged along vertical and horizontal lines

- `"orthogonal"` arrangement with lines in the `"direct"` mode

![](/img/direct_ortogonal.png)

- `"orthogonal"` arrangement with lines in the `"edges"` mode

![](/img/edges_ortogonal.png)

### "radial" mode

Shapes are arranged on imaginary circles relative to the central shape, i.e. the shape with the most connections

- `"radial"` arrangement with lines in the `"direct"` mode

![](/img/direct_radial.png)

- `"radial"` arrangement with lines in the `"edges"` mode

![](/img/edges_radial.png)

**Change log**:

- The `itemPadding` and `levelPadding` parameters are added in v6.1.3
- The `placeMode` parameter is added in v5.0
- The `autoplacement` property is added in v3.0

**Related sample**: [Diagram editor. Default mode. Radial auto layout algorithm](https://snippet.dhtmlx.com/f0cespbk)
