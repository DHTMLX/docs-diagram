---
sidebar_label: 快捷键
title: 编辑器指南 - 快捷键列表
description: 您可以在 DHTMLX JavaScript Diagram 库的文档中了解编辑器的快捷键。浏览开发者指南和 API 参考，试用代码示例和在线演示，并下载 DHTMLX Diagram 的免费 30 天评估版本。
---

# 快捷键列表 {#hotkey-list}

本节列出了一组在编辑器中创建图表时可以使用的标准快捷键，介绍了这些快捷键所执行的操作，并给出了可被覆盖的快捷键的键值字符串参数。要在编辑器中管理键盘快捷键，请使用 [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) 属性。

| 快捷键组合             | 说明                                          | 参数键值字符串    |
|--------------------------------|------------------------------------------------------|-------------------------|
| `Alt+1`                        | 显示/隐藏 shapebar（仅默认模式）             | `"alt+1"`               |
| `Alt+2`                        | 显示/隐藏 Editbar                                  | `"alt+2"`               |
| `Alt+3`                        | 显示/隐藏网格区域                                | `"alt+3"`               |
| `Ctrl+Z`（Win）、`CMD+Z`（macOS） | 撤销最近一次操作                            | `"ctrl+z"`              |
| `Ctrl+Shift+Z`（Win）、`CMD+Shift+Z`（macOS） | 恢复已撤销的操作           | `"ctrl+shift+z"`        |
| `Ctrl+D`（Win）、`CMD+D`（macOS） | 创建选中元素的副本（仅默认模式）    | `"ctrl+d"`              |
| `Ctrl+C`（Win）、`CMD+C`（macOS） | 复制选中的元素（仅默认模式）        | `"ctrl+c"`              |
| `Ctrl+V`（Win）、`CMD+V`（macOS） | 粘贴选中的元素（仅默认模式）        | `"ctrl+v"`              |
| `Ctrl+Alt+C`（Win）、`CMD+Alt+C`（macOS） | 复制选中项目的样式（适用于同类元素）| `"alt+ctrl+c"`       |
| `Ctrl+Alt+V`（Win）、`CMD+Alt+V`（macOS） | 将已复制的样式应用到选中项目（适用于同类元素）| `"alt+ctrl+v"` |
| `Ctrl+A`（Win）、`CMD+A`（macOS） | 选中所有项目                                    | `"ctrl+a"`              |
| `Ctrl+Shift+A`（Win）、`CMD+Shift+A`（macOS） | 取消选中所有已选项目             | `"ctrl+shift+a"`        |
| `Escape`                       | 取消选中所有已选项目；焦点仍保留在该项目上 | `"escape"`              |
| `Shift+Left Click`             | 将某一项目添加到已选项目列表中           | （并非直接对应 `hotkeys` 的参数键） |
| `Alt+Left Click`               | 取消选中该选中的项目                          | （并非直接对应 `hotkeys` 的参数键） |
| `Delete`（`Del`）、`Backspace`  | 删除一个或多个项目                                   | `"delete"`、`"backspace"` |
| `Arrow-Left`、`Arrow-Right`、`Arrow-Up`、`Arrow-Down`| 将选中的项目移动一个网格步长；未选中任何项目时，该键保留其浏览器默认行为 | `"arrowLeft"`、`"arrowRight"`、`"arrowUp"`、`"arrowDown"` |
| `Shift+Arrow-Left`、`Shift+Arrow-Right`、`Shift+Arrow-Up`、`Shift+Arrow-Down` | 将选中的项目移动十个网格步长 | `"shift+arrowLeft"`、`"shift+arrowRight"`、`"shift+arrowUp"`、`"shift+arrowDown"` |
| `Alt+Shift+Arrow-Left`、`Alt+Shift+Arrow-Right`、`Alt+Shift+Arrow-Up`、`Alt+Shift+Arrow-Down` | 将获得焦点的形状连接到该方向上最近的形状；焦点和选中状态将移动到该形状（仅在默认模式下可用，且需启用[连接点](api/diagram_editor/editor/config/connectionpoints_property.md)） | `"alt+shift+arrowLeft"`、`"alt+shift+arrowRight"`、`"alt+shift+arrowUp"`、`"alt+shift+arrowDown"` |
| `Ctrl+Mousewheel`（Win）、`CMD+Mousewheel`（macOS）| 增大/减小缩放比例 | （并非直接对应 `hotkeys` 的参数键） |

## 导航和选择键 {#navigation-and-selection-keys}

以下按键用于在编辑器中移动焦点和选中状态。它们不依赖于 [`hotkeys`](api/diagram_editor/editor/config/hotkeys_property.md) 属性，即使在 `hotkeys: false` 时也可使用。

`Tab` 和 `Shift+Tab` 用于在工具栏、形状栏、网格区域和 Editbar 之间移动焦点。工具栏、形状栏和网格区域各自只是一个 Tab 停靠点；而在 Editbar 中，`Tab` 用于在其字段之间移动。

不含编辑器的 Diagram 的按键（例如 `Home` 和 `End`）在无障碍指南的[键盘导航](accessibility.md#keyboard-navigation)部分中介绍。

### 网格区域 {#grid-area}

在网格区域中，选中状态跟随键盘焦点：新获得焦点的项目将成为选中项目。

| 快捷键 | 说明 |
|--------|-------------|
| `Ctrl+Arrow`（Win）、`CMD+Arrow`（macOS） | 将焦点移动到该方向上的下一个项目。在默认模式下，焦点移动到同一分组或泳道内最近的形状或线条，并在到达容器边缘时离开该容器。在组织结构图模式下，`Arrow-Up` 和 `Arrow-Down` 移动到上一个和下一个可见卡片；`Arrow-Right` 展开卡片或移动到其第一个子项；`Arrow-Left` 折叠卡片或移动到其父项。在思维导图模式下，`Arrow-Up` 和 `Arrow-Down` 按绘制顺序移动到同一侧的上一个和下一个同级主题；指向远离根节点方向的箭头键展开主题或移动到其第一个子项，指向根节点方向的箭头键折叠主题或移动到其父项 |
| `Ctrl+Shift+Arrow`（Win）、`CMD+Shift+Arrow`（macOS） | 按 `Ctrl+Arrow` 的方式移动焦点，并将新获得焦点的项目添加到选中项目中 |
| `Enter` | 展开已折叠的项目；否则将焦点移入分组或泳道，或移动到卡片或主题的第一个子项 |
| `Shift+Enter` | 折叠已展开的项目；否则将焦点移动到容纳该项目的分组或泳道，或移动到其父级卡片或主题 |
| `Space` | 将获得焦点的项目设为唯一的选中项目 |
| `Shift+Space` | 将获得焦点的项目添加到选中项目中 |
| `F2`、`Ctrl+Enter`（Win）、`CMD+Enter`（macOS） | 打开获得焦点的项目的[内联文本编辑器](guides/inline_editing.md) |
| `Shift+F10`、上下文菜单键、`Alt+Enter`（Win）、`Option+Return`（macOS） | 打开获得焦点的项目的项目操作菜单：即其工具栏中的命令 |

### 形状栏 {#shapebar}

| 快捷键 | 说明 |
|--------|-------------|
| `Arrow-Up`、`Arrow-Down` | 将焦点移动到上一个或下一个分区标题或形状 |
| `Home`、`End` | 将焦点移动到第一个或最后一个按钮 |
| `Enter`、`Space` | 在分区标题上，折叠或展开该分区；在形状上，将该形状添加到可见网格区域的中间，新形状将获得焦点并被选中 |

### 工具栏 {#toolbar}

| 快捷键 | 说明 |
|--------|-------------|
| `Arrow-Left`、`Arrow-Right`、`Home`、`End` | 在工具栏项目之间移动焦点，包括缩放按钮 |
| `Enter`、`Space` | 打开项目的菜单并将焦点移动到其第一个命令，或激活按钮 |
| `Arrow-Down` | 打开项目的菜单并将焦点移动到其第一个命令 |
| `Arrow-Up` | 打开项目的菜单并将焦点移动到其最后一个命令 |
| `Escape` | 关闭菜单并将焦点返回到其所属项目 |

## 内联文本编辑器快捷键 {#inline-text-editor-shortcuts}

当[内联文本编辑器](guides/inline_editing.md)处于激活状态时，可以使用以下快捷键。这些快捷键无法通过 `hotkeys` 属性进行配置。

| 快捷键 | 说明 |
|--------|-------------|
| `F2`、`Ctrl+Enter`（Win）、`CMD+Enter`（macOS） | 打开获得焦点的项目的内联文本编辑器，作为双击操作的替代方式。仅适用于具有可编辑文本的项目。 |
| `Shift+Enter` | 插入换行符（`\n`），同时保持编辑器处于打开状态。 |
| `Delete`（`Del`）、`Backspace` | 删除光标位置处的字符，不会删除元素本身。 |
| `Enter` | 确认当前文本并关闭编辑器。由于编辑器会在输入时动态应用更改，按下 Enter 键即表示编辑成功完成。焦点将返回到被编辑的项目；若编辑的是线条标题，则返回到其所属线条。 |
| `Escape` | 放弃所有未保存的更改并关闭编辑器，将元素的文本恢复为编辑开始前的值。焦点将返回到被编辑的项目；若编辑的是线条标题，则返回到其所属线条。 |
