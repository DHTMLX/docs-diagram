---
sidebar_label: paint()
title: Editor의 paint 메서드
description: DHTMLX JavaScript Diagram 라이브러리 문서에서 에디터의 paint 메서드에 대해 알아볼 수 있습니다. 개발자 가이드와 API 참조를 살펴보고, 코드 예제와 라이브 데모를 직접 확인해 보세요. 그리고 DHTMLX Diagram의 30일 무료 평가판을 다운로드하세요.
---

# paint()

### 설명 {#description}

@short: 에디터를 다시 그립니다

이 메서드는 Toolbar와 Shapebar의 텍스트도 현재 로케일에서 다시 읽어오므로, 에디터가 생성된 후에 호출한 `setLocale()`을 반영합니다.

### 사용법 {#usage}

~~~jsx
paint(): void;
~~~

### 예제 {#example}

~~~jsx {4}
const editor = new dhx.DiagramEditor("editor_container");
editor.parse(data);

editor.paint();
~~~

**변경 로그**: 현재 로케일을 읽어오는 기능은 v6.2에서 추가되었습니다

**관련 문서**: [현지화](guides/localization.md)
