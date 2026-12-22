# ✨ ChatGPT 流光 · 液态玻璃

为 Android 版 ChatGPT（`com.openai.chatgpt`）带来全屏无缝动态流光背景、4D Apple 风格 AGSL 液态玻璃材质、iOS 26 自适应悬浮水滴底栏与引擎级 120Hz GPU 性能优化。

> **源码与问题反馈主页**：https://github.com/dx101625/ChatGPT-Flow-LiquidGlass  
> 基于上游开源项目 [NorthWolf8192/ChatGPT-Flow](https://github.com/NorthWolf8192/ChatGPT-Flow)（MIT License）演进。

## 📸 实机预览

| 主聊天页 · 悬浮水滴底栏 | 扩展探索页 · 液态玻璃瓷砖 | 设置页 · 全分组玻璃卡片 | 模块控制台 · 外观参数 |
| :---: | :---: | :---: | :---: |
| ![主聊天页](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/showcase-home.png) | ![扩展探索页](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/showcase-explore.png) | ![设置页](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/showcase-settings.png) | ![外观设置](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/showcase-module-dark.png) |

## ✨ 核心特性

- **全屏无缝动态流光**：覆盖主聊天页、Dots 对话页、Codex 主页 / 对话、扩展探索页（YouScreen）、侧边栏与设置页，彻底消除顶栏白底与滚动阴影隔断。
- **4D Apple 风格 AGSL 液态玻璃（Android 13+）**：支持透明度、边缘折射、7 波段彩虹色散、双瓣镜面高光、按压交互形变与可选 360° 重力追光。
- **iOS 26 自适应悬浮水滴底栏**：自动贴合 3 / 4 / 5 枚自定义底栏图标宽度，按住横向滑动切换标签时自动液化放大为跟手水滴透镜；Codex 顶部宿主筛选胶囊同步支持同款滑动交互。
- **纯净输入框 & 防白底防环路**：后台切回、输入法弹出或任意滚动均不串字；切 Tab 与后台恢复不闪白底，杜绝 `RenderNode` 环路闪退。
- **引擎级 GPU 性能优化**：单进程共享 `RuntimeShader`、AGSL 平坦区快速路径、持久化 GPU 合成层缓存与离屏视口裁剪；设置页滑动掉帧由 `98.55%` 降至 `6.67%`，Skia 离屏显存降低 50–85%，静止自动降频休眠。
- **两层宽松版本兼容**：同构热更自动满血放行，未适配新大版本自动启用运行时反射兜底，并支持旧包参数无感迁移。

## 🧩 兼容性

- **Android**：Android 12L（API 32）+（液态玻璃需 Android 13 / API 33+）
- **框架**：支持 `libxposed` API 102 的 LSPosed
- **已精确验证 ChatGPT**：`1.2026.349 (2634919 / 2634921)`、`1.2026.342 (2634224)`、`1.2026.335 (2633521)`、`1.2026.328 (2632815)`、`1.2026.321`、`1.2026.314`、`1.2026.307`
- **作用域**：`com.openai.chatgpt`
- **模块包名**：`io.github.dx101625.chatgptflow.liquidglass`（零网络权限）

## 🚀 使用步骤

1. 下载并安装本模块 APK；
2. 打开模块 App（首次启动自动迁移旧版外观参数）；
3. 在 LSPosed 中启用本模块并勾选作用域 `com.openai.chatgpt`（如有旧版模块请先停用）；
4. 在模块「概览」点击「重启 ChatGPT」（或手动强行停止后重开）即可生效。
