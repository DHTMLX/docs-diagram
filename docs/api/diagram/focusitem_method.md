---
sidebar_label: focusItem()
title: focusItem Method
description: You can learn about the focusItem method in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# focusItem()

### Description

@short: Moves keyboard focus to the specified item

Focus moves after the next redraw, and the item becomes the tab stop of the diagram. If focus has moved elsewhere before the redraw, it stays there. The method doesn't expand collapsed groups, branches or mind map sides and doesn't fire events, so an item that isn't drawn doesn't receive focus.

In the editor, call the method on `editor.diagram`.

### Usage

~~~jsx
focusItem(id: string | number): void;
~~~

### Parameters

- `id` - (required) the ID of the item

### Example

~~~jsx {7}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default"
});

document.querySelector("#add").addEventListener("click", () => {
    const id = editor.diagram.data.add({ type: "rectangle", text: "New step", x: 100, y: 100 });
    editor.diagram.focusItem(id);
});
~~~

**Change log**: Added in v6.2

**Related article**: [Manipulating items](guides/manipulating_items.md#adding-an-item)
