---
sidebar_label: ariaLabel
title: ariaLabel 属性
description: 您可以在 DHTMLX JavaScript Diagram 库的文档中了解 ariaLabel 属性。浏览开发者指南和 API 参考，试用代码示例和在线演示，并下载 DHTMLX Diagram 的免费 30 天评估版。
---

# ariaLabel

### 描述 {#description}

@short: 可选。设置 Diagram 的无障碍名称

当焦点进入 Diagram 时，屏幕阅读器会播报该名称，以便区分同一页面上的两个 Diagram。如果未设置该属性，名称来自语言包，并取决于 Diagram 类型："Flowchart"、"Org chart"、"Mind map" 或 "PERT chart"（即 `aria_flowchart`、`aria_orgChart`、`aria_mindMap` 和 `aria_pertChart` 键）。

### 用法 {#usage}

~~~jsx
ariaLabel?: string;
~~~

### 示例 {#example}

~~~jsx {3}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    ariaLabel: "Sales process"
});
~~~

**更新日志：**v6.2 中新增

**相关文章：**[本地化](guides/localization.md)
