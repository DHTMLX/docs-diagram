---
sidebar_label: Editbar
title: 编辑器指南 - Editbar
description: 您可以在 DHTMLX JavaScript Diagram 库的文档中了解编辑器的 Editbar。浏览开发者指南和 API 参考，试用代码示例和在线演示，并下载 DHTMLX Diagram 的免费 30 天评估版本。
---

# Editbar {#editbar}

Editbar 是编辑器的一部分，提供用于编辑 Diagram 元素属性的控件。选中某个元素后，即可在 Editbar 中编辑其属性。

## 初始化 Editbar {#initializing-editbar}

要初始化并配置 Editbar，请使用 [`view`](api/diagram_editor/editor/config/view_property.md) 配置选项的 `editbar` 属性。

您可以通过两种方式初始化 Editbar：

- 使用 `editbar: true` 设置创建默认的 Editbar：

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    view: {
        editbar: true // displaying the default Editbar
    }
});
~~~

- 将 Editbar 指定为带有[一组属性](/category/editbar-properties/)的对象来配置它：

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

`editbar` 对象包含以下属性：

- `show` - (boolean) 可选，[定义初始化时是否显示 Editbar](#showinghiding-the-editbar)
- `css` - (string) 可选，[为 Editbar 应用自定义 CSS 类](#editbar-appearance)
- `width` - (number) 可选，[设置 Editbar 的宽度](#setting-the-width-of-the-editbar)
- `controls` - (object) 可选，一组[定义一个或多个自定义控件](#creating-custom-editbar-controls)的配置
- `properties` - (object) 可选，一组[修改 Diagram 元素控件](#configuring-controls-for-diagram-elements)的配置

## Editbar 控件 {#editbar-controls}

Editbar 控件分为两种类型：

- **基础**控件 - 基础控件集中的一项。它允许渲染和/或修改所选 [Diagram 元素](guides/items_index.md)的某个属性值。此类控件基于 [DHTMLX Form](https://docs.dhtmlx.com/suite/category/list-of-form-controls/)。

[**基础控件**](api/diagram_editor/editbar/basic_controls_overview.md)列表包括：Avatar、Button、Checkbox、CheckboxGroup、Colorpicker、Combo、Container、Datepicker、Fieldset、Input、RadioGroup、Select、Slider、Spacer、Textarea、Timepicker、Toggle、ToggleGroup。

- **复合**控件 - 包含多个基础控件或复合控件的一项。

[**复合控件**](api/diagram_editor/editbar/complex_controls_overview.md)列表包括：Arrange、Border、Grid step、Header、Header common、Header position、Line shape、Pointer view、Position、Size、Text align、Text style。

您可以[配置默认的 Editbar 控件](#configuring-controls-for-diagram-elements)，也可以基于基础控件和/或复合控件[创建自定义控件](#creating-custom-editbar-controls)。

## 为 Diagram 元素配置控件 {#configuring-controls-for-diagram-elements}

要为特定的 Diagram 元素或[一组元素](guides/items_index.md)配置 Editbar 控件，请使用 Editbar 的 [`properties`](api/diagram_editor/editbar/config/properties_property.md) 配置。

`properties` 配置是一个对象，其键为 Diagram 元素的类型或其所属的分组，值为包含控件配置的数组。重新定义此配置选项时，需要指定 Editbar 控件的 **type**，重新定义其他属性则为可选。

您可以通过两种方式定义 Editbar 控件：

- 按[**所选形状的类型**](/shapes/default_shapes/)，例如：`rectangle`、`circle`、`card` 等。将形状类型指定为 `properties` 配置的键：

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

- 按 [Diagram 元素所属的逻辑分组](guides/items_index.md)。可用的分组如下：

    - [`$default`](#configuring-editbar-for-the-grid-area) - 在未选中任何元素、选中多个元素或图表不包含数据时应用
    - [`$shape`](#configuring-editbar-for-shapes) - 应用于[所有形状（包括自定义形状）](/category/shapes)
    - [`$group`](#configuring-editbar-for-group-elements) - 应用于所有 [`group`](/groups/) 类型的元素
    - [`$swimlane`](#configuring-editbar-for-swimlanes) - 应用于所有 [`swimlane`](/swimlanes/) 类型的元素
    - [`$line`](#configuring-editbar-for-lines) - 应用于所有 [`line`](/lines/) 类型的元素
    - [`$lineTitle`](#configuring-editbar-for-line-titles) - 应用于所有 [`lineTitle`](/line_titles/) 类型的元素

分组名称以 `$` 开头。重新定义某个分组时，新的配置将应用于属于该分组的所有元素类型。

如果同时配置了形状类型及其所属分组，则形状类型的配置优先。Editbar 会对该类型的形状使用此配置，并忽略分组配置。这两种配置不会合并：

~~~jsx {3,5}
properties: {
    // applied to all shapes, except the rectangle ones
    $shape: [{ type: "arrange" }, { type: "border" }],
    // applied to the rectangle shapes only
    rectangle: [{ type: "input", label: "Shape name" }],
}
~~~

:::tip 注意
您为某个属性指定的配置会完全替换该属性的默认配置，其余属性的默认配置保持不变。
:::

**相关示例：** [Diagram Editor. Default mode. Customization of editbar. Added shape count](https://snippet.dhtmlx.com/ealq0m4l?mode=js)

### 重新定义控件的属性 {#redefining-properties-of-controls}

控件沿用其所基于的 DHTMLX Form 控件的配置。下表列出了每种类型的控件支持的通用配置：

| 配置 | 基础控件 | 复合控件 |
| ---- | :----: | :----: |
| `hidden` | ✓ | ✓ |
| `disabled` | ✓ | ✓ |
| `readOnly` | ✓ | 仅限基于基础 **Input** 控件的 [**Grid step**](api/diagram_editor/editbar/complex_controls/gridstep.md) |

要了解每个控件的完整配置列表，请查看[基础控件](api/diagram_editor/editbar/basic_controls_overview.md)和[复合控件](api/diagram_editor/editbar/complex_controls_overview.md) API。

除 DHTMLX Form 控件的配置外，您还可以重新定义控件的*服务*属性，例如用于设置事件监听器的 `$on`。详情请参阅[控件的服务属性](#service-properties-of-controls)部分。

#### 基础控件 {#basic-controls}

基础控件通过 `key` 配置来访问所选元素的属性，而 `wrap` 配置会将控件渲染在带有指定标签的 fieldset 中。`wrap` 配置仅在指定了 `label` 配置时才有效。

下面的示例展示了如何通过 `properties` 配置对象，为一组 Diagram 元素重新定义基础控件的配置：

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

在上面的示例中，Editbar 将 **Colorpicker** 控件渲染在带有 *Header color* 标签的 fieldset 中。该控件用于修改 `$shape` 分组中所有 Diagram 元素的 `headerColor` 属性。

#### 复合控件 {#complex-controls}

要重新定义复合控件所包含的控件，请使用 `$properties` 服务属性。它是一个对象，其键为所包含控件的 `key`，值为用于重新定义该控件的配置。

:::warning
不建议重新定义[默认](#editbar-controls)类型控件的服务属性和方法，因为这可能会破坏这些控件。
:::

请查看下面的示例：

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

在上面的示例中，`$properties` 服务属性隐藏了复合 **Arrange** 控件的 `angle` 控件。

:::tip 注意
复合控件也可以[包含其他*复合*控件](#custom-controls-that-include-complex-controls)，此类控件无法被重新定义。
:::

**相关示例：** [Diagram Editor. Default mode. PERT chart with the legend](https://snippet.dhtmlx.com/w8mrh3ay?mode=js)

### 为网格区域配置 Editbar {#configuring-editbar-for-the-grid-area}

`$default` 分组允许在未选中任何元素或选中多个元素时配置 Editbar 控件。当图表不包含数据时（例如加载新数据或删除所有数据后），Editbar 也会应用此配置。

![Default Editbar for the grid area](/img/editbar-guide/editbar_grid_area.png)

由于这些情况下没有可编辑的元素，请将 `$default` 用于修改编辑器设置的控件。例如，[**Grid step**](api/diagram_editor/editbar/complex_controls/gridstep.md) 控件用于显示和修改编辑器的 [`gridStep`](api/diagram_editor/editor/config/gridstep_property.md) 配置。在下面的示例中，它以只读模式渲染：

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
访问 Diagram 元素属性的控件（例如 **Border** 或 **Arrange**）在 `$default` 中渲染时没有值，且在其中所做的更改不会生效。
:::

要在未选中任何元素与选中多个元素时渲染不同的控件集，请将 `$default` 指定为[函数](#creating-a-dynamic-editbar)。

**相关复合控件：** [网格步长](api/diagram_editor/editbar/complex_controls/gridstep.md)

### 为形状配置 Editbar {#configuring-editbar-for-shapes}

`$shape` 分组允许为[所有形状（包括自定义形状）](/category/shapes)配置 Editbar 控件。

![Arrange, Text and Text style controls of the default Editbar for shapes in the default mode](/img/editbar-guide/editbar_shape.png)

适用于形状的控件集取决于[编辑器的模式](api/diagram_editor/editor/config/type_property.md)。例如，形状的位置和大小需要不同的控件：

- 在 `default` 模式下，[**Arrange**](api/diagram_editor/editbar/complex_controls/arrange.md) 控件用于设置形状的坐标、大小和角度：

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

在上面的示例中，Editbar 为所有形状渲染 **Arrange** 和 **Border** 控件。

- 在 `org` 和 `mindmap` 模式下，形状会自动排列，[**Position**](api/diagram_editor/editbar/complex_controls/position.md) 控件用于设置相对于计算位置的偏移量，[**Size**](api/diagram_editor/editbar/complex_controls/size.md) 控件用于设置形状的宽度和高度：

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

在上面的示例中，Editbar 为所有形状渲染 **Position** 控件，并禁用 x 轴方向的偏移量，因此用户只能更改形状的垂直偏移量。

**相关复合控件：** [边框](api/diagram_editor/editbar/complex_controls/border.md)、[排列](api/diagram_editor/editbar/complex_controls/arrange.md)、[位置](api/diagram_editor/editbar/complex_controls/position.md)、[大小](api/diagram_editor/editbar/complex_controls/size.md)、[文本对齐](api/diagram_editor/editbar/complex_controls/textalign.md)、[文本样式](api/diagram_editor/editbar/complex_controls/textstyle.md)

### 为分组元素配置 Editbar {#configuring-editbar-for-group-elements}

`$group` 分组允许为所有 [`group`](/groups/) 类型的元素配置 Editbar 控件。

![Arrange and Header controls of the default Editbar for groups](/img/editbar-guide/editbar_group.png)

分组将其设置存储在嵌套的 [`style` 和 `header`](groups/configuration_properties.md) 对象中。因此，此类元素的控件通过键数组来访问分组的属性，例如：

- `key: ["style", "fill"]` - 用于分组的背景色
- `key: ["header", "text"]` - 用于分组表头的文本

请查看下面的示例：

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

在上面的示例中，**Colorpicker** 控件访问 `style` 对象的 `fill` 属性，而 `$properties` 服务属性重新定义了 **Border** 控件所包含控件的键。

:::warning
默认访问元素扁平属性的控件（例如 **Border**、**Text align**、**Text style**），在应用到分组之前，需要通过 `$properties` 服务属性[重新定义](#complex-controls)其键。
:::

某些[复合控件](#editbar-controls) 默认访问分组的嵌套属性，[**Header**](api/diagram_editor/editbar/complex_controls/header.md) 控件就是其中之一，因此可以直接将其应用于分组：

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

在上面的示例中，**Header** 控件用于配置所有分组的表头，包括可见性、填充色、高度、位置、文本样式和对齐方式。*Group header style* 标签显示在这些控件上方。

**相关复合控件：** [边框](api/diagram_editor/editbar/complex_controls/border.md)、[排列](api/diagram_editor/editbar/complex_controls/arrange.md)、[表头](api/diagram_editor/editbar/complex_controls/header.md)、[通用表头](api/diagram_editor/editbar/complex_controls/headercommon.md)、[表头位置](api/diagram_editor/editbar/complex_controls/headerposition.md)、[大小](api/diagram_editor/editbar/complex_controls/size.md)、[文本对齐](api/diagram_editor/editbar/complex_controls/textalign.md)、[文本样式](api/diagram_editor/editbar/complex_controls/textstyle.md)

### 为泳道配置 Editbar {#configuring-editbar-for-swimlanes}

`$swimlane` 分组允许为所有 [`swimlane`](/swimlanes/) 类型的元素配置 Editbar 控件。

![Header and subheader controls of the default Editbar for swimlanes](/img/editbar-guide/editbar_swimlane.png)

泳道将其设置存储在嵌套的 [`style` 和 `header`](swimlanes/configuration_properties.md) 对象中，因此其控件访问这些对象的方式与[分组的控件相同](#configuring-editbar-for-group-elements)。

此外，泳道还包含 `subHeaderCols` 和 `subHeaderRows` 对象，用于存储其子表头的设置。要配置它们，请使用重新定义了键的 [**Header common**](api/diagram_editor/editbar/complex_controls/headercommon.md) 控件：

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

在上面的示例中，**Header common** 控件出现了两次：它通过 `subHeaderCols` 对象配置顶部/底部子表头，并通过 `subHeaderRows` 对象配置左侧/右侧子表头。

[**Header**](api/diagram_editor/editbar/complex_controls/header.md) 控件默认访问泳道的 `header` 对象：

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

在上面的示例中，**Header** 控件以与分组相同的方式配置所有泳道的表头。*Swimlane header style* 标签显示在其控件上方。

**相关复合控件：** [边框](api/diagram_editor/editbar/complex_controls/border.md)、[排列](api/diagram_editor/editbar/complex_controls/arrange.md)、[表头](api/diagram_editor/editbar/complex_controls/header.md)、[通用表头](api/diagram_editor/editbar/complex_controls/headercommon.md)、[表头位置](api/diagram_editor/editbar/complex_controls/headerposition.md)、[大小](api/diagram_editor/editbar/complex_controls/size.md)、[文本对齐](api/diagram_editor/editbar/complex_controls/textalign.md)、[文本样式](api/diagram_editor/editbar/complex_controls/textstyle.md)

### 为线条配置 Editbar {#configuring-editbar-for-lines}

`$line` 分组允许为所有 [`line`](/lines/) 类型的元素配置 Editbar 控件。

![Default Editbar for lines](/img/editbar-guide/editbar_line.png)

以下控件专用于线条：

- [**Line shape**](api/diagram_editor/editbar/complex_controls/lineshape.md) - 设置线条的 `connectType` 属性
- [**Pointer view**](api/diagram_editor/editbar/complex_controls/pointerview.md) - 设置线条的 `backArrow` 和 `forwardArrow` 属性

请查看下面的示例：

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

在上面的示例中，Editbar 为所有线条渲染 **Line shape** 和 **Pointer view** 控件，因此用户可以更改线条的连接类型和箭头。

线条连接两个形状，其几何形状由 [`from`、`to` 和 `points`](lines/configuration_properties.md) 属性决定。因此，访问元素位置和大小的控件（例如 **Arrange** 或 **Size**）不适用于线条。

[**Border**](api/diagram_editor/editbar/complex_controls/border.md) 控件用于设置线条的样式。默认配置会为其渲染 *Line style* 标签：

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

在上面的示例中，与默认配置一样，Editbar 为所有线条渲染带有 *Line style* 标签的 **Border** 控件。

:::note
线条显示的文本属于单独的元素，因此需要通过 [`$lineTitle`](#configuring-editbar-for-line-titles) 分组对其进行配置。
:::

**相关复合控件：** [边框](api/diagram_editor/editbar/complex_controls/border.md)、[线条形状](api/diagram_editor/editbar/complex_controls/lineshape.md)、[指针视图](api/diagram_editor/editbar/complex_controls/pointerview.md)

### 为线条标题配置 Editbar {#configuring-editbar-for-line-titles}

`$lineTitle` 分组允许为所有 [`lineTitle`](/line_titles/) 类型的元素配置 Editbar 控件。

![Default Editbar for line titles](/img/editbar-guide/editbar_line_title.png)

线条标题是一个单独的 Diagram 元素，线条通过 [`parent`](line_titles/configuration_properties.md) 属性拥有它，因此需要将其控件与线条本身的控件分开配置。

:::note
线条标题仅在编辑器的 default 模式下可用（type: `"default"`）。
:::

线条标题将其文本设置存储在扁平属性中，例如 `text`、`fontColor`、`textAlign`，并且仅支持文本的水平对齐。因此，默认配置会隐藏 **Text align** 控件中的 `textVerticalAlign` 控件。重新定义线条标题的控件时，请以相同的方式将其隐藏：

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

在上面的示例中，Editbar 为所有线条标题渲染 **Text align** 控件，并隐藏线条标题不支持的垂直对齐。

**相关复合控件：** [文本对齐](api/diagram_editor/editbar/complex_controls/textalign.md)、[文本样式](api/diagram_editor/editbar/complex_controls/textstyle.md)

## 创建自定义 Editbar 控件 {#creating-custom-editbar-controls}

您可以使用 Editbar 视图的 [`controls`](api/diagram_editor/editbar/config/controls_property.md) 属性创建自定义控件。`controls` 属性是一个对象，其键为新控件的类型，值为其配置对象。创建自定义控件后，请通过 [`properties`](api/diagram_editor/editbar/config/properties_property.md) 配置将其应用到 Diagram 元素。

:::warning
不建议使用默认控件类型的名称（参见[基础控件](api/diagram_editor/editbar/basic_controls_overview.md)和/或[复合控件](api/diagram_editor/editbar/complex_controls_overview.md)）作为自定义控件的名称，因为自定义控件会在所有位置替换默认控件，包括默认的 Editbar 配置和复合控件内部的控件。请为每个自定义控件使用唯一的名称。
:::

### 基于基础控件的自定义控件 {#custom-controls-based-on-basic-controls}

您可以将多个基础控件组合成一个逻辑块，以便将它们作为一个控件进行复用和重新定义。自定义控件通常使用基础 [**Fieldset**](api/diagram_editor/editbar/basic_controls/fieldset.md) 控件作为容器。

下面的示例展示了如何基于基础控件创建自定义控件：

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

在上面的示例中：

- **Estimate** 控件是一个自定义复合控件，组合了 **Fieldset** 和两个 **Datepicker** 控件
- **Name** 控件是基于基础 **Input** 控件的自定义控件
- 这两个控件都应用于所有形状（`$shape` 分组）

自定义控件会继承其 `type` 属性所指定控件的配置，包括 `key` 配置和服务属性。您为自定义控件指定的配置会重新定义所继承的配置。

**相关示例：** [Diagram Editor. Default mode. Customization of cards, editbar, toolbar and shapebar](https://snippet.dhtmlx.com/1p0wemnn?mode=js)

### 包含复合控件的自定义控件 {#custom-controls-that-include-complex-controls}

创建自定义控件时，您可以像使用基础控件一样使用复合控件。请查看以下示例：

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

在上面的示例中，类型为 **pert** 的[自定义形状](/shapes/custom_shape/)包含：

- 一个复合 **Arrange** 控件，其 `angle` 属性通过 [`$properties`](#complex-controls) 配置重新定义
- 一个使用 **Fieldset** 控件创建的自定义 **Details** 控件。它包含一个复合 **Size** 控件和若干基础控件。自定义复合 **Details** 控件的配置无法通过 `$properties` 配置重新定义，因为其[配置对象中包含复合控件](#complex-controls)。

### 控件的服务属性 {#service-properties-of-controls}

基础控件以及基于它们的自定义控件，可以在其配置中包含*服务*属性和方法。此类属性的名称以 `$` 开头。您可以直接在 [`properties`](api/diagram_editor/editbar/config/properties_property.md) 配置中或在自定义控件的配置中指定 `$on`、`$handler`、`$setValue` 和 `$properties` 服务属性。`$layout` 服务属性仅在自定义控件的配置中有效。

:::warning
重新定义[默认](#editbar-controls)类型控件的服务属性和方法可能会破坏这些控件。要重新定义服务属性和方法，需要基于默认类型创建新的控件。
:::

请查看[基础控件 API](api/diagram_editor/editbar/basic_controls_overview.md)，了解每个基础控件使用哪些服务属性和方法。

- `$on` - (object) 可选，允许设置事件监听器。该对象包含以下属性：
    - `eventName` - 以 Form 控件事件的名称为键，以回调函数为值。回调函数使用以下参数调用：
        - `object` - 包含以下属性的对象：
            - `control` - Form 控件
            - `editor` - [Diagram Editor](api/diagram_editor/editor/api_overview.md) 对象
            - `id` - Diagram 元素的 id
        - `arguments` - 可选，[原始事件](https://docs.dhtmlx.com/suite/category/list-of-form-controls/)的第一个参数
- `$handler` - (function) 可选，回调函数，用于在 Form 的 `change` 事件或 Form 控件的 `input` 事件触发时处理相应操作。使用以下参数调用：
    - `object` - 包含以下属性的对象：
        - `id` - Diagram 元素的 id
        - `key` - Diagram 元素对象中被指定/修改的属性名称
        - `editor` - [Diagram Editor](api/diagram_editor/editor/api_overview.md) 对象
        - `control` - 该组件所基于的 Form 控件对象
        - `value` - Form 控件的新值
- `$setValue` - (function) 可选，回调函数，用于在控件初始化时以及 DataCollection 中的值发生变化时设置 Form 控件的值。使用以下参数调用：
    - `object` - 包含以下属性的对象：
        - `editor` - [Diagram Editor](api/diagram_editor/editor/api_overview.md) 对象
        - `control` - 该组件所基于的 Form 控件对象
        - `value` - Diagram 元素的值
- `$layout` - (function) 可选，回调函数，用于设置控件的结构。返回 Form 控件的配置。使用以下参数调用：
    - `object` - 控件的配置，包括其 `id`。不包含控件定义中的服务属性。

:::tip 注意
仅当控件的值与 Diagram 元素相关属性的值不同时，Editbar 才会调用 `$handler` 和 `$setValue` 回调函数。
:::

下面的示例展示了如何使用 `$on` 服务属性：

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

基于 [**Input**](https://docs.dhtmlx.com/suite/form/input/) Form 控件的自定义 **Name** 控件的 `$on` 服务属性为 [`focus`](https://docs.dhtmlx.com/suite/form/api/input/input_focus_event/) 事件设置了监听器。

下面的示例展示了如何使用 `$handler` 服务属性：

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

在上面的示例中，在 [**Input**](https://docs.dhtmlx.com/suite/form/input/) Form 控件的 `change` 和 `input` 事件触发时，自定义 **Name** 控件的 `$handler` 服务属性会：

- 更新 Diagram 元素的 `text` 属性
- 为控件设置新值

**Name** 控件从其所基于的 **Input** 控件继承 `text` 键。

### 执行操作的自定义控件 {#custom-controls-that-perform-actions}

执行操作的控件需要 [`$on`](#service-properties-of-controls) 服务属性。例如，基础 [**Button**](api/diagram_editor/editbar/basic_controls/button.md) 控件渲染一个按钮，在为其指定 `click` 事件的监听器之前，该按钮不执行任何操作。

您可以直接在 `properties` 配置中设置 `$on`，如 [Button](api/diagram_editor/editbar/basic_controls/button.md#example) 示例所示（请注意，重新定义默认类型控件的服务属性可能会破坏其功能）。您也可以创建自定义控件，以便在多组元素中复用该按钮：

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

在上面的示例中，基于 **Button** 控件的自定义 **Reset size** 控件在点击时会将所选形状的宽度和高度设置为 140 和 90。

## 在 Editbar 中使用自定义 HTML {#using-custom-html-in-editbar}

要在 Editbar 中显示自定义 HTML 内容，请使用基础 [**Container**](api/diagram_editor/editbar/basic_controls/container.md) 控件，并通过其 `html` 属性传入内容：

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

在上面的示例中，由于为 `$default` 分组设置了 **Container** 控件，因此在未选中任何元素或选中多个元素时，Editbar 中会显示文本和图片。

## 创建动态 Editbar {#creating-a-dynamic-editbar}

您可以创建一个 Editbar，使其控件根据所选形状的类型、是否有选中的元素或所选元素的属性而变化。

为此，请在 [`properties`](api/diagram_editor/editbar/config/properties_property.md) 配置中指定函数，而不是控件数组。默认的 Editbar 配置也使用相同的方法：内置的 `$shape` 属性是一个函数，它会根据所选元素的类型返回不同的控件集，例如针对 `text` 和 `img-card` 形状。

默认配置因[编辑器的模式](api/diagram_editor/editor/config/type_property.md)而异：`default`、`org` 和 `mindmap` 模式各有自己的控件集。

请按照下面描述的步骤创建您自己的动态 Editbar。

### 步骤 1. 选择要配置的属性 {#step-1-choosing-the-property-to-configure}

您可以将函数设置为 [`properties`](api/diagram_editor/editbar/config/properties_property.md) 配置中任意属性的值，即：

- [元素分组](#configuring-controls-for-diagram-elements)，即 `$shape`、`$group`、`$swimlane`、`$line`、`$lineTitle`
- [特定形状的类型](/shapes/default_shapes/)，例如 `rectangle`、`circle`、`card`
- `$default` 属性

:::note
在 `$default` 函数中，`item` 参数为 *undefined*，因为没有选中的元素。要区分未选中任何元素与选中多个元素这两种情况，请通过 `editor` 参数检查编辑器的状态，如[检查编辑器的状态](#checking-the-state-of-the-editor)示例所示。
:::

[属性的优先级](#configuring-controls-for-diagram-elements)与控件数组相同：Editbar 会应用形状类型的配置，并忽略该形状所属分组的配置。

### 步骤 2. 指定函数 {#step-2-specifying-a-function}

该函数必须返回包含控件配置的数组。它使用以下参数调用：

- `object` - 包含以下属性的对象：
    - `item` - 所选 Diagram 元素的对象
    - `editor` - [Diagram Editor](api/diagram_editor/editor/api_overview.md) 对象

#### 检查所选元素 {#checking-the-selected-item}

`item` 参数可用于检查所选元素的类型和属性。在下面的示例中，`$shape` 函数为所有形状返回 **Position** 和 **Size** 控件，并根据所选形状的属性添加其他控件：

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

`hasOwnProperty()` 方法用于检查元素是否具有指定的属性。如果具有，函数就会添加用于渲染和修改该属性的控件：

- 具有 `title` 属性的元素会获得 **Input** 控件
- 具有 `text` 属性的元素会获得 **Textarea** 控件
- 具有 `img` 属性的元素会获得 **Avatar** 控件

#### 检查编辑器的状态 {#checking-the-state-of-the-editor}

`editor` 参数可用于访问整个编辑器的状态，例如通过 `editor.diagram` 访问 Diagram 的数据和选中状态。在下面的示例中，当选中多个元素或图表不包含数据时，`$default` 函数会以只读模式渲染 **Grid step** 控件：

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

Selection 的 [`getIds()`](api/selection/getids_method.md) 方法和 DataCollection 的 [`getLength()`](https://docs.dhtmlx.com/suite/data_collection/api/datacollection_getlength_method/) 方法用于检查编辑器的状态。

### 步骤 3. 检查 Editbar 何时重建 {#step-3-checking-when-the-editbar-is-rebuilt}

每当 Editbar 重建其控件集时，都会调用该函数，具体情况如下：

- 选中某个 Diagram 元素时
- 取消选中元素或选中多个元素，从而应用 `$default` 配置时
- 向 Diagram 加载数据或删除所有数据后

修改所选元素的属性不会重建 Editbar。此时，已渲染的控件仅通过 [`$setValue`](#service-properties-of-controls) 服务属性刷新其值。要获取新的控件集，请重新选中该元素，例如先选中另一个元素，然后再次选中所需的元素。

## 设置 Editbar 的宽度 {#setting-the-width-of-the-editbar}

Editbar 的默认宽度为 300px。要更改宽度，请使用 [`width`](api/diagram_editor/editbar/config/width_property.md) 属性：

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

## 显示/隐藏 Editbar {#showinghiding-the-editbar}

使用 [`show`](api/diagram_editor/editbar/config/show_property.md) 属性可在初始化 Diagram Editor 时隐藏 Editbar，并在之后再显示。默认情况下，Editbar 是显示的。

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

## Editbar 外观 {#editbar-appearance}

要为 Editbar 设置样式，请使用 [`css`](api/diagram_editor/editbar/config/css_property.md) 属性。它会为 Editbar 容器应用自定义 CSS 类。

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

在上面的示例中，`custom_style` 类被添加到 Editbar 容器。该类设置了：

- 通过 `--dhx-background-primary` 变量设置 Editbar 的背景色
- 通过 `--dhx-font-size-large` 变量设置 Editbar 的字体大小

这些是 DHTMLX [主题](guides/themes.md)的 CSS 变量，因此 Editbar 会遵循当前主题的颜色和尺寸。
