# Pastecove — Mac Clipboard Manager, Screenshot OCR & Local MCP

**Mac 剪贴板管理工具，支持本机截图文字识别和本地只读 MCP。限时免费。**

[官网](https://pastecove.fuzonga.com/) · [中文官网](https://pastecove.fuzonga.com/zh/) · [English README](README.md) · [本地 MCP 专题页](https://pastecove.fuzonga.com/zh/mcp) · [常见问题](https://pastecove.fuzonga.com/zh/faq) · [竞品对比](https://pastecove.fuzonga.com/zh/compare/)

> 复制过的，按一下就回来。  
> 按 `⌥C` 从屏幕顶部呼出剪贴板货架——找回之前复制的链接、预览截图、截图直接改字、贴图、隐藏菜单栏图标，并可通过内置本地只读 MCP 让 Codex / Claude Code 直接检索剪贴板历史与截图 OCR。

![Pastecove 剪贴板历史货架，按类型筛选文字、链接和图片](images/clipboard-history.png)

---

## 下载 v0.3.4

打开 **苹果菜单 → 关于本机**。如果“芯片”显示 Apple M 系列，选 **Apple 芯片版（arm64）**。如果“处理器”显示 Intel，选 **Intel 版（x86_64）**。

- **最新版本**：`v0.3.4`（要求 **macOS 14 Sonoma 及以上**，支持 Apple 芯片与 Intel）
- **价格**：**限时免费**，无需注册账号、无 App 内统计上报
- **官网下载**：[https://pastecove.fuzonga.com/zh/](https://pastecove.fuzonga.com/zh/)
  - [Apple 芯片版 DMG](https://pastecove.fuzonga.com/downloads/Pastecove-0.3.4-arm64.dmg)（4.6 MB）
  - [Intel 芯片版 DMG](https://pastecove.fuzonga.com/downloads/Pastecove-0.3.4-x86_64.dmg)（4.9 MB）
- **签名与安全**：已通过 **Developer ID 签名与 Apple 公证（Notarized）**。SHA-256 校验值和权限说明见 [中文 FAQ](https://pastecove.fuzonga.com/zh/faq)。

双击打开 DMG，把 **Pastecove** 拖进 **应用程序**，再从那里启动。复制一条链接，按 `⌥C` 就能在货架上找到它。[查看版本说明](https://github.com/frankxiongsir/pastecove/releases/tag/v0.3.4)

---

## 核心功能

- **剪贴板历史货架（`⌥C`）**：支持文本、代码、链接、色值、图片（支持图内文字搜索）与文件；支持 `⌘1–9` 快捷粘贴、纯文本粘贴、大图预览、收藏集、顺序粘贴队列（`⌥⇧⌘V`）、格式化粘贴（JSON、大小写、清理链接、Base64 等）与文本片段。自动跳过密码管理器复制内容。
- **截图与本机文字识别（OCR）**：区域截图（`⌥⇧⌘4`，带放大镜与取色）、窗口截图（`⌥⇧⌘5`）、全屏截图（`⌥⇧⌘3`）、滚动长截图（`⌥⇧⌘6`）、延时截图（`⌥⇧⌘D`），以及基于 Apple Vision 的本机 OCR 与二维码/条码识别（`⌥⇧⌘T`）。
- **截图标注与贴屏**：箭头、图形、画笔、荧光笔、文字、步骤编号、马赛克/模糊、聚光灯、裁剪、**直接修改截图里的文字（按 `E`）**、敏感信息自动打码（邮箱、手机号、证件号、密钥/Token、IP、IBAN）、自定义水印、多平台画布比例与背景、屏幕贴图置顶。
- **录屏与 GIF**：支持区域/窗口/全屏录制 MP4（`⌥⇧⌘8`）与循环 GIF（`⌥⇧⌘9`），支持暂停、系统音频/麦克风、鼠标点击与按键显示。
- **菜单栏管理与系统监控**：隐藏多余图标、已隐藏项快捷键面板（`⌥⇧⌘H`）、菜单栏搜索（`⌥⇧⌘M`，可搜刘海遮挡项）及轻量系统状态监控。
- **本地只读 MCP（`v0.3.0+`）**：在「设置 → 剪贴板 → MCP」一键开启并复制接入提示词，让 Codex、Claude Code、WorkBuddy 等本地 AI 客户端通过 **7 个只读工具** 检索剪贴板历史、截图 OCR、置顶项与文本片段。默认关闭、不监听端口、无网络通信。

---

## 本地 MCP 设置

![剪贴板设置中的本地 MCP 开关和复制接入提示词按钮](images/mcp-zh.webp)

仅在信任本机客户端时开启 MCP。云端 AI 客户端可能将查询结果发送给服务商。

## 竞品对比

- [中文对比总览 · Paste、Snipaste、iShot、PixPin](https://pastecove.fuzonga.com/zh/compare/)
- [Pastecove 和 Paste 怎么选](https://pastecove.fuzonga.com/zh/compare/paste)

---

## 定制咨询与支持

- 个人与团队如需按使用习惯定制配置包（`.pastecoveconfig`）或专属工作流，请通过[官网定制咨询](https://pastecove.fuzonga.com/zh/#custom)联系。
- 日常交流与更新动态：X（[@A_Xlove](https://x.com/A_Xlove)）
- 支持页：[https://pastecove.fuzonga.com/zh/support](https://pastecove.fuzonga.com/zh/support) · 隐私政策：[https://pastecove.fuzonga.com/zh/privacy](https://pastecove.fuzonga.com/zh/privacy)
