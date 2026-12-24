---
title: "Narro TTS"
date: 2026-06-25
draft: false
description: "面向 Linux 和 GNOME 的开源文本转语音 (TTS) 套件，整合了 NarroPDF 与 Narro RSA"
tags: ["TTS", "Text-to-Speech", "PDF", "Reader", "Linux", "GNOME", "Wayland", "Desktop Application", "Python", "GTK4", "Libadwaita", "Flatpak"]
---

**Narro TTS** 是一套面向 Linux 和 GNOME 的现代、易用且原生的开源文本转语音 (TTS) 应用套件。它将 **NarroPDF** 与 **Narro - Read Selection Aloud (Narro RSA)** 整合到同一个生态系统中，通过实时视觉同步和深度桌面集成，将文档和所选文本转换为自然流畅的语音。

访问官方套件主页 [narro-tts.github.io](https://narro-tts.github.io/) 或前往 [GitHub 组织](https://github.com/narro-tts)了解更多信息。

### 共享架构
* **双 TTS 引擎:** 支持在 **Piper TTS**（100% 离线神经语音模型，保障隐私与本地朗读）与 **Microsoft Edge TTS**（覆盖 70 多种语言和方言的自然云端语音）之间自由切换。
* **原生 GNOME 界面:** 使用 **Python**、**GTK4** 和 **Libadwaita** 开发，遵循 GNOME 设计规范，支持浅色与深色主题。
* **Flatpak 与 Wayland:** 通过沙盒化的 Flatpak 包分发，在各类现代 Linux 发行版上提供安全且一致的体验。

## NarroPDF

**NarroPDF** 是一款现代、极简的 PDF 阅读与批注工具，内置实时同步的文本转语音引擎。

### 核心功能
* **逐词实时同步:** 在朗读过程中实时高亮显示当前句子与词语，实现视听同步。
* **交互式播放控制:** 支持 0.5x 至 4.0x 语速调节、循环播放、跳转句子，以及双击任意句子立即开始朗读。
* **批注与标记:** 支持高亮、下划线和添加注释，可自定义透明度，并支持完整的撤销/重做 (`Ctrl+Z` / `Ctrl+Shift+Z`)。
* **三标签左侧边栏:** 包含页面缩略图、层级目录 (TOC) 和统一的批注列表。
* **手势模式与快捷键:** 提供平滑拖拽滚动的手势模式 (`Ctrl+1`)、选择模式 (`Ctrl+4`)、搜索 (`Ctrl+F`) 以及常用工具快捷键 (`1`/`2`/`3`、`Space`)。

![NarroPDF](narro-pdf.png)

{{< github repo="geraldohomero/narropdf" >}}

## Narro - Read Selection Aloud (Narro RSA)

**Narro - Read Selection Aloud (Narro RSA)** 是一款面向 GNOME/Wayland 的通用文本与剪贴板朗读工具，可直接朗读任意应用中的文本。

### 核心功能
* **通用朗读:** 在浏览器、终端、编辑器、聊天工具等任意应用中选中或复制文本，即可立即触发朗读。
* **自动配置全局快捷键:** 首次启动时自动在 GNOME 中注册并启用全局快捷键。
* **双 TTS 引擎与应用内模型下载:** 支持在离线 **Piper TTS**（内置语音目录与实时下载进度）与 **Microsoft Edge TTS** 之间轻松切换。
* **基于 MPV 的实时语速控制:** 通过 MPV IPC Unix 套接字平滑、即时地调节播放速度。
* **系统托盘指示器:** 可选的 AppIndicator，一键即可播放、暂停、停止或打开设置。

![Narro - Read Selection Aloud](narro-rsa.png)

{{< github repo="geraldohomero/narro-read-selection-aloud" >}}
