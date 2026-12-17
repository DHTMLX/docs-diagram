---
sidebar_label: toolbar
title: Свойство toolbar
description: Вы можете изучить свойство toolbar в документации библиотеки DHTMLX JavaScript Diagram. Просмотрите руководства для разработчиков и справочник API, попробуйте примеры кода и живые демо, а также загрузите бесплатную 30-дневную пробную версию DHTMLX Diagram.
---

# toolbar

### Описание {#description}

@short: Необязательный. Массив объектов иконок, который задает панель инструментов с кнопками для элементов

### Использование {#usage}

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
    {...} // другие объекты иконок
];
~~~

### Параметры {#parameters}

Массив `toolbar` включает набор объектов иконок. Каждый объект иконки может содержать следующие параметры:

- `id` - (обязательный) идентификатор иконки
- `content` - (обязательный) содержимое иконки. Может содержать HTML-элемент с именем класса иконки
- `check` - (необязательный) проверяет, должна ли иконка применяться к элементу. Функция принимает объект элемента и возвращает *true*, если иконка будет отображена для этого элемента
- `css` - (необязательный) функция, которая возвращает имя (имена) CSS-класса(ов), который(е) должен(ы) применяться к элементу
- `tooltip` - (необязательный) всплывающая подсказка, которая появляется при наведении на иконку. Этот текст также служит доступным именем иконки и её подписью в меню действий элемента, поэтому задавайте его для каждой иконки. Функция вызывается каждый раз при использовании текста и возвращает текст, поэтому он может учитывать более поздний вызов `setLocale()`
- `items` - (необязательный) функция, которая возвращает команды, отображаемые меню действий элемента как подменю иконки. Меню открывается по `Shift+F10`, клавише контекстного меню или `Alt+Enter` на элементе в фокусе. Функция вызывается с объектом элемента каждый раз, когда меню открывается для одного элемента, и возвращает массив объектов элементов Suite Menu (`id`, `value`, `icon`, `hotkey`, `type: "separator"`). При нескольких выбранных элементах или пустом массиве иконка становится обычной командой. Выбранная команда вызывает событие [`shapeIconClick`](api/diagram/shapeiconclick_event.md) с идентификатором `"<icon id>/<command id>"`, а команда из `items` команды добавляет свой идентификатор таким же образом, на любом уровне вложенности. Клик по иконке вызывает событие с идентификатором иконки
- `hotkey` - (необязательный) текст сочетания клавиш, который меню действий элемента отображает рядом с командой. Функция вызывается каждый раз при открытии меню. Диаграмма не привязывает клавишу, поэтому привяжите её в своём коде. Внутри открытого меню текст сочетания клавиш команды первого уровня меню, например `"Ctrl+D"`, также запускает команду

### Пример {#example}

~~~jsx
const diagram = new dhx.Diagram("diagram_container", {
    type: "org",
    select: true,
    // настройка панели инструментов с кнопками для элементов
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

~~~jsx title="Добавление подменю в меню действий элемента"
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
        // отметить выбранную фигуру как одобренную
    }
});
~~~

~~~jsx title="Отображение текста сочетания клавиш в меню действий элемента"
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    select: true,
    toolbar: [
        {
            id: "duplicate",
            content: "<i class='dxi dxi-copy'></i>",
            tooltip: "Duplicate",
            hotkey: "Ctrl+D" // отображается рядом с командой в меню действий элемента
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

// диаграмма не привязывает клавишу, поэтому привяжите её в своём коде
document.getElementById("diagram_container").addEventListener("keydown", event => {
    if (event.ctrlKey && event.key === "d") {
        event.preventDefault();
        duplicate();
    }
});
~~~

**Журнал изменений**:

- Параметр `tooltip` добавлен в v5.0
- Параметры `items` и `hotkey` и функциональное значение `tooltip` добавлены в v6.2

**Полезные статьи**:

- [Настройка панели инструментов для фигур](guides/diagram/configuration.md#setting-toolbar-for-shapes)
- [Иконки по умолчанию](https://docs.dhtmlx.com/suite/helpers/icon/)

**Связанный пример**: [Diagram. Конфигурация. Панель инструментов фигур](https://snippet.dhtmlx.com/4if395hd)
