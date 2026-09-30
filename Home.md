**English** · [中文](#中文)

# OpenVideoHarness Wiki

<a href="https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/04-intro-film"><img src="https://raw.githubusercontent.com/ZLHad/OpenVideoHarness/main/showcase/04-intro-film/media/poster.png" width="720" alt="A frame from the OpenVideoHarness intro film"></a>

OpenVideoHarness lets coding agents such as Claude Code and Codex make videos by writing programs, and makes the results dependable. It is a set of docs, templates and one command-line tool (`bin/vh`) that sits on top of rendering engines like HyperFrames, Manim, Remotion and p5.brush.

**Who it's for:** people who already work with a coding agent and want explainers, science shorts, launch films, music videos, data stories or paper videos without animating by hand. Also researchers who study how agents make video, and anyone who wants to add a video type, a style or a case study.

The [repository](https://github.com/ZLHad/OpenVideoHarness) holds the rules and the reference material. This wiki is the map: where to start, how the parts fit, what works today and what comes next.

## 60-second tour

1. One command installs the repo, the bundled hand-drawn engine and the agent skill. `bin/vh doctor` checks your tools.
2. Open Claude Code or Codex in the repo and describe the video in a sentence.
3. The agent picks one of 8 video types and reads that type's workflow: engine, steps, taste, bans.
4. **Gate ①**: a one-screen outline, with 2–3 styles to choose from.
5. **Gate ②**: a storyboard, with one keyframe per shot on a single sheet.
6. Sound comes first. Then it writes the film scene by scene, looks at its own frames, measures the mix and fixes whatever fails a 20-item checklist. A reviewer who didn't make the film scores the draft.
7. **Gate ③**: the first draft, plus the 2–3 things it likes least. Once you approve, it renders the final and writes what it learned back into the docs.

Want a quick try without the stops? Ask for a "quick draft" (effort level `quick`).

## Start here

| You are… | Read |
|---|---|
| New to it | [Getting Started](Getting-Started) → [FAQ](FAQ) |
| Making a video | [Video Types](Video-Types) → [Style Library](Style-Library) → [Sound and Voice](Sound-and-Voice) → [Showcase](Showcase) |
| Contributing | [Contributing](Contributing) → [Roadmap](Roadmap) → [Project Status](Project-Status) |
| Researching agent video | [How It Works](How-It-Works) → [research mechanisms](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/06-research-mechanisms.md) → [case studies](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/README.md) |

Stuck? See [Troubleshooting](Troubleshooting). Unfamiliar word? See the [Glossary](Glossary).

## Status on 2026-10-01

| | |
|---|---|
| Version | v0.2.1 ([release](https://github.com/ZLHad/OpenVideoHarness/releases/tag/v0.2.1), 2026-09-30), plus unreleased changes on `main`: Linux fixes, CI and branch rules, audio defaults, ElevenLabs word timing, community files |
| Works today | 8 video types · 28 style presets, each with a rendered 5-second swatch · three review gates and three effort levels · Chinese and English voiceover, bilingual captions, code-composed music, 15 built-in sound effects, mixing and audio QA · CI on Linux and macOS |
| In progress | genre-true soundtracks for all 28 swatches, on a new music engine ([PR #13](https://github.com/ZLHad/OpenVideoHarness/pull/13)) · narration and music for showcase films 00–03 · a README gallery of playable samples · fixes from a second review ([#14](https://github.com/ZLHad/OpenVideoHarness/pull/14), [#15](https://github.com/ZLHad/OpenVideoHarness/pull/15)) |

Details: [Roadmap](Roadmap) · [Project Status](Project-Status)

---

## 中文

[English](#openvideoharness-wiki) · **中文**

OpenVideoHarness 让 Claude Code、Codex 这类 coding agent 用写程序的方式做视频，而且做得稳。它是一套文档、模板和一个命令行工具 `bin/vh`，架在 HyperFrames、Manim、Remotion、p5.brush 这些渲染引擎之上。

**适合谁**：已经在用 coding agent，想做科普讲解、知识短视频、发布片、MV、数据故事或论文视频，又不想手工做动画的人；研究 agent 怎么做视频的人；想给它加视频类型、风格或案例的贡献者。

规则和参考资料以[仓库](https://github.com/ZLHad/OpenVideoHarness)为准。这个 wiki 是一张地图：从哪里开始、各部分怎么配合、现在能用什么、接下来做什么。

### 60 秒看懂

1. 一条命令装好仓库、自带的手绘引擎和 agent skill，`bin/vh doctor` 检查环境。
2. 在仓库里打开 Claude Code 或 Codex，用一句话说你要什么视频。
3. agent 判断它属于 8 类视频中的哪一类，去读那一类的工作流：用什么引擎、分几步、什么算好看、什么不许做。
4. **关卡 ①**：一屏长的大纲，附两三个风格让你挑。
5. **关卡 ②**：分镜，加一张每镜一帧的预览图。
6. 先做声音，再逐段写代码。每写完一段就看自己渲出来的帧、测混音，照 20 条清单改到合格；整片再交给一个没参与制作的 reviewer 打分。
7. **关卡 ③**：初版，外加它自己最不满意的两三处。你点头后它出成片，并把踩过的坑写回文档。

只想快速试一版？说"快速出一版"（努力程度 `quick`），它就不停下来问你。

### 从哪里开始

| 你是 | 先读 |
|---|---|
| 第一次用 | [快速开始](快速开始) → [常见问题](常见问题) |
| 要做视频 | [视频类型](视频类型) → [风格库](风格库) → [声音与配音](声音与配音) → [样片](样片) |
| 想参与贡献 | [参与贡献](参与贡献) → [路线图](路线图) → [项目状态](项目状态) |
| 做相关研究 | [工作原理](工作原理) → [学术工作里的机制](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/06-research-mechanisms.md) → [案例库](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/README.md) |

遇到问题看[排错](排错)，名词不熟看[术语表](术语表)。

### 当前状态（2026-10-01）

| | |
|---|---|
| 版本 | v0.2.1（[Release](https://github.com/ZLHad/OpenVideoHarness/releases/tag/v0.2.1)，2026-09-30）；`main` 上另有尚未发版的改动：Linux 修复、CI 和分支规则、声音默认值、ElevenLabs 词级时间、社区文件 |
| 现在能用 | 8 类视频 · 28 个风格预设，各带一段真渲的 5 秒样片 · 三道人工关卡和三档努力程度 · 中英配音、双语字幕、代码作曲、15 个内置音效、混音和音频质检 · Linux 和 macOS 上的 CI |
| 正在做 | 给 28 个样片配上更贴合各自风格的配乐，用新的配乐引擎（[PR #13](https://github.com/ZLHad/OpenVideoHarness/pull/13)）· 给 showcase 00–03 加旁白和配乐 · README 里可以直接播放的样片展示 · 第二轮复查的修复（[#14](https://github.com/ZLHad/OpenVideoHarness/pull/14)、[#15](https://github.com/ZLHad/OpenVideoHarness/pull/15)） |

详见[路线图](路线图)和[项目状态](项目状态)。
