---
sidebar_label: shapeToolbar
title: 编辑器的 shapeToolbar 属性
description: 您可以在 DHTMLX JavaScript Diagram 库的文档中了解编辑器的 shapeToolbar 属性。浏览开发者指南和 API 参考，试用代码示例和在线演示，并下载 DHTMLX Diagram 的免费 30 天试用版。
---

# shapeToolbar

### 描述 {#description}

@short: 可选。定义应在图表项的个人工具栏中显示哪些控件

### 用法 {#usage}

~~~jsx
shapeToolbar?: boolean | array;
~~~

### 参数 {#parameters}

作为数组时，`shapeToolbar` 属性可以包含：

- 一个 *boolean* 值 - 用于显示或隐藏默认工具栏
- 带有工具栏控件名称的字符串值。这些值在数组中的排列顺序决定了控件在工具栏中的显示顺序。不属于当前模式控件的值会被跳过。每个控件仅针对其旁边列出的项目显示。可用的值如下：
    - 在默认模式下：
        - `"copy"` - 形状、分组和泳道，但不包括分组或泳道内部的项目
        - `"connect"` - 形状，当[连接点](api/diagram_editor/editor/config/connectionpoints_property.md)开启时
        - `"remove"` - 任意项目，但选中了某个点的线条除外
        - `"removePoint"` - 选中了某个点的线条
        - `"addLineTitle"` - 未选中任何点的线条
        - `"lineTitleAutoPositionEnable"`、`"lineTitleAutoPositionDisable"` - 自动定位已关闭或已开启的线条标题
        - `"addRowLast"`、`"addColumnLast"` - 泳道
        - `"alignHorizontalLeft"`、`"alignHorizontalCenter"`、`"alignHorizontalRight"`、`"alignHorizontalDistribute"`、`"alignVerticalTop"`、`"alignVerticalMiddle"`、`"alignVerticalBottom"`、`"alignVerticalDistribute"` - 多个选中的项目
    - 在组织结构图模式下：
        - `"add"` - 形状，但不包括助理和伙伴
        - `"menu"` - 形状，但不包括助理和伙伴。打开该形状的菜单：*"添加伙伴"*、*"添加助理"*、针对带有子项的形状的 *"垂直对齐"* 或 *"水平对齐"*，以及针对除根形状外任意形状的 *"删除"*
        - `"remove"` - 助理、伙伴以及多个选中的项目
    - 在思维导图模式下：
        - `"add"` - 形状，但不包括根形状
        - `"addLeft"`、`"addRight"` - 根形状
        - `"remove"` - 形状（根形状除外）以及多个选中的项目
- 一组图标对象。每个图标对象可以具有以下属性：
    - `id: string` -（必需）图标的 id。请注意，禁止将工具栏控件的默认名称用作新控件的 id
    - `content: string` -（必需）图标的内容，可以包含带有图标类名的 HTML 元素
    - `check: function` -（可选）用于检查该图标是否应用于形状。该函数接收一个形状对象作为参数，如果将为该形状渲染此图标，则返回 *true*
    - `css: function` -（可选）返回应应用于形状的 CSS 类名称的函数
    - `tooltip: string | function` -（可选）鼠标悬停在图标上时显示的工具提示。该文本同时也是图标的无障碍名称及其在项目操作菜单中的标签，因此请为每个图标都设置该参数。函数形式的值会在每次使用该文本时被调用一次并返回文本，因此文本可以随后续的 `setLocale()` 调用而更新
    - `items: function` -（可选）一个函数，返回项目操作菜单中作为该图标子菜单显示的命令。该菜单会在聚焦的项目上按下 `Shift+F10`、上下文菜单键或 `Alt+Enter` 时打开。每次为某个项目打开菜单时，都会使用该项目对象调用此函数，并返回一个 Suite Menu 项目对象数组（`id`、`value`、`icon`、`hotkey`、`type: "separator"`）。当选中了多个项目或返回空数组时，该图标将作为普通命令使用。选择某条命令会触发图表的 [`shapeIconClick`](api/diagram/shapeiconclick_event.md) 事件，并带有 `"<icon id>/<command id>"` 形式的 id；命令的 `items` 中的命令会以同样的方式在任意深度添加自己的 id
    - `hotkey: string | function` -（可选）项目操作菜单在命令旁显示的按键文本。每次菜单打开时都会调用一次该函数。编辑器不会绑定该按键，因此需要在您的代码中自行绑定

在项目操作菜单中，当 [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) 开启时，内置的 `"connect"` 控件会将 `Alt+Shift+Arrow` 显示为其按键文本，组织结构图模式的 Menu 控件则会将卡片菜单的命令列为子菜单。

### 示例 {#example}

~~~jsx title="将属性设置为布尔值"
const editor = new dhx.DiagramEditor("editor_container", {
    type: "org",
    shapeToolbar: false, // 默认为 true
});
~~~

~~~jsx title="将属性设置为图标名称或图标对象的数组"
const editor = new dhx.DiagramEditor("editor_container", {
    type: "org",
    shapeToolbar: [
        "add",
        // 添加自定义 "download" 控件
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

### 为特定项目重新定义默认工具栏 {#redefining-the-default-toolbar-for-certain-items}

您可能需要为部分项目提供特定的工具栏控件，而其他项目则使用默认工具栏。在这种情况下，您应在 `shapeToolbar` 数组中指定 *true* 值以启用默认工具栏，并添加必要的图标对象，该对象应包含一个 check 函数来定义该图标将应用于哪种形状。

~~~jsx title="为 start 类型的项设置下载图标"
const editor = new dhx.DiagramEditor("editor_container", {
    shapeToolbar:
    [
        true,
        {
            id: "download",
            content: "<i class='dxi dxi-download'></i>",
            tooltip: "Download to PDF",
            check: item => item.type === "start"
        }
    ]
});
~~~

**更新日志：**

- 图标对象的 `tooltip` 参数已在 v5.0 中新增
- 图标对象的 `items` 和 `hotkey` 参数以及 `tooltip` 的函数值已在 v6.2 中新增

**相关文章：** [网格区域](guides/diagram_editor/grid_area.md#configuring-the-toolbar-of-an-item)

**相关示例：** [Diagram Editor。组织结构图模式。形状工具栏配置](https://snippet.dhtmlx.com/b2agwets)
