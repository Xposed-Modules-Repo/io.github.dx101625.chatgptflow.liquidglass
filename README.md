# ✨ ChatGPT 流光 · 液态玻璃

为 Android 版 ChatGPT（`com.openai.chatgpt`）带来动态流光背景、4D Apple 风格 AGSL 液态玻璃材质、Codex 全屏无缝流光与 iOS 26 悬浮 4 图标水滴底栏。

> 源码与问题反馈主页：https://github.com/dx101625/ChatGPT-Flow-LiquidGlass  
> 基于上游开源项目 [NorthWolf8192/ChatGPT-Flow](https://github.com/NorthWolf8192/ChatGPT-Flow)（MIT License）演进。

## 实机预览

| 主聊天页 · 悬浮液态玻璃底栏 | Codex · 全屏无缝流光 | 模块概览 · 浅色 | 外观参数 · 深色 |
| :---: | :---: | :---: | :---: |
| ![主聊天页](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/preview-chat-dock.jpg) | ![Codex 流光](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/preview-codex-flow.jpg) | ![模块概览](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/overview-light.png) | ![外观设置](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/appearance-dark.png) |

## 核心特性

- **全屏无缝动态流光**：覆盖主聊天页、侧边栏、设置页及 Codex 主页 / 对话，彻底消除顶栏与底栏白块隔断。
- **4D Apple 风格 AGSL 液态玻璃（Android 13+）**：支持透明度、边缘折射、7 波段彩虹色散、双瓣镜面高光、按压交互形变与可选 360° 重力追光。
- **iOS 26 悬浮四图标水滴底栏**：适配 ChatGPT 新版四标签底栏（聊天 / Dots / Codex / 应用），按住横向滑动切换标签时自动液化放大为跟手水滴透镜。
- **纯净输入框防串字**：后台切回、输入法弹出或任意滚动位置均不透出背后聊天正文，保证打字清晰。
- **三档功耗与帧率架构**：省电优先（静止 `0fps` 休眠＋滑动 `60fps`）／原画自适应（`16fps`＋`120Hz`）／始终 `120Hz`，后台自动暂停零耗电。

## 兼容性

- **Android**：Android 12L（API 32）+（液态玻璃需 Android 13 / API 33+）
- **框架**：支持 `libxposed` API 102 的 LSPosed
- **适配 ChatGPT**：`1.2026.335 (2633521)`、`1.2026.328 (2632815)`、`1.2026.321`、`1.2026.314`、`1.2026.307`
- **作用域**：`com.openai.chatgpt`
- **模块包名**：`io.github.dx101625.chatgptflow.liquidglass`（首次打开自动导入旧版设置）

## 使用步骤

1. 下载并安装本模块 APK；
2. 打开模块 App（首次运行将自动迁移旧版外观参数）；
3. 在 LSPosed 中启用本模块并勾选作用域 `com.openai.chatgpt`（如有旧版模块请先停用）；
4. 强行停止并重新打开 ChatGPT 即可生效。
