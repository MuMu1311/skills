---
name: docx
description: Use when creating, reading, editing, validating, or converting Word documents (.docx), including structured reports, templates, letters, and documents with tables, images, headings, or tracked changes.
---

# DOCX creation, editing, and analysis

Source: `https://github.com/anthropics/skills/blob/main/skills/docx/SKILL.md`

中文注释：这个 skill 的核心不是“写文档内容”，而是“控制文档结构和兼容性”。

## When to use

- create new `.docx` files
- edit existing Word documents
- extract text from documents
- convert legacy `.doc` to `.docx`
- handle comments, tracked changes, tables, images, headers, footers, and TOC

## What I learned

- DOCX work is XML-first: generate or unpack, then edit safely, then validate.
- Layout correctness depends on explicit page size, table widths, and style choices.
- Many problems come from Word compatibility rather than the content itself.
- The skill expects disciplined formatting, not ad hoc HTML-style markup.

## 中文说明

- 适合创建报告、备忘录、信函、模板、合同草稿等正式文档。
- 适合处理表格、图片、页眉页脚、目录、脚注、修订痕迹。
- 适合“先结构后内容”的写作方式，尤其是需要多人协作的文档。

## Core workflow

1. Read or unpack the document.
2. Edit the XML or generate a new document.
3. Pack or validate the result.

## Decision guide

- Need a report, memo, letter, or template? Use this skill.
- Need tracked changes or comments? Use XML-aware editing.
- Need a polished layout? Define page size, styles, and table widths up front.
- Need a conversion or extraction? Prefer pandoc / unpack / pack flow.

## 常见做法

- 新建文档：先定页面大小、样式、标题层级。
- 编辑文档：先解包，再改 XML，最后打包校验。
- 做表格：同时设置表宽和单元格宽度。
- 做列表：用编号配置，不要手写圆点。

## Key rules

- Set page size explicitly.
- Use proper numbering for lists.
- Use dual widths for tables.
- Put page breaks inside paragraphs.
- Validate the final file.

## Practical notes

- Use `pandoc` for extraction when possible.
- Use the DOCX skill reference for detailed XML and layout rules.
- Keep tables, images, and headings consistent across editors.
- Validate after every structural change, not just at the end.

## Common failure modes

- Missing explicit page size.
- Broken table widths or cell widths.
- Manual bullet characters instead of numbering config.
- Page breaks outside paragraphs.
- Invalid XML nesting around tracked changes.

## 备注

- 中文内容不影响规则，但排版和 XML 结构必须严格。
- 最后一定做验证，避免 Word / Google Docs 打开异常。
