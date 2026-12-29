---
name: pptx-posters
description: "用 python-pptx 生成可编辑、无宏的学术/会议海报 PPTX，或审已有 PPT：排版、可读性、图、字号。用户说「帮我做 PPT 海报」时用。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# pptx-posters（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：要能编辑的 PPT 海报
- **用**：审一张海报的排版
- **不用**：要 LaTeX 海报（用 latex-posters）
- **不用**：要带演讲的幻灯片（用 scientific-slides）

## 怎么做

1. 定尺寸（如 A0 纵向）和三栏。
2. 给 python-pptx 脚本：标题区、分栏文本框、图像位、页脚。
3. 检查：字号（正文≥24pt@A0）、对比、溢出。

## 规则

- 不写宏；所有内容可编辑。
