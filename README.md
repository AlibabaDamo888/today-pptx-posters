# today-pptx-posters

```yaml
skill: pptx-posters
repo: https://github.com/AlibabaDamo888/today-pptx-posters
for: Today (todayai.cn) local skill
category: design
what: "用 python-pptx 生成可编辑、无宏的学术/会议海报 PPTX，或审已有 PPT：排版、可读性、图、字号。"
use_when:
  - "要能编辑的 PPT 海报"
  - "审一张海报的排版"
not_for:
  - "要 LaTeX 海报（用 latex-posters）"
  - "要带演讲的幻灯片（用 scientific-slides）"
triggers:
  - "帮我做 PPT 海报"
  - "这张海报有什么问题"
  - "用 pptx 排个学术海报"
skill_path: ~/.today/skills/user/pptx-posters/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-pptx-posters.git ~/.today/skills/user/pptx-posters
commands:
  - "读 references/upstream-skill.md 的完整流程（K-Dense-AI/scientific-agent-skills）"
input: "海报内容 + 尺寸"
output: "python-pptx 脚本 / 修改清单"
runtime: "纯提示词（必要的数据查询可联网）"
upstream: https://github.com/K-Dense-AI/scientific-agent-skills
upstream_stars: "61,987"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)（2026-12-28：61,987 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-pptx-posters.git ~/.today/skills/user/pptx-posters
```

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词，无本地脚本；YAML 摘要已校验可解析。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)

## 许可证

MIT，见 `LICENSE`。
