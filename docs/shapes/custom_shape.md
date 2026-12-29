---
sidebar_label: Custom shape
title: Custom Shape
description: You can learn about the Custom Shape in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# Custom shape

If the default shapes don't meet your needs, you can create a custom shape.

Let's imagine you want to create a new `networkCard` shape that renders an image, text, and an IP address.

<iframe src="https://snippet.dhtmlx.com/u1xqyo9w?mode=result" frameborder="0" class="snippet_iframe" width="100%" height="650"></iframe>

To do that, you need to take the following steps:

1\. Apply the [`addShape()`](api/diagram/addshape_method.md) method to add a unique name for your shape (*"networkCard"* in our case) and provide a template for it:

~~~jsx
diagram.addShape("networkCard", {
    template: ({ img, text, ip }) => (`
        <section class="dhx-diagram-demo_network-card">
            <img src="${img}" alt="${text}"></img>
            <span>${text}</span>
            <span>${ip}</span>
        </section>
    `),
    // the default configuration for the shapes with type:"networkCard"
    defaults: {
        width: 160,
        height: 160,
        img: path.network + "desktop.svg",
        text: "Network Card",
        ip: "138.68.41.78"
    }
});
~~~

The `defaults` attribute is used to define the default configuration of a `"networkCard"` shape. The values of the specified properties can be changed in the configuration objects of separate shapes if needed.

2\. Use the unique name of the shape as a value of the `type` attribute inside the shape object while preparing a data set for loading into the diagram.

:::note
The data object of a custom shape can contain any [configuration properties](shapes/configuration_properties.md) including custom ones.
:::

~~~jsx
const networkDiagram = [
    {
        "id": 1,
        "type": "networkCard",
        "x": 0,
        "y": 380,
        // change the default values of the text and ip attributes
        "text": "Remote expert desktop",
        "ip": "192.168.32.2" // a custom property
    },
    // more options
]
~~~

To change the default values of the *text* and *ip* properties, we've specified the same properties with the new values in the configuration object of a shape.
Thus, the *"Network Card"* text value will be replaced with the *"Remote expert desktop"* one and the *"138.68.41.78"* ip value will be replaced with *"192.168.32.2"*.

## Outline of a custom shape

A line can be [attached to the center of a shape](/lines/#lines-connected-to-the-center-of-a-shape). Such a line is drawn from the outline of the shape, so its arrow stays visible. By default, the outline of a custom shape is its rectangle. If the shape looks like a circle, a diamond or another figure, set its outline via the `outline` attribute of the [`addShape()`](api/diagram/addshape_method.md) method, and the lines will start and end at the visible border of the shape.

The `outline` attribute takes one of the following values:

- **the name of a flow chart shape**. The custom shape takes the outline of this shape at its own size:

~~~jsx {4}
diagram.addShape("avatar", {
    template: ({ text }) => `<div class="avatar">${text}</div>`,
    defaults: { width: 100, height: 100, text: "AB" },
    outline: "circle"
});
~~~

The available names are: `"circle"`, `"rectangle"`, `"triangle"`, `"start"`, `"end"`, `"process"`, `"output"`, `"decision"`, `"display"`, `"document"`, `"data"`, `"database"`, `"internal"`, `"offline"`, `"delay"`, `"page"`, `"input"`, `"operation"`, `"punchcard"`, `"subroutine"`, `"comment"`, `"storage"`, `"extract"`, `"collate"`, `"or"`, `"junction"`, `"keyring"`, `"tape"`, `"preparation"`, `"endpoint"`, `"roll"`.

- **a function** that takes the configuration object of the shape as a parameter and returns the outline as SVG path data:

~~~jsx {4-5}
diagram.addShape("choice", {
    template: ({ text }) => `<div class="choice">${text}</div>`,
    defaults: { width: 160, height: 100, text: "Choice" },
    outline: ({ width, height }) =>
        `M ${width / 2} 0 L ${width} ${height / 2} L ${width / 2} ${height} L 0 ${height / 2} Z`
});
~~~

The path returned by the function follows these rules:

- the coordinates are relative to the top-left corner of the shape, so the path fits between (0, 0) and (`width`, `height`). Don't apply the rotation of the shape: the diagram rotates the outline together with the shape
- the path can contain the `M`, `L`, `H`, `V`, `C`, `S`, `Q`, `T`, `A` and `Z` commands and their relative forms
- the outline is the area that the path fills: each subpath is closed, and a point inside any subpath is inside the shape

The function is called while the diagram is rendered, only for the shapes that have a line attached to their center, and no more than once per shape in each render. Keep the function fast and free of side effects.

If the name is unknown, or the function returns an empty string or a path that can't be read, the outline is the rectangle of the shape.

## Event handlers for custom shapes

You may need to add handlers to the events that occur when the user interacts with custom shapes. It can be done by adding event handlers to HTML elements of the template of a shape via the `eventHandlers` attribute of the [`addShape()`](api/diagram/addshape_method.md) method.

In the example below, a context menu will be opened after the user clicks on the icon with the `toggle_container` class:

<iframe src="https://snippet.dhtmlx.com/8fubjmlz?mode=js" frameborder="0" class="snippet_iframe" width="100%" height="550"></iframe>

The `eventHandlers` object includes a set of *key:value* pairs, where:

- *key* - the name of the event. Note that the `'on'` prefix is used at the beginning of the event name (onclick, onmouseover).
- *value* - an object that contains a *key:value* pair, where *key* is the css class name that the handler will be applied to and *value* is a function that takes two parameters:
	- `event` - an event object
	- `shape` - the shape object

*We recommend that you use different CSS classes for different custom shapes.*
