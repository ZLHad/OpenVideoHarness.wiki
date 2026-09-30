**English** · [中文](视频类型)

The agent routes every request to one of 8 video types and then reads that type's workflow. A type doc covers when to use the type, the engine, the steps, what looks good, what is banned, a prompt block that `bin/vh new` pastes into your brief, the checks to run, and cases to learn from. The routing table is in [CLAUDE.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/CLAUDE.md).

| # | Type (`bin/vh new` name) | For | Default engine | Look at | Doc |
|---|---|---|---|---|---|
| 01 | Math and science explainers (`math`) | a principle, theorem, algorithm or physical process, 3Blue1Brown style; usually 1–10 min, 16:9 | Manim CE | [showcase 03](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/03-math-fourier) (Fourier series), [Code2Video case](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/explainer-code2video.md) | [01](https://github.com/ZLHad/OpenVideoHarness/blob/main/video-types/01-math-science-explainer.md) |
| 02 | Knowledge shorts, vertical or wide (`short`) | 30–90 s explainers for Douyin, Bilibili, Xiaohongshu, Shorts or TikTok, with no presenter on camera | HyperFrames | [showcase 02](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/02-short-leo-doppler) (LEO Doppler), [black-hole explainer case](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/explainer-interstellar-blackhole.md) | [02](https://github.com/ZLHad/OpenVideoHarness/blob/main/video-types/02-knowledge-short.md) |
| 03 | Product and launch films (`promo`) | 10–90 s launch films, app and SaaS promos, feature reveals, project intros | HyperFrames | [showcase 00](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/00-promo-launch-film), [showcase 04](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/04-intro-film), [HeyGen launch films case](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/promo-hyperframes-launches.md) | [03](https://github.com/ZLHad/OpenVideoHarness/blob/main/video-types/03-product-promo.md) |
| 04 | Lyric videos and MVs (`mv`) | a video for a song you made or licensed: a painted MV with lyrics off screen, or kinetic type | ClaudeAnimationBase (p5.brush) or HyperFrames | [P(doom) case](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/mv-pdoom.md), [Functional Emotions case](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/mv-functional-emotions.md) | [04](https://github.com/ZLHad/OpenVideoHarness/blob/main/video-types/04-lyric-music-video.md) |
| 05 | Data stories (`data`) | one conclusion from data: a trend, comparison, ranking or distribution | HyperFrames + SVG | no showcase yet; the presets [`editorial-data`](https://github.com/ZLHad/OpenVideoHarness/tree/main/styles/editorial-data), [`bubble-chart-story`](https://github.com/ZLHad/OpenVideoHarness/tree/main/styles/bubble-chart-story), [`isotype`](https://github.com/ZLHad/OpenVideoHarness/tree/main/styles/isotype) | [05](https://github.com/ZLHad/OpenVideoHarness/blob/main/video-types/05-data-story.md) |
| 06 | Paper and conference videos (`paper`) | paper explainers, ~30 s teasers, 3–5 min explainers, talk recordings, supplementary videos | Manim (mechanisms) + HyperFrames (structure, results) | [Paper2Video case](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/paper-paper2video.md), [Code2Video case](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/explainer-code2video.md) | [06](https://github.com/ZLHad/OpenVideoHarness/blob/main/video-types/06-paper-explainer.md) |
| 07 | Hand-drawn, watercolour, whiteboard, paper-cut (`handdrawn`) | character shorts and hand-drawn explainers; Chinese characters written in stroke order | ClaudeAnimationBase (p5.brush, bundled) | [showcase 01](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/01-handdrawn-clawd-leaf) (Clawd and the leaf), [P(doom) case](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/mv-pdoom.md) | [07](https://github.com/ZLHad/OpenVideoHarness/blob/main/video-types/07-hand-drawn.md) |
| 08 | Brutalist, meme and fast-cut edits (`meme`) | 15–40 s memes, opinion cuts, visual hooks for tech social media | HyperFrames | [Claude Pop case](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/mv-claude-pop.md), the preset [`brutalist-meme`](https://github.com/ZLHad/OpenVideoHarness/tree/main/styles/brutalist-meme) | [08](https://github.com/ZLHad/OpenVideoHarness/blob/main/video-types/08-brutalist-meme.md) |

## How routing works

- One sentence is the normal case. The agent fills the brief from the type's defaults and asks at most three questions that change the result.
- A video can span two types, say a paper explainer cut as a vertical short. The agent reads both docs, and the main type wins where they disagree.
- When nothing fits, the agent picks an engine from the table in [playbook/00](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/00-paradigm.md) and writes down why in `NOTES.md`.

## Not a type (yet)

| You want | Where the guidance is |
|---|---|
| Realistic people, real physics, a live-action feel | [playbook/05](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/05-hybrid-genvideo.md): a generative video model with a code layer on top. It costs money and results vary, so the budget is confirmed with you in the brief before anything is spent |
| Effects, transitions, particles, shaders, audio-reactive picture | [playbook/08](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/08-vfx-and-motion-sources.md) |
| 3D or shader films (Three.js) | No type doc yet. Use the promo type's motion rules plus playbook/08 (one-take camera paths, effect presets, sub-frame motion blur); [showcase 04](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/04-intro-film) is the worked example. A 3D type doc is on the [Roadmap](Roadmap) |
| "How was this video made?" | [playbook/07](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/07-reverse-engineer.md): break a reference film down; the result is a new case study in `cases/` |
| Editing existing footage, talking heads | Not covered yet. The README roadmap lists it as a possible type 9; [community-skills.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/references/community-skills.md) points to community editing skills |

## Starting a project of a given type

```bash
bin/vh types                                   # the 8 types and their docs
bin/vh new short leo-doppler                   # projects/<date>-leo-doppler with a portrait HyperFrames scaffold
bin/vh new math fourier --style dark-math      # with a style preset
bin/vh new promo launch --effort studio        # with an effort level
```

You rarely need to run these yourself: the agent does it once it has routed your request. Choosing a look comes next: [Style Library](Style-Library).
