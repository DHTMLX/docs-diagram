---
sidebar_label: 접근성
title: 접근성
description: DHTMLX JavaScript Diagram 라이브러리 문서에서 접근성에 대해 알아볼 수 있습니다. 개발자 가이드와 API 참조를 살펴보고, 코드 예제와 라이브 데모를 사용해 보고, DHTMLX Diagram 무료 30일 평가판을 다운로드하세요.
---

# DHTMLX Diagram의 접근성

DHTMLX Diagram과 Diagram Editor는 키보드, 스크린 리더, 화면 확대, 고대비 테마와 함께 작동합니다. 다이어그램은 이름, 도형 유형, 연결, 상태와 함께 도형을 목록 또는 트리 형태로 노출합니다. 하나의 로빙 포커스(roving focus)가 화살표 키로 항목들 사이를 이동합니다. 에디터는 이름이 지정된 영역, 드래그에 대한 키보드 및 단일 포인터 대안, 그리고 포커스로는 드러나지 않는 변경 사항에 대한 안내를 추가합니다. WAI-ARIA 출력은 렌더링된 마크업의 일부이며 별도의 옵션이 필요하지 않습니다.

:::info 목표 준수 수준
DHTMLX Diagram은 미국 재활법(U.S. Rehabilitation Act)의 **WCAG 2.2 Level AA**, **Section 508**, 그리고 유럽 접근성법의 기술적 기준인 **EN 301 549**를 충족하도록 설계되었습니다. WCAG 2.2 AA는 ADA와 Section 508의 요구 사항도 충족하므로, 하나의 준수 목표로 주요 규제 요구 사항을 모두 충당할 수 있습니다.

준수 여부는 성공 기준별로 보고됩니다. 세부 **접근성 적합성 보고서 (VPAT® 2.5)**를 확인할 수 있습니다: [접근성 적합성 보고서](accessibility_conformance_report.md).
:::

## 한눈에 보기 {#at-a-glance}

| 영역 | 지원 |
| ---- | ------- |
| 키보드 조작 | Diagram: 화살표 키, `Home` / `End`, `Enter` / `Shift+Enter`, `F2`, 그리고 선택 기능이 켜져 있을 때 `Space`와 항목 작업 메뉴. Editor: `Ctrl`+화살표 키로 포커스와 선택, 화살표 키로 이동, `Alt+Shift`+화살표 키로 연결, Shapebar에서 `Enter`로 도형 추가, 그리고 키보드로 조작하는 Toolbar, Shapebar, Editbar |
| WAI-ARIA 시맨틱 | 기본 모드와 PERT 모드에서는 `option` 도형으로 이루어진 `listbox`, 조직도 모드와 마인드맵 모드에서는 `treeitem` 도형으로 이루어진 `tree`, 그룹·프로젝트·스윔레인에 대해 이름이 지정된 `group`, 그리고 이름이 지정된 에디터 영역. 항상 렌더링됨 |
| 포커스 모델 | 다이어그램은 하나의 탭 정지점이며, 그 항목들 위를 로빙 포커스가 이동합니다. 에디터에서는 Toolbar, Shapebar, 그리드 영역이 각각 하나의 탭 정지점이며, `Tab`은 Editbar 필드 사이를 이동합니다 |
| 스크린 리더 | Windows에서 NVDA와 Firefox로 테스트됨 |
| 상태 안내 | 다이어그램마다 하나의 polite 라이브 영역(`role="status"`)과 공개 [`announce()`](api/diagram/announce_method.md) 메서드 |
| 시각적 접근성 | `contrast-light`와 `contrast-dark` 테마는 텍스트 및 비텍스트 요소에 대해 AA 명암비를 충족합니다. 모든 테마에서 2px 포커스 표시 제공 |
| 확대와 텍스트 크기 조정 | 텍스트는 브라우저 확대 200%까지 함께 확대되고, 다이어그램은 양방향으로 스크롤되며, WCAG 텍스트 간격 재정의가 적용되어도 텍스트를 읽을 수 있습니다 |
| 현지화 | 스크린 리더가 듣는 모든 이름과 메시지는 `aria_*` 로케일 키에서 제공됩니다 |
| 표준 | WCAG 2.2 AA, Section 508, EN 301 549 |

이 페이지를 사용하여 자체 접근성 체크리스트에 따라 컴포넌트를 검증하고, 접근 가능한 배포를 위해 다이어그램과 에디터를 구성하는 방법을 알아보세요.

<!-- TODO: link to the live Accessibility sample here, in the form:
     To try it hands-on, see the live [Accessibility sample](<snippet url>). -->

## 범위 {#scope}

이 가이드에서는 다음을 다룹니다:

- 모든 모드의 **다이어그램**: 기본(플로우차트), PERT, 조직도, 마인드맵과 그 도형, 선, 선 제목, 그룹, PERT 프로젝트, 스윔레인
- **항목 툴바**와 키보드로 여는 항목 작업 메뉴
- **Diagram Editor**: Toolbar, Shapebar, 그리드 영역, Editbar, 인라인 텍스트 편집기
- 이 구성 요소들을 연결하는 키보드 모델.

임베드 가능한 다른 컴포넌트와 마찬가지로, 최종 페이지의 접근성은 통합자 애플리케이션에도 좌우됩니다([통합자 페이지의 책임](#host-page-responsibilities) 참조).

## 접근 가능한 다이어그램 설정하기 {#recommendedconfiguration}

다이어그램은 기본적으로 접근 가능하게 제공됩니다. WAI-ARIA 출력과 키보드 탐색은 항상 켜져 있으며, 에디터에서는 [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md), [연결 지점](api/diagram_editor/editor/config/connectionpoints_property.md), Editbar가 기본적으로 켜져 있습니다. WCAG 2.2 AA를 충족하는 배포를 위해서는 AA 명암비 테마를 선택하십시오. 권장 설정은 다음과 같습니다:

~~~jsx
// 1. WAI-ARIA 출력과 키보드 탐색은 항상 켜져 있습니다 - 별도 작업이 필요하지 않습니다
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    ariaLabel: "Order process", // 기본값은 다이어그램 유형 이름("Flowchart")입니다
    select: true // Space로 포커스된 도형을 선택하며, 선택 상태는 aria-selected로 노출됩니다
});
diagram.data.parse(data);

// 2. AA 준수 테마를 선택합니다
dhx.setTheme("contrast-light"); // 또는 "contrast-dark"
~~~

에디터에도 동일하게 적용됩니다. 에디터의 [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md)은 그리드 영역의 이름을 지정하고 Toolbar, Shapebar, Editbar의 이름에도 추가되므로, 한 페이지에 있는 두 개의 에디터를 구분할 수 있습니다:

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    ariaLabel: "Order process" // Toolbar: "Editor commands, Order process"
});
editor.parse(data);

dhx.setTheme("contrast-light"); // 또는 "contrast-dark"
~~~

컨테이너 또는 루트 요소의 `data-dhx-theme` 속성을 통해 테마를 적용할 수도 있습니다. 에디터 사용자는 에디터 Toolbar의 **View → Theme**에서 테마를 전환할 수 있습니다. 모든 옵션은 [기본 제공 테마](guides/themes/themes.md)를 참조하십시오.

Editbar를 계속 표시하십시오(`view.editbar`, 기본값은 *true*, [`view`](api/diagram_editor/editor/config/view_property.md) 참조). Editbar의 필드는 항목의 위치, 크기, 각도를 설정합니다. 이는 크기 조절 핸들과 회전 핸들에 대한 단일 포인터 및 키보드 대안입니다.

### 자체 콘텐츠에 이름 지정하기 {#namingcontent}

기본 제공 구성 요소의 이름은 로케일에서 가져옵니다. 직접 추가하는 구성 요소의 이름은 사용자가 지정한 내용에 따라 결정됩니다:

- **항목 툴바의 아이콘.** 다이어그램의 [`toolbar`](api/diagram/toolbar_property.md)와 에디터의 [`shapeToolbar`](api/diagram_editor/editor/config/shapetoolbar_property.md)에 있는 모든 아이콘에 `tooltip`을 설정하십시오. 이 텍스트는 아이콘 버튼의 접근 가능한 이름이자 항목 작업 메뉴에서의 레이블이 됩니다. `items`는 해당 메뉴에서 아이콘에 하위 메뉴를 부여하며, `hotkey`는 직접 코드에 바인딩한 키 텍스트를 표시합니다.
- **사용자 지정 도형.** `text`가 있는 [사용자 지정 도형](shapes/custom_shape.md)은 그 텍스트로 이름이 지정되며, 그렇지 않으면 템플릿이 그리는 텍스트로 이름이 지정됩니다. 템플릿의 이미지와 색상은 사용자의 콘텐츠입니다([통합자 페이지의 책임](#host-page-responsibilities) 참조).
- **사용자 지정 Editbar 필드.** 보이는 `label`이 있는 컨트롤은 그 레이블로 이름이 지정되며, 레이블이 없는 컨트롤(예: 아이콘만 있는 토글)에는 `ariaLabel`을 설정하십시오. [Input](api/diagram_editor/editbar/basic_controls/input.md), [Toggle](api/diagram_editor/editbar/basic_controls/toggle.md), [ToggleGroup](api/diagram_editor/editbar/basic_controls/togglegroup.md)과 같은 Editbar의 기본 컨트롤, 그리고 Suite Form의 [`ariaLabel`](https://docs.dhtmlx.com/suite/form/api/form_arialabel_config/) 속성을 참조하십시오.
- **에디터 Toolbar의 사용자 지정 토글.** 항목에 `isChecked`를 지정하십시오([`items`](api/diagram_editor/toolbar/config/items_property.md) 참조). 메뉴 안에서는 항목이 `aria-checked`를 노출하고, Toolbar 최상위 레벨에서는 `aria-pressed`를 노출합니다.
- **직접 작성한 코드가 추가하는 항목.** Shapebar가 하는 것처럼 [`focusItem()`](api/diagram/focusitem_method.md)을 호출하여 새 항목으로 키보드 포커스를 이동하십시오.
- **직접 작성한 코드가 만드는 변경 사항.** [`announce()`](api/diagram/announce_method.md)로 안내하십시오([동적 변경 사항 안내하기](#announcing-dynamic-changes) 참조).

<!-- TODO: live demo iframe for the accessible diagram setup, as:
     <iframe src="https://snippet.dhtmlx.com/<id>?mode=result" frameborder="0" class="snippet_iframe" width="100%" height="600"></iframe> -->

아래 섹션에서는 각 기능을 자세히 설명합니다.

## WAI-ARIA 속성 {#wai-aria-attributes}

다이어그램과 에디터는 자동으로 마크업에 WAI-ARIA 역할과 속성을 추가합니다. 이는 **항상 렌더링**되며 끌 수 없습니다. 기본 모드와 PERT 모드에서는 다이어그램을 도형 목록으로 노출하고, 조직도 모드와 마인드맵 모드에서는 트리로 노출합니다. 각 구성 요소는 고유한 역할, 이름, 상태를 가지므로 스크린 리더가 이를 올바르게 안내합니다.

### 다이어그램 컨테이너 {#diagram-container}

다음 표는 다이어그램의 모든 항목을 담는 항목 레이어의 속성과, 다이어그램이 그 옆에 추가하는 두 요소의 속성을 나열합니다:

| 선택자 | 역할/속성 | 목적 |
| -------- | ---------------- | ------- |
| `.dhx_diagram__shape-container` | `role="listbox"` + `aria-roledescription="diagram"` | 기본 모드와 PERT 모드 |
| `.dhx_diagram__shape-container` | `role="tree"` | 조직도 모드와 마인드맵 모드 |
| `.dhx_diagram__shape-container` | `aria-label` | 접근 가능한 이름으로, [`ariaLabel`](api/diagram/arialabel_property.md) 속성을 통해 설정됩니다. 설정하지 않으면 다이어그램 유형의 이름인 "Flowchart", "Org chart", "Mind map" 또는 "PERT chart"가 사용됩니다. 에디터에서는 에디터의 [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md)이 사용됩니다 |
| `.dhx_diagram__shape-container` | `aria-multiselectable="true"` | 선택 기능이 켜져 있을 때: [`select`](api/diagram/select_property.md) 속성, 에디터에서는 항상 켜져 있음 |
| `.dhx_diagram__shape-container` | `aria-owns` | 에디터의 기본 모드에서: 선이며, 스크린 리더는 도형 다음에 선을 나열합니다 |
| `.dhx_diagram__shape-container` | `tabindex="0"` | 다이어그램에 항목이 없을 때만 적용되어, 포커스가 여전히 진입할 수 있도록 합니다 |
| `.dhx_diagram__live-region` | `role="status"` + `aria-live="polite"` + `aria-atomic="true"` | 시각적으로 숨겨진 라이브 영역으로, 다이어그램 루트의 형제 요소입니다([동적 변경 사항 안내하기](#announcing-dynamic-changes) 참조). 내보낸 이미지와 PDF 파일에서는 제외됩니다 |
| `.dhx_diagram`의 마지막 자식 요소 | `hidden` + `id` | 포커스된 도형의 연결 설명으로, `aria-describedby`가 참조합니다 |

### 도형 {#shapes}

다음 표는 기본 모드와 PERT 모드에서 도형의 속성을 나열합니다. 조직도 모드와 마인드맵 모드의 도형은 트리 항목입니다([조직도와 마인드맵 계층 구조](#org-chart-and-mindmap-hierarchy) 참조):

| 선택자 | 역할/속성 | 목적 |
| -------- | ---------------- | ------- |
| `.dhx_diagram_shape` | `role="option"` | 다이어그램의 도형 |
| `.dhx_diagram_shape` | `aria-label` | 도형의 텍스트입니다. 텍스트가 없는 도형은 그 유형으로 이름이 지정됩니다 |
| `.dhx_diagram_shape` | `aria-roledescription` | 도형 유형으로, 예를 들어 "Decision", "Process", "Card"입니다 |
| `.dhx_diagram_shape` | `aria-describedby` | 선이 있는 포커스된 도형에서: 선 제목과 함께 그 연결 정보 |
| `.dhx_diagram_shape` | `aria-selected` | 선택 기능이 켜져 있을 때의 선택 상태 |
| `.dhx_diagram_shape` | `tabindex` | 탭 정지점인 하나의 항목에는 `"0"`, 나머지에는 `"-1"`(로빙 tabindex) |
| PERT 작업 | `aria-label` | 작업 텍스트 뒤에 작업이 표시하는 값이 이어집니다: "Research, start 05-01-2026, duration 3, end 08-01-2026" |
| `img.dhx_diagram_item__image` | `alt=""` | 이미지 카드의 이미지는 장식 요소이며, 카드 텍스트가 이름을 지정합니다 |

[사용자 지정 템플릿](shapes/custom_shape.md)으로 그려진 도형도 동일한 역할을 갖습니다. 항목에 `text`가 있을 때만 `aria-label`이 지정되며, 그렇지 않으면 템플릿이 그리는 텍스트로 이름이 지정됩니다.

### 선과 연결 {#lines-and-connections}

다이어그램에서, 그리고 조직도와 마인드맵 에디터에서 선은 보조 기술에서 숨겨지며, 연결 정보는 도형에 표현됩니다:

- 기본 모드와 PERT 모드에서는 포커스된 도형, 그룹, 프로젝트, 또는 스윔레인이 그 연결 정보로 설명됩니다. 먼저 그 도형에서 시작하는 선, 그다음 그 도형에서 끝나는 선이 각각 선 제목 텍스트와 함께 설명됩니다(`Leads to {name}.`, `Leads to {name}, via {title}.`, `Comes from {name}.`, `Comes from {name}, via {title}.`).
- 조직도 모드와 마인드맵 모드에서는 계층 구조가 관계를 나타냅니다. 각 도형에 `aria-level`, `aria-setsize`, `aria-posinset`, `aria-expanded`가 지정됩니다.

에디터의 기본 모드에서는 선에 포커스를 두고 편집할 수 있으므로, 각 선은 목록의 항목이 됩니다:

| 선택자 | 역할/속성 | 목적 |
| -------- | ---------------- | ------- |
| `g.dhx_diagram_line` | `role="option"` + `aria-roledescription="line"` | 기본 에디터의 선 |
| `g.dhx_diagram_line` | `aria-label` | `Line from {from} to {to}`이며, 선 제목이 있으면 함께 표시됩니다 |
| `g.dhx_diagram_line` | `aria-selected` | 선택 상태 |
| `g.dhx_diagram_line` | `tabindex` | 탭 정지점인 선에는 `"0"`, 나머지에는 `"-1"` |
| `div.dhx_diagram_line_title` | `aria-hidden="true"` | 제목 텍스트는 선 이름과 연결 설명의 일부입니다. 제목을 편집하는 동안에는 이 속성이 제거됩니다 |

### 그룹과 스윔레인 {#groups-and-swimlanes}

다음 표는 그룹, PERT 프로젝트, 스윔레인의 속성을 나열합니다. 이들은 자신의 항목을 담는 이름이 지정된 컨테이너입니다:

| 선택자 | 역할/속성 | 목적 |
| -------- | ---------------- | ------- |
| 그룹, PERT 프로젝트, 스윔레인 | `role="group"` | 컨테이너입니다. 그 구성원은 하위 요소로 유지됩니다 |
| 그룹, PERT 프로젝트, 스윔레인 | `aria-labelledby` | 헤더 텍스트입니다. 헤더 텍스트가 없으면 `aria-label`로 "Group" 또는 "Swimlane"이 지정됩니다 |
| 그룹, PERT 프로젝트, 스윔레인 | `aria-expanded` | `header.closable`이 켜져 있을 때의 열림/닫힘 상태 |
| 그룹, PERT 프로젝트, 스윔레인 | `tabindex` | 다이어그램의 로빙 tabindex의 일부 |
| 스윔레인 셀 | `role="group"` + `aria-labelledby` | 행과 열의 서브헤더로 이름이 지정되며, 행이 먼저입니다. 셀은 포커스를 받지 않습니다 |
| `div.dhx_diagram_swimlane__subheader_container` | `role="option"` + `aria-roledescription` | 행 또는 열 서브헤더로, "row header" 또는 "column header"이며 그 텍스트로 이름이 지정됩니다. 포커스를 받으며 행 또는 열 명령을 엽니다 |

### 조직도와 마인드맵 계층 구조 {#org-chart-and-mindmap-hierarchy}

다음 표는 트리 항목의 속성을 나열합니다. 이는 깊이, 형제 항목 사이의 위치, 가지의 열림/닫힘 상태를 전달합니다:

| 선택자 | 역할/속성 | 목적 |
| -------- | ---------------- | ------- |
| `.dhx_diagram_shape` | `role="treeitem"` + `aria-label` | 텍스트로 이름이 지정되는 카드 또는 토픽 |
| `.dhx_diagram_shape` | `aria-level` | 계층 구조에서의 깊이 |
| `.dhx_diagram_shape` | `aria-setsize` + `aria-posinset` | 형제 항목의 수와 그 중에서의 위치입니다. 마인드맵 모드에서는 루트의 하위 항목이 위에서 아래로, 각 측면별로 계산됩니다 |
| `.dhx_diagram_shape` | `aria-expanded` | 하위 항목이 있는 항목의 열림/닫힘 상태 |
| `.dhx_diagram_shape` | `aria-selected` | 선택 기능이 켜져 있을 때의 선택 상태 |
| `.dhx_diagram_shape` | `tabindex` | 로빙 tabindex |

### 항목 툴바 {#toolbar-of-an-item}

| 선택자 | 역할/속성 | 목적 |
| -------- | ---------------- | ------- |
| `div.dhx_diagram_toolbar` | `role="toolbar"` + `aria-label="Item actions"` | 선택된 항목 옆에 표시되는 툴바 |
| `div.dhx_diagram_toolbar__icon` | `role="button"` + `aria-label` | `tooltip` 텍스트로 이름이 지정되는 아이콘 |
| 항목 작업 메뉴 | `role="menu"` + `aria-label="Item actions"` | 키보드로 열리는, 포커스된 항목의 툴바 명령들입니다([키보드 탐색](#keyboard-navigation) 참조) |
| 스윔레인 서브헤더 메뉴 | `role="menu"` + `aria-label="Swimlane actions"` | 서브헤더의 행 또는 열 명령 |

### 에디터 Toolbar와 Shapebar {#editor-toolbar-and-shapebar}

| 선택자 | 역할/속성 | 목적 |
| -------- | ---------------- | ------- |
| 에디터 Toolbar | `role="toolbar"` + `aria-label` | "Editor commands"입니다. `ariaLabel`이 있으면 이름이 추가됩니다: "Editor commands, Order process" |
| 메뉴가 있는 Toolbar 항목 | `aria-haspopup="menu"` + `aria-expanded` | 명령 메뉴를 엽니다 |
| View 토글(Shapebar, Editbar, Grid, Connection points 등) | `role="menuitemcheckbox"` + `aria-checked` | 켜짐/꺼짐 상태 |
| Theme 및 Placement mode 항목 | `role="menuitemradio"` + `aria-checked` | 해당 그룹에서 현재 선택된 항목 |
| 확대/축소 버튼 | `aria-label="Zoom out"` / `aria-label="Zoom in"` | 로케일에서 이름이 지정되는 아이콘 버튼 |
| `div.dhx_editor_shapebar__wrapper` | `role="toolbar"` + `aria-orientation="vertical"` + `aria-label` | Shapebar이며, "Shapes"입니다 |
| `button.dhx_editor_shapebar__label` | `aria-expanded` | 자신의 섹션을 접거나 펼치는 섹션 헤더 |
| `div.dhx_editor_shapebar__preview` | `role="button"` + `aria-label` | "Add"에 미리보기가 보여주는 내용이 붙습니다: 그 텍스트 또는 도형 유형 이름, 예를 들어 "Add Decision" |

미리보기 안의 그림은 `aria-hidden="true"`로 숨겨지므로, 버튼은 이름으로만 읽힙니다.

### Editbar {#editbar}

Editbar는 "Properties"라는 이름의 폼이며(`ariaLabel`이 있으면 "Properties, Order process"), 그래서 랜드마크이기도 합니다. 각 필드는 눈에 보이는 레이블로 이름이 지정됩니다. X, Y, Width, Height, Angle, Stroke color와 같이 그룹 안에 있는 숫자, 색상, 콤보 필드는 로케일에서 이름이 지정됩니다. Bold와 Italic 같은 토글은 `aria-pressed`를 노출합니다. 정렬, 위치, 선 모양 옵션의 그룹에는 이름이 지정되며, 각 옵션에도 이름이 지정됩니다. 헤더 표시 여부 토글은 두 상태 모두에서 텍스트 "Visible"을 유지하며, `aria-pressed`가 상태를 전달합니다. 필드에 추가한 유효성 검사는 `aria-invalid`로 노출되며, 오류 텍스트는 필드의 설명이 됩니다.

### 인라인 텍스트 편집기 {#inline-text-editor}

| 선택자 | 역할/속성 | 목적 |
| -------- | ---------------- | ------- |
| `.dhx_diagram_inline_editor` | `role="textbox"` + `aria-multiline="true"` | 인라인 텍스트 편집기 |
| `.dhx_diagram_inline_editor` | `aria-label` | "Text of"에 항목 이름이 붙습니다, 예를 들어 "Text of Approve" |

### 숨겨진 요소와 장식 요소 {#hidden-and-decorative-elements}

다이어그램은 `aria-hidden="true"`로 장식 요소를 숨깁니다. 대상은 SVG `defs`, 플로우 도형의 윤곽 `svg`, 카드의 헤더 바, 펼침/접힘 아이콘(그 상태는 항목의 `aria-expanded`로 표시됨), 스윔레인 서브헤더의 메뉴 아이콘, 그리고 기본 에디터 외부의 선 레이어입니다. 에디터는 또한 크기 조절 및 회전 핸들, 연결 지점, 자석 가이드, 선택 상자, 드래그 그림자를 숨깁니다. 스크린 리더는 그 자체로는 의미가 없는 마크업을 읽지 않습니다.

## 스크린 리더 지원 {#screen-reader-support}

DHTMLX Diagram은 다음 보조 기술로 테스트되었습니다:

| 스크린 리더 | 브라우저 | 플랫폼 |
| ------------- | ------- | -------- |
| NVDA | Firefox | Windows |

항목 레이어는 `listbox` 또는 `tree`이므로, 포커스가 항목에 도달하면 스크린 리더가 포커스 모드로 전환되고 화살표 키가 다이어그램에 전달됩니다. 도형은 이름과 도형 유형, 선택 상태와 함께 읽히며, 기본 모드와 PERT 모드에서는 연결 정보도 함께 읽힙니다. 트리 항목은 레벨, 형제 항목 사이의 위치, 펼침 상태와 함께 읽힙니다.

그 외의 상태도 동일한 방식으로, 해당 상태가 속한 요소를 통해 전달됩니다:

| 상태 | 노출 방식 | 읽히는 대상 |
| ----- | --------------- | ------- |
| 도형 유형 | `aria-roledescription` | 기본 모드와 PERT 모드의 도형, 기본 에디터의 선, 스윔레인 서브헤더 |
| 연결 | `aria-describedby` | 기본 모드와 PERT 모드의 포커스된 도형, 그룹, 프로젝트, 스윔레인 |
| 선택 | `aria-selected` | 선택 기능이 켜져 있을 때의 도형, 트리 항목, 기본 에디터의 선 |
| 다중 선택 가능 여부 | `aria-multiselectable` | 항목 레이어 |
| 계층 구조 | `aria-level`, `aria-setsize`, `aria-posinset`, `aria-expanded` | 조직도 모드와 마인드맵 모드의 트리 항목 |
| 컨테이너의 열림/닫힘 상태 | `aria-expanded` | `header.closable`이 있는 그룹, 프로젝트, 스윔레인 |
| 눌림 및 체크 상태 | `aria-pressed`, `aria-checked` | Editbar 토글, 에디터 Toolbar 토글, 메뉴 항목 |

포커스된 항목 자체가 선택, 펼침과 접힘, 그리고 Shapebar에서 추가된 도형을 전달합니다. 다이어그램은 이를 별도로 안내하지 않습니다.

### 동적 변경 사항 안내하기 {#announcing-dynamic-changes}

포커스로는 드러나지 않는 변경 사항에 대해, 다이어그램은 시각적으로 숨겨진 라이브 영역(`role="status"`, `aria-live="polite"`, `aria-atomic="true"`)에 텍스트를 기록하며, 스크린 리더는 포커스를 이동하지 않고 이를 소리 내어 읽습니다. 각 다이어그램은 하나의 영역을 가지며, 에디터는 그 다이어그램의 영역을 사용합니다. 이 영역은 [`announce()`](api/diagram/announce_method.md) 메서드를 통해 직접 작성한 코드에서 사용할 수 있습니다:

~~~jsx
diagram.autoPlace();
diagram.announce("Layout updated");
~~~

에디터에서는 `editor.diagram`에서 호출하십시오. 메시지는 항상 **polite**입니다. 스크린 리더는 현재 문장을 먼저 끝마칩니다. 100ms 이내에 전송된 메시지는 서로를 대체하며, 반복된 메시지도 다시 안내되고, 빈 문자열은 영역을 지웁니다.

다이어그램과 에디터는 기본적으로 다음을 자동으로 안내합니다:

| 이벤트 | 안내 텍스트 |
| ----- | -------------- |
| 하나의 항목 삭제 / 여러 항목 삭제 | `{name} deleted` / `{count} items deleted` |
| `Alt+Shift`+화살표 또는 Connect 컨트롤로 두 도형 연결 | `{from} connected to {to}` |
| 그 방향에 도형이 없는 상태에서 `Alt+Shift`+화살표 | `No shape to the left`, `No shape to the right`, `No shape above`, `No shape below` |
| Arrange → Auto layout → Orthogonal 또는 Radial | `Auto layout applied` |
| 에디터 확대/축소 | `Zoom {percent}%` |
| 최솟값보다 작은 그리드 스텝 보정 | `Grid step set to the minimum, {step}` |
| 스윔레인 행 또는 열 추가 | `Row added above`, `Row added below`, `Column added to the left`, `Column added to the right` |
| 스윔레인 행 또는 열 이동 | `{name} row moved up`, `{name} column moved right`, 그 외 방향들 |
| 스윔레인 행 또는 열 삭제 | `{name} row deleted`, `{name} column deleted` |

다이어그램은 API를 통해 변경된 데이터를 자동으로 안내하지 않습니다. 이를 위해서는 `announce()`를 사용하십시오.

### 번역 가능한 스크린 리더용 이름 {#translatable-screen-reader-names}

모든 인터페이스 문자열은 런타임에 전환할 수 있는 활성 `diagram` 로케일에서 가져오며, 위젯은 다른 언어로 된 텍스트를 추가하지 않습니다. 스크린 리더가 듣는 문자열은 나머지 UI와 함께 번역됩니다. 이는 두 그룹으로 나뉩니다:

- **안내 메시지(announcements)**: `aria_itemDeleted`, `aria_itemsDeleted`, `aria_shapesConnected`, `aria_noShapeLeft`, `aria_noShapeRight`, `aria_noShapeAbove`, `aria_noShapeBelow`, `aria_layoutDone`, `aria_zoom`, `aria_gridStepMinimum`, 그리고 스윔레인 행과 열 메시지;
- **접근 가능한 이름(accessible names)**: 유형별 다이어그램 이름(`aria_flowchart`, `aria_orgChart`, `aria_mindMap`, `aria_pertChart`), 도형 유형(`aria_shape*`), 연결 설명(`aria_leadsTo`, `aria_comesFrom` 및 그 `Via` 형태), 선·그룹·스윔레인·서브헤더 이름, 항목 작업 이름, 인라인 텍스트 편집기, Shapebar 버튼, 에디터 영역, Editbar 필드의 이름.

다른 로케일 레이블과 마찬가지로 재정의할 수 있습니다:

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_orgChart: "Organigramm",
    aria_shapeDecision: "Entscheidung",
    aria_leadsTo: "Führt zu {name}.",
    aria_itemDeleted: "{name} gelöscht"
});
~~~

중괄호 안의 플레이스홀더(`{name}`, `{title}`, `{from}`, `{to}`, `{count}`, `{percent}`, `{step}` 등)는 런타임에 치환되므로 번역된 문자열에도 그대로 유지해야 합니다. 모든 키와 그 기본 텍스트는 현지화 문서의 [Announcements](guides/localization.md#announcements)와 [Accessible names](guides/localization.md#accessible-names) 섹션을 참조하십시오.

## 키보드 탐색 {#keyboard-navigation}

키보드 탐색은 항상 켜져 있습니다. 다이어그램은 하나의 탭 정지점입니다. 페이지에서 `Tab`을 누르면 포커스된 항목으로 이동하며, 아직 포커스를 받은 항목이 없으면 첫 번째로 선택된 항목으로, 그마저 없으면 읽기 순서상 첫 번째 항목으로 이동합니다. 다이어그램 안에서는 하나의 로빙 포커스가 화살표 키로 항목들 사이를 이동하며, `Tab`은 다이어그램을 벗어납니다. 읽기 순서는 조직도 모드와 마인드맵 모드에서는 트리 순서이고, 기본 모드와 PERT 모드에서는 데이터 순서입니다. 그룹이나 스윔레인의 구성원은 자신의 컨테이너를 따릅니다.

에디터는 레이아웃 순서대로 영역마다 하나의 탭 정지점을 가집니다: Toolbar, Shapebar(기본 모드), 그리드 영역, Editbar. `Tab`과 `Shift+Tab`은 이들 사이를 이동하며, Editbar 안에서는 `Tab`이 필드 사이를 이동합니다.

모든 단축키는 `Ctrl`(macOS에서는 `CMD`), `Alt`, `Shift`를 다른 키와 함께 사용하거나, 화살표, `Delete`, `Enter`, `Escape`, `F2`와 같은 비문자 키를 사용합니다. 단축키는 다이어그램이나 에디터에 포커스가 있을 때만 작동합니다.

포커스된 항목은 가장자리 바깥쪽에 2px 포커스 표시를 보여줍니다. 기본 에디터에서 포커스된 선은 선을 따라 표시가 나타납니다. 에디터에서 유일하게 선택된 항목은 점선 선택 윤곽선으로 포커스를 표시합니다.

<!-- TODO: screenshot - a focused shape with the focus ring in the default theme, with a descriptive alt text -->

### 다이어그램 {#diagram}

다음 키들은 다이어그램의 항목에 포커스가 있을 때 작동합니다. 에디터에서는 동일한 이동 동작에 `Ctrl`(macOS에서는 `CMD`)과 화살표 키를 함께 사용합니다([에디터](#editor) 참조).

| 키 | 동작 |
| ---- | ------ |
| `Tab`, `Shift+Tab` | 포커스를 다이어그램 안으로 이동시키거나 밖으로 이동시킵니다 |
| 화살표 키(기본 모드와 PERT 모드) | 같은 그룹, 프로젝트, 스윔레인에 속한 항목들 또는 최상위 항목들 중에서 해당 방향으로 가장 가까운 항목으로 포커스를 이동합니다. 컨테이너 안에 그 방향으로 항목이 없으면 포커스는 컨테이너를 벗어나 그 바깥의 가장 가까운 항목으로 이동합니다 |
| `Arrow-Up`, `Arrow-Down` (조직도 모드) | 이전 또는 다음에 보이는 카드로 포커스를 이동합니다 |
| `Arrow-Right`, `Arrow-Left` (조직도 모드) | `Arrow-Right`는 접힌 카드를 펼치거나 그 첫 번째 하위 항목으로 이동합니다. `Arrow-Left`는 펼쳐진 카드를 접거나 그 상위 항목으로 이동합니다 |
| `Arrow-Up`, `Arrow-Down` (마인드맵 모드) | 같은 쪽에 있는 이전 또는 다음 형제 토픽으로 포커스를 이동합니다. 순서는 위에서 아래로 그려지는 순서를 따릅니다 |
| `Arrow-Right`, `Arrow-Left` (마인드맵 모드) | 루트에서 멀어지는 방향의 화살표는 접힌 토픽을 펼치거나 그 최상단 하위 항목으로 이동합니다. 루트를 향하는 방향의 화살표는 펼쳐진 토픽을 접거나 그 상위 항목으로 이동합니다. 루트에서는 각 화살표가 해당 쪽을 열거나 그 쪽의 최상단 토픽으로 이동합니다 |
| `Ctrl+Arrow` (Win), `CMD+Arrow` (macOS) | 화살표 키와 동일합니다 |
| `Home`, `End` | 읽기 순서상 첫 번째 또는 마지막으로 보이는 항목으로 포커스를 이동합니다. 마인드맵 모드에서는 `Home`이 루트로 이동하고, `End`는 오른쪽의 맨 아래 토픽으로 이동하며, 오른쪽에 토픽이 없으면 왼쪽의 맨 아래 토픽으로 이동합니다 |
| `Enter` | 접힌 그룹, 프로젝트, 스윔레인, 카드, 토픽을 펼칩니다(마인드맵 루트에서는 닫힌 모든 쪽). 그렇지 않으면 포커스를 그룹, 프로젝트, 스윔레인 안으로, 또는 카드나 토픽의 첫 번째 하위 항목으로 이동합니다 |
| `Shift+Enter` | 펼쳐진 항목을 접습니다(마인드맵 루트에서는 열린 모든 쪽). 그렇지 않으면 포커스를 해당 항목을 담고 있는 그룹, 프로젝트, 스윔레인으로, 또는 상위 카드나 토픽으로 이동합니다 |
| `Space` | 클릭과 동일하게 포커스된 항목을 선택합니다([`select`](api/diagram/select_property.md) 필요) |
| `Shift+Space` | `Shift`+클릭과 동일하게 포커스된 항목을 선택 영역에 추가합니다(`select` 필요) |
| `F2` | 포커스된 항목의 [인라인 텍스트 편집기](guides/inline_editing.md)를 엽니다: 도형 텍스트, 이미지 카드 제목, 또는 그룹이나 스윔레인의 헤더 |
| `Shift+F10`, 컨텍스트 메뉴 키, `Alt+Enter` (Win), `Option+Return` (macOS) | 항목 작업 메뉴를 엽니다: 포커스된 항목의 툴바 명령들입니다(`select` 필요). 스윔레인 서브헤더에서는 그 행 또는 열 명령을 엽니다 |

스윔레인 안에서는 화살표 키가 열과 행의 서브헤더, 그리고 모든 셀의 항목들 사이를 이동합니다. 열린 스윔레인에서 `Enter`를 누르면 포커스가 첫 번째 열 서브헤더로 이동합니다.

키보드로 펼치거나 접으면 토글을 클릭할 때와 동일한 `beforeExpand`, `afterExpand`, `beforeCollapse`, `afterCollapse` 이벤트가 발생합니다. 키보드 선택도 클릭과 동일한 선택 이벤트를 발생시킵니다.

### 에디터 {#editor}

에디터의 그리드 영역에서는 선택이 키보드 포커스를 따릅니다. 새로 포커스된 항목이 선택된 항목이 되며, Editbar는 포커스를 가져가지 않고 그 필드를 표시합니다. 포커스를 이동하고 선택하는 키, `Enter`, `Shift+Enter`, `F2`, `Ctrl+Enter`, 그리고 항목 작업 메뉴의 키는 다이어그램에 속합니다. 이들은 `hotkeys: false`에서도 작동하며 이를 통해 변경되지 않습니다. 항목을 이동, 연결, 삭제하는 키, `Escape`, 실행 취소와 다시 실행, `Ctrl+A`는 [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md)이므로 재정의할 수 있습니다.

#### 그리드 영역 {#grid-area}

| 키 | 동작 |
| ---- | ------ |
| `Ctrl+Arrow` (Win), `CMD+Arrow` (macOS) | [다이어그램](#diagram)의 화살표 키와 동일하게, 포커스와 선택을 해당 방향의 다음 항목으로 이동합니다. 기본 모드에서는 선에도 도달합니다 |
| `Ctrl+Shift+Arrow` (Win), `CMD+Shift+Arrow` (macOS) | 동일한 방식으로 포커스를 이동하고, 새로 포커스된 항목을 선택 영역에 추가합니다 |
| `Enter`, `Shift+Enter` | [다이어그램](#diagram)에서와 마찬가지로, 포커스된 항목을 펼치거나 접거나, 그룹·스윔레인·가지 안팎으로 이동합니다 |
| `Space`, `Shift+Space` | 포커스된 항목을 유일하게 선택된 항목으로 만들거나, 선택 영역에 추가합니다 |
| 화살표 키 | 선택된 항목들을 그리드 스텝 한 칸만큼 이동합니다 |
| `Shift+Arrow` | 선택된 항목들을 그리드 스텝 10칸만큼 이동합니다 |
| `Alt+Shift+Arrow` | 포커스된 도형을 해당 방향의 가장 가까운 도형에 연결합니다. 포커스와 선택은 그 도형으로 이동하므로, 다음에 눌렀을 때 연결 체인이 이어집니다(기본 모드, 연결 지점이 켜져 있을 때) |
| `Delete` (`Del`), `Backspace` | 선택된 항목들을 삭제합니다. 포커스는 남아 있는 가장 가까운 항목으로 이동합니다 |
| `Escape` | 선택을 해제합니다. 포커스는 해당 항목에 그대로 유지됩니다 |
| `F2`, `Ctrl+Enter` (Win), `CMD+Enter` (macOS) | 포커스된 항목의 인라인 텍스트 편집기를 엽니다. 기본 모드의 선에서는 그 첫 번째 제목을 엽니다 |
| `Shift+F10`, 컨텍스트 메뉴 키, `Alt+Enter` (Win), `Option+Return` (macOS) | 포커스된 항목 또는 선의 항목 작업 메뉴를 엽니다 |
| `Ctrl+Z` / `Ctrl+Shift+Z` (Win), `CMD+Z` / `CMD+Shift+Z` (macOS) | 실행 취소 / 다시 실행 |
| `Ctrl+A` (Win), `CMD+A` (macOS) | 모든 항목을 선택합니다 |

#### Shapebar {#shapebar}

| 키 | 동작 |
| ---- | ------ |
| `Arrow-Up`, `Arrow-Down` | 이전 또는 다음 섹션 헤더나 도형으로 포커스를 이동합니다. 접힌 섹션의 도형은 건너뜁니다 |
| `Home`, `End` | 첫 번째 또는 마지막 버튼으로 포커스를 이동합니다 |
| `Enter`, `Space` | 섹션 헤더에서는 섹션을 접거나 펼칩니다. 도형에서는 보이는 그리드 영역의 중앙에 도형을 추가합니다. 새 도형은 포커스를 받고 선택됩니다 |

#### Toolbar {#toolbar}

| 키 | 동작 |
| ---- | ------ |
| `Arrow-Left`, `Arrow-Right`, `Home`, `End` | 확대/축소 버튼을 포함하여 Toolbar 항목들 사이에서 포커스를 이동합니다 |
| `Enter`, `Space` | 항목의 메뉴를 열고 첫 번째 명령으로 포커스를 이동하거나, 버튼을 실행합니다. 확대/축소 버튼은 한 단계만큼 확대/축소하고 새 비율을 안내합니다 |
| `Arrow-Down` | 항목의 메뉴를 열고 첫 번째 명령으로 포커스를 이동합니다 |
| `Arrow-Up` | 항목의 메뉴를 열고 마지막 명령으로 포커스를 이동합니다 |
| `Escape` | 메뉴를 닫고 포커스를 해당 항목으로 되돌립니다 |

#### Editbar {#editbar-1}

`Tab`과 `Shift+Tab`은 필드 사이를 이동합니다. 필드를 변경하면 포커스를 이동하거나 창을 열지 않고도 다이어그램이 즉시 업데이트됩니다.

삭제와 편집은 `Ctrl+Z`로 실행 취소하고 `Ctrl+Shift+Z`로 다시 실행할 수 있습니다. 추가나 삭제를 확인하거나 취소하려면 다이어그램 데이터의 [`beforeAdd`](api/data_collection/beforeadd_event.md)와 [`beforeRemove`](api/data_collection/beforeremove_event.md) 이벤트를 처리하십시오.

`hotkeys` 속성의 키 문자열을 포함한 에디터 키의 전체 목록은 [단축키 목록](guides/diagram_editor/hot_keys.md)에 있습니다.

### 대화상자와 팝업 {#dialogs-and-popups}

| 구성 요소 | 키 |
| ---- | ---- |
| 항목 작업 메뉴, 스윔레인 서브헤더 메뉴, Toolbar 메뉴 | `Arrow-Up`과 `Arrow-Down`은 명령들 사이를 이동합니다. `Enter` 또는 `Space`는 명령을 실행하거나 하위 메뉴를 엽니다. `Escape`는 메뉴를 닫고 메뉴를 연 항목이나 컨트롤로 포커스를 되돌립니다 |
| 인라인 텍스트 편집기 | `Enter`는 텍스트를 저장하고, `Shift+Enter`는 줄바꿈을 삽입하며, `Escape`는 변경 사항을 취소합니다. 두 경우 모두 편집기를 닫고 편집한 항목으로 포커스를 되돌리며, 선 제목에서는 그 선으로 되돌립니다 |
| Editbar의 색상, 날짜, 시간 필드 | `Escape`는 팝업을 닫고 포커스를 해당 필드로 되돌립니다 |
| Editbar의 콤보 박스 | 활성 옵션은 `aria-activedescendant`로 노출됩니다. `Escape`는 목록을 닫습니다 |

색상 팔레트는 이름이 지정된 색상들의 그리드입니다. 포커스는 결코 갇히지 않습니다. `Tab`과 `Shift+Tab`은 다이어그램과 각 에디터 영역을 벗어납니다.

## 포인터 대안 {#pointer-alternatives}

드래그를 사용하는 모든 작업에는 단일 포인터 또는 키보드 대안이 있습니다:

| 포인터 작업 | 대안 |
| ----------------- | ----------- |
| Shapebar에서 도형 드래그 | 미리보기 클릭, 또는 포커스된 미리보기에서 `Enter`나 `Space`: 도형이 보이는 그리드 영역의 중앙에 추가되고, 포커스를 받고 선택됩니다. 드래그된 도형은 그리드 영역 위에서 놓였을 때만 추가됩니다 |
| 연결 지점에서 선 드래그 | 포커스된 도형에서 `Alt+Shift`+화살표, 또는 항목 툴바의 Connect 컨트롤 다음에 다른 도형 클릭(이때 `Escape`나 빈 공간 클릭은 취소합니다) |
| 도형 이동 | 화살표 키는 선택된 항목을 그리드 스텝 한 칸만큼, `Shift`+화살표 키는 10칸만큼 이동시킵니다. Editbar의 X, Y 필드도 사용할 수 있습니다 |
| 도형 크기 조절과 회전 | Editbar의 Width, Height, Angle 필드 |
| 선의 모양 변경 | Editbar의 Straight 및 Elbow 옵션 |
| 선택 상자로 여러 항목 선택 | `Shift+Space`, `Ctrl+Shift`+화살표 키, `Ctrl+A` |

항목을 다른 그룹으로 또는 다른 상위 항목 아래로 이동하는 것, 그리고 선의 점과 선 제목을 배치하는 것은 포인터 전용 기능입니다. 드래그를 사용하지 않는 대안이 필요하면, 공개 데이터 API를 직접 만든 컨트롤이나 단축키에 바인딩하십시오. `parent`(조직도와 마인드맵 도형, PERT 작업과 프로젝트), `groupChildren`(그룹과 스윔레인 셀), `points`(선), `distance`(선 제목)와 함께 사용하는 [`data.update()`](api/data_collection/update_method.md)가 그 방법입니다. 약간의 커스터마이징이 필요합니다:

~~~jsx
// 직접 만든 컨트롤에서 선택된 조직도 카드를 다른 카드 아래로 이동합니다;
// targetId는 새 상위 카드의 id입니다
document.querySelector("#move_under").addEventListener("click", () => {
    const [id] = editor.diagram.selection.getIds();
    editor.diagram.data.update(id, { parent: targetId });
    editor.diagram.focusItem(id);
});
~~~

포인터 작업은 놓는 순간 완료되며, 추가된 모든 도형이나 선은 `Ctrl+Z`로 제거할 수 있습니다.

## 저시력과 색상 {#low-vision-and-color}

### 고대비 테마 {#highcontrastthemes}

라이브러리에는 라이트와 다크 고대비 테마인 `contrast-light`와 `contrast-dark`가 기본 제공됩니다. `dhx.setTheme("contrast-light")` / `dhx.setTheme("contrast-dark")`로 활성화하거나, 컨테이너나 루트 요소에 `data-dhx-theme="contrast-light"` / `data-dhx-theme="contrast-dark"`를 설정하거나, 에디터에서 **View → Theme**을 통해 활성화할 수 있습니다. 기본 제공 테마 문서의 [라이트 고대비 테마](guides/themes/themes.md#light-high-contrast-theme)와 [다크 고대비 테마](guides/themes/themes.md#dark-high-contrast-theme) 섹션을 참조하십시오.

이 테마들에서는:

- 모든 제품 텍스트는 배경과 최소 4.5:1의 명암비를 가집니다;
- 도형, 그룹, 스윔레인의 윤곽선, 선, 카드 테두리, 펼침 아이콘, Shapebar 미리보기, Editbar 필드 경계선은 인접한 요소와 최소 3:1의 명암비를 가집니다;
- 눌린 Editbar 토글은 색상 외에도 안쪽 테두리를 가지며, 드래그된 항목을 거부하는 드롭 대상은 색상 외에도 점선 윤곽선을 가집니다.

이 테마들은 렌더링 시 기본 색상으로 그려진 항목의 색을 다시 지정합니다. 기본 색상으로 저장된 다이어그램도 고대비 색상을 적용받으며, 데이터 자체는 변경되지 않습니다. 기본값과 다른, 데이터를 통해 직접 지정한 색상은 그대로 유지됩니다. 이러한 색상의 변수 목록은 [다이어그램 항목 색상 조정](guides/themes/base_themes_configuration.md#adjusting-the-colors-of-diagram-items)에 나와 있습니다.

<!-- TODO: screenshot - the default editor in the contrast-light theme, with a descriptive alt text -->

<!-- TODO: screenshot - a focused shape in the contrast-dark theme, with a descriptive alt text -->

### 그 외 저시력 지원 {#other-low-vision-support}

- **색상만으로 전달되는 정보는 없습니다.** 선택은 점선 윤곽선으로 표시되고 `aria-selected`로도 노출되며, 키보드 포커스는 표시로, 펼침 상태는 펼침 아이콘과 `aria-expanded`로 나타납니다.
- **모든 테마에서 보이는 포커스.** 포커스 표시는 너비 2px입니다. 포커스된 도형, 그룹, 스윔레인의 가장자리 바깥쪽에, 그리고 포커스된 행 또는 열 헤더의 가장자리 안쪽에 테마의 포커스 색상으로 그려지며, 다이어그램 배경과 최소 4.9:1의 명암비를 가집니다. 선택 윤곽선은 최소 3.3:1, 확대/축소 버튼 아이콘은 최소 3.9:1의 명암비를 가집니다. Toolbar 버튼, Shapebar 버튼, 필드, 메뉴 항목은 Suite 컨트롤의 포커스 표시를 보여줍니다.
- **모든 테마에서의 텍스트 명암비.** 플로우 도형, 카드, 마인드맵 토픽, 선, 그룹, 스윔레인, PERT 프로젝트의 텍스트, PERT 작업 날짜, 인라인 텍스트 편집기, 그리고 Toolbar·Shapebar·Editbar·메뉴 텍스트는 최소 5.8:1의 명암비를 가집니다.
- **포커스가 가려지지 않습니다.** 키보드로 이동할 때마다 포커스된 항목이 보이는 영역으로 스크롤되며, 에디터 패널, 항목 툴바, 메뉴에 가려지지 않습니다.
- **확대와 리플로우.** 텍스트는 CSS 단위로 크기가 지정된 HTML 텍스트이며 브라우저 확대와 함께 확대됩니다. 200%에서도 콘텐츠나 기능이 손실되지 않으며, 다이어그램은 양방향으로 스크롤됩니다. 에디터의 확대/축소는 다이어그램도 함께 확대하며, 다이어그램을 편집하는 동안에도 에디터는 Toolbar, Shapebar, Editbar를 계속 보이는 상태로 유지합니다.
- **텍스트 간격.** WCAG 텍스트 간격 재정의가 적용되어도 에디터 패널, 메뉴, 그리고 플로우 도형·그룹·스윔레인·선의 텍스트는 계속 읽을 수 있습니다.
- **대상 크기.** 컨트롤은 최소 24×24 CSS 픽셀이거나 서로 간격이 떨어져 있습니다. 펼침 아이콘과 스윔레인 서브헤더 메뉴 아이콘은 24×24 픽셀의 히트 영역을 가지며, 선택된 선의 끝점과 포인트 핸들도 마찬가지입니다. 선의 툴바는 그 핸들에서 떨어진 위치에 배치됩니다.
- **툴팁.** 툴팁은 포인터가 위에 있는 동안 계속 보이며, 시간이 지나도 사라지지 않고, `Escape`로 닫힙니다.
- **동작.** 0.2초와 0.5초의 짧은 애니메이션 두 가지가 한 번만 실행됩니다. 어떤 것도 자동으로 움직이거나 깜박이거나 스크롤되지 않습니다.

## 통합자 페이지의 책임 {#host-page-responsibilities}

일부 접근성 요구 사항은 컴포넌트 내부가 아니라 페이지 수준에 있습니다. 통합자 문서가 다음을 충족하는지 확인하십시오:

- 문서 언어를 설정합니다. 예: `<html lang="en">`;
- 페이지 제목과 `<h1>`을 제공하고, 다이어그램을 적절한 랜드마크(예: `<main>`)로 감싸며, 페이지에 필요한 경우 건너뛸 수 있는 방법을 제공합니다;
- 한 페이지에 여러 위젯이 있을 때 [`ariaLabel`](api/diagram/arialabel_property.md) 속성으로 각 다이어그램과 에디터에 접근 가능한 이름을 지정합니다;
- 다이어그램에 넣는 콘텐츠의 접근성을 유지합니다: 사용자 지정 도형 템플릿의 텍스트, 데이터를 통해 설정한 텍스트와 선 색상, 템플릿에 배치한 링크, 그리고 템플릿에서 텍스트 대안이 필요한 이미지.

## 테스트와 방법론 {#testing-and-methodology}

접근성은 단일 데모 페이지가 아니라 컴포넌트 소스 코드를 기준으로 검증되므로, 그 결과는 다이어그램과 에디터의 모든 모드에 적용됩니다:

1. **자동화 테스트**: [axe-core](https://github.com/dequelabs/axe-core)와 브라우저에서 실행되는 스크립트 기반의 키보드, 포커스, 명암비, 대상 크기, 확대, 리플로우, 텍스트 간격 검사를, 모든 모드를 대표하는 페이지와 light, dark, `contrast-light`, `contrast-dark` 테마에서 수행합니다.
2. **수동 검토**: 소스 코드를 대상으로, 다이어그램과 에디터의 각 구성 요소가 내보내는 역할·상태·접근 가능한 이름, 키보드 처리와 포커스 모델, 그리고 모든 테마에 대해 계산된 명암비를 포함한 테마 토큰을 검토합니다.
3. **수동 테스트**: 키보드만 사용한 전체 점검, Windows에서 NVDA와 Firefox로 진행하는 스크린 리더 점검, 200% 확대 상태 점검, 320 CSS 픽셀에서의 리플로우 점검, forced colors 모드 점검, 동작 줄임(reduced motion) 점검, 색각 이상 에뮬레이션 하의 점검을 수행합니다.
4. **준수 보고**: 결과는 성공 기준별로 [접근성 적합성 보고서](accessibility_conformance_report.md)에 공개적으로 게시됩니다.

## 리소스 {#resources}

- [접근성 적합성 보고서 (VPAT 2.5)](accessibility_conformance_report.md)
- [단축키 목록](guides/diagram_editor/hot_keys.md)
- [인라인 편집](guides/inline_editing.md)
- [Diagram의 `ariaLabel`](api/diagram/arialabel_property.md)
- [Diagram Editor의 `ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md)
- [`announce()`](api/diagram/announce_method.md)
- [`focusItem()`](api/diagram/focusitem_method.md)
- [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md)
- [`toolbar`](api/diagram/toolbar_property.md)
- [현지화](guides/localization.md)
- [기본 제공 테마](guides/themes/themes.md)
- [기본 제공 테마 구성](guides/themes/base_themes_configuration.md)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
