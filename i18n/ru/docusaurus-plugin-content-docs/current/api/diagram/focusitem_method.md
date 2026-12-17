---
sidebar_label: focusItem()
title: Метод focusItem
description: Узнайте больше о методе focusItem в документации библиотеки DHTMLX JavaScript Diagram. Изучите руководства для разработчиков и справочник API, попробуйте примеры кода и живые демонстрации, а также загрузите бесплатную 30-дневную ознакомительную версию DHTMLX Diagram.
---

# focusItem()

### Описание {#description}

@short: Перемещает фокус клавиатуры на указанный элемент

Фокус перемещается после следующей перерисовки, и элемент становится точкой табуляции диаграммы. Если до перерисовки фокус уже переместился в другое место, он там и останется. Метод не разворачивает свёрнутые группы, ветви или стороны интеллект-карты и не вызывает события, поэтому элемент, который не отрисован, фокус не получает.

В редакторе вызывайте метод через `editor.diagram`.

### Использование {#usage}

~~~jsx
focusItem(id: string | number): void;
~~~

### Параметры {#parameters}

- `id` - (обязательный) идентификатор элемента

### Пример {#example}

~~~jsx {7}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default"
});

document.querySelector("#add").addEventListener("click", () => {
    const id = editor.diagram.data.add({ type: "rectangle", text: "New step", x: 100, y: 100 });
    editor.diagram.focusItem(id);
});
~~~

**Журнал изменений**: Добавлено в v6.2

**Полезная статья**: [Управление элементами](guides/manipulating_items.md#adding-an-item)
