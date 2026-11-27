---
sidebar_label: Accessibility
title: Accessibility
description: You can learn about accessibility in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# Accessibility in DHTMLX Diagram

DHTMLX Diagram and Diagram Editor work with a keyboard, a screen reader, screen magnification and high-contrast themes. The diagram exposes its shapes as a list or a tree, with names, shape types, connections and states. One roving focus moves over the items with the arrow keys. The editor adds named regions, keyboard and single-pointer alternatives to dragging, and announcements of the changes that focus does not show. WAI-ARIA output is part of the rendered markup and needs no option.

:::info Target conformance
DHTMLX Diagram is designed to meet **WCAG 2.2 Level AA**, **Section 508** of the U.S. Rehabilitation Act, and **EN 301 549** (the technical baseline of the European Accessibility Act). Because WCAG 2.2 AA also satisfies ADA and Section 508 expectations, a single conformance target covers the major regulatory requirements.

Conformance is reported criterion by criterion. The detailed **Accessibility Conformance Report (VPAT® 2.5)** is available: [Accessibility Conformance Report](accessibility_conformance_report.md).
:::

## At a glance

| Area | Support |
| ---- | ------- |
| Keyboard operation | Diagram: the arrow keys, `Home` / `End`, `Enter` / `Shift+Enter` and `F2`, and with selection on, `Space` and the item actions menu. Editor: focus and selection with `Ctrl`+arrow keys, moving with the arrow keys, connecting with `Alt+Shift`+arrow keys, adding shapes from the shapebar with `Enter`, and the toolbar, the shapebar and the editbar from the keyboard |
| WAI-ARIA semantics | A `listbox` of `option` shapes in the default and PERT modes, a `tree` of `treeitem` shapes in the org chart and mindmap modes, named `group`s for groups, projects and swimlanes, and named editor regions; always rendered |
| Focus model | The diagram is one tab stop with a roving focus over its items. In the editor, the toolbar, the shapebar and the grid area are one tab stop each, and `Tab` moves through the editbar fields |
| Screen readers | Tested with NVDA and Firefox on Windows |
| Status announcements | A polite live region per diagram (`role="status"`) and the public [`announce()`](api/diagram/announce_method.md) method |
| Visual accessibility | The `contrast-light` and `contrast-dark` themes meet AA contrast for text and non-text parts; a 2 px focus ring in every theme |
| Zoom and text resize | Text scales with browser zoom to 200%, the diagram scrolls in both directions, and WCAG text-spacing overrides keep text readable |
| Localization | Every name and message a screen reader hears comes from the `aria_*` locale keys |
| Standards | WCAG 2.2 AA, Section 508, EN 301 549 |

Use this page to verify the component against your own accessibility checklist, and to learn how to configure the diagram and the editor for an accessible deployment.

<!-- TODO: link to the live Accessibility sample here, in the form:
     To try it hands-on, see the live [Accessibility sample](<snippet url>). -->

## Scope

This guide covers:

- the **diagram** in every mode: default (flowchart), PERT, org chart and mindmap, with its shapes, lines and line titles, groups, PERT projects and swimlanes
- the **toolbar of an item** and the item actions menu that opens it from the keyboard
- **Diagram Editor**: the toolbar, the shapebar, the grid area, the editbar and the inline text editor
- the keyboard model that connects these parts.

As with any embeddable component, the accessibility of the final page also depends on the host application (see [Host-page responsibilities](#host-page-responsibilities)).

## Setting up an accessible diagram {#recommendedconfiguration}

The diagram ships accessible by default: WAI-ARIA output and keyboard navigation are always on, and in the editor the [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md), the [connection points](api/diagram_editor/editor/config/connectionpoints_property.md) and the editbar are on by default. For a deployment that meets WCAG 2.2 AA, select an AA-contrast theme. The recommended configuration is:

~~~jsx
// 1. WAI-ARIA output and keyboard navigation are always on - no action needed
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    ariaLabel: "Order process", // the diagram type name ("Flowchart") by default
    select: true // Space selects the focused shape; the selection is exposed as aria-selected
});
diagram.data.parse(data);

// 2. Select an AA-conformant theme
dhx.setTheme("contrast-light"); // or "contrast-dark"
~~~

The same applies to the editor. Its [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) names the grid area and is added to the names of the toolbar, the shapebar and the editbar, so two editors on one page can be told apart:

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    ariaLabel: "Order process" // toolbar: "Editor commands, Order process"
});
editor.parse(data);

dhx.setTheme("contrast-light"); // or "contrast-dark"
~~~

You can also apply the theme through the `data-dhx-theme` attribute of the container or of the root element. Editor users can switch it in **View → Theme** of the editor toolbar. See [Built-in themes](guides/themes/themes.md) for all the options.

Keep the editbar shown (`view.editbar`, *true* by default, see [`view`](api/diagram_editor/editor/config/view_property.md)). Its fields set the position, size and angle of an item. That's the single-pointer and keyboard alternative to the resize grips and the rotate handle.

### Naming your own content {#namingcontent}

The built-in parts are named from the locale. The parts you add are named by what you give them:

- **Icons of the toolbar of an item.** Set `tooltip` on every icon of the diagram [`toolbar`](api/diagram/toolbar_property.md) and of the editor [`shapeToolbar`](api/diagram_editor/editor/config/shapetoolbar_property.md): the text is the accessible name of the icon button and its label in the item actions menu. `items` gives an icon a submenu in that menu, and `hotkey` shows the key text you bind in your own code.
- **Custom shapes.** A [custom shape](shapes/custom_shape.md) with `text` is named by it; otherwise it is named by the text its template draws. Images and colors in a template are your content (see [Host-page responsibilities](#host-page-responsibilities)).
- **Custom editbar fields.** A control with a visible `label` is named by it; set `ariaLabel` for a control without one, for example a toggle with an icon only. See the basic controls of the editbar, such as [Input](api/diagram_editor/editbar/basic_controls/input.md), [Toggle](api/diagram_editor/editbar/basic_controls/toggle.md) and [ToggleGroup](api/diagram_editor/editbar/basic_controls/togglegroup.md), and the [`ariaLabel`](https://docs.dhtmlx.com/suite/form/api/form_arialabel_config/) property of Suite Form.
- **Custom toggles of the editor toolbar.** Give the item `isChecked` (see [`items`](api/diagram_editor/toolbar/config/items_property.md)): in a menu the item exposes `aria-checked`, at the top level of the toolbar `aria-pressed`.
- **Items your code adds.** Call [`focusItem()`](api/diagram/focusitem_method.md) to move keyboard focus to the new item, as the shapebar does.
- **Changes your code makes.** Report them with [`announce()`](api/diagram/announce_method.md) (see [Announcing dynamic changes](#announcing-dynamic-changes)).

<!-- TODO: live demo iframe for the accessible diagram setup, as:
     <iframe src="https://snippet.dhtmlx.com/<id>?mode=result" frameborder="0" class="snippet_iframe" width="100%" height="600"></iframe> -->

The sections below describe each capability in detail.

## WAI-ARIA attributes

The diagram and the editor add WAI-ARIA roles and attributes to their markup automatically. They're **always rendered** and can't be turned off. The default and PERT modes expose the diagram as a list of shapes, and the org chart and mindmap modes as a tree. Each part gets its own role, name and state, so a screen reader announces it correctly.

### Diagram container

The following table lists the attributes of the item layer, which holds every item of the diagram, and of the two elements the diagram adds next to it:

| Selector | Role / attribute | Purpose |
| -------- | ---------------- | ------- |
| `.dhx_diagram__shape-container` | `role="listbox"` + `aria-roledescription="diagram"` | Default and PERT modes |
| `.dhx_diagram__shape-container` | `role="tree"` | Org chart and mindmap modes |
| `.dhx_diagram__shape-container` | `aria-label` | Accessible name, set through the [`ariaLabel`](api/diagram/arialabel_property.md) property; without it, the name of the diagram type: "Flowchart", "Org chart", "Mind map" or "PERT chart". In the editor, the editor [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) |
| `.dhx_diagram__shape-container` | `aria-multiselectable="true"` | Selection is on: the [`select`](api/diagram/select_property.md) property, and always in the editor |
| `.dhx_diagram__shape-container` | `aria-owns` | In the default mode of the editor: the lines, which screen readers list after the shapes |
| `.dhx_diagram__shape-container` | `tabindex="0"` | Only when the diagram has no items, so focus can still enter it |
| `.dhx_diagram__live-region` | `role="status"` + `aria-live="polite"` + `aria-atomic="true"` | The visually hidden live region, a sibling of the diagram root (see [Announcing dynamic changes](#announcing-dynamic-changes)); it is left out of exported images and PDF files |
| Last child of `.dhx_diagram` | `hidden` + `id` | The connection description of the focused shape, referenced by `aria-describedby` |

### Shapes

The following table lists the attributes of a shape in the default and PERT modes. Shapes in the org chart and mindmap modes are tree items (see [Org chart and mindmap hierarchy](#org-chart-and-mindmap-hierarchy)):

| Selector | Role / attribute | Purpose |
| -------- | ---------------- | ------- |
| `.dhx_diagram_shape` | `role="option"` | A shape of the diagram |
| `.dhx_diagram_shape` | `aria-label` | The text of the shape; a shape without text is named by its type |
| `.dhx_diagram_shape` | `aria-roledescription` | The shape type, for example "Decision", "Process" or "Card" |
| `.dhx_diagram_shape` | `aria-describedby` | On the focused shape that has lines: its connections with their line titles |
| `.dhx_diagram_shape` | `aria-selected` | Selection state, when selection is on |
| `.dhx_diagram_shape` | `tabindex` | `"0"` on the one item that is the tab stop, `"-1"` on the rest (roving tabindex) |
| PERT task | `aria-label` | The task text followed by the values the task shows: "Research, start 05-01-2026, duration 3, end 08-01-2026" |
| `img.dhx_diagram_item__image` | `alt=""` | The image of an image card is decorative; the card text names it |

A shape drawn by a [custom template](shapes/custom_shape.md) gets the same role. It has `aria-label` only when the item has `text`; otherwise the text the template draws names it.

### Lines and connections

In the diagram, and in the org chart and mindmap editors, lines are hidden from assistive technology, and the connections are expressed on the shapes:

- In the default and PERT modes, the focused shape, group, project or swimlane is described by its connections: first the lines that start at it, then the lines that end at it, each with the text of its line titles (`Leads to {name}.`, `Leads to {name}, via {title}.`, `Comes from {name}.`, `Comes from {name}, via {title}.`).
- In the org chart and mindmap modes, the hierarchy is the relation: `aria-level`, `aria-setsize`, `aria-posinset` and `aria-expanded` on each shape.

In the default mode of the editor, lines can be focused and edited, so each line is an item of the list:

| Selector | Role / attribute | Purpose |
| -------- | ---------------- | ------- |
| `g.dhx_diagram_line` | `role="option"` + `aria-roledescription="line"` | A line of the default editor |
| `g.dhx_diagram_line` | `aria-label` | `Line from {from} to {to}`, with the line title when the line has one |
| `g.dhx_diagram_line` | `aria-selected` | Selection state |
| `g.dhx_diagram_line` | `tabindex` | `"0"` on the line that is the tab stop, `"-1"` on the rest |
| `div.dhx_diagram_line_title` | `aria-hidden="true"` | The title text is part of the line name and of the connection description; the attribute is removed while the title is edited |

### Groups and swimlanes

The following table lists the attributes of groups, PERT projects and swimlanes, which are named containers of their items:

| Selector | Role / attribute | Purpose |
| -------- | ---------------- | ------- |
| Group, PERT project, swimlane | `role="group"` | A container; its members stay its descendants |
| Group, PERT project, swimlane | `aria-labelledby` | The header text; without header text, `aria-label` "Group" or "Swimlane" |
| Group, PERT project, swimlane | `aria-expanded` | Open or closed state, when `header.closable` is on |
| Group, PERT project, swimlane | `tabindex` | Part of the roving tabindex of the diagram |
| Swimlane cell | `role="group"` + `aria-labelledby` | Named by its row and column subheaders, rows first; a cell takes no focus |
| `div.dhx_diagram_swimlane__subheader_container` | `role="option"` + `aria-roledescription` | A row or column subheader, "row header" or "column header", named by its text; it takes focus and opens the row or column commands |

### Org chart and mindmap hierarchy

The following table lists the attributes of the tree items, which convey the depth, the position among siblings and the open or closed state of a branch:

| Selector | Role / attribute | Purpose |
| -------- | ---------------- | ------- |
| `.dhx_diagram_shape` | `role="treeitem"` + `aria-label` | A card or topic, named by its text |
| `.dhx_diagram_shape` | `aria-level` | Depth in the hierarchy |
| `.dhx_diagram_shape` | `aria-setsize` + `aria-posinset` | Number of siblings and the position among them; in the mindmap mode, the children of the root are counted per side, from top to bottom |
| `.dhx_diagram_shape` | `aria-expanded` | Open or closed state of an item with children |
| `.dhx_diagram_shape` | `aria-selected` | Selection state, when selection is on |
| `.dhx_diagram_shape` | `tabindex` | Roving tabindex |

### Toolbar of an item

| Selector | Role / attribute | Purpose |
| -------- | ---------------- | ------- |
| `div.dhx_diagram_toolbar` | `role="toolbar"` + `aria-label="Item actions"` | The toolbar shown beside the selected item |
| `div.dhx_diagram_toolbar__icon` | `role="button"` + `aria-label` | An icon, named by its `tooltip` text |
| Item actions menu | `role="menu"` + `aria-label="Item actions"` | The commands of the toolbar of the focused item, opened from the keyboard (see [Keyboard navigation](#keyboard-navigation)) |
| Swimlane subheader menu | `role="menu"` + `aria-label="Swimlane actions"` | The row or column commands of a subheader |

### Editor toolbar and shapebar

| Selector | Role / attribute | Purpose |
| -------- | ---------------- | ------- |
| Editor toolbar | `role="toolbar"` + `aria-label` | "Editor commands"; with `ariaLabel`, the name is added: "Editor commands, Order process" |
| Toolbar item with a menu | `aria-haspopup="menu"` + `aria-expanded` | Opens a menu of commands |
| View toggles (Shapebar, Editbar, Grid, Connection points, …) | `role="menuitemcheckbox"` + `aria-checked` | On or off state |
| Theme and Placement mode items | `role="menuitemradio"` + `aria-checked` | The current choice of the group |
| Zoom buttons | `aria-label="Zoom out"` / `aria-label="Zoom in"` | Icon buttons named from the locale |
| `div.dhx_editor_shapebar__wrapper` | `role="toolbar"` + `aria-orientation="vertical"` + `aria-label` | The shapebar, "Shapes" |
| `button.dhx_editor_shapebar__label` | `aria-expanded` | A section header that collapses or expands its section |
| `div.dhx_editor_shapebar__preview` | `role="button"` + `aria-label` | "Add" with what the preview shows: its text, or the shape type name, for example "Add Decision" |

The drawing inside a preview is hidden with `aria-hidden="true"`, so the button is read by its name only.

### Editbar

The editbar is a form named "Properties" (with `ariaLabel`, "Properties, Order process"), so it is also a landmark. Each field is named by its visible label. Number, color and combo fields inside a group, such as X, Y, Width, Height, Angle or Stroke color, are named from the locale. Toggles such as Bold and Italic expose `aria-pressed`. The groups of alignment, position and line shape options are named, as is each option. The header visibility toggle keeps the text "Visible" in both states, and `aria-pressed` carries the state. Validation that you add to a field is exposed with `aria-invalid`, and its error text is the description of the field.

### Inline text editor

| Selector | Role / attribute | Purpose |
| -------- | ---------------- | ------- |
| `.dhx_diagram_inline_editor` | `role="textbox"` + `aria-multiline="true"` | The inline text editor |
| `.dhx_diagram_inline_editor` | `aria-label` | "Text of" with the item name, for example "Text of Approve" |

### Hidden and decorative elements

The diagram hides its decorative parts with `aria-hidden="true"`: SVG `defs`, the outline `svg` of flow shapes, the header bar of cards, the expand and collapse icons (their state is `aria-expanded` on the item), the menu icons of swimlane subheaders, and the line layer outside the default editor. The editor also hides the resize and rotate grips, the connection points, the magnetic guides, the selection box and the drag shadow. Screen readers don't read markup that means nothing on its own.

## Screen-reader support

DHTMLX Diagram is tested with the following assistive technology:

| Screen reader | Browser | Platform |
| ------------- | ------- | -------- |
| NVDA | Firefox | Windows |

The item layer is a `listbox` or a `tree`, so a screen reader switches to focus mode when focus lands on an item, and the arrow keys reach the diagram. A shape is read by its name and its shape type, with its selection state, and in the default and PERT modes with its connections. A tree item is read with its level, its position among its siblings and its expanded state.

The rest of the state travels the same way, on the element it belongs to:

| State | Exposed through | Read on |
| ----- | --------------- | ------- |
| Shape type | `aria-roledescription` | Shapes of the default and PERT modes, lines of the default editor, swimlane subheaders |
| Connections | `aria-describedby` | The focused shape, group, project or swimlane of the default and PERT modes |
| Selection | `aria-selected` | Shapes, tree items and lines of the default editor, when selection is on |
| Multi-selection capability | `aria-multiselectable` | The item layer |
| Hierarchy | `aria-level`, `aria-setsize`, `aria-posinset`, `aria-expanded` | Tree items of the org chart and mindmap modes |
| Open or closed container | `aria-expanded` | Groups, projects and swimlanes with `header.closable` |
| Pressed and checked | `aria-pressed`, `aria-checked` | Editbar toggles, editor toolbar toggles and menu items |

The focused item itself conveys selection, expanding and collapsing, and a shape added from the shapebar. The diagram doesn't announce them separately.

### Announcing dynamic changes

For changes that focus does not show, the diagram writes text into a visually hidden live region (`role="status"`, `aria-live="polite"`, `aria-atomic="true"`) that the screen reader reads aloud without moving focus. Each diagram has one region, and the editor uses the region of its diagram. The region is available to your own code through the [`announce()`](api/diagram/announce_method.md) method:

~~~jsx
diagram.autoPlace();
diagram.announce("Layout updated");
~~~

In the editor, call it on `editor.diagram`. The message is always **polite**: the screen reader finishes its current sentence first. Messages sent within 100 ms of each other replace each other, a repeated message is announced again, and an empty string clears the region.

The diagram and the editor already announce the following out of the box:

| Event | Announced text |
| ----- | -------------- |
| Deleting one item / several items | `{name} deleted` / `{count} items deleted` |
| Connecting two shapes with `Alt+Shift`+arrow or the Connect control | `{from} connected to {to}` |
| `Alt+Shift`+arrow with no shape in that direction | `No shape to the left`, `No shape to the right`, `No shape above`, `No shape below` |
| Arrange → Auto layout → Orthogonal or Radial | `Auto layout applied` |
| Zooming the editor | `Zoom {percent}%` |
| Correcting a grid step below its minimum | `Grid step set to the minimum, {step}` |
| Adding a swimlane row or column | `Row added above`, `Row added below`, `Column added to the left`, `Column added to the right` |
| Moving a swimlane row or column | `{name} row moved up`, `{name} column moved right`, and the other directions |
| Deleting a swimlane row or column | `{name} row deleted`, `{name} column deleted` |

The diagram doesn't announce data changed through the API. Use `announce()` for it.

### Translatable screen-reader names

All interface strings come from the active `diagram` locale, which you can switch at runtime, and the widget adds no text in another language. The strings that a screen reader hears are translated with the rest of the UI. They fall into two groups:

- **announcements**: `aria_itemDeleted`, `aria_itemsDeleted`, `aria_shapesConnected`, `aria_noShapeLeft`, `aria_noShapeRight`, `aria_noShapeAbove`, `aria_noShapeBelow`, `aria_layoutDone`, `aria_zoom`, `aria_gridStepMinimum`, and the swimlane row and column messages;
- **accessible names**: the diagram names by type (`aria_flowchart`, `aria_orgChart`, `aria_mindMap`, `aria_pertChart`), the shape types (`aria_shape*`), the connection descriptions (`aria_leadsTo`, `aria_comesFrom` and their `Via` forms), the line, group, swimlane and subheader names, the names of the item actions, the inline text editor, the shapebar buttons, the editor regions and the editbar fields.

Override them like any other locale label:

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_orgChart: "Organigramm",
    aria_shapeDecision: "Entscheidung",
    aria_leadsTo: "Führt zu {name}.",
    aria_itemDeleted: "{name} gelöscht"
});
~~~

Placeholders in curly braces (`{name}`, `{title}`, `{from}`, `{to}`, `{count}`, `{percent}`, `{step}` and the others) are substituted at runtime and must be kept in the translated string. See the [Announcements](guides/localization.md#announcements) and [Accessible names](guides/localization.md#accessible-names) sections of the Localization article for every key and its default text.

## Keyboard navigation

Keyboard navigation is always on. The diagram is one tab stop: `Tab` from the page lands on the focused item, or, before an item has had focus, on the first selected item, otherwise on the first item in reading order. Inside the diagram, one roving focus moves over the items with the arrow keys, and `Tab` leaves the diagram. The reading order is tree order in the org chart and mindmap modes and the order of the data in the default and PERT modes; the members of a group or swimlane follow their container.

The editor has one tab stop per region, in layout order: the toolbar, the shapebar (default mode), the grid area and the editbar. `Tab` and `Shift+Tab` move between them, and inside the editbar `Tab` moves through its fields.

Every shortcut uses `Ctrl` (`CMD` on macOS), `Alt` or `Shift` with a key, or a non-character key such as an arrow, `Delete`, `Enter`, `Escape` or `F2`. Shortcuts act only while the diagram or the editor has focus.

A focused item shows a 2 px focus ring outside its edge. A focused line of the default editor shows the ring along the line. In the editor, an item that is the only selected item shows focus by its dashed selection outline.

<!-- TODO: screenshot - a focused shape with the focus ring in the default theme, with a descriptive alt text -->

### Diagram

The following keys act while an item of the diagram has focus. In the editor, the same moves use `Ctrl` (`CMD` on macOS) with the arrow keys (see [Editor](#editor)).

| Keys | Action |
| ---- | ------ |
| `Tab`, `Shift+Tab` | Moves focus into the diagram and out of it |
| Arrow keys (default and PERT modes) | Moves focus to the nearest item in that direction among the items of the same group, project or swimlane, or among the top-level items. With no item in that direction inside a container, focus leaves the container to the nearest item outside it |
| `Arrow-Up`, `Arrow-Down` (org chart mode) | Moves focus to the previous or next visible card |
| `Arrow-Right`, `Arrow-Left` (org chart mode) | `Arrow-Right` expands a collapsed card or moves to its first child; `Arrow-Left` collapses an expanded card or moves to its parent |
| `Arrow-Up`, `Arrow-Down` (mindmap mode) | Moves focus to the previous or next sibling topic on the same side, in the order they are drawn from top to bottom |
| `Arrow-Right`, `Arrow-Left` (mindmap mode) | The arrow pointing away from the root expands a collapsed topic or moves to its topmost child; the arrow pointing toward the root collapses an expanded topic or moves to its parent. On the root, each arrow opens its side or moves to the topmost topic of that side |
| `Ctrl+Arrow` (Win), `CMD+Arrow` (macOS) | The same as the arrow key |
| `Home`, `End` | Moves focus to the first or last visible item in reading order. In the mindmap mode, `Home` moves to the root and `End` to the bottom topic of the right side, or of the left side when the right side shows none |
| `Enter` | Expands a collapsed group, project, swimlane, card or topic (on the mindmap root, every closed side). Otherwise moves focus into a group, project or swimlane, or to the first child of a card or topic |
| `Shift+Enter` | Collapses an expanded item (on the mindmap root, every open side). Otherwise moves focus to the group, project or swimlane that holds the item, or to the parent card or topic |
| `Space` | Selects the focused item, as a click does (requires [`select`](api/diagram/select_property.md)) |
| `Shift+Space` | Adds the focused item to the selection, as `Shift`+click does (requires `select`) |
| `F2` | Opens the [inline text editor](guides/inline_editing.md) of the focused item: the shape text, the image card title, or the header of a group or swimlane |
| `Shift+F10`, the context-menu key, `Alt+Enter` (Win), `Option+Return` (macOS) | Opens the item actions menu: the commands of the toolbar of the focused item (requires `select`). On a swimlane subheader, opens its row or column commands |

Inside a swimlane, the arrow keys move over the column and row subheaders and the items of all its cells. `Enter` on an open swimlane moves focus to its first column subheader.

Expanding and collapsing from the keyboard fire the same `beforeExpand`, `afterExpand`, `beforeCollapse` and `afterCollapse` events as a click on the toggle. Keyboard selection fires the same selection events as a click.

### Editor

In the grid area of the editor, the selection follows keyboard focus: the newly focused item becomes the selected item, and the editbar shows its fields without taking focus. The keys that move focus and select, `Enter`, `Shift+Enter`, `F2`, `Ctrl+Enter` and the keys of the item actions menu belong to the diagram: they work with `hotkeys: false` and aren't changed through it. The keys that move, connect and delete items, `Escape`, undo and redo, and `Ctrl+A` are [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md), so you can override them.

#### Grid area

| Keys | Action |
| ---- | ------ |
| `Ctrl+Arrow` (Win), `CMD+Arrow` (macOS) | Moves focus and the selection to the next item in that direction, as the arrow keys of the [diagram](#diagram) do. In the default mode, lines are reached too |
| `Ctrl+Shift+Arrow` (Win), `CMD+Shift+Arrow` (macOS) | Moves focus the same way and adds the newly focused item to the selection |
| `Enter`, `Shift+Enter` | Expands or collapses the focused item, or moves into or out of a group, swimlane or branch, as in the [diagram](#diagram) |
| `Space`, `Shift+Space` | Makes the focused item the only selected item, or adds it to the selection |
| Arrow keys | Moves the selected items by one grid step |
| `Shift+Arrow` | Moves the selected items by ten grid steps |
| `Alt+Shift+Arrow` | Connects the focused shape to the nearest shape in that direction; focus and selection move to that shape, so the next press continues the chain (default mode, with connection points on) |
| `Delete` (`Del`), `Backspace` | Deletes the selected items; focus moves to the nearest remaining item |
| `Escape` | Clears the selection; focus stays on the item |
| `F2`, `Ctrl+Enter` (Win), `CMD+Enter` (macOS) | Opens the inline text editor of the focused item; on a line of the default mode, its first title |
| `Shift+F10`, the context-menu key, `Alt+Enter` (Win), `Option+Return` (macOS) | Opens the item actions menu of the focused item or line |
| `Ctrl+Z` / `Ctrl+Shift+Z` (Win), `CMD+Z` / `CMD+Shift+Z` (macOS) | Undo / Redo |
| `Ctrl+A` (Win), `CMD+A` (macOS) | Selects all items |

#### Shapebar

| Keys | Action |
| ---- | ------ |
| `Arrow-Up`, `Arrow-Down` | Moves focus to the previous or next section header or shape; the shapes of a collapsed section are skipped |
| `Home`, `End` | Moves focus to the first or last button |
| `Enter`, `Space` | On a section header, collapses or expands the section. On a shape, adds the shape to the middle of the visible grid area; the new shape gets focus and is selected |

#### Toolbar

| Keys | Action |
| ---- | ------ |
| `Arrow-Left`, `Arrow-Right`, `Home`, `End` | Moves focus between the toolbar items, including the zoom buttons |
| `Enter`, `Space` | Opens the menu of an item and moves focus to its first command, or activates a button; a zoom button zooms by one step and announces the new zoom |
| `Arrow-Down` | Opens the menu of an item and moves focus to its first command |
| `Arrow-Up` | Opens the menu of an item and moves focus to its last command |
| `Escape` | Closes the menu and returns focus to its item |

#### Editbar

`Tab` and `Shift+Tab` move through the fields. Changing a field updates the diagram in place, without moving focus or opening a window.

Deleting and editing can be undone with `Ctrl+Z` and redone with `Ctrl+Shift+Z`. To confirm or cancel an addition or a removal, handle the [`beforeAdd`](api/data_collection/beforeadd_event.md) and [`beforeRemove`](api/data_collection/beforeremove_event.md) events of the diagram data.

The full list of editor keys, with the key strings of the `hotkeys` property, is in the [Hotkey list](guides/diagram_editor/hot_keys.md).

### Dialogs and popups

| Part | Keys |
| ---- | ---- |
| Item actions menu, swimlane subheader menu, toolbar menus | `Arrow-Up` and `Arrow-Down` move between the commands; `Enter` or `Space` runs a command or opens its submenu; `Escape` closes the menu and returns focus to the item or control that opened it |
| Inline text editor | `Enter` saves the text, `Shift+Enter` inserts a line break, `Escape` discards the changes; both close the editor and return focus to the edited item, and from a line title to its line |
| Color, date and time fields of the editbar | `Escape` closes the popup and returns focus to the field |
| Combo boxes of the editbar | The active option is exposed with `aria-activedescendant`; `Escape` closes the list |

The color palette is a grid of named colors. Focus is never trapped: `Tab` and `Shift+Tab` leave the diagram and each editor region.

## Pointer alternatives

Every operation that uses dragging has a single-pointer or keyboard alternative:

| Pointer operation | Alternative |
| ----------------- | ----------- |
| Dragging a shape from the shapebar | A click on the preview, or `Enter` or `Space` on the focused preview: the shape is added to the middle of the visible grid area, focused and selected. A dragged shape is added only when it is released over the grid area |
| Dragging a line from a connection point | `Alt+Shift`+arrow on the focused shape; or the Connect control of the toolbar of an item followed by a click on another shape, where `Escape` or a click on empty space cancels |
| Moving a shape | The arrow keys move the selected items by one grid step, `Shift`+arrow keys by ten; the X and Y fields of the editbar |
| Resizing and rotating a shape | The Width, Height and Angle fields of the editbar |
| Changing the shape of a line | The Straight and Elbow options of the editbar |
| Selecting several items with a selection box | `Shift+Space`, `Ctrl+Shift`+arrow keys, `Ctrl+A` |

Moving an item into another group or under another parent, and placing line points and the line title, are pointer features. For a non-drag alternative, bind the public data API to your own controls or shortcuts: [`data.update()`](api/data_collection/update_method.md) with `parent` (org chart and mindmap shapes, PERT tasks and projects), `groupChildren` (groups and swimlane cells), `points` (lines) or `distance` (line titles). It takes a small customization:

~~~jsx
// moves the selected org chart card under another card, from your own control;
// targetId is the id of the new parent card
document.querySelector("#move_under").addEventListener("click", () => {
    const [id] = editor.diagram.selection.getIds();
    editor.diagram.data.update(id, { parent: targetId });
    editor.diagram.focusItem(id);
});
~~~

Pointer actions complete on release, and every added shape or line can be removed with `Ctrl+Z`.

## Low vision and color

### High-contrast themes {#highcontrastthemes}

Light and dark high-contrast themes ship with the library, `contrast-light` and `contrast-dark`. Activate them with `dhx.setTheme("contrast-light")` / `dhx.setTheme("contrast-dark")`, by setting `data-dhx-theme="contrast-light"` / `data-dhx-theme="contrast-dark"` on the container or the root element, or in the editor through **View → Theme**. See the [Light high contrast theme](guides/themes/themes.md#light-high-contrast-theme) and [Dark high contrast theme](guides/themes/themes.md#dark-high-contrast-theme) sections of the Built-in themes article.

In these themes:

- all product text measures at least 4.5:1 against its background;
- the outlines of shapes, groups and swimlanes, the lines, the card frames, the expand icons, the shapebar previews and the editbar field boundaries measure at least 3:1 against what lies next to them;
- a pressed editbar toggle also has an inset frame, and a drop target that refuses the dragged item a dashed outline, in addition to their colors.

The themes recolor items drawn with the default colors at render. Diagrams saved with the default colors get the contrast colors too, and the data doesn't change. A color you set through the data that differs from the default stays as it is. The variables behind these colors are listed in [Adjusting the colors of diagram items](guides/themes/base_themes_configuration.md#adjusting-the-colors-of-diagram-items).

<!-- TODO: screenshot - the default editor in the contrast-light theme, with a descriptive alt text -->

<!-- TODO: screenshot - a focused shape in the contrast-dark theme, with a descriptive alt text -->

### Other low-vision support

- **Color is never the only signal.** Selection is shown by a dashed outline and exposed as `aria-selected`, keyboard focus by a ring, and the expanded state by the expand icon and `aria-expanded`.
- **Visible focus in every theme.** The focus ring is 2 px wide. It's drawn in the theme focus color outside the edge of a focused shape, group or swimlane, and inside the edge of a focused row or column header, and measures at least 4.9:1 against the diagram background. The selection outline measures at least 3.3:1, and the zoom button icons at least 3.9:1. Toolbar buttons, shapebar buttons, fields and menu items show the focus indicator of the Suite controls.
- **Text contrast in every theme.** The text of flow shapes, cards, mindmap topics, lines, groups, swimlanes and PERT projects, the PERT task dates, the inline text editor, and the toolbar, shapebar, editbar and menu text measure at least 5.8:1.
- **Focus is not obscured.** After every keyboard move, the focused item is scrolled into view and is not covered by the editor panels, the toolbar of an item or a menu.
- **Zoom and reflow.** Text is HTML text sized in CSS units and scales with browser zoom; at 200% no content or function is lost, and the diagram scrolls in both directions. The editor zoom scales the diagram as well, and the editor keeps its toolbar, shapebar and editbar in view while the diagram is edited.
- **Text spacing.** With WCAG text-spacing overrides applied, the editor panels, menus and the text of flow shapes, groups, swimlanes and lines remain readable.
- **Target size.** Controls are at least 24 by 24 CSS pixels or spaced apart. The expand icons and the swimlane subheader menu icon have a 24 by 24 pixel hit area, the end and point grips of a selected line too, and the toolbar of a line is placed clear of its grips.
- **Tooltips.** Tooltips stay visible while the pointer is over them, don't time out, and close with `Escape`.
- **Motion.** Two short animations, of 0.2 s and 0.5 s, run once. Nothing moves, blinks or scrolls automatically.

## Host-page responsibilities

A few accessibility requirements live at the page level, not inside the component. Make sure the host document:

- sets a document language, e.g. `<html lang="en">`;
- provides a page title and an `<h1>`, wraps the diagram in an appropriate landmark (e.g. `<main>`), and offers a way to skip it where the page needs one;
- gives each diagram and editor an accessible name with the [`ariaLabel`](api/diagram/arialabel_property.md) property where several widgets share a page;
- keeps the content you put into the diagram accessible: text in custom shape templates, text and line colors set through the data, links placed in templates, and images, which need a text alternative in your template.

## Testing and methodology

Accessibility is validated against the component source rather than a single demo page, so the results hold for every mode of the diagram and the editor:

1. **Automated testing** with [axe-core](https://github.com/dequelabs/axe-core) and scripted keyboard, focus, contrast, target-size, zoom, reflow and text-spacing checks in the browser, on representative pages of every mode and in the light, dark, `contrast-light` and `contrast-dark` themes.
2. **Manual review** of the source: the roles, states and accessible names emitted per part of the diagram and the editor; the keyboard handling and the focus model; and the theme tokens, with contrast ratios computed for every theme.
3. **Manual testing**: keyboard-only walkthroughs, screen-reader passes with NVDA and Firefox on Windows, and checks at 200% zoom, with reflow at 320 CSS pixels, in forced colors mode, with reduced motion and under color-vision-deficiency emulation.
4. **Conformance reporting**: results are published openly, criterion by criterion, in the [Accessibility Conformance Report](accessibility_conformance_report.md).

## Resources

- [Accessibility Conformance Report (VPAT 2.5)](accessibility_conformance_report.md)
- [Hotkey list](guides/diagram_editor/hot_keys.md)
- [Inline editing](guides/inline_editing.md)
- [`ariaLabel` of Diagram](api/diagram/arialabel_property.md)
- [`ariaLabel` of Diagram Editor](api/diagram_editor/editor/config/arialabel_property.md)
- [`announce()`](api/diagram/announce_method.md)
- [`focusItem()`](api/diagram/focusitem_method.md)
- [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md)
- [`toolbar`](api/diagram/toolbar_property.md)
- [Localization](guides/localization.md)
- [Built-in themes](guides/themes/themes.md)
- [Configuring built-in themes](guides/themes/base_themes_configuration.md)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
