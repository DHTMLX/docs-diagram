---
sidebar_label: items
title: items Property of Toolbar
description: You can learn about the items property of Toolbar in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# items

### Description

@short: Optional. An array with controls displayed on Toolbar of Diagram Editor

### Usage

~~~jsx
items?: (object | string)[];
~~~

### Configuring items via strings

The `items` property allows you to specify [**Service elements**](guides/diagram_editor/toolbar.md#service-elements) as an array of strings:

~~~jsx
items: [ "file", "edit", "view", "arrange", "spacer", "scale" ];
~~~

The full list of service elements you can see [here](guides/diagram_editor/toolbar.md#service-elements).

### Configuring items via objects

The `items` property allows you to specify [**Service elements**](guides/diagram_editor/toolbar.md#service-elements) and [**Base elements**](guides/diagram_editor/toolbar.md#base-elements) as an array of objects:

~~~jsx
items: [
    {
        type: string,
        id?: string,
        value?: string,
        hotkey?: string,
        icon?: string,
        hidden?: boolean,
        disabled?: boolean,
        css?: string | string[],
        items?: (string | object)[],
        checkIcon?: (editor: object) => string,
        isChecked?: (editor: object) => boolean,
        handler?: (editor: object, event: Event) => void
    }, {...}
];
~~~

#### Parameters

For all [**service elements**](guides/diagram_editor/toolbar.md#service-elements), excluding `separator` / `spacer` / `scale`, you can specify an object with the following parameters:

- `type` - (required) - the type of a service element. The full list of service element types you can see [here](guides/diagram_editor/toolbar.md)
- `id` - (optional) - the ID of a service element. By default, the ID of a service element includes `$` and the `type` of the service element: `$file`
- `value` - (optional) - the label of a service element
- `hotkey` - (optional) - the hot key combination label of a service element
- `icon` - (optional) - the css class of a service element icon
- `hidden` - (optional) - hides a service element
- `disabled` - (optional) - disables a service element
- `css` - (optional) - applies a custom css class to a service element
- `items` - (optional) - defines the structure of the child elements
- `checkIcon` - (optional) - the handler that returns the icon css class. It is called with the following argument:
    - `editor` - the Diagram Editor object
- `isChecked` - (optional) - the handler that returns whether a toggle item is on. It is called with the following argument:
    - `editor` - the Diagram Editor object

  The toolbar calls it when the editor is created, when a menu opens and after a click on an item with `isChecked` or `checkIcon`. In a menu, the item shows the check icon and exposes `aria-checked`: an item without `group` is a `menuitemcheckbox`, an item with `group` is a `menuitemradio`. At the top level of the toolbar, the item shows the pressed style and exposes `aria-pressed`. The `handler` of the item changes the state that `isChecked` returns. `checkIcon` changes only the icon
- `handler` - (optional) - the handler that runs when the `click` or `inputChange` events occurs. It is called with the following arguments:
    - `editor` - the Diagram Editor object
    - `event` - a [native event](https://developer.mozilla.org/en-US/docs/Web/API/Event)

### Example 1

The example below shows how to configure Toolbar items via strings:

~~~jsx {10-14}
// Configuring items via strings
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        // toolbar: true, // displays default Toolbar
        // or configure Toolbar via object
        toolbar: {
            css: "custom_css",
            navigationType: "pointer",
            items: [
                "file",
                "spacer",
                "scale"
            ]
        }
    }
});
~~~

### Example 2

The example below shows how to configure Toolbar items via objects:

~~~jsx {7-38}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        toolbar: {
            css: "custom_css",
            navigationType: "pointer",
            items: [
                {
                    type: "file",
                    items: [
                        "importJson",
                        {
                            type: "exportJson",
                            value: "Export to JSON"
                        },
                        {
                            id: "custom_id_1",
                            type: "menuItem",
                            value: "Server export",
                            icon: "dxi dxi-vault",
                            items: [
                                "exportPdf",
                                {
                                    id: "custom_id_2",
                                    type: "menuItem",
                                    value: "PNG",
                                    handler: editor => {
                                        editor.diagram.export.png();
                                        // custom logic here
                                    }
                                }
                            ]
                        }
                    ]
                },
                "spacer",
                "scale"
            ]
        }
    }
});
~~~

**Change log**:

- Added in v6.0
- The `isChecked` parameter is added in v6.2

**Related article**:  [Toolbar configuration](guides/diagram_editor/toolbar.md)

**Related sample**: [Diagram Editor. Default mode. Customization of toolbar. Added search by shapes ](https://snippet.dhtmlx.com/846cz71r)
