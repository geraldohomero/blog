---
title: "Goodreads CSV Importer"
date: 2026-11-13
draft: false
description: "Import Goodreads CSV library exports into Obsidian as Markdown notes with customizable YAML frontmatter, synopses, and cover images"
tags: ["Obsidian", "Obsidian Plugin", "Goodreads", "CSV", "Markdown", "TypeScript", "Books", "Productivity"]
---

**Goodreads CSV Importer** is an Obsidian community plugin that imports Goodreads library exports (`.csv`) directly into your vault as Markdown notes with customizable YAML frontmatter, book synopses, and local cover images. It was built as a workflow replacement after the end of the Goodreads RSS feed, inspired by [Booksidian](https://github.com/MichaBrugger/booksidian_plugin).

Available on the [Obsidian Community Plugins directory](https://community.obsidian.md/plugins/goodreads-csv-importer).

### Key Features
* **CSV Export Import:** Select a `.csv` file from your vault, pick one from your computer, or drag and drop `goodreads_library_export.csv` into the import modal.
* **Cover & Synopsis Fetching:** Optionally fetches the Goodreads book page to download local cover images (`<id>.jpg`) and convert the synopsis into clean Markdown.
* **Customizable Frontmatter Builder:** Configure which YAML properties are generated, rename keys, reorder fields, choose formatting (`single-quoted`, `plain`, `list`, `block-scalar`), edit value templates with `{{variables}}`, and preview the generated note live in settings.
* **Body Template & Safe Updates:** Define a custom body template and choose how to handle existing notes — skip, overwrite, or update **only the frontmatter** while preserving your reading notes.
* **Shelf Filtering & Exclusion:** Filter which shelf to import (or import all shelves), combine `Bookshelves` and `Exclusive Shelf` alphabetically, and exclude specific shelves from frontmatter.

{{< github repo="geraldohomero/goodreads-csv-importer" >}}
