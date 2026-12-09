---
sidebar_label: 편집 바
title: 에디터 가이드 - 편집 바
description: DHTMLX JavaScript Diagram 라이브러리 문서에서 에디터의 편집 바에 대해 알아볼 수 있습니다. 개발자 가이드와 API 참조를 살펴보고, 코드 예제와 라이브 데모를 사용해 보고, DHTMLX Diagram 무료 30일 평가판을 다운로드하세요.
---

# 편집 바 {#editbar}

편집 바는 Diagram 항목의 속성을 편집하는 컨트롤을 제공하는 에디터의 일부입니다. 항목을 선택하면 편집 바에서 해당 속성을 편집할 수 있습니다.

## 편집 바 초기화 {#initializing-editbar}

편집 바를 초기화하고 구성하려면 [`view`](api/diagram_editor/editor/config/view_property.md) 구성 옵션의 `editbar` 속성을 사용합니다.

편집 바는 두 가지 방법으로 초기화할 수 있습니다.

- `editbar: true` 설정을 사용하여 기본 편집 바를 생성합니다.

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: true // displaying the default Editbar
    }
});
~~~

- [속성 집합](/category/editbar-properties/)이 포함된 객체로 편집 바를 지정하여 구성합니다.

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        // configuring Editbar via an object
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

`editbar` 객체에는 다음 속성이 포함됩니다.

- `show` - (boolean) 선택 사항, [초기화 시 편집 바를 표시할지 여부를 정의합니다](#showinghiding-the-editbar)
- `css` - (string) 선택 사항, [편집 바에 커스텀 CSS 클래스를 적용합니다](#editbar-appearance)
- `width` - (number) 선택 사항, [편집 바의 너비를 설정합니다](#setting-the-width-of-the-editbar)
- `controls` - (object) 선택 사항, [하나 이상의 커스텀 컨트롤을 정의하는](#creating-custom-editbar-controls) 구성 집합
- `properties` - (object) 선택 사항, [Diagram 항목의 컨트롤을 수정하는](#configuring-controls-for-diagram-elements) 구성 집합

## 편집 바 컨트롤 {#editbar-controls}

편집 바 컨트롤에는 두 가지 유형이 있습니다.

- **기본** 컨트롤 - 기본 컨트롤 집합에 속한 항목입니다. 선택한 [Diagram 항목](guides/items_index.md)의 속성 중 하나의 값을 렌더링하거나 수정할 수 있습니다. 이 유형의 컨트롤은 [DHTMLX Form](https://docs.dhtmlx.com/suite/category/list-of-form-controls/)을 기반으로 합니다.

[**기본 컨트롤**](api/diagram_editor/editbar/basic_controls_overview.md) 목록에는 Avatar, Button, Checkbox, CheckboxGroup, Colorpicker, Combo, Container, Datepicker, Fieldset, Input, RadioGroup, Select, Slider, Spacer, Textarea, Timepicker, Toggle, ToggleGroup이 포함됩니다.

- **복합** 컨트롤 - 둘 이상의 기본 컨트롤 또는 복합 컨트롤을 포함하는 항목입니다.

[**복합 컨트롤**](api/diagram_editor/editbar/complex_controls_overview.md) 목록에는 Arrange, Border, Grid step, Header, Header common, Header position, Line shape, Pointer view, Position, Size, Text align, Text style이 포함됩니다.

[기본 편집 바 컨트롤을 구성](#configuring-controls-for-diagram-elements)하거나 기본 컨트롤 및/또는 복합 컨트롤을 기반으로 [커스텀 컨트롤을 생성](#creating-custom-editbar-controls)할 수 있습니다.

## Diagram 요소에 대한 컨트롤 구성 {#configuring-controls-for-diagram-elements}

특정 Diagram 요소 또는 [요소 그룹](guides/items_index.md)에 대한 편집 바 컨트롤을 구성하려면 편집 바의 [`properties`](api/diagram_editor/editbar/config/properties_property.md) 설정을 사용합니다.

`properties` 설정은 키가 Diagram 요소의 유형 또는 해당 요소가 속한 그룹이고, 값이 컨트롤 구성의 배열인 객체입니다. 이 구성 옵션을 재정의할 때는 편집 바 컨트롤의 **type**을 지정해야 합니다. 다른 속성의 재정의는 선택 사항입니다.

편집 바 컨트롤은 두 가지 방법으로 정의할 수 있습니다.

- [**선택한 도형의 유형**](/shapes/default_shapes/)을 기준으로 정의합니다. 예: `rectangle`, `circle`, `card` 등. `properties` 설정의 키로 도형 유형을 지정합니다.

~~~jsx {5-10} title="Configuring the rectangle shape type"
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

- [Diagram 항목이 속한 논리 그룹](guides/items_index.md)을 기준으로 정의합니다. 사용할 수 있는 그룹은 다음과 같습니다.

    - [`$default`](#configuring-editbar-for-the-grid-area) - 선택된 요소가 없거나, 두 개 이상의 요소가 선택되었거나, 다이어그램에 데이터가 없을 때 적용됩니다
    - [`$shape`](#configuring-editbar-for-shapes) - [커스텀 도형을 포함한 모든 도형](/category/shapes)에 적용됩니다
    - [`$group`](#configuring-editbar-for-group-elements) - [`group`](/groups/) 유형의 모든 요소에 적용됩니다
    - [`$swimlane`](#configuring-editbar-for-swimlanes) - [`swimlane`](/swimlanes/) 유형의 모든 요소에 적용됩니다
    - [`$line`](#configuring-editbar-for-lines) - [`line`](/lines/) 유형의 모든 요소에 적용됩니다
    - [`$lineTitle`](#configuring-editbar-for-line-titles) - [`lineTitle`](/line_titles/) 유형의 모든 요소에 적용됩니다

그룹 이름은 `$`로 시작합니다. 그룹을 재정의하면 새 구성이 해당 그룹에 속한 모든 항목 유형에 적용됩니다.

도형 유형과 해당 그룹을 모두 구성한 경우 도형 유형의 구성이 우선합니다. 편집 바는 해당 유형의 도형에 도형 유형 구성을 사용하고 그룹 구성은 무시합니다. 두 구성은 병합되지 않습니다.

~~~jsx {3,5}
properties: {
    // applied to all shapes, except the rectangle ones
    $shape: [{ type: "arrange" }, { type: "border" }],
    // applied to the rectangle shapes only
    rectangle: [{ type: "input", label: "Shape name" }],
}
~~~

:::tip Note
속성에 지정한 구성은 해당 속성의 기본 구성을 완전히 대체합니다. 나머지 속성의 기본 구성은 변경되지 않습니다.
:::

**관련 샘플:** [Diagram Editor. Default mode. Customization of editbar. Added shape count](https://snippet.dhtmlx.com/ealq0m4l?mode=js)

### 컨트롤 속성 재정의 {#redefining-properties-of-controls}

컨트롤은 기반이 되는 DHTMLX Form 컨트롤의 설정을 그대로 사용합니다. 아래 표는 각 컨트롤 유형이 지원하는 공통 설정을 보여줍니다.

| 설정 | 기본 컨트롤 | 복합 컨트롤 |
| ---- | :----: | :----: |
| `hidden` | ✓ | ✓ |
| `disabled` | ✓ | ✓ |
| `readOnly` | ✓ | 기본 **Input** 컨트롤을 기반으로 하는 [**Grid step**](api/diagram_editor/editbar/complex_controls/gridstep.md)만 해당 |

각 컨트롤의 전체 설정 목록은 [기본 컨트롤](api/diagram_editor/editbar/basic_controls_overview.md) 및 [복합 컨트롤](api/diagram_editor/editbar/complex_controls_overview.md) API에서 확인하세요.

DHTMLX Form 컨트롤의 설정 외에도 컨트롤의 *서비스* 속성을 재정의할 수 있습니다. 예를 들어 이벤트 리스너를 설정하는 `$on`이 있습니다. 자세한 내용은 [컨트롤의 서비스 속성](#service-properties-of-controls) 섹션을 참조하세요.

#### 기본 컨트롤 {#basic-controls}

기본 컨트롤은 `key` 설정을 통해 선택한 항목의 속성을 지정하며, `wrap` 설정은 지정한 레이블이 있는 fieldset 안에 컨트롤을 렌더링합니다. `wrap` 설정은 `label` 설정을 지정한 경우에만 작동합니다.

아래 예제는 `properties` 구성 객체를 통해 Diagram 항목 그룹에 대한 기본 컨트롤의 구성을 재정의하는 방법을 보여줍니다.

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

위 예제에서 편집 바는 *Header color* 레이블이 있는 fieldset 안에 **Colorpicker** 컨트롤을 렌더링합니다. 이 컨트롤은 `$shape` 그룹에 속한 모든 Diagram 항목의 `headerColor` 속성을 변경합니다.

#### 복합 컨트롤 {#complex-controls}

복합 컨트롤에 포함된 컨트롤을 재정의하려면 `$properties` 서비스 속성을 사용합니다. 이 속성은 키가 포함된 컨트롤의 `key`이고 값이 해당 컨트롤을 재정의하는 구성인 객체입니다.

:::warning
컨트롤의 [기본](#editbar-controls) 유형에 대한 서비스 속성과 메서드를 재정의하면 컨트롤이 손상될 수 있으므로 권장하지 않습니다.
:::

아래 예제를 확인하세요.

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

위 예제에서 `$properties` 서비스 속성은 복합 **Arrange** 컨트롤의 `angle` 컨트롤을 숨깁니다.

:::tip Note
복합 컨트롤은 [다른 *복합* 컨트롤을 포함](#custom-controls-that-include-complex-controls)할 수도 있습니다. 이러한 컨트롤은 재정의할 수 없습니다.
:::

**관련 샘플:** [Diagram Editor. Default mode. PERT chart with the legend](https://snippet.dhtmlx.com/w8mrh3ay?mode=js)

### 그리드 영역에 대한 편집 바 구성 {#configuring-editbar-for-the-grid-area}

`$default` 그룹을 사용하면 선택된 요소가 없거나 두 개 이상의 요소가 선택된 경우의 편집 바 컨트롤을 구성할 수 있습니다. 편집 바는 다이어그램에 데이터가 없을 때, 예를 들어 새 데이터를 로드한 후나 모든 데이터를 삭제한 후에도 이 구성을 적용합니다.

![Default Editbar for the grid area](/img/editbar-guide/editbar_grid_area.png)

이러한 경우에는 편집할 항목이 없으므로 에디터의 설정을 수정하는 컨트롤에 `$default`를 사용합니다. 예를 들어 [**Grid step**](api/diagram_editor/editbar/complex_controls/gridstep.md) 컨트롤은 에디터의 [`gridStep`](api/diagram_editor/editor/config/gridstep_property.md) 설정을 표시하고 수정합니다. 아래 예제에서는 이 컨트롤이 읽기 전용 모드로 렌더링됩니다.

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
**Border**나 **Arrange**처럼 Diagram 항목의 속성을 다루는 컨트롤은 `$default` 안에서 값 없이 렌더링되며, 해당 컨트롤에서 변경한 내용은 아무런 효과가 없습니다.
:::

선택이 없는 경우와 여러 항목이 선택된 경우에 서로 다른 컨트롤 집합을 렌더링하려면 `$default`를 [함수](#creating-a-dynamic-editbar)로 지정하세요.

**관련 복합 컨트롤:** [그리드 스텝](api/diagram_editor/editbar/complex_controls/gridstep.md)

### 도형에 대한 편집 바 구성 {#configuring-editbar-for-shapes}

`$shape` 그룹을 사용하면 [커스텀 도형을 포함한 모든 도형](/category/shapes)에 대해 편집 바 컨트롤을 구성할 수 있습니다.

![Arrange, Text and Text style controls of the default Editbar for shapes in the default mode](/img/editbar-guide/editbar_shape.png)

도형에 적합한 컨트롤 집합은 [에디터의 모드](api/diagram_editor/editor/config/type_property.md)에 따라 달라집니다. 예를 들어 도형의 위치와 크기에는 서로 다른 컨트롤이 필요합니다.

- `default` 모드에서는 [**Arrange**](api/diagram_editor/editbar/complex_controls/arrange.md) 컨트롤이 도형의 좌표, 크기, 각도를 설정합니다.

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

위 예제에서 편집 바는 모든 도형에 대해 **Arrange** 및 **Border** 컨트롤을 렌더링합니다.

- 도형이 자동으로 배치되는 `org` 및 `mindmap` 모드에서는 [**Position**](api/diagram_editor/editbar/complex_controls/position.md) 컨트롤이 계산된 위치로부터의 오프셋을 설정하고, [**Size**](api/diagram_editor/editbar/complex_controls/size.md) 컨트롤이 도형의 너비와 높이를 설정합니다.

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

위 예제에서 편집 바는 모든 도형에 대해 **Position** 컨트롤을 렌더링하고 x축 오프셋을 비활성화하므로, 사용자는 도형의 세로 오프셋만 변경할 수 있습니다.

**관련 복합 컨트롤:** [테두리](api/diagram_editor/editbar/complex_controls/border.md), [배치](api/diagram_editor/editbar/complex_controls/arrange.md), [위치](api/diagram_editor/editbar/complex_controls/position.md), [크기](api/diagram_editor/editbar/complex_controls/size.md), [텍스트 정렬](api/diagram_editor/editbar/complex_controls/textalign.md), [텍스트 스타일](api/diagram_editor/editbar/complex_controls/textstyle.md)

### 그룹 요소에 대한 편집 바 구성 {#configuring-editbar-for-group-elements}

`$group` 그룹을 사용하면 [`group`](/groups/) 유형의 모든 요소에 대해 편집 바 컨트롤을 구성할 수 있습니다.

![Arrange and Header controls of the default Editbar for groups](/img/editbar-guide/editbar_group.png)

그룹은 설정을 중첩된 [`style` 및 `header`](groups/configuration_properties.md) 객체에 저장합니다. 따라서 이러한 요소의 컨트롤은 키 배열을 통해 그룹의 속성을 지정합니다. 예:

- `key: ["style", "fill"]` - 그룹의 배경색
- `key: ["header", "text"]` - 그룹 헤더의 텍스트

아래 예제를 확인하세요.

~~~jsx {6-18}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $group: [
                    // the background color of a group
                    { type: "colorpicker", key: ["style", "fill"], label: "Fill", wrap: true },
                    // the border settings of a group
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

위 예제에서 **Colorpicker** 컨트롤은 `style` 객체의 `fill` 속성을 지정하고, `$properties` 서비스 속성은 **Border** 컨트롤에 포함된 컨트롤의 키를 재정의합니다.

:::warning
**Border**, **Text align**, **Text style**처럼 기본적으로 항목의 평면 속성을 다루는 컨트롤은 그룹에 적용하기 전에 `$properties` 서비스 속성을 통해 키를 [재정의](#complex-controls)해야 합니다.
:::

일부 [복합 컨트롤](#editbar-controls)은 기본적으로 그룹의 중첩 속성을 다룹니다. [**Header**](api/diagram_editor/editbar/complex_controls/header.md) 컨트롤이 그중 하나이므로 그룹에 그대로 적용할 수 있습니다.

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

위 예제에서 **Header** 컨트롤은 모든 그룹의 헤더에 대해 표시 여부, 채우기, 높이, 위치, 텍스트 스타일, 정렬을 구성합니다. 이 컨트롤들 위에 *Group header style* 레이블이 표시됩니다.

**관련 복합 컨트롤:** [테두리](api/diagram_editor/editbar/complex_controls/border.md), [배치](api/diagram_editor/editbar/complex_controls/arrange.md), [헤더](api/diagram_editor/editbar/complex_controls/header.md), [공통 헤더](api/diagram_editor/editbar/complex_controls/headercommon.md), [헤더 위치](api/diagram_editor/editbar/complex_controls/headerposition.md), [크기](api/diagram_editor/editbar/complex_controls/size.md), [텍스트 정렬](api/diagram_editor/editbar/complex_controls/textalign.md), [텍스트 스타일](api/diagram_editor/editbar/complex_controls/textstyle.md)

### 스윔레인에 대한 편집 바 구성 {#configuring-editbar-for-swimlanes}

`$swimlane` 그룹을 사용하면 [`swimlane`](/swimlanes/) 유형의 모든 요소에 대해 편집 바 컨트롤을 구성할 수 있습니다.

![Header and subheader controls of the default Editbar for swimlanes](/img/editbar-guide/editbar_swimlane.png)

스윔레인은 설정을 중첩된 [`style` 및 `header`](swimlanes/configuration_properties.md) 객체에 저장하므로, 스윔레인의 컨트롤도 [그룹의 컨트롤과 같은 방식](#configuring-editbar-for-group-elements)으로 이 객체를 지정합니다.

또한 스윔레인에는 서브헤더 설정이 담긴 `subHeaderCols` 및 `subHeaderRows` 객체가 있습니다. 이를 구성하려면 키를 재정의한 [**Header common**](api/diagram_editor/editbar/complex_controls/headercommon.md) 컨트롤을 사용합니다.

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

위 예제에서 **Header common** 컨트롤은 두 번 나타납니다. 하나는 `subHeaderCols` 객체를 통해 상단/하단 서브헤더를 구성하고, 다른 하나는 `subHeaderRows` 객체를 통해 좌측/우측 서브헤더를 구성합니다.

[**Header**](api/diagram_editor/editbar/complex_controls/header.md) 컨트롤은 기본적으로 스윔레인의 `header` 객체를 지정합니다.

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

위 예제에서 **Header** 컨트롤은 그룹과 같은 방식으로 모든 스윔레인의 헤더를 구성합니다. 해당 컨트롤 위에 *Swimlane header style* 레이블이 표시됩니다.

**관련 복합 컨트롤:** [테두리](api/diagram_editor/editbar/complex_controls/border.md), [배치](api/diagram_editor/editbar/complex_controls/arrange.md), [헤더](api/diagram_editor/editbar/complex_controls/header.md), [공통 헤더](api/diagram_editor/editbar/complex_controls/headercommon.md), [헤더 위치](api/diagram_editor/editbar/complex_controls/headerposition.md), [크기](api/diagram_editor/editbar/complex_controls/size.md), [텍스트 정렬](api/diagram_editor/editbar/complex_controls/textalign.md), [텍스트 스타일](api/diagram_editor/editbar/complex_controls/textstyle.md)

### 선에 대한 편집 바 구성 {#configuring-editbar-for-lines}

`$line` 그룹을 사용하면 [`line`](/lines/) 유형의 모든 요소에 대해 편집 바 컨트롤을 구성할 수 있습니다.

![Default Editbar for lines](/img/editbar-guide/editbar_line.png)

다음 컨트롤은 선에 특화되어 있습니다.

- [**Line shape**](api/diagram_editor/editbar/complex_controls/lineshape.md) - 선의 `connectType` 속성을 설정합니다
- [**Pointer view**](api/diagram_editor/editbar/complex_controls/pointerview.md) - 선의 `backArrow` 및 `forwardArrow` 속성을 설정합니다

아래 예제를 확인하세요.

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

위 예제에서 편집 바는 모든 선에 대해 **Line shape** 및 **Pointer view** 컨트롤을 렌더링하므로, 사용자는 선의 연결 유형과 화살표를 변경할 수 있습니다.

선은 두 도형을 연결하며 [`from`, `to`, `points`](lines/configuration_properties.md) 속성에서 형상을 가져옵니다. 따라서 **Arrange**나 **Size**처럼 항목의 위치와 크기를 다루는 컨트롤은 선에 적합하지 않습니다.

[**Border**](api/diagram_editor/editbar/complex_controls/border.md) 컨트롤은 선의 스타일을 설정합니다. 기본 구성은 이 컨트롤을 *Line style* 레이블과 함께 렌더링합니다.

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

위 예제에서 편집 바는 기본 구성과 마찬가지로 모든 선에 대해 *Line style* 레이블이 있는 **Border** 컨트롤을 렌더링합니다.

:::note
선이 표시하는 텍스트는 별도의 항목에 속하므로 [`$lineTitle`](#configuring-editbar-for-line-titles) 그룹을 통해 구성해야 합니다.
:::

**관련 복합 컨트롤:** [테두리](api/diagram_editor/editbar/complex_controls/border.md), [선 모양](api/diagram_editor/editbar/complex_controls/lineshape.md), [포인터 보기](api/diagram_editor/editbar/complex_controls/pointerview.md)

### 선 제목에 대한 편집 바 구성 {#configuring-editbar-for-line-titles}

`$lineTitle` 그룹을 사용하면 [`lineTitle`](/line_titles/) 유형의 모든 요소에 대해 편집 바 컨트롤을 구성할 수 있습니다.

![Default Editbar for line titles](/img/editbar-guide/editbar_line_title.png)

선 제목은 선이 [`parent`](line_titles/configuration_properties.md) 속성을 통해 소유하는 별도의 Diagram 항목이므로, 선 자체의 컨트롤과는 별도로 컨트롤을 구성합니다.

:::note
선 제목은 에디터의 default 모드(type: `"default"`)에서만 사용할 수 있습니다.
:::

선 제목은 텍스트 설정을 `text`, `fontColor`, `textAlign` 같은 평면 속성에 저장하며 텍스트의 가로 정렬만 지원합니다. 그래서 기본 구성은 **Text align** 컨트롤 안의 `textVerticalAlign` 컨트롤을 숨깁니다. 선 제목의 컨트롤을 재정의할 때도 같은 방식으로 숨기세요.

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

위 예제에서 편집 바는 모든 선 제목에 대해 **Text align** 컨트롤을 렌더링하고, 선 제목이 지원하지 않는 세로 정렬을 숨깁니다.

**관련 복합 컨트롤:** [텍스트 정렬](api/diagram_editor/editbar/complex_controls/textalign.md), [텍스트 스타일](api/diagram_editor/editbar/complex_controls/textstyle.md)

## 커스텀 편집 바 컨트롤 생성 {#creating-custom-editbar-controls}

편집 바 뷰의 [`controls`](api/diagram_editor/editbar/config/controls_property.md) 속성을 사용하여 커스텀 컨트롤을 생성할 수 있습니다. `controls` 속성은 새 컨트롤 유형을 키로, 해당 구성 객체를 값으로 갖는 객체입니다. 커스텀 컨트롤을 생성한 후에는 [`properties`](api/diagram_editor/editbar/config/properties_property.md) 설정을 통해 Diagram 요소에 적용합니다.

:::warning
기본 컨트롤 유형([기본 컨트롤](api/diagram_editor/editbar/basic_controls_overview.md) 및/또는 [복합 컨트롤](api/diagram_editor/editbar/complex_controls_overview.md) 참조)의 이름을 커스텀 컨트롤의 이름으로 사용하지 않는 것이 좋습니다. 커스텀 컨트롤이 기본 편집 바 구성과 복합 컨트롤 내부의 컨트롤을 포함한 모든 곳에서 기본 컨트롤을 대체하기 때문입니다. 각 커스텀 컨트롤에 고유한 이름을 사용하세요.
:::

### 기본 컨트롤 기반 커스텀 컨트롤 {#custom-controls-based-on-basic-controls}

기본 컨트롤을 논리 블록으로 결합하여 하나의 컨트롤처럼 재사용하고 재정의할 수 있습니다. 커스텀 컨트롤은 보통 기본 [**Fieldset**](api/diagram_editor/editbar/basic_controls/fieldset.md) 컨트롤을 컨테이너로 사용합니다.

아래 예제는 기본 컨트롤을 기반으로 커스텀 컨트롤을 생성하는 방법을 보여줍니다.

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

위 예제에서

- **Estimate** 컨트롤은 **Fieldset** 컨트롤과 두 개의 **Datepicker** 컨트롤을 결합한 커스텀 복합 컨트롤입니다
- **Name** 컨트롤은 기본 **Input** 컨트롤을 기반으로 하는 커스텀 컨트롤입니다
- 두 컨트롤 모두 모든 도형(`$shape` 그룹)에 적용됩니다

커스텀 컨트롤은 `type` 속성에 지정한 컨트롤의 구성을 `key` 설정과 서비스 속성을 포함하여 상속합니다. 커스텀 컨트롤에 지정한 설정은 상속된 설정을 재정의합니다.

**관련 샘플:** [Diagram Editor. Default mode. Customization of cards, editbar, toolbar and shapebar](https://snippet.dhtmlx.com/1p0wemnn?mode=js)

### 복합 컨트롤을 포함하는 커스텀 컨트롤 {#custom-controls-that-include-complex-controls}

커스텀 컨트롤을 생성할 때 복합 컨트롤을 기본 컨트롤과 같은 방식으로 사용할 수 있습니다. 다음 예제를 확인하세요.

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
                // creating a custom control
                details: {
                    type: "fieldset",
                    label: "Task details",
                    rows: [
                        // using a complex Size control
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

위 예제에서 **pert** 유형의 [커스텀 도형](/shapes/custom_shape/)에는 다음이 포함됩니다.

- [`$properties`](#complex-controls) 설정을 통해 `angle` 속성을 재정의한 복합 **Arrange** 컨트롤
- **Fieldset** 컨트롤로 생성한 커스텀 **Details** 컨트롤. 복합 **Size** 컨트롤과 여러 기본 컨트롤을 포함합니다. 커스텀 복합 **Details** 컨트롤의 구성은 구성 객체 안에 [복합 컨트롤을 포함](#complex-controls)하고 있으므로 `$properties` 설정을 통해 재정의할 수 없습니다.

### 컨트롤의 서비스 속성 {#service-properties-of-controls}

기본 컨트롤과 이를 기반으로 하는 커스텀 컨트롤은 구성에 *서비스* 속성과 메서드를 가질 수 있습니다. 이러한 속성의 이름은 `$`로 시작합니다. `$on`, `$handler`, `$setValue`, `$properties` 서비스 속성은 [`properties`](api/diagram_editor/editbar/config/properties_property.md) 설정 내에서 직접 지정하거나 커스텀 컨트롤의 구성에서 지정할 수 있습니다. `$layout` 서비스 속성은 커스텀 컨트롤의 구성에서만 작동합니다.

:::warning
컨트롤의 [기본](#editbar-controls) 유형에 대한 서비스 속성과 메서드를 재정의하면 컨트롤이 손상될 수 있습니다. 서비스 속성과 메서드를 재정의하려면 기본 유형을 기반으로 새 컨트롤을 생성해야 합니다.
:::

각 기본 컨트롤이 사용하는 서비스 속성과 메서드는 [기본 컨트롤 API](api/diagram_editor/editbar/basic_controls_overview.md)에서 확인하세요.

- `$on` - (object) 선택 사항, 이벤트 리스너를 설정할 수 있습니다. 객체에는 다음 속성이 있습니다.
    - `eventName` - 키는 Form 컨트롤 이벤트의 이름이고, 값은 콜백 함수입니다. 콜백은 다음 매개변수와 함께 호출됩니다.
        - `object` - 다음 속성을 가진 객체입니다.
            - `control` - Form 컨트롤
            - `editor` - [Diagram Editor](api/diagram_editor/editor/api_overview.md)의 객체
            - `id` - Diagram 항목의 id
        - `arguments` - 선택 사항, [원본 이벤트](https://docs.dhtmlx.com/suite/category/list-of-form-controls/)의 첫 번째 인수
- `$handler` - (function) 선택 사항, Form의 `change` 이벤트 또는 Form 컨트롤의 `input` 이벤트가 발생할 때 동작을 처리할 수 있는 콜백 함수입니다. 다음 매개변수와 함께 호출됩니다.
    - `object` - 다음 속성을 가진 객체입니다.
        - `id` - Diagram 항목의 id
        - `key` - Diagram 항목 객체에서 지정되었거나 수정된 속성의 이름
        - `editor` - [Diagram Editor](api/diagram_editor/editor/api_overview.md)의 객체
        - `control` - 컴포넌트의 기반이 되는 Form 컨트롤의 객체
        - `value` - Form 컨트롤의 새 값
- `$setValue` - (function) 선택 사항, 컨트롤을 초기화할 때와 DataCollection의 값이 변경될 때 Form 컨트롤의 값을 설정할 수 있는 콜백 함수입니다. 다음 매개변수와 함께 호출됩니다.
    - `object` - 다음 속성을 가진 객체입니다.
        - `editor` - [Diagram Editor](api/diagram_editor/editor/api_overview.md)의 객체
        - `control` - 컴포넌트의 기반이 되는 Form 컨트롤의 객체
        - `value` - Diagram 항목의 값
- `$layout` - (function) 선택 사항, 컨트롤의 구조를 설정할 수 있는 콜백 함수입니다. Form 컨트롤의 구성을 반환합니다. 다음 매개변수와 함께 호출됩니다.
    - `object` - `id`를 포함한 컨트롤의 구성입니다. 컨트롤 정의의 서비스 속성은 포함되지 않습니다.

:::tip Note
편집 바는 컨트롤의 값과 Diagram 항목의 관련 속성 값이 서로 다를 때만 `$handler` 및 `$setValue` 콜백을 호출합니다.
:::

아래 예제는 `$on` 서비스 속성을 사용하는 방법을 보여줍니다.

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

[**Input**](https://docs.dhtmlx.com/suite/form/input/) Form 컨트롤을 기반으로 하는 커스텀 **Name** 컨트롤의 `$on` 서비스 속성은 [`focus`](https://docs.dhtmlx.com/suite/form/api/input/input_focus_event/) 이벤트의 리스너를 설정합니다.

다음 예제는 `$handler` 서비스 속성을 사용하는 방법을 보여줍니다.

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

위 예제에서 [**Input**](https://docs.dhtmlx.com/suite/form/input/) Form 컨트롤의 `change` 및 `input` 이벤트가 발생하면 커스텀 **Name** 컨트롤의 `$handler` 서비스 속성은 다음을 수행합니다.

- Diagram 항목의 `text` 속성을 업데이트합니다
- 컨트롤에 새 값을 설정합니다

**Name** 컨트롤은 기반이 되는 **Input** 컨트롤의 `text` 키를 상속합니다.

### 동작을 수행하는 커스텀 컨트롤 {#custom-controls-that-perform-actions}

동작을 수행하는 컨트롤에는 [`$on`](#service-properties-of-controls) 서비스 속성이 필요합니다. 예를 들어 기본 [**Button**](api/diagram_editor/editbar/basic_controls/button.md) 컨트롤은 `click` 이벤트의 리스너를 지정하기 전까지는 아무 동작도 하지 않는 버튼을 렌더링합니다.

[Button](api/diagram_editor/editbar/basic_controls/button.md#example) 예제와 같이 `properties` 설정 내에서 직접 `$on`을 설정할 수 있습니다(기본 컨트롤 유형의 서비스 속성을 재정의하면 기능이 손상될 수 있습니다). 또는 커스텀 컨트롤을 생성하여 여러 요소 그룹에서 버튼을 재사용할 수도 있습니다.

~~~jsx {13-21}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $shape: [
                    // keeps the Arrange control, since $shape replaces the default controls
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

위 예제에서 **Button** 컨트롤을 기반으로 하는 커스텀 **Reset size** 컨트롤은 클릭 시 선택한 도형의 너비와 높이를 140과 90으로 설정합니다.

## 편집 바에서 커스텀 HTML 사용 {#using-custom-html-in-editbar}

편집 바에 커스텀 HTML 콘텐츠를 표시하려면 기본 [**Container**](api/diagram_editor/editbar/basic_controls/container.md) 컨트롤을 사용하고 `html` 속성을 통해 콘텐츠를 전달합니다.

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

위 예제에서는 **Container** 컨트롤이 `$default` 그룹에 설정되어 있으므로, 선택된 항목이 없거나 여러 항목이 선택되었을 때 편집 바에 텍스트와 이미지가 표시됩니다.

## 동적 편집 바 생성 {#creating-a-dynamic-editbar}

선택한 도형 유형, 선택된 항목의 부재, 또는 선택한 항목의 속성에 따라 컨트롤이 바뀌는 편집 바를 만들 수 있습니다.

이를 위해 [`properties`](api/diagram_editor/editbar/config/properties_property.md) 설정 내에서 컨트롤 배열 대신 함수를 지정합니다. 기본 편집 바 구성도 같은 방식을 사용합니다. 내장 `$shape` 속성은 선택한 항목의 유형, 예를 들어 `text` 및 `img-card` 도형에 따라 서로 다른 컨트롤 집합을 반환하는 함수입니다.

기본 구성은 [에디터의 모드](api/diagram_editor/editor/config/type_property.md)마다 다릅니다. `default`, `org`, `mindmap` 모드는 각자의 컨트롤 집합을 가지고 있습니다.

아래 단계에 따라 나만의 동적 편집 바를 만드세요.

### 1단계. 구성할 속성 선택 {#step-1-choosing-the-property-to-configure}

[`properties`](api/diagram_editor/editbar/config/properties_property.md) 설정 내의 모든 속성의 값으로 함수를 지정할 수 있습니다. 구체적으로 다음과 같습니다.

- [요소 그룹](#configuring-controls-for-diagram-elements), 즉 `$shape`, `$group`, `$swimlane`, `$line`, `$lineTitle`
- [특정 도형의 유형](/shapes/default_shapes/), 예: `rectangle`, `circle`, `card`
- `$default` 속성

:::note
`$default` 함수에서는 선택된 항목이 없으므로 `item` 매개변수가 *undefined*입니다. 선택이 없는 경우와 여러 항목이 선택된 경우를 구분하려면 [에디터 상태 확인](#checking-the-state-of-the-editor) 예제와 같이 `editor` 매개변수를 통해 에디터의 상태를 확인하세요.
:::

[속성의 우선순위](#configuring-controls-for-diagram-elements)는 컨트롤 배열의 경우와 동일합니다. 편집 바는 도형 유형의 구성을 적용하고 해당 도형이 속한 그룹의 구성은 무시합니다.

### 2단계. 함수 지정 {#step-2-specifying-a-function}

함수는 컨트롤 구성의 배열을 반환해야 합니다. 함수는 다음 매개변수와 함께 호출됩니다.

- `object` - 다음 속성을 가진 객체입니다.
    - `item` - 선택한 Diagram 항목의 객체
    - `editor` - [Diagram Editor](api/diagram_editor/editor/api_overview.md)의 객체

#### 선택한 항목 확인 {#checking-the-selected-item}

`item` 매개변수를 사용하면 선택한 항목의 유형과 속성을 확인할 수 있습니다. 아래 예제에서 `$shape` 함수는 모든 도형에 대해 **Position** 및 **Size** 컨트롤을 반환하고, 선택한 도형의 속성에 따라 다른 컨트롤을 추가합니다.

~~~jsx {7-25}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "org",
    shapeType: "img-card",
    view: {
        editbar: {
            show: true,
            properties: {
                // setting the $shape property as a function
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

`hasOwnProperty()` 메서드는 항목에 지정한 속성이 있는지 확인합니다. 속성이 있으면 함수는 해당 속성을 렌더링하고 수정하는 컨트롤을 추가합니다.

- `title` 속성이 있는 항목에는 **Input** 컨트롤이 추가됩니다
- `text` 속성이 있는 항목에는 **Textarea** 컨트롤이 추가됩니다
- `img` 속성이 있는 항목에는 **Avatar** 컨트롤이 추가됩니다

#### 에디터 상태 확인 {#checking-the-state-of-the-editor}

`editor` 매개변수를 사용하면 에디터 전체의 상태, 예를 들어 `editor.diagram`을 통해 Diagram의 데이터와 선택 상태에 접근할 수 있습니다. 아래 예제에서 `$default` 함수는 두 개 이상의 요소가 선택되었거나 다이어그램에 데이터가 없을 때 **Grid step** 컨트롤을 읽기 전용 모드로 렌더링합니다.

~~~jsx {6-13}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            properties: {
                $default: ({ editor }) => {
                    const selected = editor.diagram.selection.getIds();
                    // more than one element is selected or the diagram contains no data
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

Selection의 [`getIds()`](api/selection/getids_method.md) 메서드와 DataCollection의 [`getLength()`](https://docs.dhtmlx.com/suite/data_collection/api/datacollection_getlength_method/) 메서드로 에디터의 상태를 확인합니다.

### 3단계. 편집 바가 다시 빌드되는 시점 확인 {#step-3-checking-when-the-editbar-is-rebuilt}

편집 바는 컨트롤 집합을 다시 빌드할 때마다 함수를 호출합니다. 구체적으로 다음과 같은 경우입니다.

- Diagram 항목을 선택할 때
- 항목 선택을 해제하거나 두 개 이상의 항목을 선택하여 `$default` 구성이 적용될 때
- Diagram에 데이터를 로드하거나 모든 데이터를 삭제한 후

선택한 항목의 속성을 수정해도 편집 바는 다시 빌드되지 않습니다. 이 경우 이미 렌더링된 컨트롤은 [`$setValue`](#service-properties-of-controls) 서비스 속성을 통해 값만 갱신합니다. 새 컨트롤 집합을 얻으려면 항목을 다시 선택하세요. 예를 들어 다른 요소를 선택한 다음 필요한 요소를 다시 선택합니다.

## 편집 바 너비 설정 {#setting-the-width-of-the-editbar}

편집 바의 기본 너비는 300px입니다. 이를 변경하려면 [`width`](api/diagram_editor/editbar/config/width_property.md) 속성을 사용합니다.

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            width: 400 // 300 by default
        }
    }
});
~~~

## 편집 바 표시/숨기기 {#showinghiding-the-editbar}

Diagram Editor를 초기화할 때 편집 바를 숨기고 나중에 표시하려면 [`show`](api/diagram_editor/editbar/config/show_property.md) 속성을 사용합니다. 기본적으로 편집 바는 표시됩니다.

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: {
            show: false // true by default
        }
    }
});
~~~

## 편집 바 모양 {#editbar-appearance}

편집 바의 스타일을 지정하려면 [`css`](api/diagram_editor/editbar/config/css_property.md) 속성을 사용합니다. 이 속성은 편집 바 컨테이너에 커스텀 CSS 클래스를 적용합니다.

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

위 예제에서는 `custom_style` 클래스가 편집 바 컨테이너에 추가됩니다. 이 클래스는 다음을 설정합니다.

- `--dhx-background-primary` 변수를 통한 편집 바의 배경색
- `--dhx-font-size-large` 변수를 통한 편집 바의 글꼴 크기

이들은 DHTMLX [테마](guides/themes.md)의 CSS 변수이므로 편집 바는 현재 테마의 색상과 크기를 따릅니다.
