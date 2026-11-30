---
sidebar_label: toolbar
title: toolbar 属性
description: 您可以在 DHTMLX JavaScript Diagram 库的文档中了解 toolbar 属性。浏览开发者指南和 API 参考，尝试代码示例和实时演示，并下载 DHTMLX Diagram 的免费 30 天评估版本。
---

# toolbar

### 描述 {#description}

@short: 可选。用于为项目设置带按钮的工具栏的图标对象数组

### 用法 {#usage}

~~~jsx
toolbar?: [
    {
        id: string,
        content: string,
        check?: function,
        css?: function,
        tooltip?: string | function,
        items?: function,
        hotkey?: string | function
    },
    {...} // 其他图标对象
];
~~~

### 参数 {#parameters}

`toolbar` 数组包含一组图标对象。每个图标对象可以具有以下参数：

- `id` - （必需）图标的 ID
- `content` - （必需）图标的内容。它可以包含带有图标类名称的 HTML 元素
- `check` - （可选）检查该图标是否应应用于该项目。该函数接受一个项目对象作为参数，如果该图标将为此项目渲染，则返回 *true*
- `css` - （可选）返回应应用于该项目的 CSS 类名称的函数
- `tooltip` - （可选）鼠标悬停在图标上时出现的工具提示。该文本同时也是图标的无障碍名称及其在项目操作菜单中的标签，因此请为每个图标都设置该参数。函数形式的值会在每次使用该文本时被调用一次并返回文本，因此文本可以随后续的 `setLocale()` 调用而更新
- `items` - （可选）一个函数，返回项目操作菜单中作为该图标子菜单显示的命令。该菜单会在聚焦的项目上按下 `Shift+F10`、上下文菜单键或 `Alt+Enter` 时打开。每次为某个项目打开菜单时，都会使用该项目对象调用此函数，并返回一个 Suite Menu 项目对象数组（`id`、`value`、`icon`、`hotkey`、`type: "separator"`）。当选中了多个项目或返回空数组时，该图标将作为普通命令使用。选择某条命令会触发 [`shapeIconClick`](api/diagram/shapeiconclick_event.md) 事件，并带有 `"<icon id>/<command id>"` 形式的 id；命令的 `items` 中的命令会以同样的方式在任意深度添加自己的 id。点击图标本身会以图标的 id 触发该事件
- `hotkey` - （可选）项目操作菜单在命令旁显示的按键文本。每次菜单打开时都会调用一次该函数。图表不会绑定该按键，因此需要在您的代码中自行绑定。在打开的菜单中，位于菜单第一级的命令的按键文本（例如 `"Ctrl+D"`）同样可以运行该命令

### 示例 {#example}

~~~jsx
const diagram = new dhx.Diagram("diagram_container", {
    type: "org",
    select: true,
    // 为项目设置带按钮的工具栏
    toolbar: [
        {
            id: "add",
            content: "<i class='dxi dxi-plus-box'>",
            check: item => !item.assistant && !item.partner,
            tooltip: "Add new shape"
        },
        {
            id: "download",
            content: "<i class='dxi dxi-download'></i>",
            tooltip: "Download to PDF"
        },
        {
            id: "remove",
            content: "<i class='dxi dxi-delete-outline'>",
            check: item => item.parent,
            css: () => "dhx_diagram_toolbar__icon--remove",
            tooltip: "Remove"
        }
    ]
});
~~~

~~~jsx title="为项目操作菜单添加子菜单"
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    select: true,
    toolbar: [
        {
            id: "status",
            content: "<i class='dxi dxi-flag'></i>",
            tooltip: "Status",
            items: item => [
                { id: "approved", value: "Approved" },
                { id: "rejected", value: "Rejected" }
            ]
        }
    ]
});

diagram.events.on("shapeIconClick", id => {
    if (id === "status/approved") {
        // 将选中的形状标记为已批准
    }
});
~~~

~~~jsx title="在项目操作菜单中显示按键文本"
const diagram = new dhx.Diagram("diagram_container", {
    type: "default",
    select: true,
    toolbar: [
        {
            id: "duplicate",
            content: "<i class='dxi dxi-copy'></i>",
            tooltip: "Duplicate",
            hotkey: "Ctrl+D" // 显示在项目操作菜单中命令旁边
        }
    ]
});

const duplicate = () => {
    const item = diagram.selection.getItem();
    if (item) {
        diagram.data.add({ type: item.type, text: item.text, x: item.x + 20, y: item.y + 20 });
    }
};

diagram.events.on("shapeIconClick", id => {
    if (id === "duplicate") duplicate();
});

// 图表不会绑定该按键，因此需要在您的代码中自行绑定
document.getElementById("diagram_container").addEventListener("keydown", event => {
    if (event.ctrlKey && event.key === "d") {
        event.preventDefault();
        duplicate();
    }
});
~~~

**更新日志：**

- `tooltip` 参数已在 v5.0 中新增
- `items` 和 `hotkey` 参数以及 `tooltip` 的函数值已在 v6.2 中新增

**相关文章：**

- [为形状设置工具栏](guides/diagram/configuration.md#setting-toolbar-for-shapes)
- [默认图标](https://docs.dhtmlx.com/suite/helpers/icon/)

**相关示例：** [Diagram。配置。形状工具栏](https://snippet.dhtmlx.com/4if395hd)
