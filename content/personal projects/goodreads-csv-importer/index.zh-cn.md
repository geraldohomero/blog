---
title: "Goodreads CSV Importer"
date: 2026-11-13
draft: false
description: "将 Goodreads CSV 书库导出文件导入 Obsidian 为 Markdown 笔记，支持自定义 YAML Frontmatter、简介和封面图片"
tags: ["Obsidian", "Obsidian Plugin", "Goodreads", "CSV", "Markdown", "TypeScript", "Books", "Productivity"]
---

**Goodreads CSV Importer** 是一款 Obsidian 社区插件，可将 Goodreads 书库导出文件（`.csv`）直接导入你的仓库为 Markdown 笔记，支持自定义 YAML Frontmatter、书籍简介和本地封面图片。该插件在 Goodreads RSS 订阅停止后作为工作流替代方案开发，灵感来自 [Booksidian](https://github.com/MichaBrugger/booksidian_plugin)。

现已上架 [Obsidian 社区插件目录](https://community.obsidian.md/plugins/goodreads-csv-importer)。

### 核心功能
* **CSV 导出导入:** 支持从仓库中选择 `.csv` 文件、从电脑选取，或直接将 `goodreads_library_export.csv` 拖放到导入窗口中。
* **封面与简介抓取:** 可选访问 Goodreads 书籍页面下载本地封面图片（`<id>.jpg`），并将简介转换为整洁的 Markdown。
* **自定义 Frontmatter 构建器:** 配置需要生成的 YAML 属性、重命名键名、调整字段顺序、选择格式（`single-quoted`、`plain`、`list`、`block-scalar`），使用 `{{variables}}` 编辑值模板，并在设置中实时预览生成的笔记。
* **正文模板与安全更新:** 自定义正文模板，并可选择如何处理已存在的笔记——跳过、覆盖，或**仅更新 Frontmatter** 同时保留你的阅读笔记。
* **书架筛选与排除:** 可按书架筛选导入（或导入全部书架），按字母顺序合并 `Bookshelves` 与 `Exclusive Shelf`，并可从 Frontmatter 中排除特定书架。

{{< github repo="geraldohomero/goodreads-csv-importer" >}}
