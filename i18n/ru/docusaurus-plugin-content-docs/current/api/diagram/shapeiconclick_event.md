---
sidebar_label: shapeIconClick
title: Событие shapeIconClick
description: Подробнее о событии shapeIconClick вы можете узнать в документации библиотеки DHTMLX JavaScript Diagram. Изучите руководства для разработчиков и справочник API, попробуйте примеры кода и живые демонстрации, а также загрузите бесплатную 30-дневную ознакомительную версию DHTMLX Diagram.
---

# shapeIconClick

### Описание {#description}

@short: Срабатывает при клике на иконку панели инструментов фигуры или выборе её команды в меню действий элемента

### Использование {#usage}

~~~jsx
"shapeIconClick": (
    id: string,
    event: MouseEvent | null
) => void;
~~~

### Параметры {#parameters}

Колбек события вызывается со следующими параметрами:

- `id` - идентификатор иконки. Команда из [`items`](api/diagram/toolbar_property.md) иконки приходит в виде `"<icon id>/<command id>"`
- `event` - нативный объект события HTML: `MouseEvent` при клике на иконку или на команду меню действий элемента (`Shift+F10`, клавиша контекстного меню или `Alt+Enter` на элементе в фокусе), а также когда команда выбрана клавишей `Enter` или `Space`; `null`, когда команда запускается по тексту сочетания клавиш внутри открытого меню

### Пример {#example}

~~~jsx {23-39}
// инициализация Diagram
const diagram = new dhx.Diagram("diagram_container", {
    select: true,
    // настройка панели инструментов с кнопками для элементов
    toolbar: [
        {
            id: "add",
            content: "<i class='dxi dxi-plus-box'>"
        },
        {
            id: "download",
            content: "<i class='dxi dxi-download'></i>"
        },
        {
            id: "remove",
            content: "<i class='dxi dxi-delete-outline'>"
        }
    ]
});
// загрузка данных
diagram.data.parse(data);

diagram.events.on("shapeIconClick", function (action) {
    const selectedId = diagram.selection.getItem().id;
    switch(action) {
        case "download":
            diagram.export.pdf();
            break;
        case "remove":
            diagram.data.remove(selectedId);
            break;
        case "add":
            diagram.data.add({
                text: "New shape",
                parent: selectedId,
            });
            break;
    }
});
~~~

**Журнал изменений**: Срабатывание для команд меню действий элемента, идентификаторы вложенных команд и значение `null` параметра `event` добавлены в v6.2

**Полезная статья**: [Обработка событий](guides/event_handling.md)

**Связанный пример**: [Diagram. Конфигурация. Панель инструментов фигуры](https://snippet.dhtmlx.com/4if395hd)
