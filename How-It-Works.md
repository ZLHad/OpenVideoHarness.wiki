**English** · [中文](工作原理)

The model doesn't paint pixels. It writes a program that, given a time t, draws the frame at t. A renderer (headless Chrome, Manim) calls that program once per frame, and FFmpeg joins the frames and the sound into an MP4. OpenVideoHarness is the craft around that loop: what to build, in what order, and how to check it. The rules themselves are in [CLAUDE.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/CLAUDE.md) (the agent's entry point; `AGENTS.md` is an identical copy for Codex and other agents) and in the [playbook](https://github.com/ZLHad/OpenVideoHarness/tree/main/playbook).

## Video as code

Because every frame is a pure function of t, three things follow:
- **It's deterministic.** The same t always gives the same frame, so rendering can run in parallel, resume after a stop, or jump to any moment.
- **It can check itself.** Any moment can be rendered on its own, so the agent lays frames out on a sheet and looks at them. It can't watch video or hear audio: it sees still frames and reads transcripts, timestamps and loudness numbers.
- **It can be forked.** A new language, song or style is a code change and a re-render.

Engines: HyperFrames (HTML + GSAP) by default; Manim CE for exact math; the bundled ClaudeAnimationBase (p5.js + p5.brush) for hand-drawn work; Remotion if you prefer React; Blender for true 3D; generative video with a code layer on top when you need real people or real physics. The selection table is in [playbook/00](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/00-paradigm.md).

## The pipeline: 10 stages, 3 gates

| Stage | Output |
|---|---|
| 0 Route | video type and engine, from the routing table in `CLAUDE.md` |
| 1 Brief + outline | `BRIEF.md` and a 3–7 part outline → **gate ①** |
| 2 Style | `STYLE.md`: palette, type, easing, safe area, bans |
| 3 Script + storyboard | `STORYBOARD.md` with the reads of every shot, a keyframe sheet, optionally an animatic → **gate ②** |
| 4 Audio first | voiceover, word timings, beat map; measured durations written back into the storyboard |
| 5 Engine | render script, shared helpers, one sample scene; the same frame rendered out of order must match |
| 6 Scenes | one file per scene; long films split into chapters for parallel subagents |
| 7 Review | the 20-item checklist, then a scored review by a fresh-context reviewer |
| 8 Render | a draft first → **gate ③** → the final |
| 9 Deliver | MP4, source, render commands, asset log, `LESSONS.md` |

```mermaid
flowchart LR
  A["0 Route<br/>type + engine"] --> B["1 Brief + outline"]
  B --> G1{{"Gate ①"}}
  G1 --> C["2 Style<br/>3 Storyboard"]
  C --> G2{{"Gate ②"}}
  G2 --> D["4 Audio first"]
  D --> E["5–6 Engine + scenes"]
  E --> F{"7 Review<br/>20 items · 7 scores"}
  F -- fails --> E
  F -- passes --> H["8 Draft"]
  H --> G3{{"Gate ③"}}
  G3 -- notes --> E
  G3 -- approved --> I["8 Final<br/>9 Deliver + lessons"]
```

Pass conditions for every stage: [playbook/01-pipeline.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/01-pipeline.md).

## Why the gates

Human judgment is worth most while changes are cheap. Changing a storyboard takes minutes; changing finished code takes hours. So the agent stops three times (outline, storyboard with a keyframe sheet, first draft) and waits. It skips a gate only when you choose `quick` or say plainly in the chat that you don't want to review. Your exact words and the date go into `REVIEW.md`, and a fresh-context reviewer stands in for the gates you skipped.

## Reads: the unit of pacing

A read is one thing the viewer must understand. Each shot lists its reads in order, each with a start and end time. A read needs time to be found, understood and digested, and two important reads never overlap. If the reads don't fit, the shot gets longer or loses a read; nothing gets squeezed. Pacing is where AI video most often fails, which is why the storyboard comes before any code. (The idea comes from ClaudeAnimationBase's `ANIMATION_GUIDE.md`.)

## Sound first

When there is sound, sound sets the timing. The agent makes the narration or music first, measures when every line, word and beat lands (`timeline.json`, `music.beats.json`), and the picture follows. A silent video takes its length from the reads and must make sense with the sound off. See [Sound and Voice](Sound-and-Voice).

## Self-review

The agent checks its work in layers, cheapest first ([playbook/02](https://github.com/ZLHad/OpenVideoHarness/blob/main/playbook/02-verification.md)):

1. **Does it run?** Lint, compile, dry-run.
2. **Checks without looking.** Bounding-box overlaps, black, frozen or silent stretches, frame counts, determinism spot checks.
3. **Looking at stills.** A *contact sheet* for composition, a *strip* of consecutive frames for timing, a *crop* for faces and details; each cut ±0.5 s on its own; a phone-size sheet at 360 px per frame.
4. **Critique as a choice.** A vision model picks from grid positions or rendered variants instead of guessing pixel offsets.
5. **A reviewer who didn't make it.** A fresh-context agent plays a harsh motion director and sees only the frames, the checklist and the storyboard, never the author's notes.
6. **Whole-film viewing (optional).** Gemini can read a video, but it samples about one frame per second: fine for the story, blind to fast motion.
7. **You.** The final call on taste and sound.

Every draft has to clear two bars ([TASTE_CHECKLIST.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/templates/TASTE_CHECKLIST.md)):
- **20 pass/fail items** across composition, text, colour, motion, pacing and content. Any FAIL goes back for a fix.
- **7 scored dimensions** (1–10): hook, phone readability, motion quality, variety, composition and polish, content accuracy, audio-visual sync. Each one must reach 8; the average doesn't count. The scorer is never the author: when the first 26 style swatches were reviewed, their makers scored themselves 1–2 points higher than the independent reviewer did.

The seven dimensions, the bar of 8 and the three rounds come from community practice; the checklist notes that the original sources could not all be verified.

Sound is measured the same way. `bin/vh qa` scans the final mix for digital silence, dropouts, pumping and clicks, and checks that every cue lands within one frame.

## Effort

One switch sets how much of all this happens (see "努力程度" in [CLAUDE.md](https://github.com/ZLHad/OpenVideoHarness/blob/main/CLAUDE.md), or run `bin/vh effort`):

| | `quick` | `standard` (default) | `studio` |
|---|---|---|---|
| For | trying a direction, drafts | most real videos | launch films, flagship pieces |
| Gates | none | ① ② ③ | ① ② ③, plus rendered style samples and a full-length animatic |
| Self-review | one contact sheet for the whole film | every scene: sheet, strips, crops | the same, plus phone size, loop seams, lossless determinism, a scan for silent failures |
| Scored review | none | 1 round, fix the worst 3 | at least 3 rounds; all 7 scores ≥ 8 |
| A 30 s film takes about | 10–30 min | 1–2 h | 3 h or more |

Only you can lower the level; the agent may not downgrade to save time. Some things hold at every level: every frame a pure function of t, facts copied from the source, no API keys in files, no digital silence mid-film, at most 3 full-screen white flashes per second, minimum type sizes, recorded asset licenses, and a `bin/vh check` before delivery.

## The seven hard rules

1. Every frame is a pure function of t: no `Math.random()`, `Date.now()`, CSS transitions or `@keyframes`; use seeded hashes.
2. With sound, audio sets the timing.
3. Storyboard before code.
4. Self-review every scene.
5. Facts are copied from the source; anything uncertain goes into `NOTES.md`, not the video.
6. Work only inside `projects/`; engines are templates and references are read-only.
7. No API keys in files; read them from environment variables.

When rules conflict: what you say in the chat, then the type doc, then the project's `STYLE.md`, then `playbook/`, then external references.

## Lessons flow back

Every project keeps a `LESSONS.md`. General lessons move into `playbook/` or into a type doc's checks, so the next film starts better. Many rules in the repo began this way. For example, "a dramatic stop is a held breath, never digital silence" came from the intro film: its second version paused on true silence, and the user heard the music stall.
