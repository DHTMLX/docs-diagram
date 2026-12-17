---
sidebar_label: Line ends
title: Editbar Complex Controls - Line ends
description: You can explore the Line ends control of Editbar in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Suite.
---

# Line ends

@short: The complex control for displaying and managing the sides of shapes that the ends of a connector are attached to

:::caution TODO: screenshot
The **Line ends** control in the Editbar of a selected line: the "Line ends" label and two lists side by side, the start side set to **Right** and the end side set to **Auto**. Save as `/img/editbar-complex-controls/lineends.png` (300 px wide, as the other controls) and insert it here with `<img src={useBaseUrl('/img/editbar-complex-controls/lineends.png')} alt="Line ends control" width='300'/>`.
:::

:::info
The **Line ends** control is available only for the `line` element in the *default* mode of the Diagram editor.
:::

The control contains two lists: for the start and for the end of a line. Each list offers the following options:

- **Auto** - the editor picks the best side of the shape on every render, so the end of the line follows the shape when it moves
- **Top**, **Right**, **Bottom**, **Left** - the end of the line is fixed on the selected side of the shape
- **Center** - shown only for a line end that already has the `"center"` side

Selecting an option sets the `fromSide` or `toSide` property of the [line object](lines/configuration_properties.md#properties-specific-for-the-default-mode) and rebuilds the path of the line, so the custom points of the line are removed.

## Usage

~~~jsx
{
    type: "lineEnds",

    hidden?: boolean, // false by default
    disabled?: boolean, // false by default

    css?: string,
    width?: string | number | "content", // "content" by default
    height?: string | number | "content", // "content" by default
    padding?: string | number, // "0 16px" by default

    label?: string, // "Line ends" by default
    labelAlignment?: "left" | "right" | "center", // "left" by default
    align?: "start" | "center" | "end" | "between" | "around" | "evenly", // "between" by default
    compact?: boolean, // false by default

    // Service properties
    $properties?: object
}
~~~

## Description

### Basic properties

- `type` - (required) the type of a control. Set it to `"lineEnds"`
- `hidden` - (optional) defines whether the control is hidden. *false* by default
- `disabled` - (optional) defines whether the control is enabled (*false*) or disabled (*true*). *false* by default
- `css` - (optional) adds style classes to the control
- `width` - (optional) the width of the control. `"content"` by default
- `height` - (optional) the height of the control. `"content"` by default
- `padding` - (optional) sets the padding for the content inside the control group. *"0 16px"* by default
- `label` - (optional) specifies a label for the control. *"Line ends"* by default
- `labelAlignment` - (optional) defines the position of the label. `"left"` by default
- `align` - (optional) sets the alignment of controls inside the control group. `"between"` by default
- `compact` - (optional) specifies the compact mode, removes indents and frame. *false* by default

### Service properties

- `$properties` - (optional) allows you to override values of [basic controls](api/diagram_editor/editbar/basic_controls_overview.md) within a complex control. You can configure the following elements of the **Line ends** control based on the basic controls:
    - `fromSide` - ([combo](api/diagram_editor/editbar/basic_controls/combo.md)) sets the side of the shape that the line starts from
    - `toSide` - ([combo](api/diagram_editor/editbar/basic_controls/combo.md)) sets the side of the shape that the line ends at

## Example

~~~jsx {6-14}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $line: [
                    {
                        type: "lineEnds",
                        label: "Connection sides",
                        $properties: {
                            toSide: { disabled: true }
                        }
                    }
                ]
            }
        }
    }
});
~~~

**Change log**: Added in v6.2

**Related article**: [Connecting shapes in Diagram Editor](/lines/#connecting-shapes-in-diagram-editor)
