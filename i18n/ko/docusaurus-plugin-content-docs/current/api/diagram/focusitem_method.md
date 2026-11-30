---
sidebar_label: focusItem()
title: focusItem 메서드
description: DHTMLX JavaScript Diagram 라이브러리 문서에서 focusItem 메서드에 대해 알아볼 수 있습니다. 개발자 가이드와 API 참조를 살펴보고, 코드 예제와 라이브 데모를 사용해 보고, DHTMLX Diagram의 무료 30일 평가판을 다운로드하세요.
---

# focusItem()

### 설명 {#description}

@short: 지정된 항목으로 키보드 포커스를 이동합니다

포커스는 다음 다시 그리기 후에 이동하며, 해당 항목이 다이어그램의 탭 정지점이 됩니다. 다시 그리기 전에 포커스가 다른 곳으로 이동한 경우에는 그 위치에 그대로 유지됩니다. 이 메서드는 축소된 그룹, 분기 또는 마인드맵 측면을 확장하지 않으며 이벤트를 발생시키지도 않으므로, 그려지지 않은 항목은 포커스를 받지 못합니다.

에디터에서는 `editor.diagram`에서 이 메서드를 호출하세요.

### 사용법 {#usage}

~~~jsx
focusItem(id: string | number): void;
~~~

### 매개변수 {#parameters}

- `id` - (필수) 항목의 ID

### 예제 {#example}

~~~jsx {7}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default"
});

document.querySelector("#add").addEventListener("click", () => {
    const id = editor.diagram.data.add({ type: "rectangle", text: "New step", x: 100, y: 100 });
    editor.diagram.focusItem(id);
});
~~~

**변경 로그**: v6.2에서 추가

**관련 문서**: [항목 추가](guides/manipulating_items.md#adding-an-item)
