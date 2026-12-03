---
sidebar_label: focusItem()
title: focusItem 方法
description: 您可以在 DHTMLX JavaScript Diagram 库的文档中了解 focusItem 方法。浏览开发者指南和 API 参考，试用代码示例和在线演示，并下载 DHTMLX Diagram 的免费 30 天评估版。
---

# focusItem()

### 描述 {#description}

@short: 将键盘焦点移动到指定项目

焦点会在下一次重绘后移动，该项目随即成为 Diagram 的 tab 停靠点。如果焦点在重绘前已移动到其他位置，则保持在该位置。该方法不会展开已折叠的分组、分支或思维导图侧边，也不会触发事件，因此未绘制的项目不会获得焦点。

在编辑器中，请在 `editor.diagram` 上调用该方法。

### 用法 {#usage}

~~~jsx
focusItem(id: string | number): void;
~~~

### 参数 {#parameters}

- `id` - （必需）项目的 ID

### 示例 {#example}

~~~jsx {7}
const editor = new dhx.DiagramEditor("editor_container", {
    type: "default"
});

document.querySelector("#add").addEventListener("click", () => {
    const id = editor.diagram.data.add({ type: "rectangle", text: "New step", x: 100, y: 100 });
    editor.diagram.focusItem(id);
});
~~~

**更新日志：**v6.2 中新增

**相关文章：**[操作项目](guides/manipulating_items.md#adding-an-item)
