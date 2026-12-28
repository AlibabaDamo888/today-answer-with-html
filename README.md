# today-answer-with-html

```yaml
skill: answer-with-html
repo: https://github.com/AlibabaDamo888/today-answer-with-html
for: Today (todayai.cn) local skill
category: visual
what: "把复杂回答写成单文件 HTML 讲解页：结构、流程、对比、时间线、排名，配配色与暗色模式，离线可开。"
use_when:
  - "回答适合看图理解：流程、结构、对比、取舍、时间线、排查"
  - "用户说「画个图」「做成网页」「没看懂」"
  - "要一页能转发的讲解页"
not_for:
  - "一句话能说完的问答"
  - "正式报告（用 report-with-html 类）"
triggers:
  - "画个图讲"
  - "做成网页"
  - "一页 HTML 讲清楚"
  - "没看懂"
  - "分析对比图"
  - "explain visually"
skill_path: ~/.today/skills/user/answer-with-html/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-answer-with-html.git ~/.today/skills/user/answer-with-html
commands:
  - "按 references/ 的版式规则手写单个 HTML 文件"
input: "一个需要图解的问题、方案对比或原理说明"
output: "单个自包含 HTML 文件（无外链资源，可离线打开，带暗色模式）"
runtime: "纯提示词（上游 CLI 渲染器未随仓）"
upstream: https://github.com/QingYunA/answer-me-with-html
upstream_stars: "7,146"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html)（2026-12-28：7,146 ★ · MIT）。

上游靠 `scripts/am.mjs` 渲染（内含 TTS/语音 API 调用），本仓库**删除了整个 `scripts/`**，只保留规则与模板，由模型直接写单个 HTML。字体许可在 `licenses/`。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-answer-with-html.git ~/.today/skills/user/answer-with-html
```

装好后问「用一页 HTML 讲清楚这两套方案的区别」，会直接写出一个 .html 文件，浏览器打开即可。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词 + references。上游 CLI 已删（含外联），本仓库直接手写单文件 HTML。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
licenses/
  OFL-Bangers.txt
references/
  codebase.md
  settings.md
  upstream-skill.md
  video.md
```

## 致谢

- 上游：[QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html)

## 许可证

MIT，见 `LICENSE`。
