---
sidebar_label: 无障碍
title: 无障碍
description: 您可以在 DHTMLX JavaScript Diagram 库的文档中了解无障碍相关内容。浏览开发者指南和 API 参考，试用代码示例和在线演示，并下载 DHTMLX Diagram 的免费 30 天评估版本。
---

# DHTMLX Diagram 的无障碍

DHTMLX Diagram 和 Diagram Editor 均可配合键盘、屏幕阅读器、屏幕放大和高对比度主题使用。图表将其形状以列表或树形结构的方式呈现，并提供名称、形状类型、连接关系和状态信息。单一的游走焦点（roving focus）通过方向键在各项目之间移动。编辑器增加了具名区域、键盘和单指针的拖动替代方式，以及对焦点无法体现的更改的播报。WAI-ARIA 输出是渲染标记的一部分，无需任何配置即可使用。

:::info 符合性目标
DHTMLX Diagram 的设计旨在满足 **WCAG 2.2 AA 级**、美国《康复法案》**第 508 条**（Section 508）以及 **EN 301 549**（欧洲无障碍法案的技术基准）的要求。由于 WCAG 2.2 AA 级同时满足 ADA 和 Section 508 的相关要求，因此单一的符合性目标即可覆盖主要的监管要求。

符合性按成功标准逐项报告。详细的**无障碍符合性报告（VPAT® 2.5）**已发布：[无障碍符合性报告](accessibility_conformance_report.md)。
:::

## 概览 {#at-a-glance}

| 方面 | 支持情况 |
| ---- | ------- |
| 键盘操作 | 图表：方向键、`Home` / `End`、`Enter` / `Shift+Enter` 和 `F2`；启用选择后还可使用 `Space` 和项目操作菜单。编辑器：使用 `Ctrl`+方向键进行焦点定位和选择，使用方向键移动项目，使用 `Alt+Shift`+方向键建立连接，使用 `Enter` 从形状栏添加形状，并可通过键盘操作工具栏、形状栏和 Editbar |
| WAI-ARIA 语义 | 默认模式和 PERT 模式下，形状组成 `option` 的 `listbox`；组织结构图模式和思维导图模式下，形状组成 `treeitem` 的 `tree`；分组、项目和泳道均为具名的 `group`；编辑器区域同样具有名称；这些语义始终被渲染 |
| 焦点模型 | 图表是单一的 Tab 停靠点，焦点在其项目之间游走。在编辑器中，工具栏、形状栏和网格区域分别各为一个 Tab 停靠点，`Tab` 可在 Editbar 的字段之间移动 |
| 屏幕阅读器 | 已在 Windows 系统下使用 NVDA 和 Firefox 进行测试 |
| 状态播报 | 每个图表都有一个 polite 级实时区域（live region）（`role="status"`），以及公共的 [`announce()`](api/diagram/announce_method.md) 方法 |
| 视觉无障碍 | `contrast-light` 和 `contrast-dark` 主题的文本和非文本部分均满足 AA 级对比度要求；每种主题中均有 2 px 的焦点指示器 |
| 缩放与文本大小调整 | 文本会随浏览器缩放至 200% 而相应缩放，图表可在两个方向上滚动，WCAG 文本间距覆盖设置下文本仍保持可读 |
| 本地化 | 屏幕阅读器读出的每一个名称和消息都来自 `aria_*` 本地化键 |
| 标准 | WCAG 2.2 AA、Section 508、EN 301 549 |

您可以使用本页面对照自己的无障碍检查清单来验证该组件，并了解如何配置图表和编辑器以实现无障碍部署。

<!-- TODO: link to the live Accessibility sample here, in the form:
     To try it hands-on, see the live [Accessibility sample](<snippet url>). -->

## 范围 {#scope}

本指南涵盖以下内容：

- 各种模式下的**图表**：默认模式（流程图）、PERT、组织结构图和思维导图，包括其形状、线条和线条标题、分组、PERT 项目和泳道
- **项目工具栏**，以及通过键盘打开它的项目操作菜单
- **Diagram Editor**：工具栏、形状栏、网格区域、Editbar 和内联文本编辑器
- 连接上述各部分的键盘模型。

与任何可嵌入组件一样，最终页面的无障碍程度也取决于集成方应用（参见[集成方页面职责](#host-page-responsibilities)）。

## 设置无障碍图表 {#recommendedconfiguration}

图表默认即具备无障碍能力：WAI-ARIA 输出和键盘导航始终处于启用状态；在编辑器中，[`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md)、[连接点](api/diagram_editor/editor/config/connectionpoints_property.md)和 Editbar 默认也处于启用状态。若要实现满足 WCAG 2.2 AA 级的部署，请选择一个符合 AA 对比度的主题。推荐配置如下：

~~~jsx
// 1. WAI-ARIA 输出和键盘导航始终处于启用状态 - 无需任何操作
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    ariaLabel: "Order process", // 默认情况下为图表类型名称（"Flowchart"）
    select: true // Space 选中获得焦点的形状；选择状态通过 aria-selected 暴露
});
diagram.data.parse(data);

// 2. 选择符合 AA 级的主题
dhx.setTheme("contrast-light"); // 或 "contrast-dark"
~~~

编辑器也是如此。其 [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) 用于命名网格区域，并会附加到工具栏、形状栏和 Editbar 的名称中，这样同一页面上的两个编辑器就能够被区分开：

~~~jsx
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    ariaLabel: "Order process" // 工具栏："Editor commands, Order process"
});
editor.parse(data);

dhx.setTheme("contrast-light"); // 或 "contrast-dark"
~~~

您还可以通过容器或根元素的 `data-dhx-theme` 属性应用主题。编辑器用户可以在编辑器工具栏的**视图 → 主题**中切换主题。有关所有选项，请参见[内置主题](guides/themes/themes.md)。

请保持 Editbar 处于显示状态（`view.editbar`，默认值为 *true*，参见 [`view`](api/diagram_editor/editor/config/view_property.md)）。其字段用于设置项目的位置、大小和角度，是调整大小控点与旋转手柄的单指针和键盘替代方式。

### 为您自己的内容命名 {#namingcontent}

内置部分的名称来自本地化设置。您添加的部分则根据您为其提供的内容命名：

- **项目工具栏的图标。** 请为图表 [`toolbar`](api/diagram/toolbar_property.md) 和编辑器 [`shapeToolbar`](api/diagram_editor/editor/config/shapetoolbar_property.md) 中的每个图标设置 `tooltip`：该文本即为图标按钮的无障碍名称，也是其在项目操作菜单中的标签。`items` 可为该菜单中的图标提供一个子菜单，`hotkey` 则显示您在自己代码中绑定的按键文本。
- **自定义形状。** 带有 `text` 的[自定义形状](shapes/custom_shape.md)以该文本命名；否则以其模板绘制的文本命名。模板中的图像和颜色属于您自己的内容（参见[集成方页面职责](#host-page-responsibilities)）。
- **自定义 Editbar 字段。** 带有可见 `label` 的控件以该标签命名；对于没有标签的控件（例如仅带图标的切换开关），请设置 `ariaLabel`。请参见 Editbar 的基础控件，如 [Input](api/diagram_editor/editbar/basic_controls/input.md)、[Toggle](api/diagram_editor/editbar/basic_controls/toggle.md) 和 [ToggleGroup](api/diagram_editor/editbar/basic_controls/togglegroup.md)，以及 Suite Form 的 [`ariaLabel`](https://docs.dhtmlx.com/suite/form/api/form_arialabel_config/) 属性。
- **编辑器工具栏的自定义切换开关。** 为该项目设置 `isChecked`（参见 [`items`](api/diagram_editor/toolbar/config/items_property.md)）：在菜单中该项目会暴露 `aria-checked`，在工具栏顶层则暴露 `aria-pressed`。
- **您的代码添加的项目。** 请调用 [`focusItem()`](api/diagram/focusitem_method.md) 将键盘焦点移动到新项目，就像形状栏所做的那样。
- **您的代码所做的更改。** 请使用 [`announce()`](api/diagram/announce_method.md) 进行播报（参见[播报动态更改](#announcing-dynamic-changes)）。

<!-- TODO: live demo iframe for the accessible diagram setup, as:
     <iframe src="https://snippet.dhtmlx.com/<id>?mode=result" frameborder="0" class="snippet_iframe" width="100%" height="600"></iframe> -->

以下各节将详细介绍每项能力。

## WAI-ARIA 属性 {#wai-aria-attributes}

图表和编辑器会自动在其标记中添加 WAI-ARIA 角色和属性。它们**始终会被渲染**，无法关闭。默认模式和 PERT 模式将图表呈现为形状列表，组织结构图模式和思维导图模式则呈现为树形结构。每个部分都有各自的角色、名称和状态，因此屏幕阅读器能够正确地播报它。

### 图表容器 {#diagram-container}

下表列出了项目层（承载图表中每个项目的层）的属性，以及图表在其旁边添加的两个元素的属性：

| 选择器 | 角色/属性 | 作用 |
| -------- | ---------------- | ------- |
| `.dhx_diagram__shape-container` | `role="listbox"` + `aria-roledescription="diagram"` | 默认模式和 PERT 模式 |
| `.dhx_diagram__shape-container` | `role="tree"` | 组织结构图模式和思维导图模式 |
| `.dhx_diagram__shape-container` | `aria-label` | 无障碍名称，通过 [`ariaLabel`](api/diagram/arialabel_property.md) 属性设置；未设置时，使用图表类型的名称："Flowchart"、"Org chart"、"Mind map" 或 "PERT chart"。在编辑器中，则使用编辑器的 [`ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md) |
| `.dhx_diagram__shape-container` | `aria-multiselectable="true"` | 启用选择时：即 [`select`](api/diagram/select_property.md) 属性开启时；在编辑器中则始终如此 |
| `.dhx_diagram__shape-container` | `aria-owns` | 编辑器默认模式下：线条，屏幕阅读器会将其列在形状之后 |
| `.dhx_diagram__shape-container` | `tabindex="0"` | 仅在图表没有任何项目时才会设置，以便焦点仍可以进入图表 |
| `.dhx_diagram__live-region` | `role="status"` + `aria-live="polite"` + `aria-atomic="true"` | 视觉上隐藏的实时区域（live region），是图表根元素的同级元素（参见[播报动态更改](#announcing-dynamic-changes)）；导出的图像和 PDF 文件中不包含该元素 |
| `.dhx_diagram` 的最后一个子元素 | `hidden` + `id` | 获得焦点的形状的连接描述，由 `aria-describedby` 引用 |

### 形状 {#shapes}

下表列出了默认模式和 PERT 模式下形状的属性。组织结构图模式和思维导图模式下的形状则是树形项目（参见[组织结构图和思维导图层级结构](#org-chart-and-mindmap-hierarchy)）：

| 选择器 | 角色/属性 | 作用 |
| -------- | ---------------- | ------- |
| `.dhx_diagram_shape` | `role="option"` | 图表中的一个形状 |
| `.dhx_diagram_shape` | `aria-label` | 形状的文本；没有文本的形状以其类型命名 |
| `.dhx_diagram_shape` | `aria-roledescription` | 形状类型，例如 "Decision"、"Process" 或 "Card" |
| `.dhx_diagram_shape` | `aria-describedby` | 对于具有线条的、获得焦点的形状：其连接关系及对应的线条标题 |
| `.dhx_diagram_shape` | `aria-selected` | 启用选择时的选中状态 |
| `.dhx_diagram_shape` | `tabindex` | 作为 Tab 停靠点的那一个项目为 `"0"`，其余项目为 `"-1"`（游走 tabindex） |
| PERT 任务 | `aria-label` | 任务文本后跟任务所显示的各项数值："Research, start 05-01-2026, duration 3, end 08-01-2026" |
| `img.dhx_diagram_item__image` | `alt=""` | 图片卡片中的图像为装饰性内容；卡片文本即为其命名 |

由[自定义模板](shapes/custom_shape.md)绘制的形状具有相同的角色。只有当项目具有 `text` 时才会设置 `aria-label`；否则以模板绘制的文本为其命名。

### 线条和连接 {#lines-and-connections}

在图表中，以及在组织结构图和思维导图编辑器中，线条对辅助技术是隐藏的，连接关系则表达在形状上：

- 在默认模式和 PERT 模式下，获得焦点的形状、分组、项目或泳道由其连接关系来描述：先描述以其为起点的线条，再描述以其为终点的线条，并附上各自的线条标题文本（`Leads to {name}.`、`Leads to {name}, via {title}.`、`Comes from {name}.`、`Comes from {name}, via {title}.`）。
- 在组织结构图模式和思维导图模式下，层级结构即为关系：每个形状上都有 `aria-level`、`aria-setsize`、`aria-posinset` 和 `aria-expanded`。

在编辑器的默认模式下，线条可以获得焦点并被编辑，因此每条线条都是列表中的一个项目：

| 选择器 | 角色/属性 | 作用 |
| -------- | ---------------- | ------- |
| `g.dhx_diagram_line` | `role="option"` + `aria-roledescription="line"` | 默认编辑器中的一条线条 |
| `g.dhx_diagram_line` | `aria-label` | `Line from {from} to {to}`，如果线条具有标题，则附带该标题 |
| `g.dhx_diagram_line` | `aria-selected` | 选中状态 |
| `g.dhx_diagram_line` | `tabindex` | 作为 Tab 停靠点的线条为 `"0"`，其余为 `"-1"` |
| `div.dhx_diagram_line_title` | `aria-hidden="true"` | 标题文本是线条名称和连接描述的一部分；在编辑标题期间会移除该属性 |

### 分组和泳道 {#groups-and-swimlanes}

下表列出了分组、PERT 项目和泳道的属性，它们是其项目的具名容器：

| 选择器 | 角色/属性 | 作用 |
| -------- | ---------------- | ------- |
| 分组、PERT 项目、泳道 | `role="group"` | 一个容器；其成员始终是它的后代元素 |
| 分组、PERT 项目、泳道 | `aria-labelledby` | 表头文本；没有表头文本时，使用 `aria-label` "Group" 或 "Swimlane" |
| 分组、PERT 项目、泳道 | `aria-expanded` | `header.closable` 启用时的展开或折叠状态 |
| 分组、PERT 项目、泳道 | `tabindex` | 图表游走 tabindex 的一部分 |
| 泳道单元格 | `role="group"` + `aria-labelledby` | 以其所在的行和列子表头命名，行在前；单元格本身不获得焦点 |
| `div.dhx_diagram_swimlane__subheader_container` | `role="option"` + `aria-roledescription` | 一个行或列子表头，角色描述为 "row header" 或 "column header"，以其文本命名；它可以获得焦点，并可打开行或列的命令菜单 |

### 组织结构图和思维导图层级结构 {#org-chart-and-mindmap-hierarchy}

下表列出了树形项目的属性，用于传达分支的深度、在兄弟节点中的位置以及展开或折叠状态：

| 选择器 | 角色/属性 | 作用 |
| -------- | ---------------- | ------- |
| `.dhx_diagram_shape` | `role="treeitem"` + `aria-label` | 一个卡片或主题，以其文本命名 |
| `.dhx_diagram_shape` | `aria-level` | 在层级结构中的深度 |
| `.dhx_diagram_shape` | `aria-setsize` + `aria-posinset` | 兄弟节点的数量及其中的位置；在思维导图模式下，根节点的子节点按所在一侧从上到下计数 |
| `.dhx_diagram_shape` | `aria-expanded` | 具有子项目的项目的展开或折叠状态 |
| `.dhx_diagram_shape` | `aria-selected` | 启用选择时的选中状态 |
| `.dhx_diagram_shape` | `tabindex` | 游走 tabindex |

### 项目工具栏 {#toolbar-of-an-item}

| 选择器 | 角色/属性 | 作用 |
| -------- | ---------------- | ------- |
| `div.dhx_diagram_toolbar` | `role="toolbar"` + `aria-label="Item actions"` | 显示在选中项目旁边的工具栏 |
| `div.dhx_diagram_toolbar__icon` | `role="button"` + `aria-label` | 一个图标，以其 `tooltip` 文本命名 |
| 项目操作菜单 | `role="menu"` + `aria-label="Item actions"` | 获得焦点的项目的工具栏命令，从键盘打开（参见[键盘导航](#keyboard-navigation)） |
| 泳道子表头菜单 | `role="menu"` + `aria-label="Swimlane actions"` | 子表头的行或列命令 |

### 编辑器工具栏和形状栏 {#editor-toolbar-and-shapebar}

| 选择器 | 角色/属性 | 作用 |
| -------- | ---------------- | ------- |
| 编辑器工具栏 | `role="toolbar"` + `aria-label` | "Editor commands"；设置 `ariaLabel` 后，名称中会附加该值："Editor commands, Order process" |
| 带菜单的工具栏项目 | `aria-haspopup="menu"` + `aria-expanded` | 打开一个命令菜单 |
| 视图切换项（形状栏、Editbar、网格、连接点等） | `role="menuitemcheckbox"` + `aria-checked` | 开启或关闭状态 |
| 主题和放置模式相关项目 | `role="menuitemradio"` + `aria-checked` | 该分组当前的选中项 |
| 缩放按钮 | `aria-label="Zoom out"` / `aria-label="Zoom in"` | 由本地化设置命名的图标按钮 |
| `div.dhx_editor_shapebar__wrapper` | `role="toolbar"` + `aria-orientation="vertical"` + `aria-label` | 形状栏，"Shapes" |
| `button.dhx_editor_shapebar__label` | `aria-expanded` | 可折叠或展开其分区的分区表头 |
| `div.dhx_editor_shapebar__preview` | `role="button"` + `aria-label` | "Add" 加上预览所显示的内容：其文本，或形状类型名称，例如 "Add Decision" |

预览内部的图形使用 `aria-hidden="true"` 隐藏，因此按钮仅以其名称被朗读。

### Editbar {#editbar}

Editbar 是一个名为 "Properties" 的表单（设置 `ariaLabel` 后为 "Properties, Order process"），因此它同时也是一个地标（landmark）。每个字段都以其可见标签命名。分组内的数字、颜色和下拉组合字段，例如 X、Y、Width、Height、Angle 或 Stroke color，均以本地化设置命名。诸如 Bold 和 Italic 等切换开关会暴露 `aria-pressed`。对齐、位置和线条形态选项的分组都有名称，各个选项本身也有名称。表头可见性切换开关在两种状态下均保留文本 "Visible"，状态则由 `aria-pressed` 携带。您为字段添加的校验会通过 `aria-invalid` 暴露，其错误文本即为该字段的描述。

### 内联文本编辑器 {#inline-text-editor}

| 选择器 | 角色/属性 | 作用 |
| -------- | ---------------- | ------- |
| `.dhx_diagram_inline_editor` | `role="textbox"` + `aria-multiline="true"` | 内联文本编辑器 |
| `.dhx_diagram_inline_editor` | `aria-label` | "Text of" 加上项目名称，例如 "Text of Approve" |

### 隐藏和装饰性元素 {#hidden-and-decorative-elements}

图表使用 `aria-hidden="true"` 隐藏其装饰性部分：SVG `defs`、流程形状的轮廓 `svg`、卡片的表头栏、展开和折叠图标（其状态通过项目上的 `aria-expanded` 体现）、泳道子表头的菜单图标，以及默认编辑器之外的线条层。编辑器还会隐藏调整大小和旋转的控点、连接点、磁性参考线、选择框和拖动阴影。屏幕阅读器不会朗读那些本身没有意义的标记。

## 屏幕阅读器支持 {#screen-reader-support}

DHTMLX Diagram 已使用以下辅助技术进行测试：

| 屏幕阅读器 | 浏览器 | 平台 |
| ------------- | ------- | -------- |
| NVDA | Firefox | Windows |

项目层是一个 `listbox` 或 `tree`，因此当焦点落在某个项目上时，屏幕阅读器会切换到焦点模式，方向键也随之传递给图表。形状会连同其名称、形状类型和选中状态一起被朗读；在默认模式和 PERT 模式下，还会朗读其连接关系。树形项目则会连同其层级、在兄弟节点中的位置以及展开状态一起被朗读。

其余状态也以相同方式传递，附加在其所属的元素上：

| 状态 | 暴露方式 | 朗读对象 |
| ----- | --------------- | ------- |
| 形状类型 | `aria-roledescription` | 默认模式和 PERT 模式下的形状、默认编辑器中的线条、泳道子表头 |
| 连接关系 | `aria-describedby` | 默认模式和 PERT 模式下获得焦点的形状、分组、项目或泳道 |
| 选中状态 | `aria-selected` | 启用选择时的形状、树形项目和默认编辑器中的线条 |
| 多选能力 | `aria-multiselectable` | 项目层 |
| 层级结构 | `aria-level`、`aria-setsize`、`aria-posinset`、`aria-expanded` | 组织结构图模式和思维导图模式下的树形项目 |
| 容器的展开或折叠状态 | `aria-expanded` | 具有 `header.closable` 的分组、项目和泳道 |
| 按下和选中状态 | `aria-pressed`、`aria-checked` | Editbar 切换开关、编辑器工具栏切换开关及菜单项 |

获得焦点的项目本身就能体现选中、展开和折叠状态，以及从形状栏添加的形状。图表不会针对这些情况单独进行播报。

### 播报动态更改 {#announcing-dynamic-changes}

对于焦点无法体现的更改，图表会将文本写入一个视觉上隐藏的实时区域（live region）（`role="status"`、`aria-live="polite"`、`aria-atomic="true"`），屏幕阅读器会朗读该文本而不移动焦点。每个图表都有一个这样的区域，编辑器使用其所属图表的该区域。您自己的代码可以通过 [`announce()`](api/diagram/announce_method.md) 方法使用该区域：

~~~jsx
diagram.autoPlace();
diagram.announce("Layout updated");
~~~

在编辑器中，请对 `editor.diagram` 调用该方法。消息始终为 polite（礼貌）级别：屏幕阅读器会先读完当前语句。在 100 毫秒内先后发送的多条消息会相互替换，重复发送同一条消息仍会再次播报，传入空字符串则会清空该区域。

图表和编辑器开箱即用地播报以下内容：

| 事件 | 播报文本 |
| ----- | -------------- |
| 删除一个项目 / 多个项目 | `{name} deleted` / `{count} items deleted` |
| 使用 `Alt+Shift`+方向键或 Connect 控件连接两个形状 | `{from} connected to {to}` |
| `Alt+Shift`+方向键在该方向上没有形状时 | `No shape to the left`、`No shape to the right`、`No shape above`、`No shape below` |
| 排列 → 自动布局 → 正交或径向 | `Auto layout applied` |
| 缩放编辑器 | `Zoom {percent}%` |
| 将低于最小值的网格步长修正为最小值 | `Grid step set to the minimum, {step}` |
| 添加泳道的行或列 | `Row added above`、`Row added below`、`Column added to the left`、`Column added to the right` |
| 移动泳道的行或列 | `{name} row moved up`、`{name} column moved right`，以及其他方向对应的文本 |
| 删除泳道的行或列 | `{name} row deleted`、`{name} column deleted` |

图表不会播报通过 API 更改的数据。请使用 `announce()` 来播报此类更改。

### 可翻译的屏幕阅读器名称 {#translatable-screen-reader-names}

所有界面字符串都来自当前激活的 `diagram` 本地化设置，您可以在运行时进行切换，且该组件不会添加任何其他语言的文本。屏幕阅读器听到的字符串会与界面的其余部分一同被翻译。它们分为两类：

- **播报内容（announcements）**：`aria_itemDeleted`、`aria_itemsDeleted`、`aria_shapesConnected`、`aria_noShapeLeft`、`aria_noShapeRight`、`aria_noShapeAbove`、`aria_noShapeBelow`、`aria_layoutDone`、`aria_zoom`、`aria_gridStepMinimum`，以及泳道行和列相关的消息；
- **无障碍名称（accessible names）**：按类型划分的图表名称（`aria_flowchart`、`aria_orgChart`、`aria_mindMap`、`aria_pertChart`）、形状类型（`aria_shape*`）、连接描述（`aria_leadsTo`、`aria_comesFrom` 及其 `Via` 形式）、线条、分组、泳道和子表头的名称、项目操作的名称、内联文本编辑器、形状栏按钮、编辑器区域以及 Editbar 字段的名称。

可以像覆盖其他任何本地化标签一样覆盖它们：

~~~jsx
dhx.i18n.setLocale("diagram", {
    aria_orgChart: "Organigramm",
    aria_shapeDecision: "Entscheidung",
    aria_leadsTo: "Führt zu {name}.",
    aria_itemDeleted: "{name} gelöscht"
});
~~~

花括号中的占位符（`{name}`、`{title}`、`{from}`、`{to}`、`{count}`、`{percent}`、`{step}` 等）会在运行时被替换，翻译字符串中必须保留这些占位符。有关每个键及其默认文本，请参见《本地化》一文中的[播报内容](guides/localization.md#announcements)和[无障碍名称](guides/localization.md#accessible-names)两节。

## 键盘导航 {#keyboard-navigation}

键盘导航始终处于启用状态。图表是单一的 Tab 停靠点：从页面上按 `Tab` 会落在获得焦点的项目上；如果此前没有任何项目获得过焦点，则落在第一个被选中的项目上；否则落在按阅读顺序排列的第一个项目上。在图表内部，单一的游走焦点通过方向键在各项目之间移动，`Tab` 则离开图表。阅读顺序在组织结构图模式和思维导图模式下为树形顺序，在默认模式和 PERT 模式下为数据顺序；分组或泳道的成员紧随其容器之后。

编辑器按布局顺序为每个区域设置一个 Tab 停靠点：工具栏、形状栏（默认模式）、网格区域和 Editbar。`Tab` 和 `Shift+Tab` 可在这些区域之间移动，在 Editbar 内部，`Tab` 则在其各个字段之间移动。

每个快捷键都使用 `Ctrl`（macOS 上为 `CMD`）、`Alt` 或 `Shift` 与某个键的组合，或使用非字符键，例如方向键、`Delete`、`Enter`、`Escape` 或 `F2`。快捷键只有在图表或编辑器获得焦点时才会生效。

获得焦点的项目会在其边缘外侧显示 2 px 的焦点指示器。默认编辑器中获得焦点的线条会沿线条显示该指示器。在编辑器中，作为唯一选中项目的项目会通过其虚线选择轮廓来显示焦点。

<!-- TODO: screenshot - a focused shape with the focus ring in the default theme, with a descriptive alt text -->

### 图表 {#diagram}

以下按键在图表中某个项目获得焦点时生效。在编辑器中，相同的移动操作使用 `Ctrl`（macOS 上为 `CMD`）加方向键实现（参见[编辑器](#editor)）。

| 按键 | 操作 |
| ---- | ------ |
| `Tab`、`Shift+Tab` | 将焦点移入图表或移出图表 |
| 方向键（默认模式和 PERT 模式） | 将焦点移动到同一分组、项目或泳道内（或顶层项目中）该方向上最近的项目。如果容器内该方向上没有项目，焦点会离开容器，移动到容器外最近的项目 |
| `Arrow-Up`、`Arrow-Down`（组织结构图模式） | 将焦点移动到上一个或下一个可见卡片 |
| `Arrow-Right`、`Arrow-Left`（组织结构图模式） | `Arrow-Right` 展开折叠的卡片，或移动到其第一个子项；`Arrow-Left` 折叠展开的卡片，或移动到其父项 |
| `Arrow-Up`、`Arrow-Down`（思维导图模式） | 将焦点移动到同一侧上一个或下一个兄弟主题，按从上到下的绘制顺序 |
| `Arrow-Right`、`Arrow-Left`（思维导图模式） | 指向远离根节点方向的箭头会展开折叠的主题，或移动到其最上方的子项；指向根节点方向的箭头会折叠展开的主题，或移动到其父项。在根节点上，每个箭头会打开对应一侧，或移动到该侧最上方的主题 |
| `Ctrl+Arrow`（Win）、`CMD+Arrow`（macOS） | 与方向键作用相同 |
| `Home`、`End` | 将焦点移动到按阅读顺序排列的第一个或最后一个可见项目。在思维导图模式下，`Home` 移动到根节点，`End` 移动到右侧最下方的主题；如果右侧没有主题，则移动到左侧最下方的主题 |
| `Enter` | 展开折叠的分组、项目、泳道、卡片或主题（在思维导图根节点上，展开每一个已折叠的一侧）。否则将焦点移入分组、项目或泳道，或移动到卡片或主题的第一个子项 |
| `Shift+Enter` | 折叠展开的项目（在思维导图根节点上，折叠每一个已展开的一侧）。否则将焦点移动到容纳该项目的分组、项目或泳道，或移动到父卡片或主题 |
| `Space` | 选中获得焦点的项目，效果与点击相同（需要启用 [`select`](api/diagram/select_property.md)） |
| `Shift+Space` | 将获得焦点的项目添加到选择中，效果与 `Shift`+点击相同（需要启用 `select`） |
| `F2` | 打开获得焦点的项目的[内联文本编辑器](guides/inline_editing.md)：形状文本、图片卡片标题，或分组/泳道的表头 |
| `Shift+F10`、上下文菜单键、`Alt+Enter`（Win）、`Option+Return`（macOS） | 打开项目操作菜单：即获得焦点的项目的工具栏命令（需要启用 `select`）。在泳道子表头上，则打开其行或列命令 |

在泳道内部，方向键会在列和行子表头以及其所有单元格的项目之间移动。在展开的泳道上按 `Enter` 会将焦点移动到其第一个列子表头。

通过键盘进行展开和折叠会触发与点击切换图标相同的 `beforeExpand`、`afterExpand`、`beforeCollapse` 和 `afterCollapse` 事件。键盘选择会触发与点击相同的选择事件。

### 编辑器 {#editor}

在编辑器的网格区域中，选择会跟随键盘焦点：新获得焦点的项目成为选中项目，Editbar 会显示其字段但不获取焦点。移动焦点和选择的按键——`Enter`、`Shift+Enter`、`F2`、`Ctrl+Enter` 以及项目操作菜单的按键——都属于图表：在 `hotkeys: false` 时它们依然生效，且不受该设置影响。移动、连接和删除项目的按键、`Escape`、撤销和重做，以及 `Ctrl+A`，均属于 [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md)，因此您可以覆盖它们。

#### 网格区域 {#grid-area}

| 按键 | 操作 |
| ---- | ------ |
| `Ctrl+Arrow`（Win）、`CMD+Arrow`（macOS） | 将焦点和选择移动到该方向上的下一个项目，效果与[图表](#diagram)的方向键相同。在默认模式下，也可以到达线条 |
| `Ctrl+Shift+Arrow`（Win）、`CMD+Shift+Arrow`（macOS） | 以相同方式移动焦点，并将新获得焦点的项目添加到选择中 |
| `Enter`、`Shift+Enter` | 展开或折叠获得焦点的项目，或移入/移出分组、泳道或分支，与[图表](#diagram)中相同 |
| `Space`、`Shift+Space` | 使获得焦点的项目成为唯一的选中项目，或将其添加到选择中 |
| 方向键 | 将选中的项目移动一个网格步长 |
| `Shift+Arrow` | 将选中的项目移动十个网格步长 |
| `Alt+Shift+Arrow` | 将获得焦点的形状与该方向上最近的形状连接；焦点和选择会移动到该形状，因此再次按下可以继续该连接链（仅默认模式，且需启用连接点） |
| `Delete`（`Del`）、`Backspace` | 删除选中的项目；焦点移动到最近的剩余项目 |
| `Escape` | 清除选择；焦点保持在该项目上 |
| `F2`、`Ctrl+Enter`（Win）、`CMD+Enter`（macOS） | 打开获得焦点的项目的内联文本编辑器；对于默认模式下的线条，则打开其第一个标题 |
| `Shift+F10`、上下文菜单键、`Alt+Enter`（Win）、`Option+Return`（macOS） | 打开获得焦点的项目或线条的项目操作菜单 |
| `Ctrl+Z` / `Ctrl+Shift+Z`（Win）、`CMD+Z` / `CMD+Shift+Z`（macOS） | 撤销 / 重做 |
| `Ctrl+A`（Win）、`CMD+A`（macOS） | 选中所有项目 |

#### 形状栏 {#shapebar}

| 按键 | 操作 |
| ---- | ------ |
| `Arrow-Up`、`Arrow-Down` | 将焦点移动到上一个或下一个分区表头或形状；已折叠分区中的形状会被跳过 |
| `Home`、`End` | 将焦点移动到第一个或最后一个按钮 |
| `Enter`、`Space` | 在分区表头上，折叠或展开该分区。在形状上，将该形状添加到可见网格区域的中央；新形状会获得焦点并被选中 |

#### 工具栏 {#toolbar}

| 按键 | 操作 |
| ---- | ------ |
| `Arrow-Left`、`Arrow-Right`、`Home`、`End` | 在工具栏项目（包括缩放按钮）之间移动焦点 |
| `Enter`、`Space` | 打开项目的菜单并将焦点移动到其第一个命令，或激活按钮；缩放按钮会缩放一个步长并播报新的缩放比例 |
| `Arrow-Down` | 打开项目的菜单并将焦点移动到其第一个命令 |
| `Arrow-Up` | 打开项目的菜单并将焦点移动到其最后一个命令 |
| `Escape` | 关闭菜单并将焦点返回到其所属项目 |

#### Editbar {#editbar-1}

`Tab` 和 `Shift+Tab` 在字段之间移动。更改字段会就地更新图表，不会移动焦点，也不会打开窗口。

删除和编辑操作可以通过 `Ctrl+Z` 撤销，并通过 `Ctrl+Shift+Z` 重做。要确认或取消添加或删除操作，请处理图表数据的 [`beforeAdd`](api/data_collection/beforeadd_event.md) 和 [`beforeRemove`](api/data_collection/beforeremove_event.md) 事件。

编辑器按键的完整列表，以及 `hotkeys` 属性对应的键值字符串，请参见[快捷键列表](guides/diagram_editor/hot_keys.md)。

### 对话框和弹出层 {#dialogs-and-popups}

| 部分 | 按键 |
| ---- | ---- |
| 项目操作菜单、泳道子表头菜单、工具栏菜单 | `Arrow-Up` 和 `Arrow-Down` 在命令之间移动；`Enter` 或 `Space` 执行命令或打开其子菜单；`Escape` 关闭菜单并将焦点返回到打开该菜单的项目或控件 |
| 内联文本编辑器 | `Enter` 保存文本，`Shift+Enter` 插入换行符，`Escape` 放弃更改；两者都会关闭编辑器并将焦点返回到被编辑的项目，若编辑的是线条标题，则返回到其所属线条 |
| Editbar 的颜色、日期和时间字段 | `Escape` 关闭弹出层并将焦点返回到该字段 |
| Editbar 的下拉组合框 | 活动选项通过 `aria-activedescendant` 暴露；`Escape` 关闭列表 |

调色板是一个具名颜色的网格。焦点永远不会被困住：`Tab` 和 `Shift+Tab` 可以离开图表及各个编辑器区域。

## 指针替代方式 {#pointer-alternatives}

每个使用拖动的操作都有单指针或键盘替代方式：

| 指针操作 | 替代方式 |
| ----------------- | ----------- |
| 从形状栏拖动形状 | 点击预览，或在获得焦点的预览上按 `Enter` 或 `Space`：形状会被添加到可见网格区域的中央，并获得焦点和被选中。被拖动的形状仅在释放于网格区域上方时才会被添加 |
| 从连接点拖动线条 | 在获得焦点的形状上按 `Alt+Shift`+方向键；或使用项目工具栏的 Connect 控件，然后点击另一个形状，按 `Escape` 或点击空白处可取消 |
| 移动形状 | 方向键将选中的项目移动一个网格步长，`Shift`+方向键移动十个网格步长；也可使用 Editbar 的 X 和 Y 字段 |
| 调整形状大小和旋转形状 | Editbar 的 Width、Height 和 Angle 字段 |
| 更改线条的形态 | Editbar 的 Straight 和 Elbow 选项 |
| 使用选择框选中多个项目 | `Shift+Space`、`Ctrl+Shift`+方向键、`Ctrl+A` |

将项目移入另一个分组或移到另一个父项之下，以及放置线条的控点和线条标题，都是指针功能。若需要非拖动的替代方式，可以将公共数据 API 绑定到您自己的控件或快捷键上：[`data.update()`](api/data_collection/update_method.md) 配合 `parent`（组织结构图和思维导图形状、PERT 任务和项目）、`groupChildren`（分组和泳道单元格）、`points`（线条）或 `distance`（线条标题）。这需要进行少量自定义：

~~~jsx
// 将选中的组织结构图卡片移动到另一个卡片之下，由您自己的控件触发；
// targetId 为新父卡片的 id
document.querySelector("#move_under").addEventListener("click", () => {
    const [id] = editor.diagram.selection.getIds();
    editor.diagram.data.update(id, { parent: targetId });
    editor.diagram.focusItem(id);
});
~~~

指针操作在释放时完成，且每个新增的形状或线条都可以通过 `Ctrl+Z` 移除。

## 低视力和色彩 {#low-vision-and-color}

### 高对比度主题 {#highcontrastthemes}

库内置了浅色和深色两种高对比度主题：`contrast-light` 和 `contrast-dark`。您可以通过 `dhx.setTheme("contrast-light")` / `dhx.setTheme("contrast-dark")` 启用它们，也可以在容器或根元素上设置 `data-dhx-theme="contrast-light"` / `data-dhx-theme="contrast-dark"`，或在编辑器中通过**视图 → 主题**启用。请参见《内置主题》一文中的[浅色高对比度主题](guides/themes/themes.md#light-high-contrast-theme)和[深色高对比度主题](guides/themes/themes.md#dark-high-contrast-theme)两节。

在这些主题中：

- 所有产品文本相对于其背景的对比度至少为 4.5:1；
- 形状、分组和泳道的轮廓，线条，卡片边框，展开图标，形状栏预览，以及 Editbar 字段边界，相对于其相邻内容的对比度至少为 3:1；
- 按下状态的 Editbar 切换开关还带有内凹边框；拒绝接受被拖动项目的放置目标，除了颜色之外还带有虚线轮廓。

这些主题会在渲染时为以默认颜色绘制的项目重新着色。以默认颜色保存的图表也会获得对应的高对比度颜色，且数据本身不会改变。您通过数据设置的、与默认值不同的颜色将保持不变。这些颜色背后的变量列于[调整 Diagram 元素的颜色](guides/themes/base_themes_configuration.md#adjusting-the-colors-of-diagram-items)。

<!-- TODO: screenshot - the default editor in the contrast-light theme, with a descriptive alt text -->

<!-- TODO: screenshot - a focused shape in the contrast-dark theme, with a descriptive alt text -->

### 其他低视力支持 {#other-low-vision-support}

- **颜色绝不是唯一的提示信号。** 选中状态通过虚线轮廓显示并通过 `aria-selected` 暴露，键盘焦点通过指示环显示，展开状态通过展开图标和 `aria-expanded` 显示。
- **每种主题中都有可见的焦点。** 焦点指示器宽度为 2 px，以主题焦点色绘制，位于获得焦点的形状、分组或泳道的边缘外侧，以及获得焦点的行或列表头的边缘内侧，相对于图表背景的对比度至少为 4.9:1。选择轮廓的对比度至少为 3.3:1，缩放按钮图标至少为 3.9:1。工具栏按钮、形状栏按钮、字段和菜单项则显示 Suite 控件的焦点指示器。
- **每种主题中的文本对比度。** 流程形状、卡片、思维导图主题、线条、分组、泳道和 PERT 项目的文本，PERT 任务日期，内联文本编辑器，以及工具栏、形状栏、Editbar 和菜单文本，对比度均至少为 5.8:1。
- **焦点不会被遮挡。** 每次键盘移动后，获得焦点的项目都会被滚动到可见区域内，且不会被编辑器面板、项目工具栏或菜单遮挡。
- **缩放与重排。** 文本是以 CSS 单位设置大小的 HTML 文本，会随浏览器缩放而变化；缩放至 200% 时不会丢失任何内容或功能，图表可在两个方向上滚动。编辑器缩放同样会缩放图表，并且在编辑图表期间，编辑器会使其工具栏、形状栏和 Editbar 始终保持可见。
- **文本间距。** 应用 WCAG 文本间距覆盖设置后，编辑器面板、菜单，以及流程形状、分组、泳道和线条的文本仍保持可读。
- **目标尺寸。** 控件至少为 24×24 CSS 像素，或彼此保持足够间距。展开图标和泳道子表头菜单图标具有 24×24 像素的点击区域，选中线条的端点和控点同样如此，且线条的工具栏放置位置不会遮挡其控点。
- **工具提示。** 工具提示在指针悬停于其上时保持可见，不会超时消失，并可通过 `Escape` 关闭。
- **动效。** 两个时长分别为 0.2 秒和 0.5 秒的短动画仅播放一次。没有任何内容会自动移动、闪烁或滚动。

## 集成方页面职责 {#host-page-responsibilities}

有一些无障碍要求存在于页面层面，而非组件内部。请确保集成方文档：

- 设置了文档语言，例如 `<html lang="en">`；
- 提供了页面标题和 `<h1>`，将图表包裹在合适的地标（landmark）元素中（例如 `<main>`），并在页面需要时提供跳过该内容的方式；
- 在同一页面包含多个组件实例时，通过 [`ariaLabel`](api/diagram/arialabel_property.md) 属性为每个图表和编辑器提供无障碍名称；
- 保持您放入图表中的内容具备无障碍性：自定义形状模板中的文本、通过数据设置的文本和线条颜色、模板中放置的链接，以及图像——图像需要在模板中提供文本替代。

## 测试和方法论 {#testing-and-methodology}

无障碍验证是针对组件源代码进行的，而非针对单个演示页面，因此其结果适用于图表和编辑器的每一种模式：

1. **自动化测试**：使用 [axe-core](https://github.com/dequelabs/axe-core)，并在浏览器中运行脚本化的键盘、焦点、对比度、目标尺寸、缩放、重排和文本间距检查，覆盖每种模式的代表性页面，以及浅色、深色、`contrast-light` 和 `contrast-dark` 主题。
2. **人工审查**源代码：图表和编辑器各部分所输出的角色、状态和无障碍名称；键盘处理和焦点模型；以及主题令牌（token），并为每种主题计算对比度。
3. **人工测试**：仅使用键盘的走查、在 Windows 系统下使用 NVDA 和 Firefox 进行的屏幕阅读器测试，以及在 200% 缩放下的检查、320 CSS 像素下的重排检查、强制颜色模式检查、减弱动效模式检查，以及色觉缺陷模拟检查。
4. **符合性报告**：结果按成功标准逐项公开发布于[无障碍符合性报告](accessibility_conformance_report.md)。

## 资源 {#resources}

- [无障碍符合性报告 (VPAT 2.5)](accessibility_conformance_report.md)
- [快捷键列表](guides/diagram_editor/hot_keys.md)
- [内联编辑](guides/inline_editing.md)
- [Diagram 的 `ariaLabel`](api/diagram/arialabel_property.md)
- [Diagram Editor 的 `ariaLabel`](api/diagram_editor/editor/config/arialabel_property.md)
- [`announce()`](api/diagram/announce_method.md)
- [`focusItem()`](api/diagram/focusitem_method.md)
- [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md)
- [`toolbar`](api/diagram/toolbar_property.md)
- [本地化](guides/localization.md)
- [内置主题](guides/themes/themes.md)
- [配置内置主题](guides/themes/base_themes_configuration.md)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
