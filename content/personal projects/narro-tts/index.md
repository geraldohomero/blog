---
title: "Narro TTS"
date: 2026-06-25
draft: false
description: "An open-source Text-to-Speech (TTS) suite for Linux and GNOME uniting NarroPDF and Narro RSA"
tags: ["TTS", "Text-to-Speech", "PDF", "Reader", "Linux", "GNOME", "Wayland", "Desktop Application", "Python", "GTK4", "Libadwaita", "Flatpak"]
---

**Narro TTS** is an open-source suite of modern, accessible, and native Text-to-Speech (TTS) applications for Linux and GNOME. It brings **NarroPDF** and **Narro - Read Selection Aloud (Narro RSA)** together in one ecosystem, turning documents and selected text into natural speech with real-time visual synchronization and deep desktop integration.

Visit the official suite page at [narro-tts.github.io](https://narro-tts.github.io/) or explore the organization on [GitHub](https://github.com/narro-tts).

### Shared Architecture
* **Dual TTS Engines:** Choose between **Piper TTS** (100% offline neural models for privacy and local reading) and **Microsoft Edge TTS** (natural cloud voices across 70+ languages and dialects).
* **Native GNOME Interface:** Built with **Python**, **GTK4**, and **Libadwaita** following the GNOME Human Interface Guidelines, including light/dark theme support.
* **Flatpak & Wayland:** Distributed as sandboxed Flatpak packages for security and portability across modern Linux distributions.

## NarroPDF

**NarroPDF** is a modern, minimalist PDF reader and annotator with integrated, synchronized speech synthesis.

### Key Features
* **Word-by-Word Synchronization:** Visually highlights sentences and words in real time as they are read aloud.
* **Interactive Playback Controls:** Adjust speed from 0.5x to 4.0x, loop playback, skip sentences, and double-click any sentence to start reading immediately.
* **Annotations & Markups:** Highlight, underline, and add notes with custom opacity levels and full Undo/Redo (`Ctrl+Z` / `Ctrl+Shift+Z`).
* **3-Tab Left Sidebar:** Browse page thumbnails, a hierarchical table of contents, and a consolidated annotations list.
* **Hand Mode & Keyboard Shortcuts:** Smooth drag-to-scroll Hand Mode (`Ctrl+1`), selection mode (`Ctrl+4`), search (`Ctrl+F`), and quick tool toggles (`1`/`2`/`3`, `Space`).

![NarroPDF](narro-pdf.png)

{{< github repo="geraldohomero/narropdf" >}}

## Narro - Read Selection Aloud (Narro RSA)

**Narro - Read Selection Aloud (Narro RSA)** is a universal text and clipboard reader for GNOME/Wayland that lets you listen to text from any application.

### Key Features
* **Universal Reading:** Select or copy text in any app (browser, terminal, editor, chat) and trigger playback instantly.
* **Auto-Configured Global Hotkeys:** Automatically registers global GNOME keyboard shortcuts on first launch.
* **Dual TTS Engines with In-App Downloads:** Switch between offline **Piper TTS** (with a built-in catalog and real-time voice model download progress) and **Microsoft Edge TTS**.
* **Real-Time Speed Control via MPV:** Smoothly adjust playback speed on the fly through MPV IPC Unix sockets.
* **System Tray Indicator:** Optional AppIndicator for one-click play, pause, stop, and quick access to settings.

![Narro - Read Selection Aloud](narro-rsa.png)

{{< github repo="geraldohomero/narro-read-selection-aloud" >}}
