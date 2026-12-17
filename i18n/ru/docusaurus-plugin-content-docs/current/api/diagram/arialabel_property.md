---
sidebar_label: ariaLabel
title: Свойство ariaLabel
description: Узнайте больше о свойстве ariaLabel в документации библиотеки DHTMLX JavaScript Diagram. Ознакомьтесь с руководствами для разработчиков и справочником API, попробуйте примеры кода и живые демонстрации, а также загрузите бесплатную 30-дневную ознакомительную версию DHTMLX Diagram.
---

# ariaLabel

### Описание {#description}

@short: Необязательный параметр. Задаёт доступное имя диаграммы

Скринридеры объявляют это имя, когда фокус входит в диаграмму, поэтому можно отличить одну диаграмму от другой на одной странице. Без этого свойства имя берётся из локали и зависит от типа диаграммы: "Flowchart", "Org chart", "Mind map" или "PERT chart" (ключи `aria_flowchart`, `aria_orgChart`, `aria_mindMap` и `aria_pertChart`).

### Использование {#usage}

~~~jsx
ariaLabel?: string;
~~~

### Пример {#example}

~~~jsx {3}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    ariaLabel: "Sales process"
});
~~~

**Журнал изменений**: Добавлено в v6.2

**Полезная статья**: [Локализация](guides/localization.md)
