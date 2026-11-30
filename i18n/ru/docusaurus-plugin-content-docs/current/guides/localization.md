---
sidebar_label: Локализация
title: Локализация
description: Вы можете узнать больше о локализации в документации библиотеки DHTMLX JavaScript Diagram. Изучайте руководства для разработчиков и справочник API, пробуйте примеры кода и живые демонстрации, а также загрузите бесплатную 30-дневную ознакомительную версию DHTMLX Diagram.
---

# Локализация {#localization}

Вы можете локализовать интерфейс Diagram и редактора Diagram на любой язык, включая имена и сообщения, которые читают скринридеры. Для этого нужно указать соответствующие настройки локали с помощью метода `dhx.i18n.setLocale()`.
Метод принимает два параметра: имя локали, `"diagram"`, и объект, содержащий правила локализации для конкретной страны.

~~~jsx
//пример английской локали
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

После этого нужно инициализировать редактор и проверить, как изменились названия меток.

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default" // "default" | "org" | "mindmap"
    // другие параметры конфигурации
});
~~~

Если вы вызываете `setLocale()` после создания редактора, вызовите метод редактора [`paint()`](api/diagram_editor/editor/methods/paint_method.md): панель инструментов и панель фигур получают новые строки при перерисовке, панель редактирования — при следующем выделении, а панель инструментов элемента — при его отрисовке. Частичный объект `shapebar`, `toolbar`, `hotkey` или `editbar` заменяет весь объект целиком, поэтому включайте в него все его ключи.

## Объявления {#announcements}

Редактор объявляет скринридерам изменения, которые не отражает фокус клавиатуры, а диаграмма объявляет команды меню строк и столбцов дорожки. Элементы `"addRowLast"` и `"addColumnLast"` панели инструментов дорожки в редакторе объявляют новую строку или столбец теми же сообщениями. Вы переводите эти сообщения через локаль так же, как и любую другую метку.

### Команды редактора {#editor-commands}

| Ключ | Значение по умолчанию | Когда объявляется |
| --- | ------- | -------------- |
| `aria_itemDeleted` | `{name} deleted` | Удаляется один элемент |
| `aria_itemsDeleted` | `{count} items deleted` | Одновременно удаляется несколько элементов |
| `aria_shapesConnected` | `{from} connected to {to}` | Линия добавляется с помощью `Alt+Shift+Arrow` или элемента Connect |
| `aria_noShapeLeft`, `aria_noShapeRight`, `aria_noShapeAbove`, `aria_noShapeBelow` | `No shape to the left`, `No shape to the right`, `No shape above`, `No shape below` | `Alt+Shift+Arrow` не находит фигуру в этом направлении |
| `aria_layoutDone` | `Auto layout applied` | Применяется Arrange → Auto layout → Orthogonal или Radial |
| `aria_zoom` | `Zoom {percent}%` | Редактор увеличивает или уменьшает масштаб |
| `aria_gridStepMinimum` | `Grid step set to the minimum, {step}` | Поле шага сетки исправляет значение ниже минимального |

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_itemDeleted: "{name} gelöscht",
    aria_itemsDeleted: "{count} Elemente gelöscht",
    aria_shapesConnected: "{from} mit {to} verbunden",
    aria_zoom: "Zoom {percent} %"
});
~~~

### Команды дорожки {#swimlane-commands}

`{name}` — это текст подзаголовка, из которого выполняется команда. Для подзаголовка без текста используется ключ без `Named`.

| Ключ | Значение по умолчанию | Когда объявляется |
| --- | ------- | -------------- |
| `aria_rowAddedAbove`, `aria_rowAddedBelow` | `Row added above`, `Row added below` | Строка добавляется выше или ниже |
| `aria_columnAddedLeft`, `aria_columnAddedRight` | `Column added to the left`, `Column added to the right` | Столбец добавляется слева или справа |
| `aria_namedRowMovedUp`, `aria_namedRowMovedDown` | `{name} row moved up`, `{name} row moved down` | Строка перемещается |
| `aria_namedColumnMovedLeft`, `aria_namedColumnMovedRight` | `{name} column moved left`, `{name} column moved right` | Столбец перемещается |
| `aria_namedRowDeleted`, `aria_namedColumnDeleted` | `{name} row deleted`, `{name} column deleted` | Строка или столбец удаляется |
| `aria_rowMovedUp`, `aria_rowMovedDown`, `aria_columnMovedLeft`, `aria_columnMovedRight`, `aria_rowDeleted`, `aria_columnDeleted` | `Row moved up`, `Row moved down`, `Column moved left`, `Column moved right`, `Row deleted`, `Column deleted` | То же самое для подзаголовка без текста |

### Пользовательские объявления {#custom-announcements}

Если ваш код изменяет диаграмму каким-либо другим способом, сообщите об изменении с помощью метода [`announce()`](api/diagram/announce_method.md):

~~~jsx
diagram.autoPlace();
diagram.announce("Layout updated");
~~~

## Доступные имена {#accessible-names}

Скринридеры читают имена диаграммы, её элементов и частей редактора. Эти имена также берутся из локали.

| Ключ | Значение по умолчанию | Применяется к |
| --- | ------- | ---------- |
| `aria_flowchart`, `aria_orgChart`, `aria_mindMap`, `aria_pertChart` | `Flowchart`, `Org chart`, `Mind map`, `PERT chart` | Диаграмма без свойства [`ariaLabel`](api/diagram/arialabel_property.md), по её типу |
| `aria_diagramRole` | `diagram` | Описание роли диаграммы по умолчанию или диаграммы PERT |
| `aria_shape`, `aria_shapeCard`, `aria_shapeImgCard`, `aria_shapeText`, `aria_shapeTopic`, `aria_shapeTask`, `aria_shapeMilestone`, `aria_shapeCircle` … `aria_shapeRoll` | `Shape`, `Card`, `Image card`, `Text`, `Topic`, `Task`, `Milestone`, `Circle` … `Roll` | Тип фигуры, который читается вместе с её именем; имя фигуры без текста |
| `aria_leadsTo`, `aria_leadsToVia`, `aria_comesFrom`, `aria_comesFromVia` | `Leads to {name}.`, `Leads to {name}, via {title}.`, `Comes from {name}.`, `Comes from {name}, via {title}.` | Связи фигуры в фокусе |
| `aria_lineRole`, `aria_lineName`, `aria_lineNameWithTitle` | `line`, `Line from {from} to {to}`, `Line from {from} to {to}, {title}` | Линия в режиме по умолчанию редактора |
| `aria_taskStart`, `aria_taskDuration`, `aria_taskEnd` | `start {date}`, `duration {duration}`, `end {date}` | Значения в имени задачи PERT |
| `aria_group`, `aria_swimlane` | `Group`, `Swimlane` | Группа, проект или дорожка без текста заголовка |
| `aria_rowHeader`, `aria_columnHeader` | `row header`, `column header` | Описание роли подзаголовка дорожки |
| `aria_itemActions`, `aria_swimlaneActions` | `Item actions`, `Swimlane actions` | Панель инструментов элемента и его меню действий элемента; меню подзаголовка дорожки |
| `aria_textOf` | `Text of {name}` | Встроенный текстовый редактор |
| `aria_addShape` | `Add {shape}` | Фигура на панели фигур |
| `aria_editorCommands`, `aria_editorShapes`, `aria_editorProperties` | `Editor commands`, `Shapes`, `Properties` | Панель инструментов, панель фигур и панель редактирования редактора |
| `aria_editorRegion` | `{region}, {editor}` | Панель инструментов, панель фигур и панель редактирования редактора со свойством [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) |
| `aria_fieldX` … `aria_fieldHeaderPosition`, `aria_alignLeft` … `aria_alignBottom`, `aria_positionTop` … `aria_positionRight`, `aria_lineStraight`, `aria_lineElbow` | `X` … `Header position`, `Align left` … `Align bottom`, `Top` … `Right`, `Straight`, `Elbow` | Поля, переключатели и параметры панели редактирования без видимой метки |
| `aria_headerVisible` | `Visible` | Текст переключателя видимости заголовка и подзаголовков на панели редактирования |
| `aria_connectHotkey`, `aria_deleteHotkey` | `Alt+Shift+Arrow`, `Del` | Текст клавиши команды Connect в меню действий элемента и команды Delete в меню карточки |

Заполнители в фигурных скобках (`{name}`, `{title}`, `{from}`, `{to}`, `{date}`, `{duration}`, `{shape}`, `{count}`, `{percent}`, `{step}`, `{region}`, `{editor}`) подставляются во время выполнения. Сохраняйте их в переведённой строке.

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_orgChart: "Organigramm",
    aria_shapeDecision: "Entscheidung",
    aria_leadsTo: "Führt zu {name}.",
    aria_addShape: "{shape} hinzufügen"
});
~~~

**Связанные примеры**:

- [Diagram editor. Режим по умолчанию. Локализация](https://snippet.dhtmlx.com/sivvpbyg)
- [Diagram editor. Режим org chart. Локализация](https://snippet.dhtmlx.com/7qt2mfu2)
