---
sidebar_label: 本地化
title: 本地化
description: 您可以在 DHTMLX JavaScript Diagram 库的文档中了解本地化相关内容。浏览开发者指南和 API 参考，试用代码示例和在线演示，并下载 DHTMLX Diagram 的免费 30 天评估版本。
---

# 本地化

您可以将 Diagram 和 Diagram 编辑器的界面本地化为任意语言，包括屏幕阅读器读出的名称和消息。为此，您需要通过 `dhx.i18n.setLocale()` 方法提供相应的区域设置。
该方法接受两个参数：区域设置的名称 `"diagram"`，以及一个包含特定国家/地区本地化规则的对象。

~~~jsx
// 英语区域设置示例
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

之后，您需要初始化编辑器，并检查标签名称的变化情况。

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default" // "default" | "org" | "mindmap"
    // 其他配置选项
});
~~~

如果您在编辑器创建后调用 `setLocale()`，请调用编辑器的 [`paint()`](api/diagram_editor/editor/methods/paint_method.md) 方法：工具栏和形状栏会在重新绘制时应用新的字符串，Editbar 会在下一次选择时应用，项目工具栏则在绘制时应用。部分的 `shapebar`、`toolbar`、`hotkey` 或 `editbar` 对象会替换整个对象，因此请包含该对象的所有键。

## 播报 {#announcements}

编辑器会向屏幕阅读器播报键盘焦点无法体现的变化，图表会播报泳道行和列菜单中的命令。编辑器中泳道工具栏的 `"addRowLast"` 和 `"addColumnLast"` 控件会使用相同的消息播报新增的行或列。您可以像翻译其他标签一样，通过区域设置翻译这些消息。

### 编辑器命令 {#editor-commands}

| 键 | 默认值 | 播报时机 |
| --- | ------- | -------- |
| `aria_itemDeleted` | `{name} deleted` | 删除一个项目时 |
| `aria_itemsDeleted` | `{count} items deleted` | 同时删除多个项目时 |
| `aria_shapesConnected` | `{from} connected to {to}` | 通过 `Alt+Shift+Arrow` 或 Connect 控件添加线条时 |
| `aria_noShapeLeft`, `aria_noShapeRight`, `aria_noShapeAbove`, `aria_noShapeBelow` | `No shape to the left`, `No shape to the right`, `No shape above`, `No shape below` | `Alt+Shift+Arrow` 在该方向上未找到形状时 |
| `aria_layoutDone` | `Auto layout applied` | 应用 Arrange → Auto layout → Orthogonal 或 Radial 时 |
| `aria_zoom` | `Zoom {percent}%` | 编辑器放大或缩小时 |
| `aria_gridStepMinimum` | `Grid step set to the minimum, {step}` | 网格步长字段将低于最小值的输入值修正时 |

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_itemDeleted: "{name} gelöscht",
    aria_itemsDeleted: "{count} Elemente gelöscht",
    aria_shapesConnected: "{from} mit {to} verbunden",
    aria_zoom: "Zoom {percent} %"
});
~~~

### 泳道命令 {#swimlane-commands}

`{name}` 是执行该命令所在子表头的文本。对于没有文本的子表头，则使用不带 `Named` 的键。

| 键 | 默认值 | 播报时机 |
| --- | ------- | -------- |
| `aria_rowAddedAbove`, `aria_rowAddedBelow` | `Row added above`, `Row added below` | 在上方或下方添加行时 |
| `aria_columnAddedLeft`, `aria_columnAddedRight` | `Column added to the left`, `Column added to the right` | 在左侧或右侧添加列时 |
| `aria_namedRowMovedUp`, `aria_namedRowMovedDown` | `{name} row moved up`, `{name} row moved down` | 移动行时 |
| `aria_namedColumnMovedLeft`, `aria_namedColumnMovedRight` | `{name} column moved left`, `{name} column moved right` | 移动列时 |
| `aria_namedRowDeleted`, `aria_namedColumnDeleted` | `{name} row deleted`, `{name} column deleted` | 删除行或列时 |
| `aria_rowMovedUp`, `aria_rowMovedDown`, `aria_columnMovedLeft`, `aria_columnMovedRight`, `aria_rowDeleted`, `aria_columnDeleted` | `Row moved up`, `Row moved down`, `Column moved left`, `Column moved right`, `Row deleted`, `Column deleted` | 对于没有文本的子表头，情况相同 |

### 自定义播报 {#custom-announcements}

当您的代码以其他方式更改图表时，请使用 [`announce()`](api/diagram/announce_method.md) 方法报告该更改：

~~~jsx
diagram.autoPlace();
diagram.announce("Layout updated");
~~~

## 无障碍名称 {#accessible-names}

屏幕阅读器会读出图表、图表项目以及编辑器各部分的名称。这些名称同样来自区域设置。

| 键 | 默认值 | 应用于 |
| --- | ------- | ------ |
| `aria_flowchart`, `aria_orgChart`, `aria_mindMap`, `aria_pertChart` | `Flowchart`, `Org chart`, `Mind map`, `PERT chart` | 没有设置 [`ariaLabel`](api/diagram/arialabel_property.md) 属性的图表，根据图表类型确定 |
| `aria_diagramRole` | `diagram` | 默认图表或 PERT 图表的角色描述 |
| `aria_shape`, `aria_shapeCard`, `aria_shapeImgCard`, `aria_shapeText`, `aria_shapeTopic`, `aria_shapeTask`, `aria_shapeMilestone`, `aria_shapeCircle` … `aria_shapeRoll` | `Shape`, `Card`, `Image card`, `Text`, `Topic`, `Task`, `Milestone`, `Circle` … `Roll` | 形状的类型，与其名称一起读出；没有文本的形状的名称 |
| `aria_leadsTo`, `aria_leadsToVia`, `aria_comesFrom`, `aria_comesFromVia` | `Leads to {name}.`, `Leads to {name}, via {title}.`, `Comes from {name}.`, `Comes from {name}, via {title}.` | 获得焦点的形状的连接 |
| `aria_lineRole`, `aria_lineName`, `aria_lineNameWithTitle` | `line`, `Line from {from} to {to}`, `Line from {from} to {to}, {title}` | 编辑器默认模式下的线条 |
| `aria_taskStart`, `aria_taskDuration`, `aria_taskEnd` | `start {date}`, `duration {duration}`, `end {date}` | PERT 任务名称中的数值 |
| `aria_group`, `aria_swimlane` | `Group`, `Swimlane` | 没有表头文本的分组、项目或泳道 |
| `aria_rowHeader`, `aria_columnHeader` | `row header`, `column header` | 泳道子表头的角色描述 |
| `aria_itemActions`, `aria_swimlaneActions` | `Item actions`, `Swimlane actions` | 项目工具栏及其项目操作菜单；泳道子表头的菜单 |
| `aria_textOf` | `Text of {name}` | 内联文本编辑器 |
| `aria_addShape` | `Add {shape}` | 形状栏中的形状 |
| `aria_editorCommands`, `aria_editorShapes`, `aria_editorProperties` | `Editor commands`, `Shapes`, `Properties` | 编辑器的工具栏、形状栏和 Editbar |
| `aria_editorRegion` | `{region}, {editor}` | 设置了 [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) 属性的编辑器的工具栏、形状栏和 Editbar |
| `aria_fieldX` … `aria_fieldHeaderPosition`, `aria_alignLeft` … `aria_alignBottom`, `aria_positionTop` … `aria_positionRight`, `aria_lineStraight`, `aria_lineElbow` | `X` … `Header position`, `Align left` … `Align bottom`, `Top` … `Right`, `Straight`, `Elbow` | Editbar 中没有可见标签的字段、切换开关和选项 |
| `aria_headerVisible` | `Visible` | Editbar 中表头和子表头的可见性切换开关文本 |
| `aria_connectHotkey`, `aria_deleteHotkey` | `Alt+Shift+Arrow`, `Del` | 项目操作菜单中 Connect 命令的按键文本，以及卡片菜单中 Delete 命令的按键文本 |

大括号中的占位符（`{name}`、`{title}`、`{from}`、`{to}`、`{date}`、`{duration}`、`{shape}`、`{count}`、`{percent}`、`{step}`、`{region}`、`{editor}`）会在运行时被替换。请在翻译后的字符串中保留这些占位符。

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_orgChart: "Organigramm",
    aria_shapeDecision: "Entscheidung",
    aria_leadsTo: "Führt zu {name}.",
    aria_addShape: "{shape} hinzufügen"
});
~~~

**相关示例**：

- [Diagram editor. 默认模式. 本地化](https://snippet.dhtmlx.com/sivvpbyg)
- [Diagram editor. 组织结构图模式. 本地化](https://snippet.dhtmlx.com/7qt2mfu2)
