---
sidebar_label: ariaLabel
title: ariaLabel 속성
description: DHTMLX JavaScript Diagram 라이브러리 문서에서 ariaLabel 속성에 대해 알아볼 수 있습니다. 개발자 가이드와 API 참조를 살펴보고, 코드 예제와 라이브 데모를 사용해 보고, DHTMLX Diagram의 무료 30일 평가판을 다운로드하세요.
---

# ariaLabel

### 설명 {#description}

@short: 선택 사항입니다. 다이어그램의 접근 가능한 이름을 설정합니다

포커스가 다이어그램에 들어올 때 스크린 리더가 이 이름을 안내하므로, 한 페이지에 있는 두 개의 다이어그램을 구별할 수 있습니다. 속성을 지정하지 않으면 이름은 로케일에서 가져오며, 다이어그램 유형에 따라 "Flowchart", "Org chart", "Mind map" 또는 "PERT chart"가 됩니다(`aria_flowchart`, `aria_orgChart`, `aria_mindMap`, `aria_pertChart` 키).

### 사용법 {#usage}

~~~jsx
ariaLabel?: string;
~~~

### 예제 {#example}

~~~jsx {3}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    ariaLabel: "Sales process"
});
~~~

**변경 로그**: v6.2에서 추가

**관련 문서**: [현지화](guides/localization.md)
