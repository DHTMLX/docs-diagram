---
sidebar_label: lineConfig
title: lineConfig Property
description: You can learn about the lineConfig property in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# lineConfig

### Description

@short: Optional. An object with default configuration for the connector lines

:::info
The `lineType`, `lineDirection` and `arrowsHidden` settings will be applied to the new connector lines which are added via the editor.
:::

### Usage

~~~jsx
lineConfig?: {
    lineType?: "dash" | "line",
    lineDirection?: "backArrow" | "forwardArrow",
    arrowsHidden?: boolean,
    lineGap?: number,
    connectType?: "elbow" | "straight" | "curved", // the "curved" type is used only in the mindmap mode
    lineRouting?: "avoidShapes" | "simple",
    lineSides?: "auto" | "sticky"
};
~~~

### Parameters

The `lineConfig` object contains the following parameters:

- `lineType` - (optional) the default type of the new connector lines. The value is applied, if the line object doesn't contain the `"type"` property
- `lineDirection` - (optional) the direction of the new connector lines
- `arrowsHidden` - (optional) defines whether the arrows of the new connector lines should be hidden
- `lineGap` - (optional) sets the distance to the right-angled bend of a connector line
- `connectType` - (optional) sets the connection type of the lines: `"elbow"` | `"straight"` | `"curved"` (the `"curved"` type is used only in the mindmap Diagram mode). The value is applied, if the line object doesn't contain the `"connectType"` property
- `lineRouting` - (optional) defines how elbow lines are laid out:
    - `"avoidShapes"` - (default) a line that would cross a shape goes around it. Lines also avoid running over each other, and the lines that start from the same shape share one trunk
    - `"simple"` - a line keeps the path with a single turn and may cross other shapes, as in the versions before v6.2
- `lineSides` - (optional) defines how a line end without a side works:
    - `"auto"` - (default) the editor picks the best side of the shape on every render. A line end dropped on the body of a shape also gets the `"auto"` side
    - `"sticky"` - the editor picks the side once and writes it into the line, as in the versions before v6.2. A line end can be connected only by dropping it on a connection point

:::note
The `lineDirection`, `arrowsHidden`, `lineGap`, `lineRouting` and `lineSides` parameters work only in the default mode of the editor (*type: `"default"`*)
:::

### Default config

~~~jsx
lineConfig: {
    lineType:"line",
    lineDirection: "forwardArrow",
    arrowsHidden: false,
    lineGap: 10,
    lineRouting: "avoidShapes",
    lineSides: "auto"
}
~~~

The `connectType` parameter has the following default values:

- `"elbow"` - for the default and org chart modes
- `"curved"` - for the mindmap mode (this type is used only in the mindmap mode)

### Example

~~~jsx {2-8}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    lineConfig: {
        lineType: "dash",
        lineDirection: "backArrow",
        arrowsHidden: true,
        lineGap: 50
    },
    // other config parameters
});
~~~

The result of applying the `lineGap` property is shown in the image below:

![](/img/linegap_config.png)

**Change log**:

- The `lineRouting` and `lineSides` parameters are added in v6.2
- The `connectType` parameter is added in v6.1
- The `lineGap` parameter is added in v5.0 (check the [Migration article](migration.md#42---50))
- Added in v4.2

**Related sample**: [Diagram editor. Setting the default line (connector) type. Try connecting shape A to shape B](https://snippet.dhtmlx.com/22abzn5m)

**Related articles**:

- [Connecting shapes in Diagram Editor](/lines/#connecting-shapes-in-diagram-editor)
- [Routing lines around shapes](/lines/#routing-lines-around-shapes)
- [Fixed and automatic line ends](/lines/#fixed-and-automatic-line-ends)
