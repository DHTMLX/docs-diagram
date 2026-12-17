---
sidebar_label: Localization
title: Localization
description: You can learn about the Localization in the documentation of the DHTMLX JavaScript Diagram library. Browse developer guides and API reference, try out code examples and live demos, and download a free 30-day evaluation version of DHTMLX Diagram.
---

# Localization

You can localize the interface of the Diagram and the Diagram editor into any language, including the names and messages that screen readers read. For this, you need to provide the corresponding locale settings via the `dhx.i18n.setLocale()` method.
The method takes two parameters: the name of the locale, `"diagram"`, and an object that contains rules of localization for a particular country.

~~~jsx
//an example of English locale
const en = {
    addColumnLast: "Add column",
    addLeftShape: "Add left shape",
    addLineTitle: "Add title",
    addRightShape: "Add right shape",
    addRowLast: "Add row",
    addShape: "Add shape",
    alignHorizontalCenter: "Align horizontal center",
    alignHorizontalDistribution: "Distribute horizontal spacing",
    alignHorizontalLeft: "Align left",
    alignHorizontalRight: "Align right",
    alignVerticalBottom: "Align bottom",
    alignVerticalDistribution: "Distribute vertical spacing",
    alignVerticalMiddle: "Align vertical center",
    alignVerticalTop: "Align top",
    connect: "Connect",
    copy: "Duplicate",
    lineTitleAutoPositionDisable: "Disable title auto position",
    lineTitleAutoPositionEnable: "Enable title auto position",
    menu: "Menu",
    menuAddAssistant: "Add assistant",
    menuAddColumnLeft: "Add column left",
    menuAddColumnRight: "Add column right",
    menuAddPartner: "Add partner",
    menuAddRowDown: "Add row down",
    menuAddRowUp: "Add row up",
    menuAlignChildrenHorizontally: "Align children horizontally",
    menuAlignChildrenVertically: "Align children vertically",
    menuDelete: "Delete",
    menuDeleteCol: "Delete column",
    menuDeleteRow: "Delete row",
    menuMoveColumnLeft: "Move column left",
    menuMoveColumnRight: "Move column right",
    menuMoveRowDown: "Move row down",
    menuMoveRowUp: "Move row up",
    remove: "Delete",
    removePoint: "Delete point",
    text: "Text",
    title: "Title",

    aria_flowchart: "Flowchart",
    aria_orgChart: "Org chart",
    aria_mindMap: "Mind map",
    aria_pertChart: "PERT chart",
    aria_diagramRole: "diagram",
    aria_shape: "Shape",
    aria_shapeCard: "Card",
    aria_shapeImgCard: "Image card",
    aria_shapeText: "Text",
    aria_shapeTopic: "Topic",
    aria_shapeTask: "Task",
    aria_shapeMilestone: "Milestone",
    aria_shapeCircle: "Circle",
    aria_shapeRectangle: "Rectangle",
    aria_shapeTriangle: "Triangle",
    aria_shapeStart: "Start",
    aria_shapeEnd: "End",
    aria_shapeProcess: "Process",
    aria_shapeOutput: "Output",
    aria_shapeDecision: "Decision",
    aria_shapeDisplay: "Display",
    aria_shapeDocument: "Document",
    aria_shapeData: "Data",
    aria_shapeDatabase: "Database",
    aria_shapeInternal: "Internal storage",
    aria_shapeOffline: "Offline storage",
    aria_shapeDelay: "Delay",
    aria_shapePage: "Off-page connector",
    aria_shapeInput: "Manual input",
    aria_shapeOperation: "Manual operation",
    aria_shapePunchcard: "Punched card",
    aria_shapeSubroutine: "Subroutine",
    aria_shapeComment: "Comment",
    aria_shapeStorage: "Storage",
    aria_shapeExtract: "Extract",
    aria_shapeCollate: "Collate",
    aria_shapeOr: "Or",
    aria_shapeJunction: "Summing junction",
    aria_shapeKeyring: "Keyring",
    aria_shapeTape: "Tape",
    aria_shapePreparation: "Preparation",
    aria_shapeEndpoint: "Endpoint",
    aria_shapeRoll: "Roll",
    aria_leadsTo: "Leads to {name}.",
    aria_leadsToVia: "Leads to {name}, via {title}.",
    aria_comesFrom: "Comes from {name}.",
    aria_comesFromVia: "Comes from {name}, via {title}.",
    aria_lineRole: "line",
    aria_lineName: "Line from {from} to {to}",
    aria_lineNameWithTitle: "Line from {from} to {to}, {title}",
    aria_taskStart: "start {date}",
    aria_taskDuration: "duration {duration}",
    aria_taskEnd: "end {date}",
    aria_itemActions: "Item actions",
    aria_swimlaneActions: "Swimlane actions",
    aria_rowHeader: "row header",
    aria_columnHeader: "column header",
    aria_addShape: "Add {shape}",
    aria_textOf: "Text of {name}",
    aria_group: "Group",
    aria_swimlane: "Swimlane",
    aria_itemDeleted: "{name} deleted",
    aria_itemsDeleted: "{count} items deleted",
    aria_shapesConnected: "{from} connected to {to}",
    aria_noShapeLeft: "No shape to the left",
    aria_noShapeRight: "No shape to the right",
    aria_noShapeAbove: "No shape above",
    aria_noShapeBelow: "No shape below",
    aria_layoutDone: "Auto layout applied",
    aria_zoom: "Zoom {percent}%",
    aria_gridStepMinimum: "Grid step set to the minimum, {step}",
    aria_rowAddedAbove: "Row added above",
    aria_rowAddedBelow: "Row added below",
    aria_columnAddedLeft: "Column added to the left",
    aria_columnAddedRight: "Column added to the right",
    aria_rowMovedUp: "Row moved up",
    aria_rowMovedDown: "Row moved down",
    aria_columnMovedLeft: "Column moved left",
    aria_columnMovedRight: "Column moved right",
    aria_rowDeleted: "Row deleted",
    aria_columnDeleted: "Column deleted",
    aria_namedRowMovedUp: "{name} row moved up",
    aria_namedRowMovedDown: "{name} row moved down",
    aria_namedColumnMovedLeft: "{name} column moved left",
    aria_namedColumnMovedRight: "{name} column moved right",
    aria_namedRowDeleted: "{name} row deleted",
    aria_namedColumnDeleted: "{name} column deleted",
    aria_fieldX: "X",
    aria_fieldY: "Y",
    aria_fieldWidth: "Width",
    aria_fieldHeight: "Height",
    aria_fieldAngle: "Angle",
    aria_fieldFill: "Fill",
    aria_fieldStrokeColor: "Stroke color",
    aria_fieldStrokeStyle: "Stroke style",
    aria_fieldStrokeWidth: "Stroke width",
    aria_fieldStartArrow: "Start arrow",
    aria_fieldEndArrow: "End arrow",
    aria_fieldFontSize: "Font size",
    aria_fieldLineHeight: "Line height",
    aria_fieldTextColor: "Text color",
    aria_fieldBold: "Bold",
    aria_fieldItalic: "Italic",
    aria_fieldHorizontalAlignment: "Horizontal alignment",
    aria_fieldVerticalAlignment: "Vertical alignment",
    aria_fieldLineShape: "Line shape",
    aria_fieldHeaderPosition: "Header position",
    aria_alignLeft: "Align left",
    aria_alignCenter: "Align center",
    aria_alignRight: "Align right",
    aria_alignTop: "Align top",
    aria_alignMiddle: "Align middle",
    aria_alignBottom: "Align bottom",
    aria_positionTop: "Top",
    aria_positionBottom: "Bottom",
    aria_positionLeft: "Left",
    aria_positionRight: "Right",
    aria_lineStraight: "Straight",
    aria_lineElbow: "Elbow",
    aria_editorCommands: "Editor commands",
    aria_editorShapes: "Shapes",
    aria_editorProperties: "Properties",
    aria_editorRegion: "{region}, {editor}",
    aria_headerVisible: "Visible",
    aria_connectHotkey: "Alt+Shift+Arrow",
    aria_deleteHotkey: "Del",

    shapebar: {
        shapeSections: "Shapes",
        groupSections: "Groups",
        swimlaneSections: "Swimlanes",
        group: "Group",
        swimlaneCols: "Swimlane cols",
        swimlaneRows: "Swimlane rows",
        swimlaneMix: "Swimlane mix",
        untitled: "Untitled",
    },
    editbar: {
        arrange: "Arrange",
        border: "Border",
        fill: "Fill",
        gridStep: "Grid step",
        header: "Header",
        headerColor: "Header color",
        headerPosition: "Position",
        image: "Image",
        lineShape: "Line shape",
        lineStyle: "Line style",
        pointerView: "Pointer view",
        positionOffset: "Position offset",
        size: "Size",
        subheaderCols: "Subheader for columns",
        subheaderRows: "Subheader for rows",
        text: "Text",
        textAlignment: "Text alignment",
        textStyle: "Text style",
        title: "Title"
    },
    toolbar: {
        align: "Align",
        alignHorizontalCenter: "Horizontal center",
        alignHorizontalLeft: "Left",
        alignHorizontalRight: "Right",
        alignVerticalBottom: "Bottom",
        alignVerticalCenter: "Vertical center",
        alignVerticalTop: "Top",
        arrange: "Arrange",
        connectionPoints: "Connection points",
        copy: "Copy",
        copyStyle: "Copy style",
        distribute: "Distribute",
        distributeHorizontal: "Horizontal",
        distributeVertical: "Vertical",
        duplicate: "Duplicate",
        edit: "Edit",
        editbar: "Edit bar",
        export: "Export as",
        exportJson: "JSON",
        exportPdf: "PDF",
        exportPng: "PNG",
        file: "File",
        grid: "Grid",
        gridStep: "Grid step",
        importJson: "Import from JSON",
        itemsDraggable: "Draggable items",
        layout: "Auto layout",
        layoutMode: "Placement mode",
        layoutModeDirect: "Direct",
        layoutModeEdges: "Edges",
        layoutOrthogonal: "Orthogonal",
        layoutRadial: "Radial",
        magnetic: "Magnetic",
        paste: "Paste",
        pasteStyle: "Paste style",
        redo: "Redo",
        resizePoints: "Resize points",
        selectAll: "Select all",
        selectNone: "Select none",
        shapebar: "Shape bar",
        theme: "Theme",
        themeDark: "Dark",
        themeDarkContrast: "Dark contrast",
        themeLight: "Light",
        themeLightContrast: "Light contrast",
        undo: "Undo",
        view: "View",
        zoomIn: "Zoom in",
        zoomOut: "Zoom out"
    },
    hotkey: {
        "Alt+1": "Alt+1",
        "Alt+2": "Alt+2",
        "Alt+3": "Alt+3",

        "Ctrl+Z": "Ctrl+Z",
        "Ctrl+Shift+Z": "Ctrl+Shift+Z",
        "Ctrl+D": "Ctrl+D",
        "Ctrl+C": "Ctrl+C",
        "Ctrl+V": "Ctrl+V",
        "Ctrl+Alt+C": "Ctrl+Alt+C",
        "Ctrl+Alt+V": "Ctrl+Alt+V",
        "Ctrl+A": "Ctrl+A",
        "Ctrl+Shift+A": "Ctrl+Shift+A",
        "Ctrl+Mousewheel": "Ctrl+Mousewheel",

        "CMD+Z": "CMD+Z",
        "CMD+Shift+Z": "CMD+Shift+Z",
        "CMD+D": "CMD+D",
        "CMD+C": "CMD+C",
        "CMD+V": "CMD+V",
        "CMD+Alt+C": "CMD+Alt+C",
        "CMD+Alt+V": "CMD+Alt+V",
        "CMD+A": "CMD+A",
        "CMD+Shift+A": "CMD+Shift+A",
        "CMD+Mousewheel": "CMD+Mousewheel"
    }
};

dhx.i18n.setLocale("diagram", en);
~~~

After that, you need to initialize the editor and check how the labels' names have changed.

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default" // "default" | "org" | "mindmap"
    // other config options
});
~~~

If you call `setLocale()` after the editor is created, call the editor [`paint()`](api/diagram_editor/editor/methods/paint_method.md) method: the toolbar and the shapebar take the new strings when they are repainted, the editbar at the next selection, and the toolbar of an item when it is drawn. A partial `shapebar`, `toolbar`, `hotkey` or `editbar` object replaces the whole object, so include all its keys.

## Announcements

The editor announces to screen readers the changes that keyboard focus doesn't show, and the diagram announces the commands of the swimlane row and column menus. The `"addRowLast"` and `"addColumnLast"` controls of the swimlane toolbar in the editor announce a new row or column with the same messages. You translate these messages through the locale like any other label.

### Editor commands

| Key | Default | Announced when |
| --- | ------- | -------------- |
| `aria_itemDeleted` | `{name} deleted` | One item is deleted |
| `aria_itemsDeleted` | `{count} items deleted` | Several items are deleted at once |
| `aria_shapesConnected` | `{from} connected to {to}` | A line is added by `Alt+Shift+Arrow` or by the Connect control |
| `aria_noShapeLeft`, `aria_noShapeRight`, `aria_noShapeAbove`, `aria_noShapeBelow` | `No shape to the left`, `No shape to the right`, `No shape above`, `No shape below` | `Alt+Shift+Arrow` finds no shape in that direction |
| `aria_layoutDone` | `Auto layout applied` | Arrange → Auto layout → Orthogonal or Radial is applied |
| `aria_zoom` | `Zoom {percent}%` | The editor zooms in or out |
| `aria_gridStepMinimum` | `Grid step set to the minimum, {step}` | The grid step field corrects a value below its minimum |

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_itemDeleted: "{name} gelöscht",
    aria_itemsDeleted: "{count} Elemente gelöscht",
    aria_shapesConnected: "{from} mit {to} verbunden",
    aria_zoom: "Zoom {percent} %"
});
~~~

### Swimlane commands

`{name}` is the text of the subheader the command is run from. For a subheader without text, the key without `Named` is used.

| Key | Default | Announced when |
| --- | ------- | -------------- |
| `aria_rowAddedAbove`, `aria_rowAddedBelow` | `Row added above`, `Row added below` | A row is added above or below |
| `aria_columnAddedLeft`, `aria_columnAddedRight` | `Column added to the left`, `Column added to the right` | A column is added to the left or to the right |
| `aria_namedRowMovedUp`, `aria_namedRowMovedDown` | `{name} row moved up`, `{name} row moved down` | A row is moved |
| `aria_namedColumnMovedLeft`, `aria_namedColumnMovedRight` | `{name} column moved left`, `{name} column moved right` | A column is moved |
| `aria_namedRowDeleted`, `aria_namedColumnDeleted` | `{name} row deleted`, `{name} column deleted` | A row or a column is deleted |
| `aria_rowMovedUp`, `aria_rowMovedDown`, `aria_columnMovedLeft`, `aria_columnMovedRight`, `aria_rowDeleted`, `aria_columnDeleted` | `Row moved up`, `Row moved down`, `Column moved left`, `Column moved right`, `Row deleted`, `Column deleted` | The same, for a subheader without text |

### Custom announcements

When your code changes the diagram in another way, report the change with the [`announce()`](api/diagram/announce_method.md) method:

~~~jsx
diagram.autoPlace();
diagram.announce("Layout updated");
~~~

## Accessible names

Screen readers read the names of the diagram, its items and the parts of the editor. These names come from the locale as well.

| Key | Default | Applied to |
| --- | ------- | ---------- |
| `aria_flowchart`, `aria_orgChart`, `aria_mindMap`, `aria_pertChart` | `Flowchart`, `Org chart`, `Mind map`, `PERT chart` | The diagram without the [`ariaLabel`](api/diagram/arialabel_property.md) property, by its type |
| `aria_diagramRole` | `diagram` | The role description of a default or PERT diagram |
| `aria_shape`, `aria_shapeCard`, `aria_shapeImgCard`, `aria_shapeText`, `aria_shapeTopic`, `aria_shapeTask`, `aria_shapeMilestone`, `aria_shapeCircle` … `aria_shapeRoll` | `Shape`, `Card`, `Image card`, `Text`, `Topic`, `Task`, `Milestone`, `Circle` … `Roll` | The type of a shape, read with its name; the name of a shape without text |
| `aria_leadsTo`, `aria_leadsToVia`, `aria_comesFrom`, `aria_comesFromVia` | `Leads to {name}.`, `Leads to {name}, via {title}.`, `Comes from {name}.`, `Comes from {name}, via {title}.` | The connections of the focused shape |
| `aria_lineRole`, `aria_lineName`, `aria_lineNameWithTitle` | `line`, `Line from {from} to {to}`, `Line from {from} to {to}, {title}` | A line in the default mode of the editor |
| `aria_taskStart`, `aria_taskDuration`, `aria_taskEnd` | `start {date}`, `duration {duration}`, `end {date}` | The values in the name of a PERT task |
| `aria_group`, `aria_swimlane` | `Group`, `Swimlane` | A group, project or swimlane without header text |
| `aria_rowHeader`, `aria_columnHeader` | `row header`, `column header` | The role description of a swimlane subheader |
| `aria_itemActions`, `aria_swimlaneActions` | `Item actions`, `Swimlane actions` | The toolbar of an item and its item actions menu; the menu of a swimlane subheader |
| `aria_textOf` | `Text of {name}` | The inline text editor |
| `aria_addShape` | `Add {shape}` | A shape in the shapebar |
| `aria_editorCommands`, `aria_editorShapes`, `aria_editorProperties` | `Editor commands`, `Shapes`, `Properties` | The toolbar, the shapebar and the editbar of the editor |
| `aria_editorRegion` | `{region}, {editor}` | The toolbar, the shapebar and the editbar of an editor with the [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) property |
| `aria_fieldX` … `aria_fieldHeaderPosition`, `aria_alignLeft` … `aria_alignBottom`, `aria_positionTop` … `aria_positionRight`, `aria_lineStraight`, `aria_lineElbow` | `X` … `Header position`, `Align left` … `Align bottom`, `Top` … `Right`, `Straight`, `Elbow` | The fields, toggles and options of the editbar that have no visible label |
| `aria_headerVisible` | `Visible` | The text of the visibility toggle of a header and subheaders in the editbar |
| `aria_connectHotkey`, `aria_deleteHotkey` | `Alt+Shift+Arrow`, `Del` | The key text of the Connect command in the item actions menu and of the Delete command in the card menu |

The placeholders in curly braces (`{name}`, `{title}`, `{from}`, `{to}`, `{date}`, `{duration}`, `{shape}`, `{count}`, `{percent}`, `{step}`, `{region}`, `{editor}`) are substituted at runtime. Keep them in the translated string.

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_orgChart: "Organigramm",
    aria_shapeDecision: "Entscheidung",
    aria_leadsTo: "Führt zu {name}.",
    aria_addShape: "{shape} hinzufügen"
});
~~~

**Related samples**:

- [Diagram editor. Default mode. Localization](https://snippet.dhtmlx.com/sivvpbyg)
- [Diagram editor. Org chart mode. Localization](https://snippet.dhtmlx.com/7qt2mfu2)
