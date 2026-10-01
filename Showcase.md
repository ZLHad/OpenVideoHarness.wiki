**English** · [中文](样片)

Every film on this page was made by an agent reading only this repo's docs. Each folder keeps the brief, storyboard, review notes, fix-up log and full source, so you can start a similar video from it. The README shows compressed, silent GIF previews; the originals, with their soundtracks, are each folder's `media/final.mp4`.

## The five showcase films

| # | Film | Type · engine | Format | What to look at |
|---|---|---|---|---|
| 00 | [Launch short](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/00-promo-launch-film) | promo · HyperFrames | 20 s, 1920×1080, code-composed score and 41 sound effects | A launch film built only from real material: the real output of `bin/vh new`, the routing table copied verbatim. Snapshot rounds, drafts and a fresh-context review, with every FAIL and fix logged in `NOTES.md`. The electronic score has a bar head on every cut |
| 01 | [Clawd and the leaf](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/01-handdrawn-clawd-leaf) | hand-drawn · ClaudeAnimationBase (p5.brush) | 12 s, 1920×1080, 24 fps, cartoon score and 38 sound effects | Reads used as a timing sheet; three review rounds of sheets, strips and crops, about 20 logged FAILs fixed. The underscore runs on the animation's own 120 BPM grid and the effects mimic the action as it happens |
| 02 | [Why does a LEO satellite's signal change pitch?](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/02-short-leo-doppler) | knowledge short · HyperFrames | 24.8 s, 1080×1920, Chinese narration, a light score, 23 effects | Still works with the sound off: burned-in Chinese captions, a chart computed from real orbital numbers, and the one exaggeration labelled on screen. The satellite's beacon is audible, and its pitch follows the chart's Doppler curve |
| 03 | [A square wave from sine waves](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/03-math-fourier) | math explainer · Manim CE | 25 s, 1920×1080, English narration and a felt-piano score | 3Blue1Brown-style colour discipline; a fresh-context reviewer said "don't ship as-is", and the final cut applies its four fixes. Each harmonic sounds its own tone as it is added |
| 04 | [Intro film](https://github.com/ZLHad/OpenVideoHarness/tree/main/showcase/04-intro-film) | promo · HyperFrames + Three.js | 81 s, 1920×1080, with sound and zh/en subtitle tracks | One continuous 3D shot and a score composed in code, with 97 SFX events. The history is in the folder: an outline rejected at gate ①, an authorized overnight run, a look-dev in three intensities after the user's notes. The final mix: 180/180 cues within one frame |

What each folder holds: `BRIEF.md`, `STYLE.md`, `STORYBOARD.md`, `NOTES.md` (decisions, fact checks, every review round), `LESSONS.md`, the source (`index.html`, `compositions/`, `src/` or `scenes/`), and `media/` with `final.mp4`, a preview GIF and a contact sheet. Films 00–03 also have `audio/` (the score, the sound-effect timing, the beat map, and for 02 and 03 the narration script and timelines) and `tools/build_audio.sh`. The folder READMEs also say what the docs helped with and where the agent got stuck, which is useful if you want to improve the harness.

## The soundtracks of films 00–03

These four were made and finished silent. Their sound was fitted to the finished pictures afterwards, and no picture timing changed. Each score and each sound-effect list is code (`audio/score.json`, `audio/events.json`, where every event time is taken from the scene code), mixed with the profile for its type (promo, cartoon, short, explainer), and `tools/build_audio.sh` rebuilds the soundtrack with the same bytes every run.

- **Checked with instruments.** No digital silence, dropouts or pumping; every sound cue within one frame (29 of 29 in 00, 30 of 30 in 01, 18 of 18 in 02; 03's sounds all swell, so it has no cues to check); all four at −14.0 LUFS and under −1.5 dBTP after the AAC encode.
- **The narration is AI-synthesized** (Gemini TTS, with an inaudible SynthID watermark): voice Aoede in Chinese for 02, voice Iapetus in English for 03. The takes can't be regenerated, so each narration master is committed as lossless FLAC, and the NOTES say so.
- **Colour.** 01 and 03 were re-encoded as limited-range BT.709 with all four colour tags, because a browser read their old tags (01) or missing tags (03) differently from ffmpeg and shifted saturated colours. 00 and 02 already were.
- **Not yet.** The maintainer heard first candidate mixes, not these final profile mixes. Word timings for 02 and 03 are waiting on the next Gemini transcription quota reset; they will add per-word caption timing and a word-by-word check of the mix.

**In progress:** the intro film (04) is being remade as v5. The current cut still shows what was true when it was made: 8 video workflows and 9 playbook docs on screen.

## The 28 style swatches

Each preset in `styles/` has a 5-second swatch at 1280×720 with its own code-composed score:
- the swatch: `styles/<slug>/media/swatch.mp4`, with a poster frame beside it;
- its source: `styles/<slug>/swatch.js` for the picture, `score.json` for the music and `events.json` for the sound effects;
- all 28 together: [gallery.jpg](https://github.com/ZLHad/OpenVideoHarness/blob/main/styles/gallery.jpg) and [gallery.mp4](https://github.com/ZLHad/OpenVideoHarness/blob/main/styles/gallery.mp4), the reel with each swatch's own sound.

All swatches show the same content, so you can compare styles directly. The 28 scores each have a genre, instruments and room of their own, and were measured against each other (how far apart they are, and what the ruler can't tell) in [Style Library](Style-Library#sound-28-different-scores).

## Also worth watching

The [case studies](https://github.com/ZLHad/OpenVideoHarness/blob/main/cases/README.md) break down community films made the same way, from a 156-second hand-drawn MV to a five-minute WebGL history film. Links to the originals are in the README's "Similar work from the community" section.

## Add yours

Films made with the harness are welcome in `showcase/` as a pull request. Include the brief, storyboard, notes, lessons, source and `media/final.mp4`, plus a preview made with `bin/vh gif`. See [Contributing](Contributing).
