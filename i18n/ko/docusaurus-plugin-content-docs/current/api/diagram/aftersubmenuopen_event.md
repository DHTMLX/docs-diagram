---
sidebar_label: afterSubmenuOpen
title: afterSubmenuOpen 이벤트
description: DHTMLX JavaScript Diagram 라이브러리 문서에서 afterSubmenuOpen 이벤트에 대해 알아볼 수 있습니다. 개발자 가이드와 API 참조를 살펴보고, 코드 예제와 라이브 데모를 사용해 보고, DHTMLX Diagram의 무료 30일 평가판을 다운로드하세요.
---

# afterSubmenuOpen

### 설명 {#description}

@short: 서브헤더의 메뉴가 열린 후 발생합니다

### 사용법 {#usage}

~~~jsx
afterSubmenuOpen: (
    id: string | number,
    event: MouseEvent | KeyboardEvent,
    subHeaderId?: string
) => void;
~~~

### 매개변수 {#parameters}

이벤트의 콜백은 다음 매개변수를 받습니다:

- `id` - (필수) 스윔레인의 id입니다
- `event` - (필수) 네이티브 HTML 이벤트 객체입니다: 서브헤더의 메뉴 아이콘을 클릭하면 `MouseEvent`이고, 포커스된 서브헤더에서 `Shift+F10`, 컨텍스트 메뉴 키 또는 `Alt+Enter`로 명령을 열면 `KeyboardEvent`입니다
- `subHeaderId` - (필수) 스윔레인 서브헤더의 id입니다

### 예제 {#example}

~~~jsx {9-11}
// Diagram 초기화
const diagram = new dhx.Diagram("diagram_container", {
    type: "default"
});
// 데이터 로드
diagram.data.parse(data);

// 이벤트에 핸들러 연결
diagram.events.on("afterSubmenuOpen", (id, event, subheaderId) => {
    console.log(id, event, subheaderId);
});
~~~

**변경 로그**:

- v4.0에서 추가
- `event`의 `KeyboardEvent` 타입은 v6.2에서 추가되었습니다

**관련 문서**: [이벤트 처리](guides/event_handling.md)
