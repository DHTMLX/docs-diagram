---
sidebar_label: ariaLabel
title: ariaLabel Property
description: You can learn about the ariaLabel property in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# ariaLabel

### Description

@short: Optional. Sets the accessible name of the diagram

Screen readers announce the name when focus enters the diagram, so two diagrams on one page can be told apart. Without the property, the name comes from the locale and depends on the diagram type: "Flowchart", "Org chart", "Mind map" or "PERT chart" (the `aria_flowchart`, `aria_orgChart`, `aria_mindMap` and `aria_pertChart` keys).

### Usage

~~~jsx
ariaLabel?: string;
~~~

### Example

~~~jsx {3}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    ariaLabel: "Sales process"
});
~~~

**Change log**: Added in v6.2

**Related article**: [Localization](guides/localization.md)
