---
sidebar_label: ariaLabel
title: Editor 的 ariaLabel 属性
description: 您可以在 DHTMLX JavaScript Diagram 库的文档中了解 editor 的 ariaLabel 属性。浏览开发者指南和 API 参考，试用代码示例和在线演示，并下载 DHTMLX Diagram 的免费 30 天评估版本。
---

# ariaLabel

### 描述 {#description}

@short: 可选。设置编辑器的无障碍名称

该名称会成为网格区域中 Diagram 的名称，并被添加到工具栏、形状栏和 editbar 的名称中，例如 "Editor commands, Order process"。这样，屏幕阅读器就能区分同一页面上的两个编辑器。

若未设置该属性，网格区域将以 Diagram 类型命名（"Flowchart"、"Org chart"、"Mind map"），工具栏、形状栏和 editbar 则以各自的语言包名称命名："Editor commands"、"Shapes" 和 "Properties"。

网格区域会在编辑器创建时读取该名称。更改 `editor.config.ariaLabel` 后，调用 [`paint()`](api/diagram_editor/editor/methods/paint_method.md) 可重命名工具栏和形状栏；editbar 会在下一次选择时使用新名称。

### 用法 {#usage}

~~~jsx
ariaLabel?: string;
~~~

### 示例 {#example}

~~~jsx {3}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default",
    ariaLabel: "Order process"
});
~~~

**更新日志：**v6.2 中新增

**相关文章：**[本地化](guides/localization.md)
