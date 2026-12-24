---
title: "Goodreads CSV Importer"
date: 2026-11-13
draft: false
description: "Importe exportações CSV do Goodreads para o Obsidian como notas Markdown com frontmatter YAML personalizável, sinopses e capas"
tags: ["Obsidian", "Obsidian Plugin", "Goodreads", "CSV", "Markdown", "TypeScript", "Books", "Productivity"]
---

**Goodreads CSV Importer** é um plugin da comunidade do Obsidian que importa exportações da biblioteca do Goodreads (`.csv`) diretamente para o seu vault como notas Markdown, com frontmatter YAML personalizável, sinopses e imagens de capa locais. Ele foi criado para substituir o fluxo de sincronização após o fim do feed RSS do Goodreads, inspirado no [Booksidian](https://github.com/MichaBrugger/booksidian_plugin).

Disponível no diretório de [Plugins da Comunidade do Obsidian](https://community.obsidian.md/plugins/goodreads-csv-importer).

### Principais Funcionalidades
* **Importação de Exportação CSV:** Selecione um arquivo `.csv` do vault, escolha do computador ou arraste e solte `goodreads_library_export.csv` no modal de importação.
* **Busca de Capas e Sinopses:** Opcionalmente consulta a página do livro no Goodreads para baixar a imagem de capa local (`<id>.jpg`) e converter a sinopse para Markdown limpo.
* **Construtor de Frontmatter Personalizável:** Configure quais propriedades YAML são geradas, renomeie chaves, reordene campos, escolha o formato (`single-quoted`, `plain`, `list`, `block-scalar`), edite templates com `{{variables}}` e visualize a nota gerada em tempo real nas configurações.
* **Template de Corpo e Atualizações Seguras:** Defina um template personalizado para o corpo da nota e escolha como lidar com notas existentes — ignorar, sobrescrever ou atualizar **apenas o frontmatter** preservando suas anotações de leitura.
* **Filtro e Exclusão de Estantes:** Filtre qual estante importar (ou importe todas), combine `Bookshelves` e `Exclusive Shelf` em ordem alfabética e exclua estantes específicas do frontmatter.

{{< github repo="geraldohomero/goodreads-csv-importer" >}}
