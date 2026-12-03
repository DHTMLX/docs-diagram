---
sidebar_label: 현지화
title: 현지화
description: DHTMLX JavaScript Diagram 라이브러리 문서에서 현지화에 대해 알아볼 수 있습니다. 개발자 가이드와 API 참조를 살펴보고, 코드 예제와 라이브 데모를 사용해 보며, DHTMLX Diagram의 무료 30일 평가판을 다운로드하세요.
---

# 현지화

Diagram 및 Diagram 에디터의 인터페이스를 원하는 언어로 현지화할 수 있으며, 스크린 리더가 읽는 이름과 메시지도 포함됩니다. 이를 위해서는 `dhx.i18n.setLocale()` 메서드를 통해 해당 로케일 설정을 제공해야 합니다.
이 메서드는 두 개의 매개변수를 받습니다. 로케일 이름인 `"diagram"`과 특정 국가의 현지화 규칙을 포함하는 객체입니다.

~~~jsx
// 영어 로케일의 예시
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

그런 다음 에디터를 초기화하고 레이블 이름이 어떻게 변경되었는지 확인하세요.

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default" // "default" | "org" | "mindmap"
    // 기타 구성 옵션
});
~~~

`setLocale()`를 에디터가 생성된 후에 호출하는 경우, 에디터의 [`paint()`](api/diagram_editor/editor/methods/paint_method.md) 메서드를 호출하세요. 툴바와 Shapebar는 다시 그려질 때, Editbar는 다음 선택 시, 항목 툴바는 그려질 때 새 문자열을 적용합니다. `shapebar`, `toolbar`, `hotkey`, `editbar` 객체의 일부만 지정해도 전체 객체가 교체되므로 모든 키를 포함해야 합니다.

## 안내 {#announcements}

에디터는 키보드 포커스로 나타나지 않는 변경 사항을 스크린 리더에 안내하며, diagram은 스윔레인 행 및 열 메뉴의 명령을 안내합니다. 에디터의 스윔레인 툴바에 있는 `"addRowLast"` 및 `"addColumnLast"` 컨트롤은 동일한 메시지로 새 행이나 열을 안내합니다. 이러한 메시지는 다른 레이블과 마찬가지로 로케일을 통해 번역합니다.

### 에디터 명령 {#editor-commands}

| 키 | 기본값 | 안내 시점 |
| --- | ------- | -------------- |
| `aria_itemDeleted` | `{name} deleted` | 항목 하나가 삭제됩니다 |
| `aria_itemsDeleted` | `{count} items deleted` | 여러 항목이 한 번에 삭제됩니다 |
| `aria_shapesConnected` | `{from} connected to {to}` | `Alt+Shift+Arrow` 또는 "Connect" 컨트롤로 선이 추가됩니다 |
| `aria_noShapeLeft`, `aria_noShapeRight`, `aria_noShapeAbove`, `aria_noShapeBelow` | `No shape to the left`, `No shape to the right`, `No shape above`, `No shape below` | `Alt+Shift+Arrow`가 해당 방향에서 도형을 찾지 못합니다 |
| `aria_layoutDone` | `Auto layout applied` | Arrange → Auto layout → Orthogonal 또는 Radial이 적용됩니다 |
| `aria_zoom` | `Zoom {percent}%` | 에디터가 확대되거나 축소됩니다 |
| `aria_gridStepMinimum` | `Grid step set to the minimum, {step}` | 그리드 스텝 필드가 최소값 미만의 값을 수정합니다 |

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_itemDeleted: "{name} gelöscht",
    aria_itemsDeleted: "{count} Elemente gelöscht",
    aria_shapesConnected: "{from} mit {to} verbunden",
    aria_zoom: "Zoom {percent} %"
});
~~~

### 스윔레인 명령 {#swimlane-commands}

`{name}`은 명령이 실행되는 서브헤더의 텍스트입니다. 텍스트가 없는 서브헤더의 경우 `Named`가 없는 키가 사용됩니다.

| 키 | 기본값 | 안내 시점 |
| --- | ------- | -------------- |
| `aria_rowAddedAbove`, `aria_rowAddedBelow` | `Row added above`, `Row added below` | 행이 위 또는 아래에 추가됩니다 |
| `aria_columnAddedLeft`, `aria_columnAddedRight` | `Column added to the left`, `Column added to the right` | 열이 왼쪽 또는 오른쪽에 추가됩니다 |
| `aria_namedRowMovedUp`, `aria_namedRowMovedDown` | `{name} row moved up`, `{name} row moved down` | 행이 이동됩니다 |
| `aria_namedColumnMovedLeft`, `aria_namedColumnMovedRight` | `{name} column moved left`, `{name} column moved right` | 열이 이동됩니다 |
| `aria_namedRowDeleted`, `aria_namedColumnDeleted` | `{name} row deleted`, `{name} column deleted` | 행 또는 열이 삭제됩니다 |
| `aria_rowMovedUp`, `aria_rowMovedDown`, `aria_columnMovedLeft`, `aria_columnMovedRight`, `aria_rowDeleted`, `aria_columnDeleted` | `Row moved up`, `Row moved down`, `Column moved left`, `Column moved right`, `Row deleted`, `Column deleted` | 텍스트가 없는 서브헤더에서도 동일합니다 |

### 사용자 지정 안내 {#custom-announcements}

코드가 다른 방식으로 diagram을 변경하는 경우, [`announce()`](api/diagram/announce_method.md) 메서드로 변경 사항을 알리세요.

~~~jsx
diagram.autoPlace();
diagram.announce("Layout updated");
~~~

## 접근 가능한 이름 {#accessible-names}

스크린 리더는 diagram과 그 항목, 에디터의 각 부분의 이름을 읽습니다. 이러한 이름도 로케일에서 가져옵니다.

| 키 | 기본값 | 적용 대상 |
| --- | ------- | ---------- |
| `aria_flowchart`, `aria_orgChart`, `aria_mindMap`, `aria_pertChart` | `Flowchart`, `Org chart`, `Mind map`, `PERT chart` | [`ariaLabel`](api/diagram/arialabel_property.md) 속성이 없는 diagram, 유형별 |
| `aria_diagramRole` | `diagram` | 기본 모드 또는 PERT 모드 diagram의 역할 설명 |
| `aria_shape`, `aria_shapeCard`, `aria_shapeImgCard`, `aria_shapeText`, `aria_shapeTopic`, `aria_shapeTask`, `aria_shapeMilestone`, `aria_shapeCircle` … `aria_shapeRoll` | `Shape`, `Card`, `Image card`, `Text`, `Topic`, `Task`, `Milestone`, `Circle` … `Roll` | 이름과 함께 읽히는 도형의 유형; 텍스트가 없는 도형의 이름 |
| `aria_leadsTo`, `aria_leadsToVia`, `aria_comesFrom`, `aria_comesFromVia` | `Leads to {name}.`, `Leads to {name}, via {title}.`, `Comes from {name}.`, `Comes from {name}, via {title}.` | 포커스된 도형의 연결 |
| `aria_lineRole`, `aria_lineName`, `aria_lineNameWithTitle` | `line`, `Line from {from} to {to}`, `Line from {from} to {to}, {title}` | 에디터의 기본 모드에 있는 선 |
| `aria_taskStart`, `aria_taskDuration`, `aria_taskEnd` | `start {date}`, `duration {duration}`, `end {date}` | PERT 작업 이름의 값 |
| `aria_group`, `aria_swimlane` | `Group`, `Swimlane` | 헤더 텍스트가 없는 그룹, 프로젝트 또는 스윔레인 |
| `aria_rowHeader`, `aria_columnHeader` | `row header`, `column header` | 스윔레인 서브헤더의 역할 설명 |
| `aria_itemActions`, `aria_swimlaneActions` | `Item actions`, `Swimlane actions` | 항목 툴바와 항목 작업 메뉴; 스윔레인 서브헤더의 메뉴 |
| `aria_textOf` | `Text of {name}` | 인라인 텍스트 편집기 |
| `aria_addShape` | `Add {shape}` | Shapebar의 도형 |
| `aria_editorCommands`, `aria_editorShapes`, `aria_editorProperties` | `Editor commands`, `Shapes`, `Properties` | 에디터의 툴바, Shapebar, Editbar |
| `aria_editorRegion` | `{region}, {editor}` | [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) 속성이 있는 에디터의 툴바, Shapebar, Editbar |
| `aria_fieldX` … `aria_fieldHeaderPosition`, `aria_alignLeft` … `aria_alignBottom`, `aria_positionTop` … `aria_positionRight`, `aria_lineStraight`, `aria_lineElbow` | `X` … `Header position`, `Align left` … `Align bottom`, `Top` … `Right`, `Straight`, `Elbow` | 보이는 레이블이 없는 Editbar의 필드, 토글, 옵션 |
| `aria_headerVisible` | `Visible` | Editbar에서 헤더와 서브헤더의 표시 토글 텍스트 |
| `aria_connectHotkey`, `aria_deleteHotkey` | `Alt+Shift+Arrow`, `Del` | 항목 작업 메뉴의 "Connect" 명령과 카드 메뉴의 "Delete" 명령의 키 텍스트 |

중괄호로 된 플레이스홀더(`{name}`, `{title}`, `{from}`, `{to}`, `{date}`, `{duration}`, `{shape}`, `{count}`, `{percent}`, `{step}`, `{region}`, `{editor}`)는 런타임에 치환됩니다. 번역된 문자열에도 그대로 유지하세요.

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_orgChart: "Organigramm",
    aria_shapeDecision: "Entscheidung",
    aria_leadsTo: "Führt zu {name}.",
    aria_addShape: "{shape} hinzufügen"
});
~~~

**관련 예제**:

- [Diagram editor. 기본 모드. 현지화](https://snippet.dhtmlx.com/sivvpbyg)
- [Diagram editor. 조직도 모드. 현지화](https://snippet.dhtmlx.com/7qt2mfu2)
