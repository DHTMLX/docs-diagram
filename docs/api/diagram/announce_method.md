---
sidebar_label: announce()
title: announce Method
description: You can learn about the announce method in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# announce()

### Description

@short: Sends a message to the live region of the diagram, so that a screen reader announces it

Use it for a change that doesn't move focus. The live region is a visually hidden element with `role="status"`, `aria-live="polite"` and `aria-atomic="true"`, placed after the diagram root. It isn't included in the PDF and PNG export.

Messages sent within 100 ms of each other replace each other, and only the last one is announced. A message equal to the previous one is announced again. An empty string clears the region.

The diagram announces the commands of the swimlane row and column menus, and the editor announces its own commands. Data changed through the API isn't announced.

### Usage

~~~jsx
announce(message: string): void;
~~~

### Parameters

- `message` - (required) the text to announce. An empty string clears the region

### Example

~~~jsx {6}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default"
});
diagram.data.parse(data);

diagram.announce("Layout updated");
~~~

**Change log**: Added in v6.2

**Related article**: [Localization](guides/localization.md#announcements)
