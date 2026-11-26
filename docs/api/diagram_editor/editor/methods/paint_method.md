---
sidebar_label: paint()
title: paint Method of Editor
description: You can learn about the paint method of editor in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# paint()

### Description

@short: Repaints the editor

The method also repaints the shapebar and reads the texts of the toolbar and the shapebar from the current locale, so the editor follows a `setLocale()` call made after it is created.

### Usage

~~~jsx
paint(): void;
~~~

### Example

~~~jsx {4}
const editor = new dhx.DiagramEditor("editor_container");
editor.parse(data);

editor.paint();
~~~

**Change log**: Repainting the shapebar and reading the current locale are added in v6.2

**Related article**: [Localization](guides/localization.md)
