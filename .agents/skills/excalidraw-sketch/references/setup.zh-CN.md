# 检查与安装 Excalidraw 环境

[English](setup.md) · 简体中文

按用户的操作系统和宿主客户端检查以下三项。已可用的组件可直接复用；已注册但未连通的 MCP，先诊断现有连接。

| 组件 | 检查 | 明确要求安装时 |
| --- | --- | --- |
| Node.js 与 CLI | 运行 `node --version`、`excalidraw --version` 和 `excalidraw render --help` | CLI 要求 Node.js 22+。缺少合适的 Node 时，用系统支持的安装方式安装当前受支持的 LTS，然后运行 `npm install -g @excalidraw/cli`。若全局目录受限，可用 `npx --yes @excalidraw/cli --help` 验证临时运行方式，并向用户说明安装状态。 |
| 本地渲染浏览器 | 查找可供 CLI 导出图片的 Chrome、Chromium、Edge 或 Firefox | 已装在非标准位置时，向 render 传 `--browser-path`。确实缺少时，用系统的包管理器或浏览器官方安装程序安装其中一个，并确认可执行文件的位置。 |
| Excalidraw MCP App | 在当前会话查找 Excalidraw 绘图工具，首次调用 `read_me` 验证响应；在 Codex 中还可用 `codex mcp get excalidraw` 查看注册状态 | 在 Codex CLI 中可运行下列命令。其他宿主在 MCP 客户端里添加同一官方 HTTP 服务；要求离线部署时按官方仓库的本地 stdio 说明配置。 |

```sh
codex mcp add excalidraw --url https://mcp.excalidraw.com
```

宿主需要重新加载时，告诉用户“配置已保存，当前会话尚待重新连接”，并在工具变为可见后验证调用。若已有同名服务但地址不同，先核对服务身份，以免改动用户已有配置。

报告 CLI 版本、浏览器可用状态和 MCP 连通情况。用户要求测试导出时，用含“发布 v2”、方框和箭头的临时场景渲染并检查文件。用户要求测试对话预览时，通过 MCP 展示测试图稿。逐项报告用户要求的测试结果。

**中文手写字体。** CLI 首次渲染中文时会尝试下载并缓存 Xiaolai。所有字体源都失败时，它仍可能成功输出图片，同时提示使用系统字体。检查警告与图像；需要时按渲染文档使用代理、镜像或 `--fonts-url` 指向对应版本的本地字体目录，再次渲染。无法恢复时，说明哪部分视觉效果尚待验证。

MCP App 用于在对话中展示图稿，CLI 用于本地渲染。`excalidraw mcp` 子命令访问 Excalidraw+ 工作区工具，使用该服务另需登录。普通本地原型和 PNG 导出无需工作区账号。

[官方 CLI 安装说明](https://plus.excalidraw.com/docs/cli) · [浏览器与 CJK 字体](https://plus.excalidraw.com/docs/cli/rendering) · [官方 MCP App 安装说明](https://github.com/excalidraw/excalidraw-mcp#install)
