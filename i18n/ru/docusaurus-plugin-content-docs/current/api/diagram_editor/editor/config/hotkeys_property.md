---
sidebar_label: hotkeys
title: Свойство hotkeys редактора Editor
description: Изучите свойство hotkeys редактора в документации библиотеки DHTMLX JavaScript Diagram. Ознакомьтесь с руководствами для разработчиков и справочником API, попробуйте примеры кода и живые демонстрации, а также скачайте бесплатную 30-дневную ознакомительную версию DHTMLX Diagram.
---

# hotkeys

### Описание {#description}

@short: Необязательный параметр. Позволяет управлять комбинациями клавиш (горячими клавишами) для различных действий в редакторе

Вы можете полностью отключить все горячие клавиши, отключить отдельные комбинации или переопределить их поведение с помощью пользовательских функций.

:::note
Обратите внимание, что включение или отключение стандартных горячих клавиш также повлияет на их отображение в виде подсказок или меток на панели инструментов редактора.
:::

### Использование {#usage}

~~~jsx
hotkeys?:
    | boolean
    | {
        [key: string]: false | ((event: KeyboardEvent) => void);
      };
~~~

### Параметры {#parameters}

- `hotkeys: boolean` - если задано значение *false*, все стандартные горячие клавиши будут отключены. Если задано значение *true*, все стандартные горячие клавиши включены
- `hotkeys: object` - объект, в котором ключи соответствуют названиям горячих клавиш (например, `"ctrl+c"`, `"delete"`), а значения определяют их поведение следующим образом:
	- `false` - отключает указанную горячую клавишу
	- `(event: KeyboardEvent) => void` - определяет пользовательскую функцию, которая будет выполнена при нажатии этой горячей клавиши. Функция получает объект `KeyboardEvent` в качестве аргумента

### Пример {#example}

- отключение всех горячих клавиш

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    hotkeys: false,
});
~~~

- отключение отдельных горячих клавиш (в примере ниже - `Ctrl+C` и `Ctrl+V`)

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    hotkeys: {
        "ctrl+c": false,
        "ctrl+v": false
    },
});
~~~

- переопределение поведения горячей клавиши

~~~jsx
let editor = null;

editor = new dhx.DiagramEditor("editor_container", {
    hotkeys: {
        // Переопределяет клавишу "delete" для удаления выбранных элементов
        "delete": () => editor.diagram.data.remove(editor.diagram.selection.getIds()),
        // Добавляет пользовательскую горячую клавишу "Ctrl+F"
        "ctrl+f": () => console.log("custom search"),
    },
});
~~~

### Описание {#description-1}

В таблице ниже перечислены действия, выполняемые стандартными горячими клавишами, а также приведены строковые параметры клавиш, которые можно переопределить:

#### Таблица горячих клавиш {#hotkeys-table}

| Комбинация клавиш               | Описание                                              | Строковый параметр      |
|--------------------------------|------------------------------------------------------|-------------------------|
| `Alt+1`                        | Показывает/скрывает Shapebar (только в режиме по умолчанию) | `"alt+1"`               |
| `Alt+2`                        | Показывает/скрывает Editbar                          | `"alt+2"`               |
| `Alt+3`                        | Показывает/скрывает область сетки                    | `"alt+3"`               |
| `Ctrl+Z` (Win), `CMD+Z` (macOS)| Отменяет последнее действие                           | `"ctrl+z"`              |
| `Ctrl+Shift+Z` (Win), `CMD+Shift+Z` (macOS)| Возвращает отмененное действие           | `"ctrl+shift+z"`        |
| `Ctrl+D` (Win), `CMD+D` (macOS)| Дублирует выбранный элемент (только в режиме по умолчанию) | `"ctrl+d"`              |
| `Ctrl+C` (Win), `CMD+C` (macOS)| Копирует выбранный элемент (только в режиме по умолчанию) | `"ctrl+c"`              |
| `Ctrl+V` (Win), `CMD+V` (macOS)| Вставляет выбранный элемент (только в режиме по умолчанию) | `"ctrl+v"`              |
| `Ctrl+Alt+C` (Win), `CMD+Alt+C` (macOS)| Копирует стиль выбранного элемента (применимо для элементов одного типа)| `"alt+ctrl+c"`       |
| `Ctrl+Alt+V` (Win), `CMD+Alt+V` (macOS)| Применяет скопированный стиль к выбранному элементу (применимо для элементов одного типа)| `"alt+ctrl+v"` |
| `Ctrl+A` (Win), `CMD+A` (macOS)| Выбирает все элементы                                 | `"ctrl+a"`              |
| `Ctrl+Shift+A` (Win), `CMD+Shift+A` (macOS)| Снимает выделение со всех выбранных элементов | `"ctrl+shift+a"`        |
| `Escape`                       | Снимает выделение со всех выбранных элементов; фокус остается на элементе | `"escape"`              |
| `Shift+Left Click`             | Добавляет элемент в список выбранных элементов        | (Не является параметром `hotkeys` напрямую) |
| `Alt+Left Click`               | Снимает выделение с выбранного элемента               | (Не является параметром `hotkeys` напрямую) |
| `Delete` (`Del`), `Backspace`  | Удаляет элемент(ы)                                    | `"delete"`, `"backspace"` |
| `Arrow-Left`, `Arrow-Right`, `Arrow-Up`, `Arrow-Down`| Перемещает выбранные элементы на один шаг сетки. Если ничего не выбрано, клавиша сохраняет свое стандартное действие в браузере | `"arrowLeft"`, `"arrowRight"`, `"arrowUp"`, `"arrowDown"` |
| `Shift+Arrow-Left`, `Shift+Arrow-Right`, `Shift+Arrow-Up`, `Shift+Arrow-Down` | Перемещает выбранные элементы на десять шагов сетки | `"shift+arrowLeft"`, `"shift+arrowRight"`, `"shift+arrowUp"`, `"shift+arrowDown"` |
| `Alt+Shift+Arrow-Left`, `Alt+Shift+Arrow-Right`, `Alt+Shift+Arrow-Up`, `Alt+Shift+Arrow-Down` | Соединяет сфокусированную фигуру с ближайшей фигурой в указанном направлении; фокус и выделение перемещаются на эту фигуру (только в режиме по умолчанию, при включенных [точках соединения](api/diagram_editor/editor/config/connectionpoints_property.md)) | `"alt+shift+arrowLeft"`, `"alt+shift+arrowRight"`, `"alt+shift+arrowUp"`, `"alt+shift+arrowDown"` |
| `Ctrl+Mousewheel` (Win), `CMD+Mousewheel` (macOS)| Увеличивает/уменьшает значение масштаба | (Не является параметром `hotkeys` напрямую) |

:::note
Клавиши, которые перемещают фокус, выбирают элемент в фокусе, открывают встроенный текстовый редактор и открывают меню действий элемента, относятся к диаграмме. Они не входят в объект `hotkeys` и работают при `hotkeys: false`. См. [список горячих клавиш](guides/diagram_editor/hot_keys.md#navigation-and-selection-keys).
:::

**Журнал изменений**:

- Свойство `hotkeys` добавлено в v6.1
- Горячие клавиши `"escape"`, `"shift+arrowLeft"`, `"shift+arrowRight"`, `"shift+arrowUp"`, `"shift+arrowDown"`, `"alt+shift+arrowLeft"`, `"alt+shift+arrowRight"`, `"alt+shift+arrowUp"` и `"alt+shift+arrowDown"` добавлены в v6.2

**Связанный пример**:

- [Diagram Editor. Управление добавлением, изменением и отключением горячих клавиш через API](https://snippet.dhtmlx.com/8ads5dq8)