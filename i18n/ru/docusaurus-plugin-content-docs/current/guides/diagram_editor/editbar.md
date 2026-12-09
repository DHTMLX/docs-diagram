---
sidebar_label: Панель редактирования
title: Руководства по редактору. Панель редактирования
description: Узнайте о панели редактирования редактора в документации библиотеки DHTMLX JavaScript Diagram. Изучайте руководства для разработчиков и справочник API, пробуйте примеры кода и живые демонстрации, а также скачивайте бесплатную 30-дневную ознакомительную версию DHTMLX Diagram.
---

# Панель редактирования

Панель редактирования (Editbar) - это часть редактора, которая предоставляет элементы управления для изменения свойств элементов Diagram. Выберите элемент, чтобы изменить его свойства на панели редактирования.

## Инициализация панели редактирования {#initializing-editbar}

Чтобы инициализировать и настроить панель редактирования, используйте свойство `editbar` опции конфигурации [`view`](api/diagram_editor/editor/config/view_property.md).

Инициализировать панель редактирования можно двумя способами:

- создать панель редактирования по умолчанию с помощью настройки `editbar: true`:

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: true // отображение панели редактирования по умолчанию
    }
});
~~~

- настроить панель редактирования, указав её в виде объекта с [набором свойств](/category/editbar-properties/):

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        // настройка панели редактирования через объект
        editbar: {
            css: "custom_css",
            show: true,
            width: 300,
            controls: {...},
            properties: {...}
        }
    }
});
~~~

Объект `editbar` содержит следующие свойства:

- `show` - (boolean) необязательное, [определяет, нужно ли отображать панель редактирования при инициализации](#showinghiding-the-editbar)
- `css` - (string) необязательное, [применяет пользовательский CSS-класс к панели редактирования](#editbar-appearance)
- `width` - (number) необязательное, [задаёт ширину панели редактирования](#setting-the-width-of-the-editbar)
- `controls` - (object) необязательное, набор конфигураций, которые [определяют один или несколько пользовательских элементов управления](#creating-custom-editbar-controls)
- `properties` - (object) необязательное, набор конфигураций, которые [изменяют элементы управления для элементов Diagram](#configuring-controls-for-diagram-elements)

## Элементы управления панели редактирования {#editbar-controls}

Существует два типа элементов управления панели редактирования:

- **Базовый** элемент управления - элемент из базового набора элементов управления. Он позволяет отображать и/или изменять значение одного из свойств выбранного [элемента Diagram](guides/items_index.md). Этот тип элементов управления основан на [DHTMLX Form](https://docs.dhtmlx.com/suite/category/list-of-form-controls/).

Список [**базовых элементов управления**](api/diagram_editor/editbar/basic_controls_overview.md) включает: Avatar, Button, Checkbox, CheckboxGroup, Colorpicker, Combo, Container, Datepicker, Fieldset, Input, RadioGroup, Select, Slider, Spacer, Textarea, Timepicker, Toggle, ToggleGroup.

- **Сложный** элемент управления - элемент, содержащий более одного базового или сложного элемента управления.

Список [**сложных элементов управления**](api/diagram_editor/editbar/complex_controls_overview.md) включает: Arrange, Border, Grid step, Header, Header common, Header position, Line shape, Pointer view, Position, Size, Text align, Text style.

Вы можете [настроить элементы управления панели редактирования по умолчанию](#configuring-controls-for-diagram-elements) или [создать пользовательские элементы управления](#creating-custom-editbar-controls) на основе базовых и/или сложных элементов управления.

## Настройка элементов управления для элементов Diagram {#configuring-controls-for-diagram-elements}

Чтобы настроить элементы управления панели редактирования для определённого элемента Diagram или [группы элементов](guides/items_index.md), используйте конфигурацию [`properties`](api/diagram_editor/editbar/config/properties_property.md) панели редактирования.

Конфигурация `properties` - это объект, в котором ключ является типом элемента Diagram или группой, к которой он относится, а значение - массивом с конфигурациями элементов управления. При переопределении этой опции конфигурации укажите **тип** элемента управления панели редактирования. Переопределение остальных свойств необязательно.

Элементы управления панели редактирования можно определить двумя способами:

- по [**типу выбранной фигуры**](/shapes/default_shapes/), например: `rectangle`, `circle`, `card` и т. д. Укажите тип фигуры в качестве ключа конфигурации `properties`:

~~~jsx {5-10} title="Настройка типа фигуры rectangle"
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                rectangle: [
                    { type: "input", label: "Shape name" },
                    { type: "arrange" },
                ]
            },
        }
    }
});
~~~

- по [логической группе, к которой относится элемент Diagram](guides/items_index.md). Доступны следующие группы:

    - [`$default`](#configuring-editbar-for-the-grid-area) - применяется, если не выбрано ни одного элемента, выбрано более одного элемента или диаграмма не содержит данных
    - [`$shape`](#configuring-editbar-for-shapes) - применяется ко [всем фигурам, включая пользовательские](/category/shapes)
    - [`$group`](#configuring-editbar-for-group-elements) - применяется ко всем элементам с типом [`group`](/groups/)
    - [`$swimlane`](#configuring-editbar-for-swimlanes) - применяется ко всем элементам с типом [`swimlane`](/swimlanes/)
    - [`$line`](#configuring-editbar-for-lines) - применяется ко всем элементам с типом [`line`](/lines/)
    - [`$lineTitle`](#configuring-editbar-for-line-titles) - применяется ко всем элементам с типом [`lineTitle`](/line_titles/)

Названия групп начинаются с `$`. При переопределении группы новая конфигурация применяется ко всем типам элементов, которые относятся к этой группе.

Если вы настроите и тип фигуры, и её группу, приоритет имеет конфигурация типа фигуры. Панель редактирования использует её для фигур этого типа и игнорирует для них конфигурацию группы. Две конфигурации не объединяются:

~~~jsx {3,5}
properties: {
    // применяется ко всем фигурам, кроме прямоугольников
    $shape: [{ type: "arrange" }, { type: "border" }],
    // применяется только к прямоугольникам
    rectangle: [{ type: "input", label: "Shape name" }],
}
~~~

:::tip Примечание
Конфигурация, которую вы указываете для свойства, полностью заменяет конфигурацию этого свойства по умолчанию. Конфигурации остальных свойств по умолчанию остаются без изменений.
:::

**Связанный пример:** [Diagram Editor. Default mode. Customization of editbar. Added shape count](https://snippet.dhtmlx.com/ealq0m4l?mode=js)

### Переопределение свойств элементов управления {#redefining-properties-of-controls}

Элементы управления принимают конфигурации элементов управления DHTMLX Form, на которых они основаны. В таблице ниже показано, какие общие конфигурации поддерживает каждый тип элементов управления:

| Конфигурация | Базовые элементы управления | Сложные элементы управления |
| ---- | :----: | :----: |
| `hidden` | ✓ | ✓ |
| `disabled` | ✓ | ✓ |
| `readOnly` | ✓ | только [**Grid step**](api/diagram_editor/editbar/complex_controls/gridstep.md), основанный на базовом элементе управления **Input** |

Полный список конфигураций каждого элемента управления смотрите в API [базовых](api/diagram_editor/editbar/basic_controls_overview.md) и [сложных](api/diagram_editor/editbar/complex_controls_overview.md) элементов управления.

Помимо конфигураций элементов управления DHTMLX Form, вы можете переопределять *служебные* свойства элементов управления, например `$on` для установки обработчиков событий. Подробнее смотрите в разделе [Служебные свойства элементов управления](#service-properties-of-controls).

#### Базовые элементы управления {#basic-controls}

Базовый элемент управления обращается к свойству выбранного элемента через конфигурацию `key`, а конфигурация `wrap` отображает элемент управления внутри fieldset с указанной меткой. Конфигурация `wrap` работает, только если указана конфигурация `label`.

В примере ниже показано, как переопределить конфигурации базовых элементов управления для группы элементов Diagram через объект конфигурации `properties`:

~~~jsx {6-10}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "org",
    view: {
        editbar: {
            show: true,
            properties: {
                $shape: [
                    { type: "colorpicker", label: "Header color", key: "headerColor", wrap: true }
                ],
            },
        }
    }
});
~~~

В приведённом примере панель редактирования отображает элемент управления **Colorpicker** внутри fieldset с меткой *Header color*. Элемент управления изменяет свойство `headerColor` всех элементов Diagram группы `$shape`.

#### Сложные элементы управления {#complex-controls}

Чтобы переопределить элементы управления, входящие в сложный элемент управления, используйте служебное свойство `$properties`. Это объект, в котором ключ является `key` входящего элемента управления, а значение - конфигурацией, которая его переопределяет.

:::warning
Переопределять служебные свойства и методы [стандартных](#editbar-controls) типов элементов управления не рекомендуется, так как это может нарушить их работу.
:::

Посмотрите пример ниже:

~~~jsx {10-12}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            show: true,
            properties: {
                $group: [
                    {
                        type: "arrange",
                        $properties: {
                            angle: { hidden: true },
                        },
                    },
                ]
            }
        },
    }
});
~~~

В приведённом примере служебное свойство `$properties` скрывает элемент управления `angle` сложного элемента управления **Arrange**.

:::tip Примечание
Сложные элементы управления также могут [включать другие *сложные* элементы управления](#custom-controls-that-include-complex-controls). Такие элементы управления переопределить нельзя.
:::

**Связанный пример:** [Diagram Editor. Default mode. PERT chart with the legend](https://snippet.dhtmlx.com/w8mrh3ay?mode=js)

### Настройка панели редактирования для области сетки {#configuring-editbar-for-the-grid-area}

Группа `$default` позволяет настраивать элементы управления панели редактирования, если не выбрано ни одного элемента или выбрано несколько элементов. Панель редактирования также применяет эту конфигурацию, когда диаграмма не содержит данных, например после загрузки новых данных или удаления всех данных.

![Панель редактирования по умолчанию для области сетки](/img/editbar-guide/editbar_grid_area.png)

Поскольку в этих случаях нет элемента для редактирования, используйте `$default` для элементов управления, которые изменяют настройки редактора. Например, элемент управления [**Grid step**](api/diagram_editor/editbar/complex_controls/gridstep.md) отображает и изменяет конфигурацию [`gridStep`](api/diagram_editor/editor/config/gridstep_property.md) редактора. В примере ниже он отображается в режиме только для чтения:

~~~jsx {6-11}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $default: [
                    {
                        type: "gridStep",
                        readOnly: true
                    }
                ]
            }
        }
    }
});
~~~

:::warning
Элементы управления, которые обращаются к свойствам элемента Diagram, например **Border** или **Arrange**, отображаются в `$default` без значений, а внесённые в них изменения не имеют эффекта.
:::

Чтобы отображать разные наборы элементов управления при отсутствии выделения и при выделении нескольких элементов, укажите `$default` в виде [функции](#creating-a-dynamic-editbar).

**Связанные сложные элементы управления:** [Шаг сетки](api/diagram_editor/editbar/complex_controls/gridstep.md)

### Настройка панели редактирования для фигур {#configuring-editbar-for-shapes}

Группа `$shape` позволяет настраивать элементы управления панели редактирования для [всех фигур, включая пользовательские](/category/shapes).

![Элементы управления Arrange, Text и Text style панели редактирования по умолчанию для фигур в режиме default](/img/editbar-guide/editbar_shape.png)

Набор элементов управления, подходящий для фигур, зависит от [режима редактора](api/diagram_editor/editor/config/type_property.md). Например, для позиции и размера фигуры требуются разные элементы управления:

- в режиме `default` элемент управления [**Arrange**](api/diagram_editor/editbar/complex_controls/arrange.md) задаёт координаты, размер и угол поворота фигуры:

~~~jsx {6-9}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $shape: [
                    { type: "arrange" },
                    { type: "border" }
                ]
            }
        }
    }
});
~~~

В приведённом примере панель редактирования отображает элементы управления **Arrange** и **Border** для всех фигур.

- в режимах `org` и `mindmap`, где фигуры располагаются автоматически, элемент управления [**Position**](api/diagram_editor/editbar/complex_controls/position.md) задаёт смещения от рассчитанной позиции, а элемент управления [**Size**](api/diagram_editor/editbar/complex_controls/size.md) задаёт ширину и высоту фигуры:

~~~jsx {6-13}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "mindmap",
    view: {
        editbar: {
            properties: {
                $shape: [
                    {
                        type: "position",
                        $properties: {
                            dx: { disabled: true }
                        }
                    }
                ]
            }
        }
    }
});
~~~

В приведённом примере панель редактирования отображает элемент управления **Position** для всех фигур и отключает смещение по оси x, поэтому пользователи могут изменять только вертикальное смещение фигуры.

**Связанные сложные элементы управления:** [Граница](api/diagram_editor/editbar/complex_controls/border.md), [Упорядочивание](api/diagram_editor/editbar/complex_controls/arrange.md), [Позиция](api/diagram_editor/editbar/complex_controls/position.md), [Размер](api/diagram_editor/editbar/complex_controls/size.md), [Выравнивание текста](api/diagram_editor/editbar/complex_controls/textalign.md), [Стиль текста](api/diagram_editor/editbar/complex_controls/textstyle.md)

### Настройка панели редактирования для элементов группы {#configuring-editbar-for-group-elements}

Группа `$group` позволяет настраивать элементы управления панели редактирования для всех элементов с типом [`group`](/groups/).

![Элементы управления Arrange и Header панели редактирования по умолчанию для групп](/img/editbar-guide/editbar_group.png)

Группа хранит свои настройки во вложенных объектах [`style` и `header`](groups/configuration_properties.md). Поэтому элементы управления таких элементов обращаются к свойствам группы через массив ключей, например:

- `key: ["style", "fill"]` - для цвета фона группы
- `key: ["header", "text"]` - для текста заголовка группы

Посмотрите пример ниже:

~~~jsx {6-18}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $group: [
                    // цвет фона группы
                    { type: "colorpicker", key: ["style", "fill"], label: "Fill", wrap: true },
                    // настройки границы группы
                    {
                        type: "border",
                        $properties: {
                            stroke: { key: ["style", "stroke"] },
                            strokeType: { key: ["style", "strokeType"] },
                            strokeWidth: { key: ["style", "strokeWidth"] }
                        }
                    }
                ]
            }
        }
    }
});
~~~

В приведённом примере элемент управления **Colorpicker** обращается к свойству `fill` объекта `style`, а служебное свойство `$properties` переопределяет ключи элементов управления, входящих в элемент управления **Border**.

:::warning
Элементам управления, которые по умолчанию обращаются к плоским свойствам элемента, например **Border**, **Text align**, **Text style**, перед применением к группам необходимо [переопределить](#complex-controls) ключи через служебное свойство `$properties`.
:::

Некоторые [сложные элементы управления](#editbar-controls) по умолчанию обращаются к вложенным свойствам группы. Элемент управления [**Header**](api/diagram_editor/editbar/complex_controls/header.md) относится к ним, поэтому его можно применять к группам как есть:

~~~jsx {6-11}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $group: [
                    {
                        type: "header",
                        label: "Group header style"
                    }
                ]
            }
        }
    }
});
~~~

В приведённом примере элемент управления **Header** настраивает заголовки всех групп: их видимость, заливку, высоту, позицию, стиль и выравнивание текста. Метка *Group header style* отображается над этими элементами управления.

**Связанные сложные элементы управления:** [Граница](api/diagram_editor/editbar/complex_controls/border.md), [Упорядочивание](api/diagram_editor/editbar/complex_controls/arrange.md), [Заголовок](api/diagram_editor/editbar/complex_controls/header.md), [Общий заголовок](api/diagram_editor/editbar/complex_controls/headercommon.md), [Позиция заголовка](api/diagram_editor/editbar/complex_controls/headerposition.md), [Размер](api/diagram_editor/editbar/complex_controls/size.md), [Выравнивание текста](api/diagram_editor/editbar/complex_controls/textalign.md), [Стиль текста](api/diagram_editor/editbar/complex_controls/textstyle.md)

### Настройка панели редактирования для дорожек {#configuring-editbar-for-swimlanes}

Группа `$swimlane` позволяет настраивать элементы управления панели редактирования для всех элементов с типом [`swimlane`](/swimlanes/).

![Элементы управления Header и subheader панели редактирования по умолчанию для дорожек](/img/editbar-guide/editbar_swimlane.png)

Дорожка хранит свои настройки во вложенных объектах [`style` и `header`](swimlanes/configuration_properties.md), поэтому её элементы управления обращаются к ним [так же, как элементы управления групп](#configuring-editbar-for-group-elements).

Кроме того, дорожка содержит объекты `subHeaderCols` и `subHeaderRows` с настройками подзаголовков. Чтобы настроить их, используйте элемент управления [**Header common**](api/diagram_editor/editbar/complex_controls/headercommon.md) с переопределёнными ключами:

~~~jsx {6-25}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $swimlane: [
                    {
                        type: "headerCommon",
                        label: "Top and bottom subheaders",
                        $properties: {
                            enable: { key: ["subHeaderCols", "enable"] },
                            fill: { key: ["subHeaderCols", "fill"] },
                            height: { key: ["subHeaderCols", "height"] }
                        }
                    },
                    {
                        type: "headerCommon",
                        label: "Left and right subheaders",
                        $properties: {
                            enable: { key: ["subHeaderRows", "enable"] },
                            fill: { key: ["subHeaderRows", "fill"] },
                            height: { key: ["subHeaderRows", "height"] }
                        }
                    }
                ]
            }
        }
    }
});
~~~

В приведённом примере элемент управления **Header common** присутствует дважды: он настраивает верхние и нижние подзаголовки через объект `subHeaderCols`, а левые и правые подзаголовки через объект `subHeaderRows`.

Элемент управления [**Header**](api/diagram_editor/editbar/complex_controls/header.md) по умолчанию обращается к объекту `header` дорожки:

~~~jsx {6-11}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $swimlane: [
                    {
                        type: "header",
                        label: "Swimlane header style",
                    }
                ]
            }
        }
    }
});
~~~

В приведённом примере элемент управления **Header** настраивает заголовки всех дорожек так же, как для групп. Метка *Swimlane header style* отображается над его элементами управления.

**Связанные сложные элементы управления:** [Граница](api/diagram_editor/editbar/complex_controls/border.md), [Упорядочивание](api/diagram_editor/editbar/complex_controls/arrange.md), [Заголовок](api/diagram_editor/editbar/complex_controls/header.md), [Общий заголовок](api/diagram_editor/editbar/complex_controls/headercommon.md), [Позиция заголовка](api/diagram_editor/editbar/complex_controls/headerposition.md), [Размер](api/diagram_editor/editbar/complex_controls/size.md), [Выравнивание текста](api/diagram_editor/editbar/complex_controls/textalign.md), [Стиль текста](api/diagram_editor/editbar/complex_controls/textstyle.md)

### Настройка панели редактирования для линий {#configuring-editbar-for-lines}

Группа `$line` позволяет настраивать элементы управления панели редактирования для всех элементов с типом [`line`](/lines/).

![Панель редактирования по умолчанию для линий](/img/editbar-guide/editbar_line.png)

Следующие элементы управления характерны для линий:

- [**Line shape**](api/diagram_editor/editbar/complex_controls/lineshape.md) - задаёт свойство `connectType` линии
- [**Pointer view**](api/diagram_editor/editbar/complex_controls/pointerview.md) - задаёт свойства `backArrow` и `forwardArrow` линии

Посмотрите пример ниже:

~~~jsx {6-15}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $line: [
                    {
                        type: "lineShape",
                        label: "Line connection type"
                    },
                    {
                        type: "pointerView",
                        label: "Line arrows"
                    }
                ]
            }
        }
    }
});
~~~

В приведённом примере панель редактирования отображает элементы управления **Line shape** и **Pointer view** для всех линий, поэтому пользователи могут изменять тип соединения и стрелки линии.

Линия соединяет две фигуры и получает свою геометрию из свойств [`from`, `to` и `points`](lines/configuration_properties.md). Поэтому элементы управления, которые обращаются к позиции и размеру элемента, например **Arrange** или **Size**, для линий не подходят.

Элемент управления [**Border**](api/diagram_editor/editbar/complex_controls/border.md) задаёт стиль линии. В конфигурации по умолчанию он отображается с меткой *Line style*:

~~~jsx {6-11}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $line: [
                    {
                        type: "border",
                        label: "Line style"
                    }
                ]
            }
        }
    }
});
~~~

В приведённом примере панель редактирования отображает элемент управления **Border** с меткой *Line style* для всех линий, как и конфигурация по умолчанию.

:::note
Текст, который отображает линия, относится к отдельному элементу, поэтому настраивать его нужно через группу [`$lineTitle`](#configuring-editbar-for-line-titles).
:::

**Связанные сложные элементы управления:** [Граница](api/diagram_editor/editbar/complex_controls/border.md), [Форма линии](api/diagram_editor/editbar/complex_controls/lineshape.md), [Вид указателя](api/diagram_editor/editbar/complex_controls/pointerview.md)

### Настройка панели редактирования для заголовков линий {#configuring-editbar-for-line-titles}

Группа `$lineTitle` позволяет настраивать элементы управления панели редактирования для всех элементов с типом [`lineTitle`](/line_titles/).

![Панель редактирования по умолчанию для заголовков линий](/img/editbar-guide/editbar_line_title.png)

Заголовок линии - это отдельный элемент Diagram, которым линия владеет через свойство [`parent`](line_titles/configuration_properties.md), поэтому его элементы управления настраиваются отдельно от элементов управления самой линии.

:::note
Заголовки линий доступны только в режиме `default` редактора (type: `"default"`).
:::

Заголовок линии хранит настройки текста в плоских свойствах, например `text`, `fontColor`, `textAlign`, и поддерживает только горизонтальное выравнивание текста. Поэтому конфигурация по умолчанию скрывает элемент управления `textVerticalAlign` внутри элемента управления **Text align**. Скрывайте его таким же образом, когда переопределяете элементы управления заголовков линий:

~~~jsx {6-14}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $lineTitle: [
                    {
                        type: "textAlign",
                        label: "Text align",
                        $properties: {
                            textVerticalAlign: { hidden: true }
                        }
                    }
                ]
            }
        }
    }
});
~~~

В приведённом примере панель редактирования отображает элемент управления **Text align** для всех заголовков линий и скрывает вертикальное выравнивание, которое заголовки линий не поддерживают.

**Связанные сложные элементы управления:** [Выравнивание текста](api/diagram_editor/editbar/complex_controls/textalign.md), [Стиль текста](api/diagram_editor/editbar/complex_controls/textstyle.md)

## Создание пользовательских элементов управления панели редактирования {#creating-custom-editbar-controls}

Вы можете использовать свойство [`controls`](api/diagram_editor/editbar/config/controls_property.md) представления панели редактирования, чтобы создать пользовательский элемент управления. Свойство `controls` - это объект, который содержит тип нового элемента управления в качестве ключа и объект его конфигурации в качестве значения. После создания пользовательского элемента управления примените его к элементам Diagram через конфигурацию [`properties`](api/diagram_editor/editbar/config/properties_property.md).

:::warning
Не рекомендуется использовать тип элемента управления по умолчанию (см. [базовые элементы управления](api/diagram_editor/editbar/basic_controls_overview.md) и/или [сложные элементы управления](api/diagram_editor/editbar/complex_controls_overview.md)) в качестве имени для пользовательского элемента управления, так как пользовательский элемент управления заменяет стандартный везде, включая конфигурацию панели редактирования по умолчанию и элементы управления внутри сложных элементов управления. Используйте уникальное имя для каждого пользовательского элемента управления.
:::

### Пользовательские элементы управления на основе базовых {#custom-controls-based-on-basic-controls}

Вы можете объединять базовые элементы управления в логический блок, чтобы повторно использовать и переопределять их как один элемент управления. Пользовательские элементы управления обычно используют базовый элемент управления [**Fieldset**](api/diagram_editor/editbar/basic_controls/fieldset.md) в качестве контейнера.

В примере ниже показано, как создать пользовательские элементы управления на основе базовых:

~~~jsx {11-20}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $shape: [
                    { type: "estimate" },
                    { type: "name" },
                ]
            },
            controls: {
                estimate: {
                    type: "fieldset",
                    label: "Time estimate",
                    rows: [
                        { type: "datepicker", key: "date_start", label: "Date start" },
                        { type: "datepicker", key: "date_end", label: "Date end" },
                    ],
                },
                name: { type: "input", label: "Name", key: "name" }
            }
        }
    }
});
~~~

В приведённом примере:

- элемент управления **Estimate** - это пользовательский сложный элемент управления, который объединяет **Fieldset** и два элемента управления **Datepicker**
- элемент управления **Name** - это пользовательский элемент управления на основе базового элемента управления **Input**
- оба элемента управления применяются ко всем фигурам (группа `$shape`)

Пользовательский элемент управления наследует конфигурацию элемента управления, указанного в его свойстве `type`, включая конфигурацию `key` и служебные свойства. Конфигурации, которые вы указываете для пользовательского элемента управления, переопределяют унаследованные.

**Связанный пример:** [Diagram Editor. Default mode. Customization of cards, editbar, toolbar and shapebar](https://snippet.dhtmlx.com/1p0wemnn?mode=js)

### Пользовательские элементы управления, включающие сложные элементы управления {#custom-controls-that-include-complex-controls}

При создании пользовательского элемента управления сложные элементы управления можно использовать так же, как базовые. Посмотрите следующий пример:

~~~jsx {8,12-23}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                pert: [
                    { type: "arrange", $properties: { angle: { hidden: true } }},
                    { type: "details"},
                ],
            },
            controls: {
                // создание пользовательского элемента управления
                details: {
                    type: "fieldset",
                    label: "Task details",
                    rows: [
                        // использование сложного элемента управления Size
                        { type: "size", label: "Task size", align: "center" },
                        { type: "checkbox", text: "Critical", key: "critical" },
                        { type: "input", key: "status", label: "Status" },
                        { type: "textarea", key: "task", label: "Description" },
                    ]
                }
            }
        }
    }
});
~~~

В приведённом примере [пользовательская фигура](/shapes/custom_shape/) с типом **pert** содержит:

- сложный элемент управления **Arrange** с переопределённым свойством `angle` через конфигурацию [`$properties`](#complex-controls)
- пользовательский элемент управления **Details**, созданный с помощью элемента управления **Fieldset**. Он включает сложный элемент управления **Size** и несколько базовых элементов управления. Конфигурацию пользовательского сложного элемента управления **Details** нельзя переопределить через конфигурацию `$properties`, так как он [содержит сложный элемент управления в своём объекте конфигурации](#complex-controls).

### Служебные свойства элементов управления {#service-properties-of-controls}

Базовые элементы управления и основанные на них пользовательские элементы управления могут иметь в конфигурации *служебные* свойства и методы. Названия таких свойств начинаются с `$`. Служебные свойства `$on`, `$handler`, `$setValue` и `$properties` можно указывать прямо в конфигурации [`properties`](api/diagram_editor/editbar/config/properties_property.md) или в конфигурации пользовательского элемента управления. Служебное свойство `$layout` работает только в конфигурации пользовательского элемента управления.

:::warning
Переопределение служебных свойств и методов [стандартных](#editbar-controls) типов элементов управления может нарушить их работу. Чтобы переопределить служебные свойства и методы, необходимо создать новый элемент управления на основе стандартного типа.
:::

Чтобы узнать, какие служебные свойства и методы использует каждый базовый элемент управления, смотрите [API базовых элементов управления](api/diagram_editor/editbar/basic_controls_overview.md).

- `$on` - (object) необязательное, позволяет установить обработчик события. Объект имеет следующие свойства:
    - `eventName` - имя события элемента управления Form в качестве ключа и функция обратного вызова в качестве значения. Функция вызывается со следующими параметрами:
        - `object` - объект со следующими свойствами:
            - `control` - элемент управления Form
            - `editor` - объект [Diagram Editor](api/diagram_editor/editor/api_overview.md)
            - `id` - id элемента Diagram
        - `arguments` - необязательный, первый аргумент [исходного события](https://docs.dhtmlx.com/suite/category/list-of-form-controls/)
- `$handler` - (function) необязательное, функция обратного вызова, позволяющая обрабатывать действия при срабатывании события `change` формы или события `input` элемента управления Form. Вызывается со следующим параметром:
    - `object` - объект со следующими свойствами:
        - `id` - id элемента Diagram
        - `key` - имя указанного/изменённого свойства в объекте элемента Diagram
        - `editor` - объект [Diagram Editor](api/diagram_editor/editor/api_overview.md)
        - `control` - объект элемента управления Form, на котором построен компонент
        - `value` - новое значение элемента управления Form
- `$setValue` - (function) необязательное, функция обратного вызова, позволяющая установить значение элемента управления Form при инициализации элемента управления и при изменении значения в DataCollection. Вызывается со следующим параметром:
    - `object` - объект со следующими свойствами:
        - `editor` - объект [Diagram Editor](api/diagram_editor/editor/api_overview.md)
        - `control` - объект элемента управления Form, на котором построен компонент
        - `value` - значение элемента Diagram
- `$layout` - (function) необязательное, функция обратного вызова, позволяющая задать структуру элемента управления. Возвращает конфигурацию элемента управления Form. Вызывается со следующим параметром:
    - `object` - конфигурация элемента управления, включая его `id`. Служебные свойства определения элемента управления не включаются.

:::tip Примечание
Панель редактирования вызывает функции обратного вызова `$handler` и `$setValue` только тогда, когда значение элемента управления и значение связанного свойства элемента Diagram различаются.
:::

В примере ниже показано, как использовать служебное свойство `$on`:

~~~jsx {13-15}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $shape: [
                    { type: "name" },
                ]
            },
            controls: {
                name: {
                    type: "input",
                    $on: {
                        focus: () => console.log("input in focus"),
                    }
                }
            }
        }
    }
});
~~~

Служебное свойство `$on` пользовательского элемента управления **Name** на основе элемента управления Form [**Input**](https://docs.dhtmlx.com/suite/form/input/) устанавливает обработчик события [`focus`](https://docs.dhtmlx.com/suite/form/api/input/input_focus_event/).

В следующем примере показано, как использовать служебное свойство `$handler`:

~~~jsx {13-19}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $shape: [
                    { type: "name" },
                ]
            },
            controls: {
                name: {
                    type: "input",
                    $handler: ({ id, editor, control, key, value }) => {
                        editor.diagram.data.update(
                            id,
                            { [key]: value, }
                        );
                        control.setValue(value);
                    },
                }
            }
        }
    }
});
~~~

В приведённом примере при событиях `change` и `input` элемента управления Form [**Input**](https://docs.dhtmlx.com/suite/form/input/) служебное свойство `$handler` пользовательского элемента управления **Name**:

- обновляет свойство `text` элемента Diagram
- устанавливает новое значение для элемента управления

Элемент управления **Name** наследует ключ `text` от элемента управления **Input**, на котором он основан.

### Пользовательские элементы управления, выполняющие действия {#custom-controls-that-perform-actions}

Элементам управления, которые выполняют действия, требуется служебное свойство [`$on`](#service-properties-of-controls). Например, базовый элемент управления [**Button**](api/diagram_editor/editbar/basic_controls/button.md) отображает кнопку, которая ничего не делает, пока для неё не указан обработчик события `click`.

Вы можете задать `$on` прямо в конфигурации `properties`, как показано в примере [Button](api/diagram_editor/editbar/basic_controls/button.md#example) (учтите, что переопределение служебных свойств стандартных типов элементов управления может нарушить их работу). Также можно создать пользовательский элемент управления, чтобы повторно использовать кнопку для нескольких групп элементов:

~~~jsx {13-21}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $shape: [
                    // сохраняет элемент управления Arrange, так как $shape заменяет элементы управления по умолчанию
                    { type: "arrange" },
                    { type: "resetSize" },
                ]
            },
            controls: {
                resetSize: {
                    type: "button",
                    text: "Reset size",
                    $on: {
                        click: ({ editor, id }) => {
                            editor.diagram.data.update(id, { width: 140, height: 90 });
                        },
                    },
                },
            },
        }
    }
});
~~~

В приведённом примере пользовательский элемент управления **Reset size** на основе элемента управления **Button** по клику задаёт выбранной фигуре ширину 140 и высоту 90.

## Использование пользовательского HTML в панели редактирования {#using-custom-html-in-editbar}

Чтобы отобразить пользовательское HTML-содержимое в панели редактирования, используйте базовый элемент управления [**Container**](api/diagram_editor/editbar/basic_controls/container.md) и передайте содержимое через его свойство `html`:

~~~jsx {9-14}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $default: [
                    {
                        type: "container",
                        html: `
                            <h3 class="editbar_logo__header">DHTMLX Diagram</h3>
                            <p class="editbar_logo__description">This is an example of simple customization of the editing panel using the container control.</p>
                            <p class="editbar_logo__description">You can also use this control to create your own controls.</p>
                            <img class="editbar_logo__image" src='https://snippet.dhtmlx.com/codebase/data/common/img/01/developer-01.svg'>
                        `,
                    },
                ],
            }
        }
    }
});
~~~

В приведённом примере текст и изображение отображаются в панели редактирования, когда не выбрано ни одного элемента или выбрано несколько элементов, так как элемент управления **Container** задан для группы `$default`.

## Создание динамической панели редактирования {#creating-a-dynamic-editbar}

Вы можете создать панель редактирования, которая изменяет свои элементы управления в зависимости от типа выбранной фигуры, отсутствия выбранных элементов или свойств выбранного элемента.

Для этого укажите функцию вместо массива элементов управления в конфигурации [`properties`](api/diagram_editor/editbar/config/properties_property.md). Конфигурация панели редактирования по умолчанию использует тот же подход: встроенное свойство `$shape` - это функция, которая возвращает разные наборы элементов управления в зависимости от типа выбранного элемента, например для фигур `text` и `img-card`.

Конфигурация по умолчанию отличается для [режимов редактора](api/diagram_editor/editor/config/type_property.md): у режимов `default`, `org` и `mindmap` свои наборы элементов управления.

Выполните описанные ниже шаги, чтобы создать собственную динамическую панель редактирования.

### Шаг 1. Выбор свойства для настройки {#step-1-choosing-the-property-to-configure}

Функцию можно задать в качестве значения любого свойства в конфигурации [`properties`](api/diagram_editor/editbar/config/properties_property.md), а именно:

- [группы элементов](#configuring-controls-for-diagram-elements), то есть `$shape`, `$group`, `$swimlane`, `$line`, `$lineTitle`
- [типа определённой фигуры](/shapes/default_shapes/), например `rectangle`, `circle`, `card`
- свойства `$default`

:::note
В функции `$default` параметр `item` имеет значение *undefined*, так как нет выбранного элемента. Чтобы отличить отсутствие выделения от выделения нескольких элементов, проверьте состояние редактора через параметр `editor`, как показано в примере [Проверка состояния редактора](#checking-the-state-of-the-editor).
:::

[Приоритет свойств](#configuring-controls-for-diagram-elements) остаётся таким же, как для массивов элементов управления: панель редактирования применяет конфигурацию типа фигуры и игнорирует конфигурацию группы, к которой относится эта фигура.

### Шаг 2. Указание функции {#step-2-specifying-a-function}

Функция должна возвращать массив с конфигурациями элементов управления. Она вызывается со следующим параметром:

- `object` - объект со следующими свойствами:
    - `item` - объект выбранного элемента Diagram
    - `editor` - объект [Diagram Editor](api/diagram_editor/editor/api_overview.md)

#### Проверка выбранного элемента {#checking-the-selected-item}

Параметр `item` позволяет проверить тип и свойства выбранного элемента. В примере ниже функция `$shape` возвращает элементы управления **Position** и **Size** для всех фигур и добавляет другие элементы управления в зависимости от свойств выбранной фигуры:

~~~jsx {7-25}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "org",
    shapeType: "img-card",
    view: {
        editbar: {
            show: true,
            properties: {
                // задание свойства $shape в виде функции
                $shape: ({ item }) => {
                    const controls = [
                        { type: "position" },
                        { type: "size" },
                    ];
                    if (item.hasOwnProperty("title")) {
                        controls.push({ type: "input", key: "title", label: "Title", wrap: true });
                    }
                    if (item.hasOwnProperty("text")) {
                        controls.push({ type: "textarea", key: "text", height: 200, label: "Text", wrap: true });
                    }
                    if (item.hasOwnProperty("img")) {
                        controls.push({ type: "avatar", key: "img", label: "Image", wrap: true });
                    }
                    return controls;
                },
            },
        }
    }
});
~~~

Метод `hasOwnProperty()` проверяет, есть ли у элемента указанное свойство. Если есть, функция добавляет элемент управления, который отображает и изменяет это свойство:

- элемент со свойством `title` получает элемент управления **Input**
- элемент со свойством `text` получает элемент управления **Textarea**
- элемент со свойством `img` получает элемент управления **Avatar**

#### Проверка состояния редактора {#checking-the-state-of-the-editor}

Параметр `editor` даёт доступ к состоянию всего редактора, например к данным и выделению Diagram через `editor.diagram`. В примере ниже функция `$default` отображает элемент управления **Grid step** в режиме только для чтения, когда выбрано более одного элемента или диаграмма не содержит данных:

~~~jsx {6-13}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $default: ({ editor }) => {
                    const selected = editor.diagram.selection.getIds();
                    // выбрано более одного элемента или диаграмма не содержит данных
                    if (selected.length > 1 || !editor.diagram.data.getLength()) {
                        return [{ type: "gridStep", readOnly: true }];
                    }
                    return [{ type: "gridStep" }];
                },
            }
        }
    }
});
~~~

Состояние редактора проверяют метод [`getIds()`](api/selection/getids_method.md) объекта Selection и метод [`getLength()`](https://docs.dhtmlx.com/suite/data_collection/api/datacollection_getlength_method/) объекта DataCollection.

### Шаг 3. Проверка момента перестроения панели редактирования {#step-3-checking-when-the-editbar-is-rebuilt}

Панель редактирования вызывает функцию каждый раз, когда перестраивает свой набор элементов управления, а именно:

- при выборе элемента Diagram
- при снятии выделения с элемента или выборе более одного элемента, когда применяется конфигурация `$default`
- после загрузки данных в Diagram или удаления всех данных

Изменение свойств выбранного элемента не перестраивает панель редактирования. В этом случае уже отображённые элементы управления только обновляют свои значения через служебное свойство [`$setValue`](#service-properties-of-controls). Чтобы получить новый набор элементов управления, выберите элемент заново, например выберите другой элемент, а затем снова нужный.

## Настройка ширины панели редактирования {#setting-the-width-of-the-editbar}

Ширина панели редактирования по умолчанию составляет 300px. Чтобы изменить её, используйте свойство [`width`](api/diagram_editor/editbar/config/width_property.md):

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            width: 400 // по умолчанию 300
        }
    }
});
~~~

## Показ/скрытие панели редактирования {#showinghiding-the-editbar}

Используйте свойство [`show`](api/diagram_editor/editbar/config/show_property.md), чтобы скрыть панель редактирования при инициализации Diagram Editor и показать её позже. По умолчанию панель редактирования отображается.

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            show: false // по умолчанию true
        }
    }
});
~~~

## Внешний вид панели редактирования {#editbar-appearance}

Чтобы стилизовать панель редактирования, используйте свойство [`css`](api/diagram_editor/editbar/config/css_property.md). Оно применяет пользовательский CSS-класс к контейнеру панели редактирования.

~~~html
<script>
    const editor = new dhx.DiagramEditor("editor_container", {
        type: "default",
        view: {
            editbar: {
                css: "custom_style"
            }
        }
    });
</script>

<style>
    .custom_style {
        background-color: var(--dhx-background-primary);
        font-size: var(--dhx-font-size-large);
    }
</style>
~~~

В приведённом примере класс `custom_style` добавляется к контейнеру панели редактирования. Класс задаёт:

- цвет фона панели редактирования через переменную `--dhx-background-primary`
- размер шрифта панели редактирования через переменную `--dhx-font-size-large`

Это CSS-переменные [тем](guides/themes.md) DHTMLX, поэтому панель редактирования следует цветам и размерам текущей темы.
