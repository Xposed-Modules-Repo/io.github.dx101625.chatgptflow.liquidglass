# ✨ ChatGPT 流光 · 液态玻璃

Android 版 ChatGPT（`com.openai.chatgpt`）4D 液态玻璃美化模块：带来 **4D Apple 风格 AGSL 液态玻璃**（含气泡与代码块）、**动态流光与浅深双壁纸**、**iOS 26 悬浮水滴底栏**、**AI 呼吸光边与输入动效**，以及中英俄三语 Miuix 控制台。

> **源码与问题反馈主页**：https://github.com/dx101625/ChatGPT-Flow-LiquidGlass

## 📸 实机预览

| 主聊天页 | 扩展探索页 | 设置页 |
| :---: | :---: | :---: |
| ![主聊天页](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/showcase-home.png) | ![扩展探索页](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/showcase-explore.png) | ![设置页](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/showcase-settings.png) |

| 模块概览 | 背景与配色 | 玻璃与动效 |
| :---: | :---: | :---: |
| ![模块概览](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/showcase-module-overview.png) | ![背景与配色](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/showcase-module-background.png) | ![玻璃与动效](https://raw.githubusercontent.com/dx101625/ChatGPT-Flow-LiquidGlass/liquid-glass/docs/images/showcase-module-glass.png) |

## ✨ 核心特性

- **4D Apple 风格 AGSL 液态玻璃（Android 13+）**：涵盖顶栏、底栏、输入框、功能卡片、**用户消息气泡**与 **Markdown 代码块**；支持透明度、边缘折射、7 波段彩虹色散、双瓣镜面高光与可选 360° 重力追光。
- **背景美学三合一**：覆盖主聊天页、Dots 对话页、Codex、扩展探索页、侧边栏与设置页；提供 **6 套双主题精选流光**、**Android 12+ Material You 动态取色**，以及零存储权限导入的 **浅色 / 深色独立双槽 0fps 自定义静态壁纸**（离线原子镜像缓存 + 柔焦模糊 + 阅读遮罩）。
- **AI 呼吸光边 & 输入框能量动效三件套**：AI 思考或流式生成时在输入框泛起彩色呼吸光边，结束即回 0fps；全场景输入框支持 **清透亮蓝能量光标**、**退格删除粒子**与 **果冻文字**入场动效。
- **iOS 26 自适应悬浮水滴底栏**：自动贴合 3 / 4 / 5 枚自定义底栏图标宽度，按住横向滑动切页瞬间液化放大为跟手水滴透镜；Codex 与各子页面顶部分类筛选胶囊同步支持同款滑动交互。
- **多语言 Miuix 控制台 & 实时沙盒**：纯 Java 还原 Miuix / HyperOS 浅深双色界面，支持 **简体中文 / English / Русский** 三语切换与线性马达触感；内置深浅一键预览沙盒、脱敏运行诊断一键复制与 JSON 配置备份。
- **引擎级 GPU 优化 & 两层自动兼容**：单进程共享 `RuntimeShader`、持久化 GPU 合成层缓存、静止 0fps 休眠与交互 120Hz 按需调度；同构热更自动满血放行，未收录新大版本自动启用运行时反射兜底。

## 🧩 兼容性

- **Android**：Android 12L（API 32）+（4D 液态玻璃需 Android 13 / API 33+）
- **框架**：支持 `libxposed` API 102 的 LSPosed
- **已精确验证 ChatGPT**：`1.2026.356 (2635606)`、`1.2026.349 (2634919 / 2634921)`、`1.2026.342 (2634224)`、`1.2026.335 (2633521)`、`1.2026.328 (2632815)`、`1.2026.321`、`1.2026.314`、`1.2026.307`
- **作用域**：`com.openai.chatgpt`
- **模块包名**：`io.github.dx101625.chatgptflow.liquidglass`（零网络权限，零个人信息采集）

## 🚀 使用步骤

1. 下载并安装本模块 APK；
2. 打开模块 App（首次启动自动迁移旧版外观参数）；
3. 在 LSPosed 中启用本模块并勾选作用域 `com.openai.chatgpt`（如有旧版模块请先停用）；
4. 在模块「概览」点击「重启 ChatGPT」（或手动强行停止后重开）即可生效。

## 🙏 致谢

- 感谢 [NorthWolf8192/ChatGPT-Flow](https://github.com/NorthWolf8192/ChatGPT-Flow)（MIT License）奠定的早期基础架构与 Compose 符号适配思路；
- 圆角距离场与折射曲线改编自 [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass/tree/2.0.1)（Apache License 2.0）。
