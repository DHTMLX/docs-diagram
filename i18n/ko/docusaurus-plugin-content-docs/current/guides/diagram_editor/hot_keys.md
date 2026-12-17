---
sidebar_label: 단축키
title: 에디터 가이드 - 단축키 목록
description: DHTMLX JavaScript Diagram 라이브러리 문서에서 에디터의 단축키에 대해 알아볼 수 있습니다. 개발자 가이드와 API 참조를 살펴보고, 코드 예제와 라이브 데모를 사용해 보고, DHTMLX Diagram 무료 30일 평가판을 다운로드하세요.
---

# 단축키 목록 {#hotkey-list}

이 섹션에서는 에디터에서 다이어그램을 만들 때 사용할 수 있는 표준 단축키 목록, 각 단축키가 수행하는 작업에 대한 설명, 재정의할 수 있는 단축키의 키 문자열 매개변수를 설명합니다. 에디터 내에서 키보드 단축키를 관리하려면 [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) 속성을 적용하세요.

| Hotkey combination             | Description                                          | Parameter key string    |
|--------------------------------|------------------------------------------------------|-------------------------|
| `Alt+1`                        | 도형 바 표시/숨기기(기본 모드에서만)             | `"alt+1"`               |
| `Alt+2`                        | 편집 바 표시/숨기기                                  | `"alt+2"`               |
| `Alt+3`                        | 그리드 영역 표시/숨기기                                | `"alt+3"`               |
| `Ctrl+Z` (Win), `CMD+Z` (macOS)| 최근 작업을 취소합니다                            | `"ctrl+z"`              |
| `Ctrl+Shift+Z` (Win), `CMD+Shift+Z` (macOS)| 취소한 작업을 다시 실행합니다           | `"ctrl+shift+z"`        |
| `Ctrl+D` (Win), `CMD+D` (macOS)| 선택한 요소를 복제합니다(기본 모드에서만)    | `"ctrl+d"`              |
| `Ctrl+C` (Win), `CMD+C` (macOS)| 선택한 요소를 복사합니다(기본 모드에서만)        | `"ctrl+c"`              |
| `Ctrl+V` (Win), `CMD+V` (macOS)| 선택한 요소를 붙여넣습니다(기본 모드에서만)        | `"ctrl+v"`              |
| `Ctrl+Alt+C` (Win), `CMD+Alt+C` (macOS)| 선택한 항목의 스타일을 복사합니다(동일한 종류의 요소에만 적용 가능)| `"alt+ctrl+c"`       |
| `Ctrl+Alt+V` (Win), `CMD+Alt+V` (macOS)| 복사한 스타일을 선택한 항목에 적용합니다(동일한 종류의 요소에만 적용 가능)| `"alt+ctrl+v"` |
| `Ctrl+A` (Win), `CMD+A` (macOS)| 모든 항목을 선택합니다                                    | `"ctrl+a"`              |
| `Ctrl+Shift+A` (Win), `CMD+Shift+A` (macOS)| 선택한 모든 항목의 선택을 해제합니다             | `"ctrl+shift+a"`        |
| `Escape`                       | 선택한 모든 항목의 선택을 해제합니다. 포커스는 해당 항목에 그대로 유지됩니다 | `"escape"`              |
| `Shift+Left Click`             | 선택한 항목 목록에 항목을 추가합니다           | (`hotkeys` 매개변수 키에 직접 해당하지 않음) |
| `Alt+Left Click`               | 선택한 항목의 선택을 해제합니다                          | (`hotkeys` 매개변수 키에 직접 해당하지 않음) |
| `Delete` (`Del`), `Backspace`  | 항목을 삭제합니다                                   | `"delete"`, `"backspace"` |
| `Arrow-Left`, `Arrow-Right`, `Arrow-Up`, `Arrow-Down`| 선택한 항목을 그리드 스텝 한 칸만큼 이동합니다. 선택된 항목이 없으면 이 키는 브라우저의 기본 동작을 유지합니다 | `"arrowLeft"`, `"arrowRight"`, `"arrowUp"`, `"arrowDown"` |
| `Shift+Arrow-Left`, `Shift+Arrow-Right`, `Shift+Arrow-Up`, `Shift+Arrow-Down` | 선택한 항목을 그리드 스텝 10칸만큼 이동합니다 | `"shift+arrowLeft"`, `"shift+arrowRight"`, `"shift+arrowUp"`, `"shift+arrowDown"` |
| `Alt+Shift+Arrow-Left`, `Alt+Shift+Arrow-Right`, `Alt+Shift+Arrow-Up`, `Alt+Shift+Arrow-Down` | 포커스된 도형을 해당 방향의 가장 가까운 도형에 연결합니다. 포커스와 선택은 그 도형으로 이동합니다(기본 모드에서만, [연결 지점](api/diagram_editor/editor/config/connectionpoints_property.md)이 켜져 있을 때) | `"alt+shift+arrowLeft"`, `"alt+shift+arrowRight"`, `"alt+shift+arrowUp"`, `"alt+shift+arrowDown"` |
| `Ctrl+Mousewheel` (Win), `CMD+Mousewheel` (macOS)| 배율 값을 늘리거나 줄입니다 | (`hotkeys` 매개변수 키에 직접 해당하지 않음) |

## 탐색 및 선택 키 {#navigation-and-selection-keys}

다음 키는 에디터에서 포커스와 선택을 이동합니다. 이 키는 [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) 속성에 의존하지 않으며 `hotkeys: false`에서도 동작합니다.

`Tab`과 `Shift+Tab`은 툴바, 도형 바, 그리드 영역, 편집 바 사이에서 포커스를 이동합니다. 툴바, 도형 바, 그리드 영역은 각각 하나의 탭 정지점이며, 편집 바에서는 `Tab`이 필드 사이를 이동합니다.

에디터가 없는 Diagram의 키(예: `Home`, `End`)는 접근성 가이드의 [키보드 탐색](accessibility.md#keyboard-navigation) 섹션에서 설명합니다.

### 그리드 영역 {#grid-area}

그리드 영역에서는 선택이 키보드 포커스를 따릅니다. 즉 새로 포커스된 항목이 선택된 항목이 됩니다.

| Hotkey | Description |
|--------|-------------|
| `Ctrl+Arrow` (Win), `CMD+Arrow` (macOS) | 포커스를 해당 방향의 다음 항목으로 이동합니다. 기본 모드에서는 같은 그룹이나 스윔레인 안에서 가장 가까운 도형이나 선으로 포커스가 이동하며, 컨테이너의 가장자리에서는 컨테이너를 벗어납니다. 조직도 모드에서는 `Arrow-Up`과 `Arrow-Down`이 이전/다음에 보이는 카드로 이동하고, `Arrow-Right`는 카드를 펼치거나 첫 번째 하위 항목으로 이동하며, `Arrow-Left`는 카드를 접거나 상위 항목으로 이동합니다. 마인드맵 모드에서는 `Arrow-Up`과 `Arrow-Down`이 그려진 순서대로 같은 쪽의 이전/다음 형제 토픽으로 이동하고, 루트에서 멀어지는 방향의 화살표는 토픽을 펼치거나 첫 번째 하위 항목으로 이동하며, 루트를 향하는 방향의 화살표는 토픽을 접거나 상위 항목으로 이동합니다 |
| `Ctrl+Shift+Arrow` (Win), `CMD+Shift+Arrow` (macOS) | 포커스는 `Ctrl+Arrow`와 동일하게 이동하며, 새로 포커스된 항목을 선택 항목에 추가합니다 |
| `Enter` | 접힌 항목을 펼칩니다. 그렇지 않으면 포커스를 그룹이나 스윔레인 안으로, 또는 카드나 토픽의 첫 번째 하위 항목으로 이동합니다 |
| `Shift+Enter` | 펼쳐진 항목을 접습니다. 그렇지 않으면 포커스를 항목을 담고 있는 그룹이나 스윔레인으로, 또는 상위 카드나 토픽으로 이동합니다 |
| `Space` | 포커스된 항목만 선택된 상태로 만듭니다 |
| `Shift+Space` | 포커스된 항목을 선택 항목에 추가합니다 |
| `F2`, `Ctrl+Enter` (Win), `CMD+Enter` (macOS) | 포커스된 항목의 [인라인 텍스트 에디터](guides/inline_editing.md)를 엽니다 |
| `Shift+F10`, 컨텍스트 메뉴 키, `Alt+Enter` (Win), `Option+Return` (macOS) | 포커스된 항목의 항목 작업 메뉴, 즉 해당 항목 툴바의 명령을 엽니다 |

### Shapebar {#shapebar}

| Hotkey | Description |
|--------|-------------|
| `Arrow-Up`, `Arrow-Down` | 포커스를 이전 또는 다음 섹션 헤더나 도형으로 이동합니다 |
| `Home`, `End` | 포커스를 첫 번째 또는 마지막 버튼으로 이동합니다 |
| `Enter`, `Space` | 섹션 헤더에서는 섹션을 접거나 펼칩니다. 도형에서는 보이는 그리드 영역의 가운데에 도형을 추가합니다. 새 도형은 포커스를 받아 선택됩니다 |

### Toolbar {#toolbar}

| Hotkey | Description |
|--------|-------------|
| `Arrow-Left`, `Arrow-Right`, `Home`, `End` | 툴바 항목 사이에서 포커스를 이동합니다(확대/축소 버튼 포함) |
| `Enter`, `Space` | 항목의 메뉴를 열고 포커스를 첫 번째 명령으로 이동하거나, 버튼을 활성화합니다 |
| `Arrow-Down` | 항목의 메뉴를 열고 포커스를 첫 번째 명령으로 이동합니다 |
| `Arrow-Up` | 항목의 메뉴를 열고 포커스를 마지막 명령으로 이동합니다 |
| `Escape` | 메뉴를 닫고 포커스를 해당 항목으로 되돌립니다 |

## 인라인 텍스트 에디터 단축키 {#inline-text-editor-shortcuts}

다음 단축키는 [인라인 텍스트 에디터](guides/inline_editing.md)가 활성화되어 있을 때 사용할 수 있습니다. 이 단축키는 `hotkeys` 속성을 통해 구성할 수 없습니다.

| Hotkey | Description |
|--------|-------------|
| `F2`, `Ctrl+Enter` (Win), `CMD+Enter` (macOS) | 포커스된 항목의 인라인 텍스트 에디터를 엽니다. 더블클릭의 대안으로 사용할 수 있습니다. 편집 가능한 텍스트가 있는 항목에만 적용됩니다. |
| `Shift+Enter` | 에디터를 닫지 않고 줄바꿈(`\n`)을 삽입합니다. |
| `Delete` (`Del`), `Backspace` | 커서 위치의 문자를 삭제합니다. 요소 자체는 삭제되지 않습니다. |
| `Enter` | 현재 텍스트를 확정하고 에디터를 닫습니다. 에디터는 입력하는 동안 변경 사항을 동적으로 적용하므로 Enter를 누르면 편집이 성공적으로 완료된 것으로 표시됩니다. 포커스는 편집한 항목으로 돌아가며, 선 제목을 편집한 경우에는 해당 선으로 돌아갑니다. |
| `Escape` | 저장되지 않은 모든 변경 사항을 취소하고 에디터를 닫아 요소의 텍스트를 편집을 시작하기 전 값으로 복원합니다. 포커스는 편집한 항목으로 돌아가며, 선 제목을 편집한 경우에는 해당 선으로 돌아갑니다. |
