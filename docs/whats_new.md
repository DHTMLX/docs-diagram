---
sidebar_label: What's new
title: What's New
description: You can learn new information about DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# What's new

If you are updating Diagram from an older version, check [Migration to Newer Version](migration.md) for details.

## Version 6.2

Released on `<DATE>`

### New functionality

- [Accessibility support](accessibility.md) in Diagram and Diagram Editor that targets WCAG 2.2 Level AA, Section 508 and EN 301 549, described in the [Accessibility Conformance Report (VPAT® 2.5)](accessibility_conformance_report.md)
- Diagram. [Keyboard navigation](accessibility.md#diagram) in all modes:
    - the diagram is one tab stop, and the arrow keys move the focus between items: along the tree in the org chart and mindmap modes, to the nearest item in the direction of the arrow in the default and PERT modes
    - <kbd>Home</kbd> / <kbd>End</kbd> move the focus to the first / last item
    - <kbd>Enter</kbd> / <kbd>Shift</kbd> + <kbd>Enter</kbd> expand and collapse items, and move the focus into and out of groups, PERT projects and swimlanes
    - <kbd>Space</kbd> / <kbd>Shift</kbd> + <kbd>Space</kbd> select the focused item or add it to the selection
    - <kbd>F2</kbd> opens the [inline text editor](guides/inline_editing.md) of the focused item
    - <kbd>Shift</kbd> + <kbd>F10</kbd>, the context-menu key or <kbd>Alt</kbd> + <kbd>Enter</kbd> open the commands of the [toolbar of an item](api/diagram/toolbar_property.md) as a menu
- Diagram. [Screen-reader support](accessibility.md#screen-reader-support):
    - shapes are exposed as a list in the default and PERT modes and as a tree in the org chart and mindmap modes, with their names, types, levels and expanded and selected states
    - a focused shape describes its connections, together with the titles of its lines
    - groups, PERT projects and swimlanes are named by their headers, and a PERT task is named together with its dates and duration
    - the row and column commands of swimlanes are [announced](accessibility.md#announcing-dynamic-changes) through the live region of the diagram
- Diagram API. The ability to set the accessible name of a diagram, to send messages to screen readers and to move the keyboard focus:
    - a new [`ariaLabel`](api/diagram/arialabel_property.md) configuration property
    - a new [`announce()`](api/diagram/announce_method.md) method
    - a new [`focusItem()`](api/diagram/focusitem_method.md) method
- Diagram API. The ability to add a submenu and a key text to a command of the toolbar of an item in the item actions menu:
    - new `items` and `hotkey` parameters of the icon object of the [`toolbar`](api/diagram/toolbar_property.md) property of Diagram
    - new `items` and `hotkey` parameters of the icon object of the [`shapeToolbar`](api/diagram_editor/editor/config/shapetoolbar_property.md) property of Diagram Editor
- Diagram Editor. [Keyboard navigation](accessibility.md#editor):
    - <kbd>Tab</kbd> moves the focus between the Toolbar, the Shapebar, the grid area and the Editbar
    - <kbd>Ctrl</kbd> + arrow keys (<kbd>Cmd</kbd> + arrow keys on macOS) move the focus and the selection between items of the grid area, including lines in the default mode; <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + arrow keys (<kbd>Cmd</kbd> + <kbd>Shift</kbd> + arrow keys on macOS) add items to the selection
    - <kbd>Shift</kbd> + arrow keys move the selected items by ten grid steps, and <kbd>Escape</kbd> clears the selection
    - <kbd>Alt</kbd> + <kbd>Shift</kbd> + arrow keys connect the focused shape to the nearest shape in that direction
    - the arrow keys move the focus between the items of the Shapebar, and <kbd>Enter</kbd> or <kbd>Space</kbd> adds the focused item to the middle of the visible grid area
- Diagram Editor. [Pointer alternatives](accessibility.md#pointer-alternatives) to dragging:
    - a click on a [Shapebar](guides/diagram_editor/shapebar.md) item adds the item to the middle of the visible grid area
    - when the Connect icon of the toolbar of a shape is on, a click on another shape [connects the two shapes](guides/diagram_editor/grid_area.md#managing-lines)
- Diagram Editor. Screen-reader support:
    - the Toolbar, the Shapebar, the grid area and the Editbar are named regions, and the new [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) configuration property adds the name of the editor to them
    - the fields of the Editbar are named by their labels
    - the toggle items of the Toolbar menus report whether they are checked, and the new `isChecked` property of the Toolbar [`items`](api/diagram_editor/toolbar/config/items_property.md) does the same for custom toggles
    - deleting items, connecting shapes, applying the auto layout, zooming and correcting the grid step are [announced](accessibility.md#announcing-dynamic-changes)
- [High-contrast themes](accessibility.md#highcontrastthemes). In the `"contrast-light"` and `"contrast-dark"` themes the default colors of shapes, lines, groups, swimlanes and PERT items meet the WCAG AA contrast requirements. In every theme, the expand/collapse icons, the menu icons of swimlane subheaders and the grips of lines have a 24 × 24 px click area
- [Localization](guides/localization.md#accessible-names) of the accessible names and screen-reader announcements through the new `aria_*` keys of the `diagram` locale

### Updates

- Diagram API. The `tooltip` parameter of the icon object of the [`toolbar`](api/diagram/toolbar_property.md) property of Diagram and of the [`shapeToolbar`](api/diagram_editor/editor/config/shapetoolbar_property.md) property of Diagram Editor can take a function, so that the text follows a change of the locale
- Diagram API. The [`shapeIconClick`](api/diagram/shapeiconclick_event.md) event also fires when a command is chosen in the item actions menu. The [`beforeSubmenuOpen`](api/diagram/beforesubmenuopen_event.md) and [`afterSubmenuOpen`](api/diagram/aftersubmenuopen_event.md) events also fire when the commands of a swimlane subheader are opened from the keyboard
- Diagram. The PERT task headers, milestones and project frames have a higher contrast in the light and dark themes. Check the [PERT colors](guides/themes/base_themes_configuration.md#adjusting-the-look-of-tasks-in-the-pert-mode)
- Diagram. The text of a text shape with the default color follows the text color of the theme, so it is readable in the dark themes
- Diagram Editor. <kbd>Ctrl</kbd> + <kbd>Enter</kbd> (<kbd>Cmd</kbd> + <kbd>Enter</kbd> on macOS) opens the inline text editor of the focused item, as <kbd>F2</kbd> does, and is no longer one of the [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md)
- Diagram Editor. The texts of the editor follow `dhx.i18n.setLocale()` called after the editor is created: the Toolbar and the Shapebar after the [`paint()`](api/diagram_editor/editor/methods/paint_method.md) method is called, the Editbar at the next selection, and the toolbar of an item when it is shown
- Diagram Editor. The Shapebar items without their own text show the localized name of the shape type, and the shapes added from them take the same text
- Diagram Editor. The zoom control of the Toolbar consists of regular Toolbar items reached with the arrow keys, and each editor on a page shows its own zoom value
- Diagram Editor. The visibility toggle of a header in the Editbar keeps the "Visible" text in both states; the icon shows the state

### Fixes

- Diagram. Fixed a script error that occurred when `diagram.js` was loaded after `suite.js` or after another script that defines `dhx.i18n`
- Diagram. Fixed the menu of swimlane subheaders and the default texts of new swimlane cells and line titles staying in English when the `diagram` locale was defined before the library was loaded
- Diagram. Fixed a script error that occurred on pressing <kbd>Escape</kbd> or clicking the page while no inline editor was open
- Diagram. Fixed the inline editor staying open after the diagram was destroyed
- Diagram. Fixed the lines connected to the items of a collapsed group being shown
- Diagram. Fixed a PERT chart not being rendered when it contained a project loaded with `open: false`
- Diagram Editor. Fixed the `destructor()` method destroying the diagram twice and leaving the context menu and the event listeners of the editor in memory
- Diagram Editor. Fixed the Shapebar, the tooltips of the toolbar of an item and the menu of org chart cards staying in English when the `diagram` locale was defined before the library was loaded
- Diagram Editor. Fixed the drop indicator being shown when a shape was dragged over a collapsed group, which doesn't accept drops
- Diagram Editor. Fixed a line of zero length being added after a click on a connection point without dragging
- Diagram Editor. Fixed a script error that occurred on adding a title to a line that was selected without clicking it, for example from the keyboard
- Diagram Editor. Fixed the toolbar of a selected line covering the grips of the line
- Diagram Editor. Fixed the slide handles of a line being shifted from the middle of their segments
- Diagram Editor. Fixed the page being scrolled when the selected items were moved with the arrow keys
- Diagram Editor. Fixed the issue where the editor hotkeys stopped working after <kbd>Ctrl</kbd> + <kbd>Enter</kbd> was pressed while a line was selected
- Diagram Editor. Fixed the collapsed default sections of the Shapebar opening again after the locale was changed
- Diagram Editor. Fixed the Grid step field keeping a value below the minimum or an empty value
- Diagram Editor. Fixed the zoom value being shown in another editor when a page had two editors
- Diagram Editor. Fixed the Theme menu not checking the current theme when the theme was set with `dhx.setTheme()`

## Version 6.1.8

Released on December 7, 2026

### Fixes

- Diagram Editor. Fixed the issue where shapes inside a group could not be rotated with the rotate icon
- Diagram Editor. Fixed the issue where hotkeys with special characters, such as `"Ctrl++"`, `"Ctrl+-"` or `"+"`, did not work
- Diagram. Fixed the issue where a connector line between shapes in a group was drawn twice after one of the shapes was rotated to 360°

## Version 6.1.7

Released on August 5, 2026

### Fixes

- Diagram Editor. Fixed the issue where connection lines lost their visual controls after moving a shape into a group or a swimlane
- Diagram Editor. Fixed the snapping of new connectors to connection points on rotated shapes
- Diagram Editor. Fixed the issue where connection lines would break or displace when rotating a shape inside a group
- Diagram Editor. Fixed the behavior of `dhx_slide` sliders to ensure they work correctly when both horizontal and vertical sliders are displayed
- Diagram Editor. Fixed the visibility of `dhx_slide` elements at zoom levels other than 100%
- Diagram Editor. Fixed the positioning of the line preview placeholder to correctly align with the connection point
- Diagram Editor. Fixed the issue where collapsed Shapebar sections would automatically expand upon clicking the diagram area
- Diagram. Fixed the issue where a default `true` value in a custom shape's property would override an explicit `false` value
- Diagram. Fixed the issue where clicking the scrollbar would clear the current selection of elements

## Version 6.1.6

Released on July 1, 2026

### Fixes

- Diagram. Fixed an error occurred when loading data into the Diagram via `ShapeCollection` (`DataCollection`) in the `mindmap` mode

## Version 6.1.5

Released on June 17, 2026

### Updates

- Diagram Editor. Improved text editing experience with new keyboard shortcuts: <kbd>Ctrl</kbd> + <kbd>Enter</kbd> to start editing, <kbd>Shift</kbd> + <kbd>Enter</kbd> for new lines, <kbd>Enter</kbd> to confirm, and <kbd>Escape</kbd> to discard changes

### Fixes

- Diagram Editor. Fixed the issue where lines passing through swimlane groups were not selectable
- Diagram Editor. Added auto-scroll functionality when dragging connection lines to shapes outside the current screen view.
- Diagram Editor. Fixed the bug that caused a shape to be deleted while editing its text
- Diagram. Fixed a Safari-specific bug where lines with the `backArrow: "filled"` property were not rendered correctly

## Version 6.1.3

Released on May 21, 2026

### Updates

- Diagram / Diagram Editor. Improvements in the autoplacement logic. Added the ability to control spacing between shapes and levels via new `itemPadding` and `levelPadding` properties in the [`autoPlace()`](api/diagram/autoplace_method.md) Diagram method and the [`autoplacement`](api/diagram/autoplacement_property.md) configuration object

### Fixes

- Diagram. Fixed the issue where applying autoplacement resulted in incorrect distances between shapes
- Diagram. Fixed the issue where calling [`autoPlace()`](api/diagram/autoplace_method.md) ignored [`fromSide` and `toSide`](lines/configuration_properties.md) link values, ensuring the diagram structure remains consistent
- Diagram. The `Radial` autoplacement algorithm was refactored to fix the issue with critically large distances between shapes, providing a more compact layout

## Version 6.1.2

Released on April 2, 2026

### Fixes

- Diagram Editor. The issue with connector creation for shapes with negative coordinates is fixed
- Diagram Editor. The issue where pressing the <kbd>Backspace</kbd> key during inline text editing would delete the shape or the line title is fixed
- Export. A security vulnerability in PDF/PNG export that allowed arbitrary local file access via HTML injection is fixed through improved sanitization and environment hardening

## Version 6.1.1

Released on February 5, 2026

### Fixes

- Diagram Editor. Inability to scroll the canvas automatically when moving items down and to the right

## Version 6.1

Released on November 25, 2025

### New functionality

- The ability to create Diagram PERT charts from Gantt data sets:
    - [a new PERT mode](/#diagram-in-the-pert-mode) set via the [new type: `"pert"` ](api/diagram/type_property.md)
    - [new types of shapes: `"task"` and `"milestone"`](shapes/default_shapes.md#shapes-in-the-pert-mode)
    - [a new group type: `"project"`](/groups/#grouping-shapes-in-the-pert-mode) (for grouping tasks and milestones)
- Diagram Editor. The ability to manage keyboard shortcuts (hotkeys) within the editor:
    - a new [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) configuration property allows modifying or switching off the existing hotkeys, as well as adding new ones
- Diagram Editor. The ability to manage shapes resizing and rotating via a set of new events:
[`beforeItemResize`](api/diagram_editor/editor/events/beforeitemresize_event.md),
[`afterItemResize`](api/diagram_editor/editor/events/afteritemresize_event.md),
[`itemResizeEnd`](api/diagram_editor/editor/events/itemresizeend_event.md),
[`beforeItemRotate`](api/diagram_editor/editor/events/beforeitemrotate_event.md),
[`afterItemRotate`](api/diagram_editor/editor/events/afteritemrotate_event.md),
[`itemRotateEnd`](api/diagram_editor/editor/events/itemrotateend_event.md)

### Updates

- DataCollection API. Updates for the PERT mode:
    - the [`parse()`](api/data_collection/parse_method.md) method may take as the first parameter an object with `data` and `links` arrays
    - the [`serialize()`](api/data_collection/serialize_method.md) method may return an object with `data` and `links` arrays
- Diagram API. The ability to set the format of rendering dates in the task shapes for the PERT mode:
    - a new `dateFormat` parameter for the [`typeConfig`](api/diagram/typeconfig_property.md) configuration property
- Diagram/Diagram Editor API. The ability to define the connection type of the lines:
    - a new `connectType` parameter for the [`lineConfig`](api/diagram/lineconfig_property.md) configuration property of Diagram
    - a new `connectType` parameter for the [`lineConfig`](api/diagram_editor/editor/config/lineconfig_property.md) configuration property of Diagram Editor
- Export API. The [`pdf()`](api/export/pdf_method.md) and [`png()`](api/export/png_method.md) export functions return a promise of data export

### Fixes

- Diagram Editor. The script error that occurred after hovering over a shape in the Safari browser
- Diagram Editor. The console warnings that occurred after removing items

### New demo on [AI integration](guides/ai-integrations/ai-demo.md)

- [DHTMLX Diagram Org Chart AI Builder](https://dhtmlx.com/docs/demo/ai-org-chart-builder/)


### New samples

- [Diagram. PERT chart. Initialization](https://snippet.dhtmlx.com/4h5fi7xd)
- [Diagram and Gantt. PERT chart. Initialization](https://snippet.dhtmlx.com/409jj9uh)
- [Diagram and Gantt. PERT chart. Full integration](https://snippet.dhtmlx.com/gcnx4a9h)
- [Diagram and Gantt. PERT chart. Popup window](https://snippet.dhtmlx.com/fvfysbdb)
- [Diagram and Gantt. PERT chart. Custom shapes and styling (custom CSS)](https://snippet.dhtmlx.com/mtk92awx)
- [Diagram. PERT chart. Different datasets](https://snippet.dhtmlx.com/2j2y8vy6)
- [Diagram. PERT chart. Filter/search tasks](https://snippet.dhtmlx.com/1b2bmmxk)
- [Diagram. PERT chart. Custom sidebar for task information](https://snippet.dhtmlx.com/712lsox0)
- [Diagram. PERT chart. Themes](https://snippet.dhtmlx.com/2e5y5u6m)
- [Diagram. Export. Bottom-left watermark](https://snippet.dhtmlx.com/d56spdsc)
- [Diagram. Export. Repeating watermark](https://snippet.dhtmlx.com/emkea55j)
- [Diagram. Interactive electrical schematic diagram](https://snippet.dhtmlx.com/cisyixkq)
- [Diagram Editor. Managing shapes' moving, rotating and resizing via events](https://snippet.dhtmlx.com/qldjbbm7)
- [Diagram Editor. Managing hotkeys' adding, modifying and disabling via API](https://snippet.dhtmlx.com/8ads5dq8)
- [Diagram Editor. Fishbone Diagram. Causes and solutions](https://snippet.dhtmlx.com/7vhwtiba)
- [Diagram Editor. Fishbone Diagram. Multiple causes](https://snippet.dhtmlx.com/0dgjwt6u)


## Version 6.0.11

Released on June 18, 2025

### Fixes

- Diagram Editor. Incorrect shapes moving while zooming in

## Version 6.0.10

Released on March 10, 2025

### Fixes

- Diagram. The issue with adjusting the size of the line shape arrow while editing the line width

## Version 6.0.9

Released on February 4, 2025

### Fixes

- Diagram Editor. An issue with moving a group with items and moving items to/from a group
- Diagram. The `itemMouseOver` and `itemMouseOut` events aren't triggered for a selected shape

## Version 6.0.8

Released on December 5, 2024

- The issue with the local trial package during import to frameworks

## Version 6.0.7

Released on November 27, 2024

- Diagram Editor. An error occurred during the shape editing with the Editbar
- Diagram Editor. An issue with a shape moving during the navigation on inline editing

## Version 6.0.4

Released on October 1, 2024

### Fixes

- Diagram Editor. Calling the `destructor()` method throws an error

## Version 6.0.3

Released on August 28, 2024

### Fixes

- Diagram Editor. Applying different locales for `calendar`, `combobox`, `colorpicker`, `form`, `timepicker` of Editbar
- Diagram Editor. Adding Diagram Editor in a Layout cell
- Diagram Editor. The `shapeToolbar` property is not optional for the `default` mode
- Diagram Editor. Incorrect hover behavior when a custom shape has a preview image


## Version 6.0.2

Released on July 16, 2024

### Fixes

- Diagram. Autoplacement. A shape hides under another shape

## Version 6.0.1

Released on June 24, 2024

### Fixes

- Diagram Editor. Memory leak
- Diagram Editor. Script error when clicking on vertical and horizontal distribute via Toolbar
- Diagram. Types issue when calling the [`getSubHeaderCellId()`](api/cell_manager/getsubheadercellid_method.md) method

## Version 6.0

Released on May 16, 2024

### Breaking changes

The new update introduces significant changes in the structure and functionality of Diagram and Diagram Editor. Check the [Migration article](migration.md#50---60) to keep in step with the latest version.

### New functionality

- Restructuring of Diagram Editor: providing the ability to interact with its parts and manage their visibility with the [`view`](api/diagram_editor/editor/config/view_property.md) property that includes the following configurations:
    - [Toolbar](guides/diagram_editor/toolbar.md) - a top part of Diagram Editor that helps users control the editing process (see [API overview](api/diagram_editor/toolbar/api_overview.md))
    - [Shapebar](guides/diagram_editor/shapebar.md) - (former Left panel) a part of Diagram Editor that renders previews of Diagram items (see [API overview](api/diagram_editor/shapebar/api_overview.md))
    - [Editbar](guides/diagram_editor/editbar.md) - (former Right panel) a part of Diagram Editor that allows users to edit Diagram items (see [API overview](api/diagram_editor/editbar/api_overview.md)). You can perform the following actions:
        - sets of predefined [Basic controls](api/diagram_editor/editbar/basic_controls_overview.md) and [Complex controls](api/diagram_editor/editbar/complex_controls_overview.md)
        - adjustable configuration of [Basic controls](api/diagram_editor/editbar/basic_controls_overview.md) and [Complex controls](api/diagram_editor/editbar/complex_controls_overview.md) depending on the provided conditions
        - dynamic management of the Editbar panel depending on the provided conditions ([Example](https://snippet.dhtmlx.com/ealq0m4l?mode=wide))
        - creation of custom controls ([Example](https://snippet.dhtmlx.com/1p0wemnn?mode=wide))
        - creation of HTML content ([Example](https://snippet.dhtmlx.com/vcnt647v?mode=wide))
- Diagram Editor. The [Copy manager API](api/diagram_editor/copymanager/api_overview.md) added
- Diagram Editor. The ability to show/hide [Shapebar](api/diagram_editor/shapebar/config/show_property.md), [Editbar](guides/diagram_editor/editbar.md) and [Toolbar](guides/diagram_editor/toolbar.md)
- Diagram Editor. The [destructor()](api/diagram_editor/editor/methods/destructor_method.md) method is added
- Diagram Editor. The ability to [hide the connection points](api/diagram_editor/editor/config/connectionpoints_property.md)
- Diagram Editor. The ability to [hide the resize points](api/diagram_editor/editor/config/resizepoints_property.md)
- Diagram Editor. The ability to [hide the grid](api/diagram_editor/editor/config/grid_property.md)
- The upgrade of the [Selection API](/api/selection/) with the ability of multiple selection
- The titles of lines are declared as separate objects defined as [`lineTitles`](/line_titles/) with their own [configuration properties](line_titles/configuration_properties.md)
- [Supporting new themes](../category/themes/): Dark, Light High Contrast and Dark High Contrast ([Example](https://snippet.dhtmlx.com/9twmlfus))
- Diagram Editor. The ability to customize the [Shapebar items' color scheme](guides/themes/base_themes_configuration.md#configuring-the-look-of-shapes-in-shapebar) by redefining the CSS variables and using the custom ones

### Updates

- Diagram Editor. [Locales](guides/localization.md) are updated
- Diagram Editor. The [Hotkeys](guides/diagram_editor/hot_keys.md) list is extended
- Diagram Editor. The behavior of Shapebar items when they are pulled to the grid and their appearance are improved
- Diagram Editor. The callback function of [`zoomIn`](api/diagram_editor/editor/events/zoomin_event.md) / [`zoomOut`](api/diagram_editor/editor/events/zoomout_event.md) events is called with the `step` parameter
- Diagram Editor. The functionality of the [`magnetic`](api/diagram_editor/editor/config/magnetic_property.md) configuration option is extended
- Diagram Editor. The move [events](api/diagram_editor/editor/events/overview.md) of the Editor object are updated:
[`afterGroupMove`](api/diagram_editor/editor/events/aftergroupmove_event.md),
[`afterItemCatch`](api/diagram_editor/editor/events/afteritemcatch_event.md),
[`afterItemMove`](api/diagram_editor/editor/events/afteritemmove_event.md),
[`afterLineTitleMove`](api/diagram_editor/editor/events/afterlinetitlemove_event.md),
[`afterShapeMove`](api/diagram_editor/editor/events/aftershapemove_event.md),
[`beforeGroupMove`](api/diagram_editor/editor/events/beforegroupmove_event.md),
[`beforeItemCatch`](api/diagram_editor/editor/events/beforeitemcatch_event.md),
[`beforeItemMove`](api/diagram_editor/editor/events/beforeitemmove_event.md),
[`beforeLineTitleMove`](api/diagram_editor/editor/events/beforelinetitlemove_event.md),
[`beforeShapeMove`](api/diagram_editor/editor/events/beforeshapemove_event.md),
[`groupMoveEnd`](api/diagram_editor/editor/events/groupmoveend_event.md),
[`itemMoveEnd`](api/diagram_editor/editor/events/itemmoveend_event.md),
[`itemTarget`](api/diagram_editor/editor/events/itemtarget_event.md),
[`lineTitleMoveEnd`](api/diagram_editor/editor/events/linetitlemoveend_event.md),
[`shapeMoveEnd`](api/diagram_editor/editor/events/shapemoveend_event.md)
- The ability to [work with line titles via the DataCollection API](/line_titles/#working-with-line-titles)

### Deprecated API

- #### Properties

    - The `controls` property of Diagram Editor is deprecated and no longer supported
    - The `editMode` property of Diagram Editor is deprecated and no longer supported
    - The `gapPreview` property of Diagram Editor is deprecated and no longer supported
    - The `reservedWidth` property of Diagram Editor is deprecated and no longer supported
    - The `scalePreview` property of Diagram Editor is deprecated and no longer supported
    - The `shapeBarWidth` property of Diagram Editor is deprecated and no longer supported
    - The `shapeSections` property of Diagram Editor is deprecated and no longer supported
    - The `title` property of [Line](lines/configuration_properties.md) data is deprecated and no longer supported

- #### Methods

    - The `getId()` method of the Selection object of Diagram is deprecated and no longer supported
    - The `getSubId()` method of the Selection object of Diagram is deprecated and no longer supported
    - The `setViewMode()` method of Diagram Editor is deprecated and no longer supported

- #### Events

    - The following events of Diagram Editor are deprecated and no longer supported, since there are no corresponding buttons in the toolbar: `resetButton`, `applyButton`, `visibility`, `exportData`, `importData`, `autoLayout`
    - The `changeGridStep` event of Diagram Editor is deprecated and no longer supported

### Fixes

- Diagram Editor. Fix a console error caused by clicking the "Import data" button for a second time after data import and not selecting a file
- Diagram Editor. Fix blocking of a new shape adding
- Diagram Editor. Fix copying of lines while selecting elements manually
- Diagram Editor. Fix dragging when the root shape is close to the child one in the `mindmap`/`org` modes
- Diagram Editor. Fix incorrect selection behavior that required an additional click for selecting a shape with the <kbd>Shift</kbd> key
- Diagram Editor. Fix moving a group and a swimlane together
- Diagram Editor. Fix removing of unused lines/connectors
- Diagram Editor. Fix the ability to move items of different parents to the target item (for the `org`/`mindmap` modes)
- Diagram Editor. Fix the ability to set default values for the Shapebar elements
- Diagram Editor. Fix the appearance of connectors on hovering moved items above any shape
- Diagram Editor. Fix the impossibility to remove selected items via menu in the `mindmap`/`org` modes
- Diagram Editor. Fix the issue with data import working just once
- Diagram Editor. Improve performance during the connector movement
- Diagram Editor. Limit the recording of actions during the connector movement in the `historyManager`
- Diagram Editor. Optimize the logic of searching for the nearest connector
- Fix the localization with complex widgets

## Version 5.0.3

Released on July 12, 2023

### Fixes

- Fix the issue when calling of the [autoPlace()](api/diagram/autoplace_method.md) method after data parsing caused an error

## Version 5.0.2

Released on May 30, 2023

### Fixes

- Diagram Editor. Fix the issue with custom points not moving during a multi select move
- Diagram Editor. Fix the impossibility to link a shape to itself
- Fix the problem with exporting a default diagram without [exportStyles](api/diagram/exportstyles_property.md)
- Fix the issue with the promiz.js library that caused an error with the setImmediate() method definition on importing the sources
- Fix path formation of the URL in the Export object
- Types for export are added

## Version 5.0.1

Released on January 19, 2023

### Fixes

- Diagram Editor. Fix the issue which caused lines not always being drawn in their places if data was exported and then loaded again
    - Now it is possible to define the coordinates for lines in the default mode (new [`points`](lines/configuration_properties.md#properties-specific-for-the-default-mode) property of the line object)
- Diagram Editor. Fix the issue with dragging of shapes in the grid after changing the zoom level
- Fix the error thrown after clicking on the "Auto layout" button in the absence of shapes
- Fix the issue with display of [default settings](api/diagram/defaults_property.md) after creation of lines via the editor
- Fix the issue with scale of Diagram/Diagram Editor appeared when auto-placing shapes in the `"radial"` mode

## Version 5.0

Released on September 7, 2022

<a href="https://dhtmlx.com/blog/dhtmlx-diagram-5-0/" target="_blank">Review of release on the blog</a>

### Breaking changes

The new release introduces some changes to the `lineGap` property. Check the [Migration article](migration.md#42---50) to keep in step with the latest version.

### New functionality

#### Diagram

- Radial algorithm of [auto-placement of shapes](guides/diagram/configuration.md#configuring-autoplacement-for-shapes):
    - the `placemode` parameter is added to the [`autoplacement`](api/diagram/autoplacement_property.md) property
    - the `placemode` parameter is added to the [`autoPlace()`](api/diagram/autoplace_method.md) method
- The ability to set tooltips for toolbar icons:
    - the `tooltip` parameter of the icon object is added to the [`toolbar`](api/diagram/toolbar_property.md) property

#### Diagram Editor

- Radial algorithm of auto-placement of shapes:
    - the `placemode` parameter is added to the [`autoplacement`](api/diagram_editor/editor/config/autoplacement_property.md) property
    - the **Auto Layout** button of [Toolbar](guides/diagram_editor/toolbar.md) now provides two options for shapes' auto-placement: *Orthogonal* and *Radial*
- [Snap lines](guides/diagram_editor/grid_area.md#enablingdisabling-snap-lines) for arrangement of shapes in the grid area with greater precision
- The ability to configure snap lines via the new [`magnetic`](api/diagram_editor/editor/config/magnetic_property.md) property
- The ability to copy and paste the styles of items via <kbd>Alt</kbd> (<kbd>Option</kbd>) + <kbd>Ctrl</kbd> (<kbd>Cmd</kbd>) + <kbd>С</kbd> => <kbd>Alt</kbd> (<kbd>Option</kbd>) + <kbd>Ctrl</kbd> (<kbd>Cmd</kbd>) + <kbd>V</kbd> (see the **[example](https://snippet.dhtmlx.com/klgvu3jq)**)
- The ability to [align and distribute multiple items](guides/diagram_editor/grid_area.md#aligning-multiple-items)
- Now tooltips will appear when you hover over controls in the personal toolbar of items
- Extended list of [locale options](guides/localization.md) for localization of tooltips in the per-item toolbar
- The ability to set tooltips for [custom toolbar icons](guides/diagram_editor/grid_area.md#configuring-the-toolbar-of-an-item):
    - the `tooltip` parameter of the icon object is added to the [`shapeToolbar`](api/diagram_editor/editor/config/shapetoolbar_property.md) property
- Improved design of [Grid area](guides/diagram_editor/grid_area.md). Now the distance between points in the grid area depends on the value of the grid step

### Fixes

- Fix the issue which caused a loading icon not to disappear from the right panel of Editor after loading a file

## Version 4.2

Released on March 3, 2022

<a href="https://dhtmlx.com/blog/dhtmlx-diagram-4-2-touch-support-default-settings-connector-lines-default-section-sets-editors-left-panel/" target="_blank">Review of release on the blog</a>

### New functionality

- [Touch support](guides/touch_support.md)
- The ability to specify the default setting for lines via the [`lineConfig`](api/diagram/lineconfig_property.md) property of Diagram
- The ability to specify the default settings for new lines created in the editor via the [`lineConfig`](api/diagram_editor/editor/config/lineconfig_property.md) property of Diagram Editor
- The ability to add default sets of org shapes, groups, swimlanes in the necessary order when [configuring sections in the left panel of the editor](guides/diagram_editor/shapebar.md#custom-sections)

### Updates

- The `defaultLinkType` property of Diagram is deprecated. Check the [Migration](migration.md#41---42) article
- The `shapeSections` property of Diagram Editor is updated. Check the [Migration](migration.md#41---42) article
- Now it is possible to define the default configurations not only for shapes of the particular types but also for lines:
    - the [`defaults`](api/diagram/defaults_property.md) property of Diagram is updated
    - the [`defaults`](api/diagram_editor/editor/config/defaults_property.md) property of Diagram Editor is updated
- The documentation for [Modes of connecting shapes](api/diagram/autoplace_method.md#modes-of-connecting-shapes) has been updated

## Version 4.1

Released on December 7, 2021

<a href="https://dhtmlx.com/blog/dhtmlx-diagram-4-1-partners-assistants-org-charts-moving-shapes-children-connector-titles-much/" target="_blank">Review of release on the blog</a>

### New functionality

- The ability to add [partner shapes](/#assistant-and-partner-shapes) in the org chart  mode
- The ability to add [assistant shapes](/#assistant-and-partner-shapes) in the org chart  mode
- The ability to add [titles to lines](/#line-titles) in the default mode
- The ability to [drag and drop shapes](editor_overview.md#editor-in-the-org-chart-mode) from one parent to another in Editor in org chart and mind map modes. The shapes are dragged with their children items
- The ability to [style target items](guides/customization.md#styling-target-shapes) in Editor in org chart and mindmap modes

### API

- New events of the Diagram object: [`emptyAreaDblClick`](api/diagram/emptyareadblclick_event.md), [`emptyAreaMouseDown`](api/diagram/emptyareamousedown_event.md), [`lineTitleClick`](api/diagram/linetitleclick_event.md), [`lineTitleDblClick`](api/diagram/linetitledblclick_event.md), [`lineTitleMouseDown`](api/diagram/linetitlemousedown_event.md)
- New [Shape properties](shapes/configuration_properties.md#properties-specific-for-the-org-chart-mode) specific for the org chart mode: `assistant`, `partner`, `catchItem`, `giveItem`
- New [Shape properties](shapes/configuration_properties.md#properties-specific-for-the-mindmap-mode) specific for the mindmap mode: `catchItem`, `giveItem`
- New [Line properties](lines/configuration_properties.md#properties-specific-for-the-default-mode) specific for the default mode: `title`
- New methods of the Editor object: `setViewMode()`, `zoomIn()`, `zoomOut()`
- New events of the Editor object: [`beforeLineTitleMove`](api/diagram_editor/editor/events/beforelinetitlemove_event.md), [`afterLineTitleMove`](api/diagram_editor/editor/events/afterlinetitlemove_event.md), [`lineTitleMoveEnd`](api/diagram_editor/editor/events/linetitlemoveend_event.md), [`itemTarget`](api/diagram_editor/editor/events/itemtarget_event.md), [`beforeItemCatch`](api/diagram_editor/editor/events/beforeitemcatch_event.md), [`afterItemCatch`](api/diagram_editor/editor/events/afteritemcatch_event.md)
- New properties of the Editor object: [`itemsDraggable`](api/diagram_editor/editor/config/itemsdraggable_property.md)
- New HistoryManager methods: [`add()`](api/diagram_editor/historymanager/methods/add_method.md), [`disable()`](api/diagram_editor/historymanager/methods/disable_method.md), [`enable()`](api/diagram_editor/historymanager/methods/enable_method.md), [`isRedo()`](api/diagram_editor/historymanager/methods/isredo_method.md), [`redo()`](api/diagram_editor/historymanager/methods/redo_method.md), [`reset()`](api/diagram_editor/historymanager/methods/reset_method.md), [`undo()`](api/diagram_editor/historymanager/methods/undo_method.md)
- New HistoryManager properties: `disabled`, [`saveDelay`](api/diagram_editor/historymanager/config/savedelay_property.md)
- New Selection method: `getSubId()`

### Updates

- Updated events of [InlineEditor](/api/inline_editor/): *subHeaderId* parameter has been changed to *subId*
- Updated events of [Selection API](/api/selection/#events): *subId* parameter has been added
- The default type of the shape in the default mode has been changed to [*"rectangle"*](shapes/configuration_properties.md#common-properties)

### Fixes

- The performance has been improved for all types of diagrams
- Fix of the incorrect work of *undo/redo* buttons in Toolbar of Editor

## Version 4.0.1

Released on September 16, 2021

### Fixes

- Fix the display of connectors when rotating the shape
- Fix the minified styles of the diagram
- Fix the work of the algorithm when adding new items into the diagram editor in the org chart/mindmap modes
- Fix the work of the right panel of the editor when working with styles of the text

## Version 4.0

Released on September 7, 2021

<a href="https://dhtmlx.com/blog/dhtmlx-diagram-4-0-groups-swimlanes-angular-react-vue-demos/" target="_blank">Review of release on the blog</a>

### New functionality

- New diagram items are added: [Groups](/groups/), [Swimlanes](/swimlanes/)
- New sections in the left panel of the Diagram Editor are added: [Groups, Swimlanes](guides/diagram_editor/shapebar.md#default-sections)
- [New sidebar options are added to the right panel of the editor for Groups, Swimlanes](guides/diagram_editor/editbar.md)
- The ability to edit [Groups](guides/diagram_editor/grid_area.md#managing-groups) and [Swimlanes](guides/diagram_editor/grid_area.md#managing-swimlanes) via UI
- Extended list of [locale options](guides/localization.md)
- The ability to operate the cells of a swimlane via [CellManager API](/api/cell_manager/)
- The ability to edit the text of an item by double-clicking on it
- [DHTMLX Diagram with Angular](guides/integrations/angular_integration.md) demo is added
- [DHTMLX Diagram with React](guides/integrations/react_integration.md) demo is added
- [DHTMLX Diagram with Vue.js](guides/integrations/vue_integration.md) demo is added
- The ability [to add identical items with different styles and settings to the left panel of the editor](guides/diagram_editor/shapebar.md)

### API

- New [CellManager API](/api/cell_manager/) methods: [add()](api/cell_manager/add_method.md), [getCellId()](api/cell_manager/getcellid_method.md), [getCellIndex()](api/cell_manager/getcellindex_method.md), [getSubHeaderCellId()](api/cell_manager/getsubheadercellid_method.md), [getSubHeaderCellIndex()](api/cell_manager/getsubheadercellindex_method.md), [getSubHeaderType()](api/cell_manager/getsubheadertype_method.md), [move()](api/cell_manager/move_method.md), [remove()](api/cell_manager/remove_method.md), [resetSwimlane()](api/cell_manager/resetswimlane_method.md), [setSwimlane()](api/cell_manager/setswimlane_method.md), [validation()](api/cell_manager/validation_method.md)
- New [CellManager API](/api/cell_manager/) events: [afterCellsAdd](api/cell_manager/aftercellsadd_event.md), [afterCellsMove](api/cell_manager/aftercellsmove_event.md), [afterCellsRemove](api/cell_manager/aftercellsremove_event.md), [afterCellsValidation](api/cell_manager/aftercellsvalidation_event.md), [beforeCellsAdd](api/cell_manager/beforecellsadd_event.md), [beforeCellsMove](api/cell_manager/beforecellsmove_event.md), [beforeCellsRemove](api/cell_manager/beforecellsremove_event.md), [beforeCellsValidation](api/cell_manager/beforecellsvalidation_event.md)
- New events of the Diagram object: [afterSubmenuOpen](api/diagram/aftersubmenuopen_event.md), [beforeSubmenuOpen](api/diagram/beforesubmenuopen_event.md), [groupClick](api/diagram/groupclick_event.md), [groupDblClick](api/diagram/groupdblclick_event.md), [groupHeaderClick](api/diagram/groupheaderclick_event.md), [groupHeaderDblClick](api/diagram/groupheaderdblclick_event.md), [groupMouseDown](api/diagram/groupmousedown_event.md), [itemClick](api/diagram/itemclick_event.md), [itemDblClick](api/diagram/itemdblclick_event.md), [itemMouseDown](api/diagram/itemmousedown_event.md), [itemMouseOut](api/diagram/itemmouseout_event.md), [itemMouseOver](api/diagram/itemmouseover_event.md), [lineDblClick](api/diagram/linedblclick_event.md), [lineMouseDown](api/diagram/linemousedown_event.md)
- New events of the Editor object:  [shapeMoveEnd](api/diagram_editor/editor/events/shapemoveend_event.md), [beforeItemMove](api/diagram_editor/editor/events/beforeitemmove_event.md), [afterItemMove](api/diagram_editor/editor/events/afteritemmove_event.md), [itemMoveEnd](api/diagram_editor/editor/events/itemmoveend_event.md), [beforeGroupMove](api/diagram_editor/editor/events/beforegroupmove_event.md), [afterGroupMove](api/diagram_editor/editor/events/aftergroupmove_event.md), [groupMoveEnd](api/diagram_editor/editor/events/groupmoveend_event.md)
- New methods of DataCollection: [eachChild()](api/data_collection/eachchild_method.md), [eachParent()](api/data_collection/eachparent_method.md), [getRoot()](api/data_collection/getroot_method.md), [getRoots()](api/data_collection/getroots_method.md)
- New events of InlineEditor: [afterEditorClose](api/inline_editor/aftereditorclose_event.md), [afterEditorEditing](api/inline_editor/aftereditorediting_event.md), [afterEditorOpen](api/inline_editor/aftereditoropen_event.md), [beforeEditorClose](api/inline_editor/beforeeditorclose_event.md), [beforeEditorEditing](api/inline_editor/beforeeditorediting_event.md), [beforeEditorOpen](api/inline_editor/beforeeditoropen_event.md)
- New "editable" and "fixed" configuration attributes of the [shape object](shapes/configuration_properties.md)

### Updates

- Improved keyboard navigation
- Redesigned shapes
- Updated events of the Editor object: [beforeShapeMove](api/diagram_editor/editor/events/beforeshapemove_event.md) and [afterShapeMove](api/diagram_editor/editor/events/aftershapemove_event.md)
- Upgraded structure of Shape Collection API

### Fixes

- Fix the incorrect work of TypeScript type definitions in the editor
- Fix the issue which caused the toolbar button pressed in the editor, which is placed inside the HTML form, to trigger the form sending
- Now it is possible to resize an element only when the angle of its rotation is equal either to 0 or 360 degrees.
- Significant optimization of Diagram styles

## Version 3.1

Released on April 15, 2021

### New functionality

- [TypeScript Support](guides/using_typescript.md)
- New mindmap mode ([type:"mindmap"](api/diagram/type_property.md)) of DHTMLX Diagram is added
- The ability [to configure the direction of the child shapes relative to the root shape in the mindmap mode of Diagram](guides/diagram/configuration.md#arranging-shapes-in-the-mindmap-mode-of-diagram) via the [typeConfig](api/diagram/typeconfig_property.md) configuration property of the diagram object
- The ability [to add custom event handlers for custom shapes](shapes/custom_shape.md#event-handlers-for-custom-shapes) via the "eventHandlers" attribute of the [addShape()](api/diagram/addshape_method.md) method
- The ability to customize the personal toolbars for editing items in the [grid area](guides/diagram_editor/grid_area.md) via the [shapeToolbar](api/diagram_editor/editor/config/shapetoolbar_property.md) property of the Editor object
- New events of the Editor object: [BeforeShapeIconClick](api/diagram_editor/editor/events/beforeshapeiconclick_event.md) and [AfterShapeIconClick](api/diagram_editor/editor/events/aftershapeiconclick_event.md), [BeforeShapeMove](api/diagram_editor/editor/events/beforeshapemove_event.md) and [AfterShapeMove](api/diagram_editor/editor/events/aftershapeiconclick_event.md)
- The ability to cancel sending CSS styles to the export service via the [exportStyles](api/diagram/exportstyles_property.md) configuration option of the diagram object

### Updates

- The [type](api/diagram/type_property.md) configuration property of the diagram object is updated: new "default" and "mindmap" values are added
- The [collapseItem()](api/diagram/collapseitem_method.md) and [expandItem()](api/diagram/expanditem_method.md) methods are updated: the second "dir" parameter is added
- The [beforeCollapse](api/diagram/beforecollapse_event.md), [afterCollapse](api/diagram/aftercollapse_event.md), [beforeExpand](api/diagram/beforeexpand_event.md) and [afterExpand](api/diagram/afterexpand_event.md) events are updated: the second "dir" parameter is added

### Fixes

- Fix the issue with the selection module for all types of DHTMLX Diagram
- Fix the issue with the scroll of the diagram, which is initialized in the default mode, when applying the "showItem()" method to the scaled diagram
- Fix the incorrect work of DOM Parser with HTML templates
- Fix the issue that caused the root shape to be collapsed after collapsing any child shape
- Fix the issue with formatting the shape text
- Fix the issue that appeared after adding long text into the textarea field of the right panel of the editor
- Fix the issue with adding special chars to the text of custom shapes
- Fix the issue with warnings shown in the console for custom shapes
- Fix the script error thrown after deleting the root shape in the editor
- Fix the issue with the error shown in the console after applying the "Auto Layout" button in the editor when the editor is not configured
- Fix the issue that caused the type of the shape outline not to be applied after its changing in the default mode of the editor
- Fix the issue with tracking the shape parameters in the right panel of the editor which is initialized in the default mode
- Fix the issue with removing focus from the shape in the default mode of the editor
- Fix the issue with setting connectors between the shapes in the necessary order when the editor is initialized in the default mode
- Fix the incorrect work of the <kbd>Ctrl</kbd> + <kbd>A</kbd> combination in the org chart mode of the editor
- Fix the issue that caused the shapes to be pasted without connectors when the connected shapes are copied
- Now there is no the ability to remove the root shape from the editor using keyboard navigation when the editor is initialized in the org chart mode

## Version 3.0.4

Released on January 27, 2021

### Fixes

- Fix the incorrect behavior of the shape selected in the Editor, which is initialized in the default mode, when working with the input field on the page
- Fix the issue that caused a collapsed/expanded item not to work with its parent
- Fix the incorrect work of the [showItem()](api/diagram/showitem_method.md) method when the child item is hidden

## Version 3.0.3

Released on December 23, 2020

### Fixes

- Fix issue with the Diagram export service

## Version 3.0.2

Released on July 14, 2020

### Fixes

- Fix issue with importing data from JSON to the Editor which is initialized in the org chart mode
- Fix the incorrect work of the [addShape()](api/diagram/addshape_method.md) method while configuring the right panel of the editor
- Improved behavior of the historyManager control of the toolbar in the Editor

## Version 3.0.1

Released on May 29, 2020

### Fixes

- Fix issue with the [autoPlace()](api/diagram/autoplace_method.md) method
- Fix issue with PNG/PDF export modules

## Version 3.0

Released on May 12, 2020

### Breaking changes

The new update introduces some changes and improvements. Check the [Migration](migration.md#22---30) article to keep in step with the latest version.

### New functionality

- New [autoPlace()](api/diagram/autoplace_method.md) method and [autoplacement](api/diagram/autoplacement_property.md) property are added for [auto-arranging connected shapes](guides/manipulating_items.md#arranging-shapes-automatically) in the hierarchical structure
- [Ability to set the default configuration of a shape](guides/diagram/configuration.md#setting-the-default-configuration-of-a-shape) via the `defaults` property when initializing [Diagram](api/diagram/defaults_property.md) or [Diagram Editor](api/diagram_editor/editor/config/defaults_property.md)
- The [addShape()](api/diagram/addshape_method.md) method for [creating custom shapes](shapes/custom_shape.md) in Diagram and Diagram Editor is added
- New properties of the Editor object: `controls`, [defaults](api/diagram_editor/editor/config/defaults_property.md), `shapeSections`, `shapeBarWidth`, `scalePreview`, [scale](api/diagram_editor/editor/config/scale_property.md), `gapPreview`
- The *Grid Step* sidebar option is added to the [right panel of the Editor](guides/diagram_editor/editbar.md)
- Ability to hide/show any toolbar buttons of the Editor as well as the *Grid Step* sidebar option via the `controls` property of the Editor object
- Ability [to configure sidebar options for editing attributes of the custom shapes in the right panel of the editor](guides/diagram_editor/editbar.md) via the `properties` attribute of the [addShape()](api/diagram/addshape_method.md) method
- [Ability to customize sections in the left panel of the Editor](guides/diagram_editor/shapebar.md#custom-sections)
- [Possibility to customize the appearance of shapes rendered in the left panel of the Editor](guides/diagram_editor/shapebar.md) via the [preview](shapes/configuration_properties.md#properties-specific-for-the-default-mode) property of the shape object
- Ability [to select, copy, paste, delete, move several shapes in the Editor](guides/diagram_editor/grid_area.md#manipulating-multiple-items)
- Ability [to select and delete several connector lines](guides/diagram_editor/grid_area.md#manipulating-multiple-items) in the editor which is initialized in the default mode
- Ability to import data from a JSON file to the Editor via the ["Import Data"](guides/diagram_editor/toolbar.md) button of the toolbar
- The [destructor()](api/diagram/destructor_method.md) method is added

### Updates

- Ability to use custom HTML templates in IE
- Diagram Editor UI was updated and improved
- Ability to connect shapes from center to center
- A set of hotkeys is updated for the Editor
- The ability to set a connector line to the *text* shape in the editor which is initialized in the default mode
- Auto-fit of the content width of the *text* shape is added

## Version 2.2.1

Released on December 30, 2019

### Fixes

- Issue with IE support for the image loader in Diagram editor

## Version 2.2

Released on November 27, 2019

### New functionality

- Ability to create custom shapes via using SVG and HTML templates
- Ability to build diagrams with different types of shapes
- The ability to export data from the Diagram Editor to the JSON format via the Export data button of the [toolbar](guides/diagram_editor/toolbar.md)
- The [showExport](migration.md#toolbar-buttons-in-editor) option and `exportData` event are added into Diagram Editor

### Fixes

- Fix the issue with exporting a diagram into the PDF and PNG formats
- Fix incorrect work of the mouse events
- Fix the issue with deleting child shapes from the diagram which is initialized in the org chart mode
- Fix incorrect work of the right and left panels in Diagram Editor
- Fix the issue with auto-generating of the unique id's of shapes and connectors

## Version 2.1.1

Released on October 11, 2019

### Fixes
- Issues with an img-card in IE

## Version 2.1

Released on May 22, 2017

### New functionality

- Handy [Diagram editor](guides/diagram_editor/initialization.md) for building clear-cut diagrams
- Enriched set of configuration options for [shapes](shapes/configuration_properties.md) and [lines](lines/configuration_properties.md)
- Greater possibilities for customizing [Diagrams](guides/customization.md)

### Updates

- [Hotkeys](guides/diagram_editor/hot_keys.md) are added for editing Diagram in the editor
- New event [emptyAreaClick](api/diagram/emptyareaclick_event.md) is added
- The `lineGap` configuration option is added

## Version 2.0

Released on February 15, 2017

### Breaking changes

The API structure was totally reorganized and improved to simplify work with it. Follow the [Migration](migration.md#11---20) article to learn all the changes.

### New functionality

- Ability to create different diagrams and stylize them
- Variety of [shapes](shapes/default_shapes.md) and [lines](/lines/)
- [Export to PDF format](guides/data_export.md)
- [Export to PNG format](guides/data_export.md)

### Updates

- Ability to [find necessary shapes](guides/manipulating_items.md#finding-the-necessary-item)
- Ability to [filter shapes by specified criteria](guides/manipulating_items.md#filtering-items)
- Ability to [add a toolbar with icons for shapes](guides/diagram/configuration.md#setting-toolbar-for-shapes) to simplify interaction with them
- Enhanced performance
- Ability to adjust to any HTML container and built-in auto-sizing

## Version 1.1

Released on December 5, 2017

### New functionality

- [Using Editor in the org chart mode](api/diagram_editor/editor/config/type_property.md)
- Ability to [save and restore the state](guides/loading_data.md#saving-and-restoring-state)
- Extended [customization possibilities](guides/customization.md)

### Updates

- [Extended API](api/diagram/api_overview.md): new methods, properties and events

## Version 1.0

Released on September 29, 2017

### Initial functionality

- Organogram mode
- Vertical and horizontal autoplacement strategies
- Loading data from JSON
- API to manage data and branch state
