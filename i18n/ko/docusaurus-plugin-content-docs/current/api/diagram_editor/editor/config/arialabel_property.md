---
sidebar_label: ariaLabel
title: Editor의 ariaLabel 속성
description: DHTMLX JavaScript Diagram 라이브러리 문서에서 editor의 ariaLabel 속성에 대해 알아볼 수 있습니다. 개발자 가이드와 API 참조를 살펴보고, 코드 예제와 라이브 데모를 사용해 보고, DHTMLX Diagram의 무료 30일 평가판을 다운로드하세요.
---

# ariaLabel

### 설명 {#description}

@short: 선택 사항입니다. editor의 접근 가능한 이름을 설정합니다

이 이름은 그리드 영역에 있는 다이어그램의 이름이 되며, Toolbar, Shapebar, Editbar의 이름에도 추가됩니다(예: "Editor commands, Order process").

속성을 지정하지 않으면 그리드 영역은 다이어그램 유형("Flowchart", "Org chart", "Mind map")으로 이름이 지정되며, Toolbar, Shapebar, Editbar는 각각의 로케일 이름인 "Editor commands", "Shapes", "Properties"로 이름이 지정됩니다.

그리드 영역은 editor가 생성될 때 이 이름을 읽습니다. `editor.config.ariaLabel`을 변경한 후에는 [`paint()`](api/diagram_editor/editor/methods/paint_method.md)를 호출하여 Toolbar와 Shapebar의 이름을 변경하세요. Editbar는 다음 선택 시 새 이름을 적용합니다.

### 사용법 {#usage}

~~~jsx
ariaLabel?: string;
~~~

### 예제 {#example}

~~~jsx {3}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    ariaLabel: "Order process"
});
~~~

**변경 로그**: v6.2에서 추가

**관련 문서**: [현지화](guides/localization.md)
