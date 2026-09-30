**English** · [中文](样片)

Every film on this page was made by an agent reading only this repo's docs. Each folder keeps the brief, storyboard, review notes, fix-up log and full source, so you can start a similar video from it. The README shows compressed GIF previews; the originals are each folder's `media/final.mp4`.

## The five showcase films

| # | Film | Type · engine | Format | What to look at |
|---|---|---|---|---|
| 00 | [Launch short](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/00-promo-launch-film) | promo · HyperFrames | 20 s, 1920×1080, silent | A launch film built only from real material: the real output of `bin/vh new`, the routing table copied verbatim. Snapshot rounds, drafts and a fresh-context review, with every FAIL and fix logged in `NOTES.md` |
| 01 | [Clawd and the leaf](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/01-handdrawn-clawd-leaf) | hand-drawn · ClaudeAnimationBase (p5.brush) | 12 s, 1920×1080, 24 fps, silent | Reads used as a timing sheet; three review rounds of sheets, strips and crops, about 20 logged FAILs fixed |
| 02 | [Why does a LEO satellite's signal change pitch?](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/02-short-leo-doppler) | knowledge short · HyperFrames | 24.8 s, 1080×1920, silent | Works with the sound off: burned-in Chinese captions, a chart computed from real orbital numbers, and the one exaggeration labelled on screen |
| 03 | [A square wave from sine waves](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/03-math-fourier) | math explainer · Manim CE | 25 s, 1920×1080, silent | 3Blue1Brown-style colour discipline; a fresh-context reviewer said "don't ship as-is", and the final cut applies its four fixes |
| 04 | [Intro film](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/04-intro-film) | promo · HyperFrames + Three.js | 81 s, 1920×1080, with sound and zh/en subtitle tracks | One continuous 3D shot and a score composed in code, with 97 SFX events. The history is in the folder: an outline rejected at gate ①, an authorized overnight run, a look-dev in three intensities after the user's notes. The final mix: 180/180 cues within one frame |

What each folder holds: `BRIEF.md`, `STYLE.md`, `STORYBOARD.md`, `NOTES.md` (decisions, fact checks, every review round), `LESSONS.md`, the source (`index.html`, `compositions/`, `src/` or `scenes/`), and `media/` with `final.mp4`, a preview GIF and a contact sheet. The folder READMEs also say what the docs helped with and where the agent got stuck, which is useful if you want to improve the harness.

**In progress:** narration and background music for films 00–03, which are silent today.

## The 28 style swatches

Each preset in `styles/` has a 5-second swatch at 1280×720 with its own code-composed score:
- the swatch: `styles/<slug>/media/swatch.mp4`, with a poster frame beside it;
- its source: `styles/<slug>/swatch.js` for the picture and `score.json` for the music;
- all 28 together: [gallery.jpg](https://github.com/ZLHad/OpenVideoHarness/blob/main/styles/gallery.jpg) and [gallery.mp4](https://github.com/ZLHad/OpenVideoHarness/blob/main/styles/gallery.mp4) (the reel is picture-only for now).

All swatches show the same content, so you can compare styles directly. How to use them and how they were reviewed: [Style Library](Style-Library).

**In progress:** a more distinct, genre-true soundtrack for every swatch, through an extended music engine.

## Also worth watching

The [case studies](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/README.md) break down community films made the same way, from a 156-second hand-drawn MV to a five-minute WebGL history film. Links to the originals are in the README's "Similar work from the community" section.

## Add yours

Films made with the harness are welcome in `showcase/` as a pull request. Include the brief, storyboard, notes, lessons, source and `media/final.mp4`, plus a preview made with `bin/vh gif`. See [Contributing](Contributing).
