# Excalidraw UI Prototype

和 AI 一起设计界面时，把一份可以拖动、改字、重新排版的 `.excalidraw` 文件作为讨论底稿。你描述需求，AI 画出手绘原型；你可以回传修改版继续讨论，也可以让 AI 按确认稿实现界面。

![发布计划示例，包含版本选择、发布流程与上线检查](examples/release-plan.png)

[打开可编辑的示例源文件](examples/release-plan.excalidraw) · [打开 Excalidraw 编辑器](https://excalidraw.com/)

## 在 Codex 中使用

在此仓库中工作时，Codex 可以从 `.agents/skills/` 发现本技能。要在其他项目中使用，把完整的 [excalidraw-ui-prototype 技能目录](.agents/skills/excalidraw-ui-prototype/) 复制到目标项目的 `.agents/skills/`，或复制到个人的 `~/.agents/skills/` 后开启新会话。Windows 上的个人目录为 `%USERPROFILE%\.agents\skills\`。

| 你可以这样说 | 会得到什么 |
| --- | --- |
| “帮我使用 excalidraw-ui-prototype skills 安装下环境。” | 检查并安装缺少的 CLI、浏览器或 MCP 连接，然后做一次实际的绘图和本地渲染检查。 |
| “做一个发布管理页，能选择版本、查看发布流程。用 $excalidraw-ui-prototype 做界面的文件给我。” | 聊天中的 MCP 原型、可编辑的 `.excalidraw` 文件，以及从该文件导出的 PNG。 |
| “这是我修改后的方案，按照这个方案开始实施。”（附最新源文件） | 在指定的应用项目里，按回传稿的布局、文案和状态实现界面。若目标项目未知，会先核对项目位置。 |
| “我把版本列表移到了右边，请再给选中版本加个归档按钮。”（附最新源文件） | 在你的排版上修改，交付修订版源文件和预览。 |
| “对比两版原型，说说改了什么。”或“把这版导出成 SVG。” | 按需得到审阅结果或指定格式的图片。 |

## 手绘与可编辑性

中文和英文使用 Excalidraw 的原生手写字体，形状和箭头保留轻微的手绘笔触。选择和状态可以用浅色斜线、交叉线及文字区分。示例里的流程节点可以移动，箭头端点会跟随，文本也可以在编辑器里直接修改。

首次使用时可请技能安装环境，也可查看[配置与字体说明](.agents/skills/excalidraw-ui-prototype/references/setup.md)。本地 CLI 渲染无需 Excalidraw+ 账号。打开示例时可将源文件直接拖入官方编辑器，修改后保存为 `.excalidraw` 再发回对话。
