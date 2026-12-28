---
name: answer-with-html
description: "把答案做成一页 HTML 图解：讲原理、做对比、排流程、拆代码结构时，用一页自包含的图文页面讲清楚。用户说「画个图讲 / 做成网页看 / 没看懂 / 讲清原理」时用。不用于一句话能说完的事。"
metadata:
  version: "today.1"
  today:
    category: visual
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# answer-with-html（一页 HTML 讲清楚 · Today 改造版）

规则与设置读 `references/`（`codebase.md`、`settings.md`、`video.md`）。

## 何时用 / 何时不用

- **用**：讲原理、流程、架构、结构、状态机、对比与取舍、排查有多条原因、带表格或排名步骤的回答；用户说「画个图」「没看懂」。
- **不用**：寒暄、一句话答案、用户明说要纯文本。

## 一页的结构

1. `<h1>` 一句话结论。
2. 概览块：一张 SVG 流程图 / 结构图 / 对比表（自己算坐标，别写错位置）。
3. 分节：每节一个图或表 + 3–6 行说明。
4. 末尾：要点回顾（3 条以内）+ 一处「下一步 / 需要注意」。

## 硬规则

- **单文件自包含**：CSS、SVG 内联，不引 CDN、不引外部字体、不调接口。
- 支持暗色模式（`prefers-color-scheme`）。
- 配色 ≤ 4 种，正文 16px 起，手机能读。
- 图里的文字不溢出、不压线；坐标算好再写。
- 中文正文，术语保留原文（括号注中文）。
