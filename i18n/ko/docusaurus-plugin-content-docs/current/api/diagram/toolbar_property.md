---
sidebar_label: toolbar
title: toolbar 속성
description: DHTMLX JavaScript Diagram 라이브러리 문서에서 toolbar 속성에 대해 알아볼 수 있습니다. 개발자 가이드와 API 참조를 살펴보고, 코드 예제와 라이브 데모를 사용해 보고, DHTMLX Diagram의 무료 30일 평가판을 다운로드하십시오.
---

# toolbar

### 설명 {#description}

@short: 선택 사항입니다. 항목에 대한 버튼이 있는 toolbar를 설정하는 아이콘 객체의 배열입니다.

### 사용법 {#usage}

~~~jsx
toolbar?: [
    {
        id: string,
        content: string,
        check?: function,
        css?: function,
        tooltip?: string | function,
        items?: function,
        hotkey?: string | function
    },
    {...} // 다른 아이콘 객체
];
~~~

### 매개변수 {#parameters}

`toolbar` 배열에는 아이콘 객체 집합이 포함됩니다. 각 아이콘 객체는 다음과 같은 매개변수를 가질 수 있습니다:

- `id` - (필수) 아이콘의 id
- `content` - (필수) 아이콘의 콘텐츠입니다. 아이콘 클래스 이름을 가진 HTML 요소를 포함할 수 있습니다
- `check` - (선택 사항) 아이콘을 항목에 적용해야 하는지 확인합니다. 이 함수는 항목 객체를 받아, 해당 항목에 아이콘이 렌더링될 경우 *true*를 반환합니다
- `css` - (선택 사항) 항목에 적용해야 할 CSS 클래스 이름을 반환하는 함수입니다
- `tooltip` - (선택 사항) 아이콘 위에 마우스를 올리면 나타나는 tooltip입니다. 이 텍스트는 아이콘의 접근 가능한 이름이자 항목 작업 메뉴에서의 레이블이기도 하므로, 모든 아이콘에 대해 설정하십시오. 함수는 텍스트가 사용될 때마다 호출되어 텍스트를 반환하므로, 이후의 `setLocale()` 호출을 따라갈 수 있습니다
- `items` - (선택 사항) 항목 작업 메뉴가 아이콘의 하위 메뉴로 표시할 명령을 반환하는 함수입니다. 이 메뉴는 포커스된 항목에서 `Shift+F10`, 컨텍스트 메뉴 키 또는 `Alt+Enter`로 열립니다. 이 함수는 한 항목에 대해 메뉴가 열릴 때마다 항목 객체와 함께 호출되며, Suite Menu 항목 객체(`id`, `value`, `icon`, `hotkey`, `type: "separator"`)의 배열을 반환합니다. 선택된 항목이 여러 개이거나 배열이 비어 있으면 아이콘은 일반 명령이 됩니다. 명령을 선택하면 [`shapeIconClick`](api/diagram/shapeiconclick_event.md) 이벤트가 `"<icon id>/<command id>"` id와 함께 발생하며, 명령의 `items`에 있는 명령도 어떤 깊이에서든 같은 방식으로 자신의 id를 추가합니다. 아이콘을 클릭하면 아이콘 id와 함께 이벤트가 발생합니다
- `hotkey` - (선택 사항) 항목 작업 메뉴가 명령 옆에 표시하는 키 텍스트입니다. 메뉴가 열릴 때마다 함수가 호출됩니다. 다이어그램은 키를 바인딩하지 않으므로, 코드에서 직접 바인딩하십시오. 열린 메뉴 안에서는 메뉴 첫 번째 수준에 있는 명령의 키 텍스트(예: `"Ctrl+D"`)로도 해당 명령을 실행할 수 있습니다

### 예제 {#example}

~~~jsx
const diagram = new dhx.Diagram("diagram_container", {
    type: "org",
    select: true,
    // 항목에 버튼이 있는 toolbar 설정
    toolbar: [
        {
            id: "add",
            content: "<i class='dxi dxi-plus-box'>",
            check: item => !item.assistant && !item.partner,
            tooltip: "Add new shape"
        },
        {
            id: "download",
            content: "<i class='dxi dxi-download'></i>",
            tooltip: "Download to PDF"
        },
        {
            id: "remove",
            content: "<i class='dxi dxi-delete-outline'>",
            check: item => item.parent,
            css: () => "dhx_diagram_toolbar__icon--remove",
            tooltip: "Remove"
        }
    ]
});
~~~

~~~jsx title="항목 작업 메뉴에 하위 메뉴 추가하기"
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    select: true,
    toolbar: [
        {
            id: "status",
            content: "<i class='dxi dxi-flag'></i>",
            tooltip: "Status",
            items: item => [
                { id: "approved", value: "Approved" },
                { id: "rejected", value: "Rejected" }
            ]
        }
    ]
});

diagram.events.on("shapeIconClick", id => {
    if (id === "status/approved") {
        // 선택한 도형을 승인됨으로 표시
    }
});
~~~

~~~jsx title="항목 작업 메뉴에 키 텍스트 표시하기"
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    select: true,
    toolbar: [
        {
            id: "duplicate",
            content: "<i class='dxi dxi-copy'></i>",
            tooltip: "Duplicate",
            hotkey: "Ctrl+D" // 항목 작업 메뉴에서 명령 옆에 표시됨
        }
    ]
});

const duplicate = () => {
    const item = diagram.selection.getItem();
    if (item) {
        diagram.data.add({ type: item.type, text: item.text, x: item.x + 20, y: item.y + 20 });
    }
};

diagram.events.on("shapeIconClick", id => {
    if (id === "duplicate") duplicate();
});

// 다이어그램은 키를 바인딩하지 않으므로, 코드에서 직접 바인딩합니다
document.getElementById("diagram_container").addEventListener("keydown", event => {
    if (event.ctrlKey && event.key === "d") {
        event.preventDefault();
        duplicate();
    }
});
~~~

**변경 로그**:

- `tooltip` 매개변수는 v5.0에서 추가되었습니다
- `items` 및 `hotkey` 매개변수와 `tooltip`의 함수 값은 v6.2에서 추가되었습니다

**관련 문서**:

- [도형에 대한 toolbar 설정](guides/diagram/configuration.md#setting-toolbar-for-shapes)
- [기본 아이콘](https://docs.dhtmlx.com/suite/helpers/icon/)

**관련 샘플**: [Diagram. 구성. 도형 toolbar](https://snippet.dhtmlx.com/4if395hd)
