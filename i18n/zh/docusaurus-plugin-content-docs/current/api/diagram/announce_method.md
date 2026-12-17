---
sidebar_label: announce()
title: announce 方法
description: 您可以在 DHTMLX JavaScript Diagram 库的文档中了解 announce 方法。浏览开发者指南和 API 参考，试用代码示例和在线演示，并下载 DHTMLX Diagram 的免费 30 天评估版。
---

# announce()

### 描述 {#description}

@short: 向 Diagram 的实时区域（live region）发送消息，以便屏幕阅读器播报该消息

用于不会移动焦点的更改。实时区域是一个视觉上隐藏的元素，带有 `role="status"`、`aria-live="polite"` 和 `aria-atomic="true"`，放置在 Diagram 根元素之后。它不包含在 PDF 和 PNG 导出中。

100 毫秒内发送的消息会相互替换，只播报最后一条。与上一条相同的消息仍会再次播报。空字符串会清空该区域。

Diagram 会播报泳道行菜单和列菜单的命令，编辑器会播报自身的命令。通过 API 更改的数据不会被播报。

### 用法 {#usage}

~~~jsx
announce(message: string): void;
~~~

### 参数 {#parameters}

- `message` - （必需）要播报的文本。空字符串会清空该区域

### 示例 {#example}

~~~jsx {6}
const diagram = new dhx.Diagram("diagram_container", {
    type: "default"
});
diagram.data.parse(data);

diagram.announce("Layout updated");
~~~

**更新日志：**v6.2 中新增

**相关文章：**[本地化](guides/localization.md#announcements)
