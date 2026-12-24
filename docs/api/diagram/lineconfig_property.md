---
sidebar_label: lineConfig
title: lineConfig Property
description: You can learn about the lineConfig property in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# lineConfig

### Description

@short: Optional. An object with default configuration for the connector lines

### Usage

~~~jsx
lineConfig?: {
    lineType?: "dash" | "line",
    lineGap?: number,
    connectType?: "elbow" | "straight" | "curved", // the "curved" type is used only in the mindmap mode
    lineRouting?: "avoidShapes" | "simple", // works only in the default mode
    lineSides?: "auto" | "sticky" // works only in the default mode
};
~~~

### Parameters

The `lineConfig` object contains the following parameters:

- `lineType` - (optional) the default type of a connector line. The value is applied, if the line object doesn't contain the `"type"` property
- `lineGap` - (optional) sets the distance to the right-angled bend of a connector line
- `connectType` - (optional) sets the connection type of the lines: `"elbow"` | `"straight"` | `"curved"` (the `"curved"` type is used only in the mindmap Diagram mode). The value is applied, if the line object doesn't contain the `"connectType"` property
- `lineRouting` - (optional) defines how elbow lines are laid out:
    - `"avoidShapes"` - (default) a line that would cross a shape goes around it. Lines also avoid running over each other, and the lines that start from the same shape share one trunk
    - `"simple"` - a line keeps the path with a single turn and may cross other shapes, as in the versions before v6.2
- `lineSides` - (optional) defines how a line end without the [`fromSide` or `toSide`](lines/configuration_properties.md#properties-specific-for-the-default-mode) property works:
    - `"auto"` - (default) the end works as an `"auto"` end: the diagram picks the best side of the shape on every render, so the line follows the shapes when they move
    - `"sticky"` - the diagram picks the side once and writes it into the line, as in the versions before v6.2

:::info
The values of the `lineType` and `connectType` settings will be applied, if the line object doesn't contain the identical ones.
:::

:::note
The `lineRouting` and `lineSides` parameters work only in the default mode of Diagram. In the PERT mode, the lines keep the path with a single turn, and their sides are picked once.
:::

### Default config

~~~jsx
lineConfig: {
    lineType: "line",
    lineGap: 10,
    lineRouting: "avoidShapes",
    lineSides: "auto"
}
~~~

The `connectType` parameter has the following default values:

- `"elbow"` - for the default and org chart Diagram modes
- `"curved"` - for the mindmap Diagram mode (this type is used only in the mindmap Diagram mode)

### Example

~~~jsx {3-9}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    lineConfig: {
        lineType: "dash",
        lineGap: 50,
        connectType: "elbow",
        lineRouting: "avoidShapes",
        lineSides: "auto"
    },
    // other config parameters
});
~~~

The result of applying the `lineGap` property is shown in the image below:

![](/img/linegap_config.png)

**Related sample**: [Diagram. Default mode. Activity diagram](https://snippet.dhtmlx.com/a9t2z2dt)

**Change log**:

- The `lineRouting` and `lineSides` parameters are added in v6.2
- The `connectType` parameter is added in v6.1
- The `lineGap` parameter is added in v5.0 (check the [Migration article](migration.md#42---50))
- Added in v4.2

**Related articles**:

- [Setting connections between shapes](/lines/#setting-connections-between-shapes)
- [Routing lines around shapes](/lines/#routing-lines-around-shapes)
- [Fixed and automatic line ends](/lines/#fixed-and-automatic-line-ends)
