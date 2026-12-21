# Agent Skills

给 Claude Code、Codex 和 Cursor 共用的工作流技能库。写作、界面设计、网页演示分目录存放，每项技能都能单独取用。

仓库现名 `my-skills`，目录已按可扩展的 monorepo 排好，可直接改名为 `agent-skills`。

[![5 项技能](https://img.shields.io/badge/skills-5-111827?style=flat-square)](#目录)
[![writing](https://img.shields.io/badge/writing-3-1D4ED8?style=flat-square)](#目录)
[![design](https://img.shields.io/badge/design-1-C2410C?style=flat-square)](#目录)
[![presentation](https://img.shields.io/badge/presentation-1-0F766E?style=flat-square)](#目录)

## 目录

| 分类 | 技能 | 标记 | 说明 |
| --- | --- | --- | --- |
| `writing/` | [`professional-and-vivid-writing-skills`](writing/professional-and-vivid-writing-skills/) | **(A)** | 主写作技能。写或改公众号、博客、行业解读、科普、教程、评测和观点稿。 |
| `writing/` | [`wechat-article-writing`](writing/wechat-article-writing/) | | 公众号起草与改稿：对比式标题、小标题排版、草稿与发布确认。 |
| `writing/` | [`beautiful-article`](writing/beautiful-article/) | | 把网页、PDF、文档或笔记做成可离线分享的单文件 HTML 文章。 |
| `design/` | [`web-design`](design/web-design/) | | 由 PRD、参考站或截图先写出设计规范，再生成 Web 界面。 |
| `presentation/` | [`web-video-presentation`](presentation/web-video-presentation/) | | 把文章或口播稿做成点击推进的 16:9 网页演示，可选合成口播。 |

`(A)` 是本库的主写作技能：`writing/professional-and-vivid-writing-skills`。写中文长文时优先用它。

## 快速开始

链入客户端的是直接包含 `SKILL.md` 的技能目录，例如 `writing/professional-and-vivid-writing-skills`。`writing/`、`design/`、`presentation/` 只负责在本库里分类。

以主写作技能为例，三个客户端可以同时链接同一份目录：

```bash
root="$(pwd)"
name="professional-and-vivid-writing-skills"
src="$root/writing/$name"

mkdir -p ~/.claude/skills ~/.agents/skills ~/.cursor/skills
ln -sfn "$src" ~/.claude/skills/"$name"
ln -sfn "$src" ~/.agents/skills/"$name"
ln -sfn "$src" ~/.cursor/skills/"$name"
```

其余技能替换 `src` 和 `name`。客户端若不跟随符号链接，改为复制该目录。

| 客户端 | 个人目录 | 项目目录 | 调用 |
| --- | --- | --- | --- |
| Claude Code | `~/.claude/skills/<name>/` | `.claude/skills/<name>/` | 输入 `/` 点名，或按 `description` 自动启用 |
| Codex | `~/.agents/skills/<name>/` | `.agents/skills/<name>/` | `/skills` 或 `$` 点名，或按 `description` 自动启用 |
| Cursor | `~/.cursor/skills/<name>/` 或 `~/.agents/skills/<name>/` | `.cursor/skills/<name>/` 或 `.agents/skills/<name>/` | 输入 `/` 点名，或按 `description` 自动启用 |

`<name>` 是包含 `SKILL.md` 的目录名。Cursor 也会读取 Claude Code 与 Codex 的技能目录。

## 归档与扩展规范

### 分类

| 目录 | 收什么 |
| --- | --- |
| `writing/` | 成稿、改稿，以及文章的网页呈现 |
| `design/` | 界面、视觉规范和设计系统 |
| `presentation/` | 讲解、演示、可录屏的网页叙事 |

一个技能只进一个分类。出现新的工作流类型时，再加一个小写英文分类目录，不要把技能平铺在仓库根。

### 命名

- 目录名使用 kebab-case：小写英文、数字和连字符。
- 技能目录直接放在分类目录下，入口文件固定为 `SKILL.md`。
- 新增技能的 frontmatter `name` 与目录名一致。

### `SKILL.md` 模板

```markdown
---
name: skill-name
description: >-
  何时启用、交付什么、明确不做什么。写成一句能用来判断的话。
---

# skill-name

## 何时使用

## 做法

## 交付
```

`description` 只负责路由。步骤、参考和脚本留在正文或同目录的 `references/`、`scripts/`、`assets/` 里，用相对路径引用。

## 旧仓库迁移对照表

技能内部的相对路径保持原样。主写作技能只改了一级标题，加上 `(A)`，正文未改。根目录 `README.md` 是本库索引，不是从旧仓库迁入的技能文件。

`web-design` 的技能原本就在仓库根，迁入时没有再套一层同名目录：`SKILL.md`、`README.md`、`LICENSE`、`.gitignore`、`docs/`、`references/`、`scripts/` 都直接落在 `design/web-design/` 下。

| 旧仓库 | 旧路径 | 新路径 | 文件 |
| --- | --- | --- | --- |
| [nynu2009-stack/my-skills](https://github.com/nynu2009-stack/my-skills) | `professional-and-vivid-writing-skills/` | `writing/professional-and-vivid-writing-skills/` | 1 |
| [nynu2009-stack/skills-daquan](https://github.com/nynu2009-stack/skills-daquan) | `wechat-article-writing/` | `writing/wechat-article-writing/` | 1 |
| [nynu2009-stack/skills-daquan](https://github.com/nynu2009-stack/skills-daquan) | `beautiful-article/` | `writing/beautiful-article/` | 57 |
| [nynu2009-stack/skills-daquan](https://github.com/nynu2009-stack/skills-daquan) | `web-video-presentation/` | `presentation/web-video-presentation/` | 95 |
| [nynu2009-stack/web-design](https://github.com/nynu2009-stack/web-design) | 仓库根 | `design/web-design/` | 123 |

<details>
<summary>逐文件对照（277）</summary>

| 旧仓库 | 旧路径 | 新路径 |
| --- | --- | --- |
| `nynu2009-stack/my-skills` | `professional-and-vivid-writing-skills/SKILL.md` | `writing/professional-and-vivid-writing-skills/SKILL.md` |
| `nynu2009-stack/skills-daquan` | `wechat-article-writing/SKILL.md` | `writing/wechat-article-writing/SKILL.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/README.md` | `writing/beautiful-article/README.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/README.zh-CN.md` | `writing/beautiful-article/README.zh-CN.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/SKILL.md` | `writing/beautiful-article/SKILL.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/assets/scaffold-template/article/Article.tsx` | `writing/beautiful-article/assets/scaffold-template/article/Article.tsx` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/assets/scaffold-template/article/Cover.tsx` | `writing/beautiful-article/assets/scaffold-template/article/Cover.tsx` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/assets/scaffold-template/article/main.tsx` | `writing/beautiful-article/assets/scaffold-template/article/main.tsx` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/assets/scaffold-template/article/sections/01-opening.tsx` | `writing/beautiful-article/assets/scaffold-template/article/sections/01-opening.tsx` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/assets/scaffold-template/index.html` | `writing/beautiful-article/assets/scaffold-template/index.html` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/assets/scaffold-template/package.json` | `writing/beautiful-article/assets/scaffold-template/package.json` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/assets/scaffold-template/tsconfig.json` | `writing/beautiful-article/assets/scaffold-template/tsconfig.json` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/assets/scaffold-template/tsconfig.node.json` | `writing/beautiful-article/assets/scaffold-template/tsconfig.node.json` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/assets/scaffold-template/vite.config.ts` | `writing/beautiful-article/assets/scaffold-template/vite.config.ts` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/manifest.json` | `writing/beautiful-article/manifest.json` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/article-types.md` | `writing/beautiful-article/references/article-types.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/article-types/briefing.md` | `writing/beautiful-article/references/article-types/briefing.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/article-types/dialogue.md` | `writing/beautiful-article/references/article-types/dialogue.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/article-types/essay.md` | `writing/beautiful-article/references/article-types/essay.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/article-types/explainer.md` | `writing/beautiful-article/references/article-types/explainer.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/article-types/full-report.md` | `writing/beautiful-article/references/article-types/full-report.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/article-types/interactive-explainer.md` | `writing/beautiful-article/references/article-types/interactive-explainer.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/article-types/longform.md` | `writing/beautiful-article/references/article-types/longform.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/article-types/review.md` | `writing/beautiful-article/references/article-types/review.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/article-types/tutorial.md` | `writing/beautiful-article/references/article-types/tutorial.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/article-types/visual-essay.md` | `writing/beautiful-article/references/article-types/visual-essay.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/asset-policy.md` | `writing/beautiful-article/references/asset-policy.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/component-policy.md` | `writing/beautiful-article/references/component-policy.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/cover.md` | `writing/beautiful-article/references/cover.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/harness.md` | `writing/beautiful-article/references/harness.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/html-output.md` | `writing/beautiful-article/references/html-output.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/information-density.md` | `writing/beautiful-article/references/information-density.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/layout.md` | `writing/beautiful-article/references/layout.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/pdf-output.md` | `writing/beautiful-article/references/pdf-output.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/plan-template.md` | `writing/beautiful-article/references/plan-template.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/raw-policy.md` | `writing/beautiful-article/references/raw-policy.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/repair-policy.md` | `writing/beautiful-article/references/repair-policy.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/review-checklist.md` | `writing/beautiful-article/references/review-checklist.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/scaffold.md` | `writing/beautiful-article/references/scaffold.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/section-build.md` | `writing/beautiful-article/references/section-build.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/source-to-markdown.md` | `writing/beautiful-article/references/source-to-markdown.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/references/theme-selection.md` | `writing/beautiful-article/references/theme-selection.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/scripts/html-to-pdf.sh` | `writing/beautiful-article/scripts/html-to-pdf.sh` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/scripts/pdf-print-overrides.css` | `writing/beautiful-article/scripts/pdf-print-overrides.css` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/scripts/scaffold.sh` | `writing/beautiful-article/scripts/scaffold.sh` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/scripts/source-to-markdown-markitdown.py` | `writing/beautiful-article/scripts/source-to-markdown-markitdown.py` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/scripts/source-to-markdown.py` | `writing/beautiful-article/scripts/source-to-markdown.py` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/andy.md` | `writing/beautiful-article/theme-profiles/andy.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/bayer.md` | `writing/beautiful-article/theme-profiles/bayer.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/bodoni.md` | `writing/beautiful-article/theme-profiles/bodoni.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/freddie.md` | `writing/beautiful-article/theme-profiles/freddie.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/fuller.md` | `writing/beautiful-article/theme-profiles/fuller.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/index.json` | `writing/beautiful-article/theme-profiles/index.json` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/knuth.md` | `writing/beautiful-article/theme-profiles/knuth.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/press.md` | `writing/beautiful-article/theme-profiles/press.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/shannon.md` | `writing/beautiful-article/theme-profiles/shannon.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/sottsass.md` | `writing/beautiful-article/theme-profiles/sottsass.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/tufte.md` | `writing/beautiful-article/theme-profiles/tufte.md` |
| `nynu2009-stack/skills-daquan` | `beautiful-article/theme-profiles/vignelli.md` | `writing/beautiful-article/theme-profiles/vignelli.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/README.md` | `presentation/web-video-presentation/README.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/README.zh-CN.md` | `presentation/web-video-presentation/README.zh-CN.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/SKILL.md` | `presentation/web-video-presentation/SKILL.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/manifest.json` | `presentation/web-video-presentation/manifest.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/AUDIO.md` | `presentation/web-video-presentation/references/AUDIO.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/CHAPTER-CRAFT.md` | `presentation/web-video-presentation/references/CHAPTER-CRAFT.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/EXAMPLES/README.md` | `presentation/web-video-presentation/references/EXAMPLES/README.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/EXAMPLES/case-tech-review/README.md` | `presentation/web-video-presentation/references/EXAMPLES/case-tech-review/README.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/EXAMPLES/case-tech-review/outline-snippet.md` | `presentation/web-video-presentation/references/EXAMPLES/case-tech-review/outline-snippet.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/EXAMPLES/hook-chapter/README.md` | `presentation/web-video-presentation/references/EXAMPLES/hook-chapter/README.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/EXAMPLES/hook-chapter/chapter.css` | `presentation/web-video-presentation/references/EXAMPLES/hook-chapter/chapter.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/EXAMPLES/hook-chapter/chapter.tsx` | `presentation/web-video-presentation/references/EXAMPLES/hook-chapter/chapter.tsx` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/EXAMPLES/list-reveal/README.md` | `presentation/web-video-presentation/references/EXAMPLES/list-reveal/README.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/EXAMPLES/list-reveal/chapter.css` | `presentation/web-video-presentation/references/EXAMPLES/list-reveal/chapter.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/EXAMPLES/list-reveal/chapter.tsx` | `presentation/web-video-presentation/references/EXAMPLES/list-reveal/chapter.tsx` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/OUTLINE-FORMAT.md` | `presentation/web-video-presentation/references/OUTLINE-FORMAT.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/RECORDING.md` | `presentation/web-video-presentation/references/RECORDING.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/SCRIPT-STYLE.md` | `presentation/web-video-presentation/references/SCRIPT-STYLE.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/references/THEMES.md` | `presentation/web-video-presentation/references/THEMES.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/scripts/scaffold.sh` | `presentation/web-video-presentation/scripts/scaffold.sh` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/index.html` | `presentation/web-video-presentation/templates/index.html` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/scripts/extract-narrations.ts` | `presentation/web-video-presentation/templates/scripts/extract-narrations.ts` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/scripts/synthesize-audio.sh` | `presentation/web-video-presentation/templates/scripts/synthesize-audio.sh` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/scripts/tts-providers/README.md` | `presentation/web-video-presentation/templates/scripts/tts-providers/README.md` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/scripts/tts-providers/minimax.sh` | `presentation/web-video-presentation/templates/scripts/tts-providers/minimax.sh` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/scripts/tts-providers/openai.sh` | `presentation/web-video-presentation/templates/scripts/tts-providers/openai.sh` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/App.tsx` | `presentation/web-video-presentation/templates/src/App.tsx` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/chapters/01-example/Example.css` | `presentation/web-video-presentation/templates/src/chapters/01-example/Example.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/chapters/01-example/Example.tsx` | `presentation/web-video-presentation/templates/src/chapters/01-example/Example.tsx` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/chapters/01-example/narrations.ts` | `presentation/web-video-presentation/templates/src/chapters/01-example/narrations.ts` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/components/AutoStartGate.css` | `presentation/web-video-presentation/templates/src/components/AutoStartGate.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/components/AutoStartGate.tsx` | `presentation/web-video-presentation/templates/src/components/AutoStartGate.tsx` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/components/AutoToggle.css` | `presentation/web-video-presentation/templates/src/components/AutoToggle.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/components/AutoToggle.tsx` | `presentation/web-video-presentation/templates/src/components/AutoToggle.tsx` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/components/MaskReveal.tsx` | `presentation/web-video-presentation/templates/src/components/MaskReveal.tsx` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/components/ProgressBar.css` | `presentation/web-video-presentation/templates/src/components/ProgressBar.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/components/ProgressBar.tsx` | `presentation/web-video-presentation/templates/src/components/ProgressBar.tsx` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/components/Stage.tsx` | `presentation/web-video-presentation/templates/src/components/Stage.tsx` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/hooks/useAudioPlayer.ts` | `presentation/web-video-presentation/templates/src/hooks/useAudioPlayer.ts` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/hooks/useAutoMode.ts` | `presentation/web-video-presentation/templates/src/hooks/useAutoMode.ts` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/hooks/useStageScale.ts` | `presentation/web-video-presentation/templates/src/hooks/useStageScale.ts` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/hooks/useStepper.ts` | `presentation/web-video-presentation/templates/src/hooks/useStepper.ts` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/main.tsx` | `presentation/web-video-presentation/templates/src/main.tsx` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/registry/chapters.ts` | `presentation/web-video-presentation/templates/src/registry/chapters.ts` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/registry/types.ts` | `presentation/web-video-presentation/templates/src/registry/types.ts` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/styles/animations.css` | `presentation/web-video-presentation/templates/src/styles/animations.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/styles/base.css` | `presentation/web-video-presentation/templates/src/styles/base.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/src/styles/fonts.css` | `presentation/web-video-presentation/templates/src/styles/fonts.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/templates/vite.config.ts` | `presentation/web-video-presentation/templates/vite.config.ts` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/bauhaus-bold/theme.json` | `presentation/web-video-presentation/themes/bauhaus-bold/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/bauhaus-bold/tokens.css` | `presentation/web-video-presentation/themes/bauhaus-bold/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/blueprint/theme.json` | `presentation/web-video-presentation/themes/blueprint/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/blueprint/tokens.css` | `presentation/web-video-presentation/themes/blueprint/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/bold-signal/theme.json` | `presentation/web-video-presentation/themes/bold-signal/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/bold-signal/tokens.css` | `presentation/web-video-presentation/themes/bold-signal/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/chalk-garden/theme.json` | `presentation/web-video-presentation/themes/chalk-garden/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/chalk-garden/tokens.css` | `presentation/web-video-presentation/themes/chalk-garden/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/creative-voltage/theme.json` | `presentation/web-video-presentation/themes/creative-voltage/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/creative-voltage/tokens.css` | `presentation/web-video-presentation/themes/creative-voltage/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/dark-botanical/theme.json` | `presentation/web-video-presentation/themes/dark-botanical/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/dark-botanical/tokens.css` | `presentation/web-video-presentation/themes/dark-botanical/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/dune/theme.json` | `presentation/web-video-presentation/themes/dune/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/dune/tokens.css` | `presentation/web-video-presentation/themes/dune/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/electric-studio/theme.json` | `presentation/web-video-presentation/themes/electric-studio/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/electric-studio/tokens.css` | `presentation/web-video-presentation/themes/electric-studio/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/forest-ink/theme.json` | `presentation/web-video-presentation/themes/forest-ink/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/forest-ink/tokens.css` | `presentation/web-video-presentation/themes/forest-ink/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/indigo-porcelain/theme.json` | `presentation/web-video-presentation/themes/indigo-porcelain/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/indigo-porcelain/tokens.css` | `presentation/web-video-presentation/themes/indigo-porcelain/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/kraft-paper/theme.json` | `presentation/web-video-presentation/themes/kraft-paper/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/kraft-paper/tokens.css` | `presentation/web-video-presentation/themes/kraft-paper/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/midnight-press/theme.json` | `presentation/web-video-presentation/themes/midnight-press/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/midnight-press/tokens.css` | `presentation/web-video-presentation/themes/midnight-press/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/monochrome-print/theme.json` | `presentation/web-video-presentation/themes/monochrome-print/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/monochrome-print/tokens.css` | `presentation/web-video-presentation/themes/monochrome-print/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/neon-cyber/theme.json` | `presentation/web-video-presentation/themes/neon-cyber/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/neon-cyber/tokens.css` | `presentation/web-video-presentation/themes/neon-cyber/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/newsroom/theme.json` | `presentation/web-video-presentation/themes/newsroom/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/newsroom/tokens.css` | `presentation/web-video-presentation/themes/newsroom/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/paper-press/theme.json` | `presentation/web-video-presentation/themes/paper-press/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/paper-press/tokens.css` | `presentation/web-video-presentation/themes/paper-press/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/pastel-dream/theme.json` | `presentation/web-video-presentation/themes/pastel-dream/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/pastel-dream/tokens.css` | `presentation/web-video-presentation/themes/pastel-dream/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/split-canvas/theme.json` | `presentation/web-video-presentation/themes/split-canvas/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/split-canvas/tokens.css` | `presentation/web-video-presentation/themes/split-canvas/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/sunset-zine/theme.json` | `presentation/web-video-presentation/themes/sunset-zine/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/sunset-zine/tokens.css` | `presentation/web-video-presentation/themes/sunset-zine/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/swiss-ikb/theme.json` | `presentation/web-video-presentation/themes/swiss-ikb/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/swiss-ikb/tokens.css` | `presentation/web-video-presentation/themes/swiss-ikb/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/terminal-green/theme.json` | `presentation/web-video-presentation/themes/terminal-green/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/terminal-green/tokens.css` | `presentation/web-video-presentation/themes/terminal-green/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/vintage-editorial/theme.json` | `presentation/web-video-presentation/themes/vintage-editorial/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/vintage-editorial/tokens.css` | `presentation/web-video-presentation/themes/vintage-editorial/tokens.css` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/warm-keynote/theme.json` | `presentation/web-video-presentation/themes/warm-keynote/theme.json` |
| `nynu2009-stack/skills-daquan` | `web-video-presentation/themes/warm-keynote/tokens.css` | `presentation/web-video-presentation/themes/warm-keynote/tokens.css` |
| `nynu2009-stack/web-design` | `.gitignore` | `design/web-design/.gitignore` |
| `nynu2009-stack/web-design` | `LICENSE` | `design/web-design/LICENSE` |
| `nynu2009-stack/web-design` | `README.md` | `design/web-design/README.md` |
| `nynu2009-stack/web-design` | `SKILL.md` | `design/web-design/SKILL.md` |
| `nynu2009-stack/web-design` | `docs/DESIGN.md` | `design/web-design/docs/DESIGN.md` |
| `nynu2009-stack/web-design` | `docs/app.js` | `design/web-design/docs/app.js` |
| `nynu2009-stack/web-design` | `docs/images/optimized/01.webp` | `design/web-design/docs/images/optimized/01.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/02.webp` | `design/web-design/docs/images/optimized/02.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/03.webp` | `design/web-design/docs/images/optimized/03.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/04.webp` | `design/web-design/docs/images/optimized/04.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/05.webp` | `design/web-design/docs/images/optimized/05.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/06.webp` | `design/web-design/docs/images/optimized/06.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/07.webp` | `design/web-design/docs/images/optimized/07.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/08.webp` | `design/web-design/docs/images/optimized/08.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/09.webp` | `design/web-design/docs/images/optimized/09.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/10.webp` | `design/web-design/docs/images/optimized/10.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/11.webp` | `design/web-design/docs/images/optimized/11.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/12.webp` | `design/web-design/docs/images/optimized/12.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/13.webp` | `design/web-design/docs/images/optimized/13.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/14.webp` | `design/web-design/docs/images/optimized/14.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/15.webp` | `design/web-design/docs/images/optimized/15.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/16.webp` | `design/web-design/docs/images/optimized/16.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/17.webp` | `design/web-design/docs/images/optimized/17.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/18.webp` | `design/web-design/docs/images/optimized/18.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/19.webp` | `design/web-design/docs/images/optimized/19.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/20.webp` | `design/web-design/docs/images/optimized/20.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/21.webp` | `design/web-design/docs/images/optimized/21.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/22.webp` | `design/web-design/docs/images/optimized/22.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/23.webp` | `design/web-design/docs/images/optimized/23.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/24.webp` | `design/web-design/docs/images/optimized/24.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/25.webp` | `design/web-design/docs/images/optimized/25.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/26.webp` | `design/web-design/docs/images/optimized/26.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/27.webp` | `design/web-design/docs/images/optimized/27.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/28.webp` | `design/web-design/docs/images/optimized/28.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/29.webp` | `design/web-design/docs/images/optimized/29.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/30.webp` | `design/web-design/docs/images/optimized/30.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/31.webp` | `design/web-design/docs/images/optimized/31.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/32.webp` | `design/web-design/docs/images/optimized/32.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/33.webp` | `design/web-design/docs/images/optimized/33.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/34.webp` | `design/web-design/docs/images/optimized/34.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/35.webp` | `design/web-design/docs/images/optimized/35.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/36.webp` | `design/web-design/docs/images/optimized/36.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/37.webp` | `design/web-design/docs/images/optimized/37.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/38.webp` | `design/web-design/docs/images/optimized/38.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/39.webp` | `design/web-design/docs/images/optimized/39.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/40.webp` | `design/web-design/docs/images/optimized/40.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/41.webp` | `design/web-design/docs/images/optimized/41.webp` |
| `nynu2009-stack/web-design` | `docs/images/optimized/42.webp` | `design/web-design/docs/images/optimized/42.webp` |
| `nynu2009-stack/web-design` | `docs/images/preview/avatar.webp` | `design/web-design/docs/images/preview/avatar.webp` |
| `nynu2009-stack/web-design` | `docs/images/preview/hero.webp` | `design/web-design/docs/images/preview/hero.webp` |
| `nynu2009-stack/web-design` | `docs/index.html` | `design/web-design/docs/index.html` |
| `nynu2009-stack/web-design` | `docs/styles.css` | `design/web-design/docs/styles.css` |
| `nynu2009-stack/web-design` | `references/design-md-template.md` | `design/web-design/references/design-md-template.md` |
| `nynu2009-stack/web-design` | `references/design-systems/INDEX.md` | `design/web-design/references/design-systems/INDEX.md` |
| `nynu2009-stack/web-design` | `references/design-systems/airbnb.md` | `design/web-design/references/design-systems/airbnb.md` |
| `nynu2009-stack/web-design` | `references/design-systems/airtable.md` | `design/web-design/references/design-systems/airtable.md` |
| `nynu2009-stack/web-design` | `references/design-systems/apple.md` | `design/web-design/references/design-systems/apple.md` |
| `nynu2009-stack/web-design` | `references/design-systems/bmw.md` | `design/web-design/references/design-systems/bmw.md` |
| `nynu2009-stack/web-design` | `references/design-systems/cal.md` | `design/web-design/references/design-systems/cal.md` |
| `nynu2009-stack/web-design` | `references/design-systems/claude.md` | `design/web-design/references/design-systems/claude.md` |
| `nynu2009-stack/web-design` | `references/design-systems/clay.md` | `design/web-design/references/design-systems/clay.md` |
| `nynu2009-stack/web-design` | `references/design-systems/clickhouse.md` | `design/web-design/references/design-systems/clickhouse.md` |
| `nynu2009-stack/web-design` | `references/design-systems/cohere.md` | `design/web-design/references/design-systems/cohere.md` |
| `nynu2009-stack/web-design` | `references/design-systems/coinbase.md` | `design/web-design/references/design-systems/coinbase.md` |
| `nynu2009-stack/web-design` | `references/design-systems/composio.md` | `design/web-design/references/design-systems/composio.md` |
| `nynu2009-stack/web-design` | `references/design-systems/cursor.md` | `design/web-design/references/design-systems/cursor.md` |
| `nynu2009-stack/web-design` | `references/design-systems/elevenlabs.md` | `design/web-design/references/design-systems/elevenlabs.md` |
| `nynu2009-stack/web-design` | `references/design-systems/expo.md` | `design/web-design/references/design-systems/expo.md` |
| `nynu2009-stack/web-design` | `references/design-systems/ferrari.md` | `design/web-design/references/design-systems/ferrari.md` |
| `nynu2009-stack/web-design` | `references/design-systems/figma.md` | `design/web-design/references/design-systems/figma.md` |
| `nynu2009-stack/web-design` | `references/design-systems/framer.md` | `design/web-design/references/design-systems/framer.md` |
| `nynu2009-stack/web-design` | `references/design-systems/hashicorp.md` | `design/web-design/references/design-systems/hashicorp.md` |
| `nynu2009-stack/web-design` | `references/design-systems/ibm.md` | `design/web-design/references/design-systems/ibm.md` |
| `nynu2009-stack/web-design` | `references/design-systems/intercom.md` | `design/web-design/references/design-systems/intercom.md` |
| `nynu2009-stack/web-design` | `references/design-systems/kraken.md` | `design/web-design/references/design-systems/kraken.md` |
| `nynu2009-stack/web-design` | `references/design-systems/lamborghini.md` | `design/web-design/references/design-systems/lamborghini.md` |
| `nynu2009-stack/web-design` | `references/design-systems/linear.app.md` | `design/web-design/references/design-systems/linear.app.md` |
| `nynu2009-stack/web-design` | `references/design-systems/lovable.md` | `design/web-design/references/design-systems/lovable.md` |
| `nynu2009-stack/web-design` | `references/design-systems/minimax.md` | `design/web-design/references/design-systems/minimax.md` |
| `nynu2009-stack/web-design` | `references/design-systems/mintlify.md` | `design/web-design/references/design-systems/mintlify.md` |
| `nynu2009-stack/web-design` | `references/design-systems/miro.md` | `design/web-design/references/design-systems/miro.md` |
| `nynu2009-stack/web-design` | `references/design-systems/mistral.ai.md` | `design/web-design/references/design-systems/mistral.ai.md` |
| `nynu2009-stack/web-design` | `references/design-systems/mongodb.md` | `design/web-design/references/design-systems/mongodb.md` |
| `nynu2009-stack/web-design` | `references/design-systems/notion.md` | `design/web-design/references/design-systems/notion.md` |
| `nynu2009-stack/web-design` | `references/design-systems/nvidia.md` | `design/web-design/references/design-systems/nvidia.md` |
| `nynu2009-stack/web-design` | `references/design-systems/ollama.md` | `design/web-design/references/design-systems/ollama.md` |
| `nynu2009-stack/web-design` | `references/design-systems/opencode.ai.md` | `design/web-design/references/design-systems/opencode.ai.md` |
| `nynu2009-stack/web-design` | `references/design-systems/pinterest.md` | `design/web-design/references/design-systems/pinterest.md` |
| `nynu2009-stack/web-design` | `references/design-systems/posthog.md` | `design/web-design/references/design-systems/posthog.md` |
| `nynu2009-stack/web-design` | `references/design-systems/raycast.md` | `design/web-design/references/design-systems/raycast.md` |
| `nynu2009-stack/web-design` | `references/design-systems/renault.md` | `design/web-design/references/design-systems/renault.md` |
| `nynu2009-stack/web-design` | `references/design-systems/replicate.md` | `design/web-design/references/design-systems/replicate.md` |
| `nynu2009-stack/web-design` | `references/design-systems/resend.md` | `design/web-design/references/design-systems/resend.md` |
| `nynu2009-stack/web-design` | `references/design-systems/revolut.md` | `design/web-design/references/design-systems/revolut.md` |
| `nynu2009-stack/web-design` | `references/design-systems/runwayml.md` | `design/web-design/references/design-systems/runwayml.md` |
| `nynu2009-stack/web-design` | `references/design-systems/sanity.md` | `design/web-design/references/design-systems/sanity.md` |
| `nynu2009-stack/web-design` | `references/design-systems/sentry.md` | `design/web-design/references/design-systems/sentry.md` |
| `nynu2009-stack/web-design` | `references/design-systems/spacex.md` | `design/web-design/references/design-systems/spacex.md` |
| `nynu2009-stack/web-design` | `references/design-systems/spotify.md` | `design/web-design/references/design-systems/spotify.md` |
| `nynu2009-stack/web-design` | `references/design-systems/stripe.md` | `design/web-design/references/design-systems/stripe.md` |
| `nynu2009-stack/web-design` | `references/design-systems/supabase.md` | `design/web-design/references/design-systems/supabase.md` |
| `nynu2009-stack/web-design` | `references/design-systems/superhuman.md` | `design/web-design/references/design-systems/superhuman.md` |
| `nynu2009-stack/web-design` | `references/design-systems/tesla.md` | `design/web-design/references/design-systems/tesla.md` |
| `nynu2009-stack/web-design` | `references/design-systems/together.ai.md` | `design/web-design/references/design-systems/together.ai.md` |
| `nynu2009-stack/web-design` | `references/design-systems/uber.md` | `design/web-design/references/design-systems/uber.md` |
| `nynu2009-stack/web-design` | `references/design-systems/vercel.md` | `design/web-design/references/design-systems/vercel.md` |
| `nynu2009-stack/web-design` | `references/design-systems/voltagent.md` | `design/web-design/references/design-systems/voltagent.md` |
| `nynu2009-stack/web-design` | `references/design-systems/warp.md` | `design/web-design/references/design-systems/warp.md` |
| `nynu2009-stack/web-design` | `references/design-systems/webflow.md` | `design/web-design/references/design-systems/webflow.md` |
| `nynu2009-stack/web-design` | `references/design-systems/wise.md` | `design/web-design/references/design-systems/wise.md` |
| `nynu2009-stack/web-design` | `references/design-systems/x.ai.md` | `design/web-design/references/design-systems/x.ai.md` |
| `nynu2009-stack/web-design` | `references/design-systems/zapier.md` | `design/web-design/references/design-systems/zapier.md` |
| `nynu2009-stack/web-design` | `references/icon-library.md` | `design/web-design/references/icon-library.md` |
| `nynu2009-stack/web-design` | `references/interaction-patterns.md` | `design/web-design/references/interaction-patterns.md` |
| `nynu2009-stack/web-design` | `references/motion-library.md` | `design/web-design/references/motion-library.md` |
| `nynu2009-stack/web-design` | `references/quality-checklist.md` | `design/web-design/references/quality-checklist.md` |
| `nynu2009-stack/web-design` | `references/scene-defaults.md` | `design/web-design/references/scene-defaults.md` |
| `nynu2009-stack/web-design` | `references/scroll-story-patterns.md` | `design/web-design/references/scroll-story-patterns.md` |
| `nynu2009-stack/web-design` | `references/style-seeds.md` | `design/web-design/references/style-seeds.md` |
| `nynu2009-stack/web-design` | `references/text-decoration-rules.md` | `design/web-design/references/text-decoration-rules.md` |
| `nynu2009-stack/web-design` | `scripts/crawl_website.py` | `design/web-design/scripts/crawl_website.py` |
| `nynu2009-stack/web-design` | `scripts/extract_design_tokens.py` | `design/web-design/scripts/extract_design_tokens.py` |
| `nynu2009-stack/web-design` | `scripts/fetch_unsplash_images.py` | `design/web-design/scripts/fetch_unsplash_images.py` |

</details>
