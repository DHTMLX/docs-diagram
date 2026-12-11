---
sidebar_label: ariaLabel
title: ariaLabel Property of Editor
description: You can learn about the ariaLabel property of editor in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# ariaLabel

### Description

@short: Optional. Sets the accessible name of the editor

The name becomes the name of the diagram in the grid area and is added to the names of the toolbar, the shapebar and the editbar, for example "Editor commands, Order process". Screen readers can then tell two editors on one page apart.

Without the property, the grid area is named by the diagram type ("Flowchart", "Org chart", "Mind map"), and the toolbar, the shapebar and the editbar by their locale names: "Editor commands", "Shapes" and "Properties".

The grid area reads the name when the editor is created. After a change of `editor.config.ariaLabel`, call [`paint()`](api/diagram_editor/editor/methods/paint_method.md) to rename the toolbar and the shapebar; the editbar takes the new name at the next selection.

### Usage

~~~jsx
ariaLabel?: string;
~~~

### Example

~~~jsx {3}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    ariaLabel: "Order process"
});
~~~

**Change log**: Added in v6.2

**Related article**: [Localization](guides/localization.md)
