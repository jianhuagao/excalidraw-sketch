# Excalidraw Sketch

[English](README.md) · 简体中文

把界面想法画成原型，把代码执行路径画成流程图。画好的图可以在 Excalidraw 里接着改。

## 成果展示 · 界面跳转图

这两版原型都用本技能绘制，点击预览可查看大图。

| V1 · 逐段追踪 | V2 · 路径浏览 |
| --- | --- |
| [![界面流程 V1，展示去向选择和两段界面跳转路径](examples/interface-flow-v1.png)](examples/interface-flow-v1.png) | [![界面流程 V2，展示界面卡片、选中节点和追踪后的路径](examples/interface-flow-v2.png)](examples/interface-flow-v2.png) |
| 选择要看的去向，从路径中的界面继续追踪下一段。 | 前后浏览路径，从选中的界面重新开始追踪。 |
| [打开可编辑的 V1 图稿](examples/interface-flow-v1.excalidraw) | [打开可编辑的 V2 图稿](examples/interface-flow-v2.excalidraw) |

## 界面原型

![发布计划示例，包含版本选择、发布流程与上线检查](examples/release-plan.png)

[打开可编辑的界面原型](examples/release-plan.excalidraw)

## 流程图

同一份发布计划中，冒烟测试失败后要修复并重新测试，通过后才确认回滚方案并上线。

![发布检查流程，包含测试通过、失败和修复后重测的路径](examples/release-checks.zh-CN.png)

[打开可编辑的流程图](examples/release-checks.zh-CN.excalidraw)

## 在 Codex 中使用

在此仓库中工作时，Codex 可以从 `.agents/skills/` 发现本技能。要在其他项目中使用，把完整的 [excalidraw-sketch 技能目录](.agents/skills/excalidraw-sketch/) 复制到目标项目的 `.agents/skills/`，或复制到个人的 `~/.agents/skills/` 后开启新会话。Windows 上的个人目录为 `%USERPROFILE%\.agents\skills\`。

默认加载英文说明。想用中文时，可以说“用 $excalidraw-sketch 的中文版（SKILL.zh-CN.md）画这张图”。

| 你可以这样说 | 会得到什么 |
| --- | --- |
| “帮我使用 excalidraw-sketch skills 安装下环境。” | 安装缺少的组件，检查 CLI、浏览器和 MCP 连接是否可用。 |
| “做一个发布管理页，能选择版本、查看发布流程。用 $excalidraw-sketch 做界面的文件给我。” | 可编辑的 `.excalidraw` 界面原型文件。 |
| “用 $excalidraw-sketch 把当前打包逻辑整理成流程图，生成文件给我。” | 从相关代码梳理请求、任务执行和状态变化，交付可编辑的流程图。 |
| “我觉得流程应该是图里这样，你分析一下。”（附源文件或截图） | 解释图中的执行路径，结合现有实现或讨论指出分歧和待确认的问题。 |
| “这里应该由轮询服务回写完成状态，你再调整一下。” | 在上一版图稿上调整对应路径，返回修订版源文件。 |
| “这是我修改后的方案，按照这个方案开始实施。”（附最新源文件） | 在指定的应用项目里，按回传稿的布局、文案和状态实现界面。若目标项目未知，会先核对项目位置。 |
| “我把版本列表移到了右边，请再给选中版本加个归档按钮。”（附最新源文件） | 在你的排版上修改，交付修订版 `.excalidraw` 文件。 |
| “对比两版原型，说说改了什么。”或“把这版导出成 SVG。” | 按需得到审阅结果或指定格式的图片。 |

## 编辑与导出

新画和修改的图稿默认交付可编辑的 `.excalidraw` 文件。需要 PNG、SVG 或想在对话中看图时，直接说明即可。

将源文件拖入编辑器即可移动节点和修改文字，绑定的箭头会跟随节点。保存为 `.excalidraw` 后可以发回对话，继续讨论分支和状态变化。示例使用 Excalidraw 的原生手写字体，并用浅色斜线、交叉线和文字区分选择与状态。

首次使用时可请技能安装环境。本地 CLI 渲染无需 Excalidraw+ 账号。[打开 Excalidraw 编辑器](https://excalidraw.com/) · [配置与字体说明](.agents/skills/excalidraw-sketch/references/setup.zh-CN.md)
