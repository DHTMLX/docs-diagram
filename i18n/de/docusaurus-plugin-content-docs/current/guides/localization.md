---
sidebar_label: Lokalisierung
title: Lokalisierung
description: In der Dokumentation der DHTMLX-JavaScript-Diagram-Bibliothek erfahren Sie mehr über die Lokalisierung. Durchsuchen Sie Entwicklerhandbücher und die API-Referenz, probieren Sie Codebeispiele und Live-Demos aus, und laden Sie eine kostenlose 30-Tage-Testversion von DHTMLX Diagram herunter.
---

# Lokalisierung {#localization}

Sie können die Oberfläche des Diagrams und des Diagram Editors in jede beliebige Sprache lokalisieren, einschließlich der Namen und Meldungen, die Screenreader vorlesen. Dazu müssen Sie die entsprechenden Spracheinstellungen über die Methode `dhx.i18n.setLocale()` bereitstellen.
Die Methode nimmt zwei Parameter entgegen: den Namen der Locale, `"diagram"`, und ein Objekt, das die Lokalisierungsregeln für ein bestimmtes Land enthält.

~~~jsx
// Beispiel für eine englische Locale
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

Initialisieren Sie anschließend den Editor und überprüfen Sie, wie sich die Bezeichnungen der Labels geändert haben.

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default" // "default" | "org" | "mindmap"
    // weitere Konfigurationsoptionen
});
~~~

Wenn Sie `setLocale()` aufrufen, nachdem der Editor bereits erstellt wurde, rufen Sie die Methode [`paint()`](api/diagram_editor/editor/methods/paint_method.md) des Editors auf: Die Toolbar und die Shapebar übernehmen die neuen Zeichenketten, wenn sie neu gezeichnet werden, die Editbar bei der nächsten Auswahl und die Toolbar eines Elements, wenn es gezeichnet wird. Ein partielles Objekt `shapebar`, `toolbar`, `hotkey` oder `editbar` ersetzt das gesamte Objekt, daher müssen Sie alle seine Schlüssel angeben.

## Ansagen {#announcements}

Der Editor sagt Screenreadern die Änderungen an, die der Tastaturfokus nicht zeigt, und das Diagramm sagt die Befehle der Zeilen- und Spaltenmenüs der Swimlane an. Die Steuerelemente `"addRowLast"` und `"addColumnLast"` der Swimlane-Toolbar im Editor sagen eine neue Zeile oder Spalte mit denselben Meldungen an. Sie übersetzen diese Meldungen über die Locale wie jedes andere Label.

### Editor-Befehle {#editor-commands}

| Schlüssel | Standard | Angesagt bei |
| --- | ------- | -------------- |
| `aria_itemDeleted` | `{name} deleted` | Ein Element wird gelöscht |
| `aria_itemsDeleted` | `{count} items deleted` | Mehrere Elemente werden gleichzeitig gelöscht |
| `aria_shapesConnected` | `{from} connected to {to}` | Eine Linie wird über `Alt+Shift+Arrow` oder das Connect-Steuerelement hinzugefügt |
| `aria_noShapeLeft`, `aria_noShapeRight`, `aria_noShapeAbove`, `aria_noShapeBelow` | `No shape to the left`, `No shape to the right`, `No shape above`, `No shape below` | `Alt+Shift+Arrow` findet keine Form in dieser Richtung |
| `aria_layoutDone` | `Auto layout applied` | Arrange → Auto layout → Orthogonal oder Radial wird angewendet |
| `aria_zoom` | `Zoom {percent}%` | Der Editor zoomt hinein oder heraus |
| `aria_gridStepMinimum` | `Grid step set to the minimum, {step}` | Das Feld für den Rasterschritt korrigiert einen Wert unterhalb seines Minimums |

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_itemDeleted: "{name} gelöscht",
    aria_itemsDeleted: "{count} Elemente gelöscht",
    aria_shapesConnected: "{from} mit {to} verbunden",
    aria_zoom: "Zoom {percent} %"
});
~~~

### Swimlane-Befehle {#swimlane-commands}

`{name}` ist der Text der Unterkopfzeile, aus der der Befehl ausgeführt wird. Für eine Unterkopfzeile ohne Text wird der Schlüssel ohne `Named` verwendet.

| Schlüssel | Standard | Angesagt bei |
| --- | ------- | -------------- |
| `aria_rowAddedAbove`, `aria_rowAddedBelow` | `Row added above`, `Row added below` | Eine Zeile wird oberhalb oder unterhalb hinzugefügt |
| `aria_columnAddedLeft`, `aria_columnAddedRight` | `Column added to the left`, `Column added to the right` | Eine Spalte wird links oder rechts hinzugefügt |
| `aria_namedRowMovedUp`, `aria_namedRowMovedDown` | `{name} row moved up`, `{name} row moved down` | Eine Zeile wird verschoben |
| `aria_namedColumnMovedLeft`, `aria_namedColumnMovedRight` | `{name} column moved left`, `{name} column moved right` | Eine Spalte wird verschoben |
| `aria_namedRowDeleted`, `aria_namedColumnDeleted` | `{name} row deleted`, `{name} column deleted` | Eine Zeile oder eine Spalte wird gelöscht |
| `aria_rowMovedUp`, `aria_rowMovedDown`, `aria_columnMovedLeft`, `aria_columnMovedRight`, `aria_rowDeleted`, `aria_columnDeleted` | `Row moved up`, `Row moved down`, `Column moved left`, `Column moved right`, `Row deleted`, `Column deleted` | Dasselbe, für eine Unterkopfzeile ohne Text |

### Benutzerdefinierte Ansagen {#custom-announcements}

Wenn Ihr Code das Diagramm auf andere Weise ändert, melden Sie die Änderung mit der Methode [`announce()`](api/diagram/announce_method.md):

~~~jsx
diagram.autoPlace();
diagram.announce("Layout updated");
~~~

## Zugängliche Namen {#accessible-names}

Screenreader lesen die Namen des Diagramms, seiner Elemente und der Teile des Editors vor. Auch diese Namen stammen aus der Locale.

| Schlüssel | Standard | Gilt für |
| --- | ------- | ---------- |
| `aria_flowchart`, `aria_orgChart`, `aria_mindMap`, `aria_pertChart` | `Flowchart`, `Org chart`, `Mind map`, `PERT chart` | Das Diagramm ohne die Eigenschaft [`ariaLabel`](api/diagram/arialabel_property.md), nach seinem Typ |
| `aria_diagramRole` | `diagram` | Die Rollenbeschreibung eines Standard- oder PERT-Diagramms |
| `aria_shape`, `aria_shapeCard`, `aria_shapeImgCard`, `aria_shapeText`, `aria_shapeTopic`, `aria_shapeTask`, `aria_shapeMilestone`, `aria_shapeCircle` … `aria_shapeRoll` | `Shape`, `Card`, `Image card`, `Text`, `Topic`, `Task`, `Milestone`, `Circle` … `Roll` | Der Typ einer Form, vorgelesen zusammen mit ihrem Namen; der Name einer Form ohne Text |
| `aria_leadsTo`, `aria_leadsToVia`, `aria_comesFrom`, `aria_comesFromVia` | `Leads to {name}.`, `Leads to {name}, via {title}.`, `Comes from {name}.`, `Comes from {name}, via {title}.` | Die Verbindungen der fokussierten Form |
| `aria_lineRole`, `aria_lineName`, `aria_lineNameWithTitle` | `line`, `Line from {from} to {to}`, `Line from {from} to {to}, {title}` | Eine Linie im Standardmodus des Editors |
| `aria_taskStart`, `aria_taskDuration`, `aria_taskEnd` | `start {date}`, `duration {duration}`, `end {date}` | Die Werte im Namen einer PERT-Aufgabe |
| `aria_group`, `aria_swimlane` | `Group`, `Swimlane` | Eine Gruppe, ein Projekt oder eine Swimlane ohne Kopfzeilentext |
| `aria_rowHeader`, `aria_columnHeader` | `row header`, `column header` | Die Rollenbeschreibung einer Swimlane-Unterkopfzeile |
| `aria_itemActions`, `aria_swimlaneActions` | `Item actions`, `Swimlane actions` | Die Toolbar eines Elements und sein Aktionsmenü; das Menü einer Swimlane-Unterkopfzeile |
| `aria_textOf` | `Text of {name}` | Der Inline-Texteditor |
| `aria_addShape` | `Add {shape}` | Eine Form in der Shapebar |
| `aria_editorCommands`, `aria_editorShapes`, `aria_editorProperties` | `Editor commands`, `Shapes`, `Properties` | Die Toolbar, die Shapebar und die Editbar des Editors |
| `aria_editorRegion` | `{region}, {editor}` | Die Toolbar, die Shapebar und die Editbar eines Editors mit der Eigenschaft [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) |
| `aria_fieldX` … `aria_fieldHeaderPosition`, `aria_alignLeft` … `aria_alignBottom`, `aria_positionTop` … `aria_positionRight`, `aria_lineStraight`, `aria_lineElbow` | `X` … `Header position`, `Align left` … `Align bottom`, `Top` … `Right`, `Straight`, `Elbow` | Die Felder, Umschalter und Optionen der Editbar, die kein sichtbares Label haben |
| `aria_headerVisible` | `Visible` | Der Text des Sichtbarkeits-Umschalters einer Kopfzeile und der Unterkopfzeilen in der Editbar |
| `aria_connectHotkey`, `aria_deleteHotkey` | `Alt+Shift+Arrow`, `Del` | Der Tastentext des Connect-Befehls im Aktionsmenü des Elements und des Delete-Befehls im Kartenmenü |

Die Platzhalter in geschweiften Klammern (`{name}`, `{title}`, `{from}`, `{to}`, `{date}`, `{duration}`, `{shape}`, `{count}`, `{percent}`, `{step}`, `{region}`, `{editor}`) werden zur Laufzeit ersetzt. Behalten Sie sie in der übersetzten Zeichenkette bei.

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_orgChart: "Organigramm",
    aria_shapeDecision: "Entscheidung",
    aria_leadsTo: "Führt zu {name}.",
    aria_addShape: "{shape} hinzufügen"
});
~~~

**Verwandte Beispiele**:

- [Diagram Editor. Standardmodus. Lokalisierung](https://snippet.dhtmlx.com/sivvpbyg)
- [Diagram Editor. Organigramm-Modus. Lokalisierung](https://snippet.dhtmlx.com/7qt2mfu2)
