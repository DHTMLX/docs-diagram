---
sidebar_label: shapeIconClick
title: shapeIconClick 事件
description: 您可以在 DHTMLX JavaScript Diagram 库的文档中了解 shapeIconClick 事件。浏览开发者指南和 API 参考，尝试代码示例和实时演示，并下载 DHTMLX Diagram 的免费 30 天评估版本。
---

# shapeIconClick

### 描述 {#description}

@short: 点击形状工具栏图标或在项目操作菜单中选择其命令时触发

### 用法 {#usage}

~~~jsx
"shapeIconClick": (
    id: string,
    event: MouseEvent | null
) => void;
~~~

### 参数 {#parameters}

该事件的回调函数将使用以下参数调用：

- `id` - 图标的 id。图标的 [`items`](api/diagram/toolbar_property.md) 中的命令以 `"<icon id>/<command id>"` 的形式给出
- `event` - 原生 HTML 事件对象：点击图标或项目操作菜单中的命令时（该菜单可在聚焦的项目上按 `Shift+F10`、上下文菜单键或 `Alt+Enter` 打开），以及通过 `Enter` 或 `Space` 选择命令时为 `MouseEvent`；在打开的菜单中通过按键文本运行命令时为 `null`

### 示例 {#example}

~~~jsx {23-39}
// 初始化 Diagram
const diagram = new dhx.Diagram("diagram_container", {
    select: true,
    // 为项设置带按钮的工具栏
    toolbar: [
        {
            id: "add",
            content: "<i class='dxi dxi-plus-box'>"
        },
        {
            id: "download",
            content: "<i class='dxi dxi-download'></i>"
        },
        {
            id: "remove",
            content: "<i class='dxi dxi-delete-outline'>"
        }
    ]
});
// 加载数据
diagram.data.parse(data);

diagram.events.on("shapeIconClick", function (action) {
    const selectedId = diagram.selection.getItem().id;
    switch(action) {
        case "download":
            diagram.export.pdf();
            break;
        case "remove":
            diagram.data.remove(selectedId);
            break;
        case "add":
            diagram.data.add({
                text: "New shape",
                parent: selectedId,
            });
            break;
    }
});
~~~

**更新日志**：项目操作菜单命令的触发、嵌套命令的 id 以及 `event` 的 `null` 值已在 v6.2 中新增

**相关文章：**[事件处理](guides/event_handling.md)

**相关示例：**[Diagram. 配置. 形状工具栏](https://snippet.dhtmlx.com/4if395hd)
