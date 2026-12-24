---
sidebar_label: Line properties
title: Line Properties
description: You can learn about the Line properties in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# Line properties

:::note
Specify color values in the HEX format.
:::

## Common properties

### Usage

~~~jsx
const data = [
    // line object
    {
        type: "line" | "dash",
        id?: string | number,
        from?: string | number,
        to?: string | number,
        connectType?: "straight" | "elbow" | "curved",
        strokeWidth?: number, // 2 by default
        stroke?: string
    },
    // more line objects
]
~~~

### Description

Each line object can include the following properties:

- `type` - (required) the type of the connector line: "*line*" or "*dash*"
- `id` - (optional) the id of a connector
- `from` - (optional) the id of the parent shape
- `to` - (optional) the id of the child shape
- `connectType` - (optional) the connection type of the line: ["straight"](/lines/#lines-in-the-default-mode), ["elbow"](/lines/#lines-in-the-org-chart-mode) (the default type in the default/org chart modes), ["curved"](/lines/#lines-in-the-mindmap-mode) (the default type in the mindmap mode)
- `strokeWidth` - (optional) the width of the line, 2 by default
- `stroke` - (optional) the color of the line; "#2198F3" in the default mode, and "#CCC" in the org chart/mindmap modes by default

## Properties specific for the default mode

### Usage

~~~jsx
const data = [
    // line object
    {
        // ... common properties
        forwardArrow?: string, // "filled" by default
        backArrow?: string, // "filled" by default
        fromSide?: "auto" | "top" | "bottom" | "left" | "right" | "center", // "auto" by default
        toSide?: "auto" | "top" | "bottom" | "left" | "right" | "center", // "auto" by default
        fromLocked?: boolean, // false by default
        toLocked?: boolean, // false by default
        cornersRadius?: number,
        customGap?: number,
        points?: [
            { x: number, y: number, custom?: boolean },
            // more point's objects
        ]
    },
    // more line objects
]
~~~

### Description

When preparing a data set for lines to load into the diagram in the default mode, you can add the following properties to the configuration object of a line:

- `forwardArrow` - (optional) sets a forward arrow connector and defines the type of the arrow (`"filled"` by default)
- `backArrow` - (optional) sets a back arrow connector and defines the type of the arrow (`"filled"` by default)
- `fromSide` - (optional) the side of the shape that the line starts from. The possible values are:
    - `"auto"` - (default) the diagram picks the side that gives the shortest path with the fewest bends, and picks it again whenever the shapes move
    - `"top"`, `"bottom"`, `"left"`, `"right"` - the line always leaves the shape on the specified side
    - `"center"` - the line is attached to the center of the shape

    If the property isn't set, the start of the line works as `"auto"`. To make the diagram pick a missing side only once and write it into the line, set the `lineSides` parameter of [`lineConfig`](api/diagram/lineconfig_property.md) to `"sticky"`
- `toSide` - (optional) the side of the shape that the line ends at. The possible values are:
    - `"auto"` - (default) the diagram picks the side that gives the shortest path with the fewest bends, and picks it again whenever the shapes move
    - `"top"`, `"bottom"`, `"left"`, `"right"` - the line always enters the shape on the specified side
    - `"center"` - the line is attached to the center of the shape

    If the property isn't set, the end of the line works as `"auto"`. To make the diagram pick a missing side only once and write it into the line, set the `lineSides` parameter of [`lineConfig`](api/diagram/lineconfig_property.md) to `"sticky"`
- `fromLocked` - (optional) defines whether the start of the line is locked in the editor, *false* by default. A locked start can't be dragged to another shape or connection point, and its side can't be changed in the Editbar. The start still follows its shape. Check [Locking line ends](/lines/#locking-line-ends) for details
- `toLocked` - (optional) defines whether the end of the line is locked in the editor, *false* by default. A locked end can't be dragged to another shape or connection point, and its side can't be changed in the Editbar. The end still follows its shape. Check [Locking line ends](/lines/#locking-line-ends) for details
- `cornersRadius` - (optional) the radius of rounding corners of a connector
- `customGap` - (optional) sets the distance from the shape to the right-angled bend of a connector line
- `points` - (optional) sets an array with point's objects for a line. Each object contains the following properties:
    - `x` - (required) the x coordinate of the point
    - `y` - (required) the y coordinate of the point
    - `custom` - (optional) defines whether the point is fixed. If *true*, the position of the point can be changed only after interaction with it. Custom points are used when both ends of the line have fixed sides: a line with an `"auto"` end builds its path automatically

:::info
The diagram doesn't write the picked side into a line end with the `"auto"` value. The [`serialize()`](api/data_collection/serialize_method.md) method returns such an end the same way it was loaded: with `"auto"` or without a side. Check [Fixed and automatic line ends](/lines/#fixed-and-automatic-line-ends) for details.
:::

### Example

~~~jsx
const data = [
    // configuring shapes
    { "id": 1, "x": 200, "y": 0, "text": "Start", "type": "start" },
    { "id": 2, "x": 200, "y": 320, "text": "Call Client and \n set-up Appointment", "type": "process" },
    { "id": 3, "x": 500, "y": 480, "text": "Send a Reminder", "type": "process" },
    // configuring lines
    {
        "type": "line",
        "stroke": "#0AB169",
        "connectType": "straight",
        "from": 1,
        "to": 2,
        "fromSide": "bottom",
        "toSide": "top",
        "forwardArrow": "filled"
    },
    {
        "type": "line",
        "from": 2,
        "to": 3,
        "fromSide": "right", // the start of the line is fixed on the right side
        "toSide": "auto", // the end of the line moves to the best side of the shape
        "forwardArrow": "filled"
    }
];
~~~

## Properties specific for links in the PERT mode

### Usage

~~~jsx
const dataset = {
    data: [...], // an array of shapes (tasks, milestones, projects)
    links: [
        // link object
        {
            id?: string | number,
            source: string | number,
            target: string | number
        },
        // more link objects
    ]
}
~~~

### Description

When preparing a data set for links to load into the diagram in the PERT mode, you can add the following properties to the configuration object of a link:

- `id` - (optional) the id of a link connector
- `source` - (required) the id of a task that the link will start from
- `target` - (required) the id of a task that the link will end with

:::info important
Note that only the links of the `type: "0"` ("finish" -> "start") are supported in the PERT Diagram. All other [types of links used in the DHTMLX Gantt chart](https://docs.dhtmlx.com/gantt/desktop__link_properties.html) will also be processed as `type: "0"`.
:::

:::tip
Pay attention that since the ids of items in the data collection of Diagram must be unique, the `$link` prefix is added to the existing id of a link on loading data or adding a new link.

For example:

~~~jsx
{
    data: [...],
    links: [
        { id: "1" }, // will be available in the diagram as "$link:1"
    ]
}

// diagram.data.getItem("$link:1");
~~~
:::

### Example

~~~jsx {11-16}
const dataset = {
    data: [
        // configuring a project shape
        { id: "1", text: "Project #1", type: "project", parent: null },
        // configuring task shapes
        { id: "1.1", text: "Task #1", parent: "1", type: "task", start_date: new Date(2026, 0, 1), duration: 10 },
        { id: "1.2", text: "Task #2", parent: "1", type: "task", start_date: new Date(2026, 0, 1), duration: 10 },
        { id: "2.1", text: "Task #3", parent: null, type: "task", start_date: new Date(2026, 0, 1), duration: 10 },
        { id: "2.2", text: "Task #4", parent: null, type: "task", start_date: new Date(2026, 0, 1), duration: 10 }
    ],
    links: [
        // configuring links objects
        { id: "line-1", source: "1.1", target: "1.2" },
        { id: "line-2", source: "1.2", target: "2.1" },
        { id: "line-3", source: "2.1", target: "2.2" }
    ]
};
~~~

**Change log**:

- The `fromLocked` and `toLocked` properties of the `line` object were added in v6.2
- The `"auto"` value of the `fromSide` and `toSide` properties of the `line` object was added in v6.2
- The `links` type of connectors used in the PERT mode of Diagram was added in v6.1
- The `title` property of the `line` object was deprecated in v6.0

**Related article**: [Configuring lines](/lines/)
