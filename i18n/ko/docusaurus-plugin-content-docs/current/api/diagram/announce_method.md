---
sidebar_label: announce()
title: announce 메서드
description: DHTMLX JavaScript Diagram 라이브러리 문서에서 announce 메서드에 대해 알아볼 수 있습니다. 개발자 가이드와 API 참조를 살펴보고, 코드 예제와 라이브 데모를 사용해 보고, DHTMLX Diagram의 무료 30일 평가판을 다운로드하세요.
---

# announce()

### 설명 {#description}

@short: 다이어그램의 라이브 영역(live region)에 메시지를 전송하여 스크린 리더가 이를 안내하도록 합니다

포커스를 이동시키지 않는 변경 사항에 사용하세요. 라이브 영역은 `role="status"`, `aria-live="polite"`, `aria-atomic="true"` 속성을 가지며 시각적으로 숨겨진 요소로, 다이어그램 루트 뒤에 배치됩니다. PDF 및 PNG 내보내기에는 포함되지 않습니다.

100ms 이내에 전송된 메시지는 서로를 대체하며, 마지막 메시지만 안내됩니다. 이전 메시지와 동일한 메시지도 다시 안내됩니다. 빈 문자열을 전달하면 영역이 지워집니다.

다이어그램은 스윔레인 행 및 열 메뉴의 명령을 안내하며, 에디터는 자체 명령을 안내합니다. API를 통해 변경된 데이터는 안내되지 않습니다.

### 사용법 {#usage}

~~~jsx
announce(message: string): void;
~~~

### 매개변수 {#parameters}

- `message` - (필수) 안내할 텍스트입니다. 빈 문자열을 지정하면 영역이 지워집니다

### 예제 {#example}

~~~jsx {6}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default"
});
diagram.data.parse(data);

diagram.announce("Layout updated");
~~~

**변경 로그**: v6.2에서 추가

**관련 문서**: [현지화](guides/localization.md#announcements)
