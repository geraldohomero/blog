---
title: "Narro TTS"
date: 2026-06-25
draft: false
description: "Uma suíte open-source de Text-to-Speech (TTS) para Linux e GNOME reunindo NarroPDF e Narro RSA"
tags: ["TTS", "Text-to-Speech", "PDF", "Reader", "Linux", "GNOME", "Wayland", "Desktop Application", "Python", "GTK4", "Libadwaita", "Flatpak"]
---

**Narro TTS** é uma suíte open-source de aplicativos modernos, acessíveis e nativos de síntese de voz (*Text-to-Speech*) para Linux e GNOME. Ela reúne o **NarroPDF** e o **Narro - Read Selection Aloud (Narro RSA)** em um mesmo ecossistema, transformando documentos e textos selecionados em fala natural com sincronização visual em tempo real e profunda integração ao desktop.

Conheça o site oficial da suíte em [narro-tts.github.io](https://narro-tts.github.io/) ou explore a organização no [GitHub](https://github.com/narro-tts).

### Arquitetura Compartilhada
* **Motores TTS Duplos:** Alterne entre o **Piper TTS** (modelos neurais 100% offline, com total privacidade) e o **Microsoft Edge TTS** (vozes naturais na nuvem em mais de 70 idiomas e dialetos).
* **Interface GNOME Nativa:** Desenvolvido em **Python**, **GTK4** e **Libadwaita**, seguindo as diretrizes visuais do GNOME (incluindo temas claro e escuro).
* **Flatpak & Wayland:** Distribuído em pacotes Flatpak em sandbox para maior segurança e portabilidade entre distribuições Linux modernas.

## NarroPDF

**NarroPDF** é um leitor e anotador de arquivos PDF moderno e minimalista com síntese de voz sincronizada integrada.

### Principais Funcionalidades
* **Sincronização Palavra por Palavra:** Destaca visualmente frases e palavras em tempo real conforme são lidas em voz alta.
* **Controles Interativos de Reprodução:** Ajuste a velocidade de 0.5x a 4.0x, ative o modo loop, avance/retroceda frases e dê duplo clique em qualquer frase para iniciar a leitura imediatamente.
* **Anotações e Marcações:** Realce, sublinhe e adicione notas com opacidade customizável e suporte completo a Desfazer/Refazer (`Ctrl+Z` / `Ctrl+Shift+Z`).
* **Barra Lateral com 3 Abas:** Miniaturas de páginas, sumário hierárquico (TOC) e lista consolidada de anotações.
* **Modo Mão e Atalhos de Teclado:** Navegação suave com arrastar para rolar (`Ctrl+1`), modo de seleção (`Ctrl+4`), busca (`Ctrl+F`) e atalhos rápidos (`1`/`2`/`3`, `Space`).

![NarroPDF](narro-pdf.png)

{{< github repo="geraldohomero/narropdf" >}}

## Narro - Read Selection Aloud (Narro RSA)

**Narro - Read Selection Aloud (Narro RSA)** é um leitor universal de texto e área de transferência para GNOME/Wayland que permite ouvir textos de qualquer aplicativo.

### Principais Funcionalidades
* **Leitura Universal:** Selecione ou copie texto em qualquer aplicativo (navegador, terminal, editor, chat) e inicie a reprodução imediatamente.
* **Atalhos Globais Autoconfigurados:** Registra automaticamente os atalhos globais do GNOME na primeira execução.
* **Motores TTS Duplos com Downloads Integrados:** Alterne entre o **Piper TTS** offline (com catálogo de vozes e barra de progresso em tempo real) e o **Microsoft Edge TTS**.
* **Controle de Velocidade em Tempo Real via MPV:** Ajuste a velocidade da fala instantaneamente via sockets Unix IPC do MPV.
* **Indicador na Bandeja do Sistema:** AppIndicator opcional para reproduzir, pausar, parar e abrir configurações com um clique.

![Narro - Read Selection Aloud](narro-rsa.png)

{{< github repo="geraldohomero/narro-read-selection-aloud" >}}
